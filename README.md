# FluxerTranslator —— Fluxer 聊天翻译 LSPosed 模块

一个面向 **Fluxer**（`com.fluxer`，开源 Flutter 聊天客户端）的 LSPosed 模块，在 **Native 层拦截网络明文数据**，把聊天消息 JSON 中的 `content` 字段通过在线翻译 API 翻译成中文，再原样写回，实现「界面消息自动翻译」。

---

## ⚠️ 先读这一节：技术现实与可行性

**Fluxer 是纯 Flutter 应用**，这决定了常规 Android Hook 手段全部无效：

| 常规做法 | 对 Fluxer 是否有效 | 原因 |
|---|---|---|
| Hook `TextView.setText` | ❌ 无效 | Flutter 用 Skia/Impeller 自绘文字，不走原生 TextView |
| Hook OkHttp | ❌ 无效 | Dart 层用 `dio`/`web_socket_channel`，不走 Java 的 OkHttp |
| Hook Java `JSONObject` | ❌ 无效 | JSON 解析在 Dart 层完成 |

因此本模块采用 **Native inline hook 网络收发函数** 的路线：

```
WebSocket/HTTPS 数据
        ↓
recv / read / SSL_read  (被 ShadowHook hook)
        ↓  拿到解密后的明文 buffer
扫描 JSON 中的 "content":"..." 字段
        ↓  JNI 同步回调
Java: TranslationEngine.translate() → 在线翻译 API
        ↓  译文写回 buffer（长度不变，空格填充）
Flutter 引擎正常渲染 → 界面显示译文
```

**必须知道的三个限制（不是代码 bug，是这条路线的固有约束）：**

1. **TLS 拦截点是否可用取决于 Fluxer 的 BoringSSL 编译方式。**
   Fluxer 用 Flutter 自带的 BoringSSL（静态编译进 `libflutter.so`），`SSL_read` 符号未必导出。模块会依次尝试 `libssl.so` → `libflutter.so` → `libboringssl.so`，并在 Logcat 打印结果。**如果三个都失败，会退回到 hook `recv/read`，此时只能拦截明文连接（很少见），实际翻译可能不生效。**

2. **缓冲区长度不变约束。**
   网络 buffer 长度不能改（改了会破坏 WebSocket/TCP 帧），所以只有**译文编码后 ≤ 原文**才会替换，多余空间用空格填充。英文翻中文通常更短，命中率高；反之则跳过该条。

3. **TCP 粘包/分包。**
   一条消息可能跨多个 `recv`，或多个消息粘在一个 `recv` 里。本模块做「尽力而为」的单 buffer 扫描，对大多数短消息有效，长消息/极端分片可能漏翻。

> 如果你要的是**稳定、100% 生效**的翻译，更可靠的两条路是：**(A) 直接改 Fluxer 开源代码重新编译**（它已内置 `local_translation` 依赖）；**(B) 用 MITM 代理 + 自签证书**。本模块是 LSPosed 路线里最接近可用的方案，但需要你按版本实测适配。

---

## 项目结构

```
FluxerTranslator/
├── app/src/main/
│   ├── assets/xposed_init              # LSPosed 入口声明
│   ├── java/com/fluxer/translator/
│   │   ├── HookEntry.java              # Xposed 入口，进程启动早期安装 hook
│   │   ├── NativeBridge.java           # JNI 桥 + ShadowHook Java 层初始化
│   │   ├── TranslationEngine.java      # 在线翻译（MyMemory/Google/DeepL/自定义）+ 缓存
│   │   ├── Config.java / ConfigProvider.java  # 跨进程配置（ContentProvider）
│   │   └── SettingsActivity.java       # 设置界面
│   └── cpp/
│       ├── native-lib.cpp              # JNI 全局上下文、Java 回调
│       ├── hooks.cpp / hooks.h         # hook 安装调度
│       ├── hook_recv.cpp               # recv/recvfrom/read hook
│       ├── hook_ssl.cpp                # SSL_read hook（TLS 明文）
│       ├── json_patch.cpp              # JSON content 字段识别 + 等长替换
│       └── cJSON.c/.h                  # JSON 库（备用）
```

## 编译

环境：Android Studio（AGP 8.5+）、JDK 17、Android SDK 34、NDK（CMake 3.22.1）。

