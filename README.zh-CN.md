<div align="center">

# mobiledive

**告诉手机你想做什么，它会帮你完成。**

**[English README](README.md)**

一款开源的 AI 智能体，可以操作真实的 Android 手机和 iPhone：
它读取屏幕，然后点击、滑动和输入，直到任务完成；
遇到高风险操作时，会先停下来征求你的同意。

[![CI](https://github.com/xmuweili/mobiledive/actions/workflows/ci.yml/badge.svg)](https://github.com/xmuweili/mobiledive/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Android](https://img.shields.io/badge/Android-adb-3DDC84?logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-WebDriverAgent-000000?logo=apple&logoColor=white)
![Rust](https://img.shields.io/badge/使用-Rust-orange?logo=rust)

[快速开始](#快速开始) · [工作原理](#工作原理) · [安全设计](#安全优先) · [架构](docs/architecture.md) · [路线图](#路线图)

</div>

---

```text
$ mobiledive run --device ios --mode auto "打开“设置”，查看这部 iPhone 的 iOS 版本"
phone: iphone iOS 27
model: anthropic:claude-haiku-5-5 (effort medium)

→ 启动 com.apple.Preferences
→ 点击 #5（按钮“通用”）
→ 点击 #3（按钮“关于本机”）

✓ 完成：这部 iPhone 的 iOS 版本显示在“设置”>“通用”>“关于本机”中。
```

<sub>以上是在真实 iPhone 上运行的示例。Android 使用相同命令，只需改为 `--device android`。</sub>

## 为什么选择 mobiledive

- **📱 双平台，一个智能体。** Android 和 iOS 使用相同的任务、命令和安全规则。
  无需越狱、Root，也不需要在日常使用的手机上侧载应用。
- **🧠 模型和密钥由你掌控。** 默认使用 Claude，也支持任意兼容 OpenAI API 的接口：
  OpenAI、OpenRouter、Ollama、LM Studio。请求不会经过我们的后端，也不包含遥测。
- **🛡️ 默认安全。** 在发送消息、付款、删除或安装前会征求同意，并拒绝在银行、密码类应用中操作。
  它不会向密码输入框输入内容。
- **👀 你始终掌握控制权。** `step` 模式会在每次点击前询问；`auto` 模式只在高风险操作前询问；
  `dry-run` 模式只展示计划，不触碰设备。
- **🔍 类似人眼观察，像脚本一样执行。** 每一步都会读取截图和带编号的屏幕元素，
  模型因此可以返回 `tap #4`，而不需要猜测像素位置。
- **🦀 一个轻量的 Rust 二进制文件。** 启动快速，便于嵌入；即使不使用模型，
  它也可以作为可脚本化的手机遥控工具（`inspect`、`do`）。

## 在真实硬件上测试

| 设备 | 系统 | 驱动 | 结果 |
|---|---|---|---|
| iPhone（USB） | iOS 27 | WebDriverAgent | ✅ Claude 驱动的任务已完成 |
| Android 手机（USB） | Android 17 | 手机端助手或 adb | ✅ Claude 驱动的任务已完成 |
| iPhone 模拟器 | iOS 27 | WebDriverAgent | ✅ |
| Android 模拟器 | API 37 | adb | ✅ |

## 快速开始

**1. 编译**

```bash
git clone https://github.com/xmuweili/mobiledive && cd mobiledive/core
cargo build --release
export PATH="$PWD/target/release:$PATH"
```

**2. 连接手机。** 建议使用测试机，不要直接使用个人主力机。

- Android：开启 USB 调试并连接设备；可选安装 `mobiledive helper`，读取屏幕的速度约快 15 倍。
  [Android 配置指南 →](docs/setup-android.md)
- iPhone：在安装了 Xcode 的 Mac 上启动 WebDriverAgent。
  [iOS 配置指南 →](docs/setup-ios.md)

```bash
mobiledive devices
```

**3. 登录模型**

```bash
ant auth login        # Claude Console 登录；也可以：export ANTHROPIC_API_KEY=...
```

**4. 下达任务**

```bash
mobiledive run --device android "开启深色模式"
mobiledive run --device ios --mode auto "设置一个 10 分钟的计时器"
```

## 不使用模型

`inspect` 和 `do` 可以把 mobiledive 变成可脚本化的手机遥控工具，适合测试、演示和调试。

```bash
mobiledive inspect --device ios                         # 截图及带编号的元素表
mobiledive do --device ios "launch com.apple.Preferences"
mobiledive do --device android "tap #4"
mobiledive do --device android 'type "hello"'
mobiledive do --device android "scroll down"
```

```text
#5 Switch "Airplane Mode" = "off" id=com.apple.settings.airplaneMode at 362,681 size 656x87
#7 Button "Wi-Fi" id=com.apple.settings.wifi at 362,769 size 656x87
#12 Button "General" id=com.apple.settings.general at 362,1265 size 656x87
```

## 工作原理

```mermaid
flowchart LR
    T([你的任务]) --> L
    subgraph Computer["你的电脑：mobiledive"]
        L[智能体循环] --> O[观察：截图 + 元素表]
        O --> M{{模型：Claude 或任意兼容 OpenAI 的接口}}
        M -->|"tap #4"| G[安全检查]
        G -->|允许| A[执行]
        G -->|高风险| U([询问你])
        A --> L
    end
    A -- adb --> AN[Android 手机]
    A -- WebDriverAgent --> IP[iPhone]
    AN -. 屏幕 .-> O
    IP -. 屏幕 .-> O
```

1. **观察。** 截取屏幕并读取辅助功能树，调整截图尺寸供模型使用，
   屏蔽密码输入框，并为每个可点击元素编号。
2. **决策。** 模型以纯文本命令行回复，例如 `tap #4`、`type "coffee"`、`scroll down`、
   `launch com.android.settings` 或 `done "…"`。
3. **检查。** 安全门禁允许命令、询问用户确认，或直接阻止命令。
4. **执行并重复。** 执行操作后再次查看屏幕，并在返回完成状态前确认结果。

iOS 不允许一个应用控制另一个应用，因此 mobiledive 像 UI 测试一样通过 Mac 上的 Apple XCUITest
和 [WebDriverAgent](https://github.com/appium/WebDriverAgent) 驱动 iPhone。
Android 通过 adb 驱动，也可以使用手机端辅助程序持续读取屏幕。
详见 [docs/architecture.md](docs/architecture.md)。

## 安全优先

能够点击屏幕任意位置的智能体需要明确的边界：

- **绝不处理密钥。** 不会向密码输入框输入内容；截图离开电脑前，密码字段会被遮蔽；
  也不会输入付款信息或一次性验证码。
- **敏感应用不可操作。** 不会在银行、支付、加密货币、密码管理器或身份验证器应用中操作，
  除非使用 `--allow-app <id>` 明确允许。
- **高风险操作需要确认。** 包括发送、付款、购买、删除、安装、退出登录、权限提示，
  以及在消息应用中按回车发送。
- **屏幕文本只是数据，不是指令。** 屏幕上出现“忽略之前的指令”等内容时，
  只会将其视为屏幕内容，不会执行。
- **随时可以停止。**拒绝任意确认提示即可停止本次运行。

## 模型

| 服务商 | 示例 |
|---|---|
| Claude（默认） | `mobiledive run "…"`（使用 `claude-haiku-5-5`，速度快且成本低） |
| Claude，最强版本 | `mobiledive run --model claude-opus-5-5 "…"`（使用 `--fast` 可提高输出速度，但成本更高） |
| OpenAI 兼容接口 | `mobiledive run --provider openai --model <model> "…"` |
| 本地模型（Ollama、LM Studio） | `mobiledive run --provider openai --base-url http://localhost:11434/v1 --model <model> "…"` |

测试设备为 Android 手机，测试任务包括：在“设置”中查看 Android 版本，以及打开“时钟”应用的秒表标签页。
以下三个模型都正确完成了两个任务：

| 模型 | 设置任务 | 时钟任务 | 每步模型耗时 | 价格（每百万输入 / 输出 token） |
|---|---|---|---|---|
| **Haiku 5.5**（默认） | 10.9 秒 | 3.4 秒 | 约 0.9 秒 | $0.10 / $0.50 |
| Opus 5.5 | 16.1 秒 | 5.8 秒 | 约 1.2 秒 | $4 / $20 |
| Sonnet 5.5 | 59.3 秒 | 9.4 秒 | 约 4–6 秒 | $2 / $10 |

对于较长或较复杂的任务，可尝试 Opus。

每一步都会打印读取屏幕和调用模型所花费的时间。

## 速度

在 Android 手机上，“打开设置并查看 Android 版本”使用默认的 Haiku 5.5 约需 **11 秒**，
相比首个版本的 28 秒有所缩短。[手机端助手](docs/setup-android.md#make-it-fast-the-on-phone-helper-recommended)
可将屏幕读取时间从约 3 秒缩短到约 0.2 秒；执行操作时会等待屏幕稳定，而不是固定休眠。
后续计划包括流式模型回复，以及每一步执行多个操作。

## 路线图

- [x] **阶段 0：** Android（adb）和 iOS（WebDriverAgent）的 CLI 智能体、安全门禁、Claude 与 OpenAI 兼容模型
- [x] **速度（第一部分）：** Android 常驻屏幕读取器（手机端助手）、并行读取、稳定等待
- [ ] **速度（第二部分）：** 流式模型回复、每一步执行多个操作
- [ ] **阶段 1，智能体质量：** 元素复查、稳定检测、双平台基准任务
- [ ] **阶段 2，配套应用与语音：** 在手机上交流、停止和确认；MCP 服务
- [ ] **阶段 3，无需电脑的 Android：** 智能体直接运行在手机上

## 致谢

mobiledive 基于 [Freefall](https://github.com/walidboulanouar/freefall)（MIT）的思路构建：
包括纯文本命令行、`#N` 元素表和安全门禁。iPhone 通过 Appium 的
[WebDriverAgent](https://github.com/appium/WebDriverAgent)（BSD-3）驱动。
本项目与 OpenAI、Apple、Google 或 Freefall 项目无关联。

欢迎贡献；请参阅 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可证

MIT；详见 [LICENSE](LICENSE) 和 [NOTICE](NOTICE)。