1. 用 Android Studio 打开本目录，等待 Gradle 同步（会自动拉取 Xposed API、ShadowHook、AndroidX）。
2. 连接设备/模拟器，确认已 root 且安装 **LSPosed（Zygisk 版）**。
3. `Build → Make Project`，生成 `app/build/outputs/apk/debug/app-debug.apk`。
4. 安装 APK 到设备。

> 无 GUI 时也可命令行：`./gradlew assembleDebug`（需先配置 `local.properties` 的 `sdk.dir`，并用 SDK 自带的 gradle wrapper）。

## 使用

1. 在 LSPosed 中启用本模块，**作用域勾选 Fluxer（`com.fluxer`）**。
2. 打开模块 App 设置界面，选择翻译引擎、目标语言，可填 API Key；点「测试翻译」验证。
   - **MyMemory**：免费、无需 Key，有频率限制，适合测试。
   - **Google**：非官方接口，部分地区不可用。
   - **DeepL**：需在 `api-free.deepl.com` 申请 Key。
   - **custom**：自建翻译服务，POST JSON `{"text":..,"target":..}` 返回 `{"text":..}`。
3. **完全杀掉 Fluxer 进程**后重新启动（hook 在进程启动时安装）。
4. 打开一条英文消息，Logcat 过滤 `FluxerTranslator` 观察日志（需打开「调试日志」）。

## 工作原理与已知限制

> **为什么不用 Hook `TextView`？** Fluxer 是 Flutter 应用，界面由 Skia/Impeller 自绘，文本不经 Android `TextView`；网络走 Dart 的 `dio`/`web_socket_channel`，不经 OkHttp。因此常规 Java 层 Hook 完全无效，必须在 native 层拦截 socket/TLS 明文。

- **拦截点**：优先 hook `SSL_read`（TLS 解密后的明文），失败则回退 `libc` 的 `recv`/`recvfrom`/`read`。hook 用字节跳动的 **ShadowHook** inline hook。
- **递归防护**：翻译请求发出的流量用 `thread_local tls_in_translation` 标记跳过，避免自我 hook 死锁。
- **长度不变的就地替换**：hook 无法改变 `recv` 返回长度，因此只在译文 UTF-8 字节数 ≤ 原文时原地覆盖并以空格补齐；更长则放弃该条。这是此方案的固有限制。
- **WebSocket 帧**：Fluxer 走 wss，客户端→服务端帧带 mask、服务端→客户端不带；网关消息是 JSON，形如 `{"t":"MESSAGE_CREATE","d":{"content":"..."}}`。本实现直接在明文里定位 `content` 字段，能覆盖文本帧；对 permessage-deflate 压缩、跨 TCP 包拆分的大消息无能为力。
- **BoringSSL 符号**：Flutter 内嵌的 BoringSSL 可能不导出 `SSL_read`，此时只有明文 ws 能被拦截，wss（绝大多数场景）不会被翻译。这是**最大的不确定性**，需要按目标版本实测适配（见下）。

### 如需进一步适配

- 用 `readelf -Ws libflutter.so | grep SSL_read` 确认符号是否存在；若被隐藏，可改用hook `libflutter.so` 内部导出名或地址偏移，或拦截 Dart runtime 的字符串构造。
- 更稳妥的替代路线（不属本模块范畴）：**重打包 Fluxer**（开源，已带 `local_translation` 依赖，在 Dart 层加翻译最可靠）或用 **MITM 代理 + 自签 CA**（需给用户装证书）。

## 代码质量说明

所有 native 源文件已通过 `g++ -fsyntax-only` 语法检查（在 stub 头文件下）。完整编译需在 Android Studio/NDK 环境完成，本环境未安装 Android SDK，因此未做真机编译验证。

## 许可与免责声明

本工程仅用于学习 Xposed/LSPosed native hook 技术。请遵守 Fluxer 的 AGPLv3 许可与当地法律，勿用于侵犯他人隐私或违反服务条款的用途。翻译需要联网调用第三方 API，注意消息内容会被发送到所选翻译服务。<tool_call:6124c78e>TaskUpdate<arg_key:6124c78e>taskId</arg_key:6124c78e><arg_value:6124c78e>5