<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/freefall-logo-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/freefall-logo-light.png">
    <img src="assets/freefall-logo-light.png" alt="Freefall" width="320">
  </picture>
</h1>

<p align="center">
  <a href="https://github.com/walidboulanouar/freefall/actions/workflows/ci.yml"><img src="https://github.com/walidboulanouar/freefall/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-black?logo=apple" alt="macOS 14 or later">
</p>

<p align="center"><a href="README.md">English</a> | <b>简体中文</b></p>

<p align="center"><b>OpenAI Skydive 的头号开源替代品。你说，它来点。</b></p>

<p align="center">
  <img src="assets/freefall-hook-talk-small.gif" alt="Freefall 动起来的样子：你说出想做的事，Freefall 伙伴飞到屏幕上正确的位置并帮你完成。" width="420">
</p>

Freefall 是一款 macOS 上的语音与屏幕代理，支持任意模型：OpenAI、Anthropic、Google Gemini、OpenRouter，或者跑在你自己机器上的模型。它实时串流你的屏幕和语音，在你还没说完时就开始行动，并把快速判断交给一个快速的决策模型，让大模型只负责规划。

## 安装

需要 Apple 芯片的 Mac，macOS 14 或更高版本；不支持 Intel Mac（[见下文](#intel-mac)）。Windows 和 Linux 为预览版：Windows MSI（尚未签名）和 Linux AppImage 都在 [Releases 页面](https://github.com/walidboulanouar/freefall/releases)。

<p>
  <a href="https://github.com/walidboulanouar/freefall/releases/latest/download/Freefall-macOS.dmg"><img src="https://img.shields.io/badge/Download-Freefall%20for%20macOS-black?style=for-the-badge&logo=apple" alt="下载 Freefall for macOS (DMG)"></a>
</p>

在终端里一行命令安装（安装前先校验 SHA-256，无需 sudo）：

```bash
curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh
```

Homebrew 还没发布。请用上面的单行安装脚本或 DMG。

从源码构建（需要 Command Line Tools，`xcode-select --install`，不需要 Xcode，以及 Python 3.11+ 或 [uv](https://docs.astral.sh/uv/)）：

```bash
git clone https://github.com/walidboulanouar/freefall && cd freefall
make app                      # 一条命令：.venv 里的 Python brain + Freefall.app
open app/build/Freefall.app
```

**第一次打开 DMG。** Freefall 还没有用 Apple Developer ID 签名，所以 macOS 会拦住首次打开：

1. 把 Freefall 拖进「应用程序」，打开一次。macOS 会提示无法检查它。
2. 打开「系统设置 > 隐私与安全性」，点 **仍要打开**（macOS 14 上也可以右键点应用选 **打开**）。

只需要操作一次。单行安装脚本会跳过这一步：它先对照 release 的 `SHA256SUMS` 校验下载，再清除 Freefall.app 的隔离标记。

应用会自己启动 brain。引导流程会请求三项权限，让你选择模型并粘贴密钥（保存在登录钥匙串里），明明白白地告诉你它会发送什么、发给谁（见 [什么东西会离开你的电脑](#what-leaves-your-computer)），然后跑一遍**试运行**：Freefall 在你真实屏幕上规划步骤，并显示它会在哪里操作，但不会点任何东西。还没有密钥？选 **Demo**，这是一个脚本化模型，不需要密钥，也不需要联网。

想在命令行里试同样的演示，运行 `freefall run --provider fake:demo --decider local --text hi`。如果演示里通常点击的位置落在截图外面，它会改用屏幕中心。

只用终端、不用 app：

```bash
make demo                     # 脚本化试运行，不需要密钥
make doctor                   # 缺什么、怎么修，用大白话告诉你
```

要测试各个服务商的连通性，运行 `freefall doctor --ping`。它会给每个有密钥的支持服务商发一条简短的文本请求，可能会产生费用。对于匹配的文本服务商，它使用你配置的模型，其他则使用默认模型。只测某一个模型，用
`freefall doctor --ping --ping-spec gemini:YOUR_MODEL_ID`。如果 ping 在 20 个 token 内没有返回文本，说明无法确定模型是否可用，会显示为检查失败。

## 工作原理

<p align="center">
  <img src="assets/freefall-feature-how-it-works.png" alt="Freefall 如何工作：屏幕流和语音流入规划模型，规划模型每行写一条命令；快速决策模型回答快速问题；每一行经过安全闸门后交给本机执行器；新画面再流回来。连按两次 Esc 停止一切；碰鼠标或键盘会暂停它。">
</p>

```mermaid
flowchart LR
    S[屏幕流<br/>变化触发，带时间戳] --> P
    V[语音<br/>部分转写] --> D
    D{决策模型<br/>是对我说的吗？完成了吗？有风险吗？} --> P
    P[规划模型<br/>每行一条命令] -->|写好一行就发一行| G
    D --> G
    G[安全闸门<br/>规则、风险、确认] --> E[执行器<br/>鼠标与键盘]
    E --> M[你的 Mac]
    M -->|新画面| S
    U[你：连按两次 Esc，<br/>鼠标或键盘] -.->|停止或暂停| E
```

## 功能特性

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/freefall-readme-hero-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/freefall-readme-hero-light.png">
    <img src="assets/freefall-readme-hero-light.png" alt="你说，它来点。一句口头请求“在通讯录里找 Jev”，以及 Freefall 光标飞向 Mac 上通讯录应用搜索框的画面。">
  </picture>
</p>

- **原生 macOS 应用。** 菜单栏应用，支持按住说话（默认快捷键 ⌃Space）、一个在屏幕上显示即将操作位置的伙伴，以及四种输入模式：试运行、后台（在别的应用里操作，指针不动）、驾驶、引导（只解释、指点和绘制，绝不操作）。见 [macOS 应用](#the-macos-app)。
- **语音回复，默认关闭。** 回答默认以文字显示在屏幕上。打开“语音朗读回复”（设置 > 语音）后，每条回复一到就会念出来，在本机完成，不需要密钥、不需要联网。也可以选配 OpenAI 语音。按下说话快捷键（默认 ⌃Space）或 Esc 会立刻停止朗读。
- **任意模型。** 用一个 `vendor:model` 字符串选择规划模型：OpenAI、Anthropic、Gemini、OpenRouter、Ollama、LM Studio、vLLM 或任何兼容 OpenAI 的服务器。也可以用你的 ChatGPT 订阅，无需 API Key，通过你已登录的 Codex CLI 运行。没有厂商 SDK；每个适配器都是轻量 HTTP 客户端。
- **持续屏幕。** 基于 ScreenCaptureKit 的采集，只发送发生变化的帧，经过缩放并带时间戳。支持 Retina 和多显示器。可以用 `--exclude-app <bundle id>` 把某个应用从采集里隐藏。
- **语音输入。** 实时麦克风或 WAV 文件。你说话过程中就会检查部分转写，请求一完整代理立刻开始。
- **语音留在本机。** `--stt whisper-local`（设置 > 语音 > “语音留在本机”）用 127.0.0.1 上的本地 Whisper 服务器把语音转成文字；其他主机、重定向和代理一律拒绝。见 [语音留在本机](#voice-that-stays-on-your-mac)。
- **说你的语言。** `--stt-language es`（或 fr、de、pt-BR、ar、hi、zh、ja、ko、ru ...）会传给语音识别，并告诉规划模型怎么理解你；命令本身保持英文。
- **即时命令，不用模型。** “向下滚动”、“下一个标签页”、“放大”、“按 cmd+t”、“点击”、“输入 hello”、“打开 Safari”，以及滚动后的“再来一次”或“多一点”，大约一毫秒内执行，不调用模型也不需要密钥，同样经过安全闸门和当前模式。其他内容才交给模型。见 [命令语法](#command-grammar)。
- **命令边生成边执行。** 规划模型每行写一条命令（`click`、`type`、`press`、`drag`、`scroll` ...），每行一写完就立刻执行。
- **快速决策模型。** 有边界的判断问题（这段语音是给我的吗、这一步完成了吗、这个操作有风险吗、计划过时了吗）交给有类型的决策后端：OpenAI Decisions、任意服务商的结构化输出、TypeSafe，或离线启发式。
- **实时与计算机使用模型。** 支持 OpenAI Realtime、Gemini Live 和 Gemini Computer Use。
- **实时模式（预览）。** 常开的语音与屏幕会话：一个实时模型一边听你说话，一边看屏幕，并一边通过工具行动。见 [实时模式](#live-mode-preview)。
- **六种时钟。** 每个动作都把观察、传输、推理、派发、应用响应和反馈时间记录到本地 JSONL。`freefall replay` 打印表格；`freefall bench` 测量采集和服务商延迟。
- **MCP 服务器。** `freefall mcp` 让其他代理（Claude Code、Codex、Cursor）通过同一个安全闸门看屏幕、启动任务和发送命令。见 [从其他代理使用](#use-it-from-other-agents-mcp)。
- **Brain 服务器。** `freefall serve` 把规划模型、决策模型、安全闸门和任务列表放在本地 WebSocket 后面运行。macOS 应用向它串流画面和音频。
- **不挡你的路。** 应用默认在后台模式操作，只在发送、删除、付款或输入密码前询问。连按两次 Esc 停止一切。命令行默认试运行，除非传 `--live`。见 [安全](#safety)。

## 命令行

`make app`（或 `make brain-only` 跳过应用）会把 `freefall` 命令装进 `.venv`。想手动安装：

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"            # 要麦克风请加 ,voice：".[dev,voice]"
```

给你运行命令的终端授予“屏幕录制”、“辅助功能”和“输入监控”权限，然后检查你的配置。`doctor` 会显示权限、它能看到的 API 密钥（只显示名字，绝不显示值）、选中的模型及其密钥是否可用（本机和应用里）、哪些模型能响应，然后用大白话列出要修什么，以及要打开哪个系统设置页面：

```bash
freefall doctor
```

在你真实屏幕上试运行。它会打印命令以及会产生的系统事件，但不注入任何输入：

```bash
export OPENROUTER_API_KEY=...       # 以及决策模型的 OPENAI_API_KEY
freefall run --dry-run --text "search for Jev in the browser" \
  --provider openrouter:anthropic/claude-haiku-5.5 --decider openai:gpt-6-luna
```

试运行看起来没问题，就正式运行。Freefall 会先让你确认。在一秒内连按两次 **Esc** 停止一切；碰鼠标或键盘会暂停代理。

```bash
freefall run --live --text "search for Jev in the browser" \
  --provider openrouter:anthropic/claude-haiku-5.5 --decider openai:gpt-6-luna
```

用说的代替打字：

```bash
freefall run --voice --provider gemini:gemini-3.1-flash-lite           # 麦克风
freefall run --voice-file hello.wav --provider gemini:gemini-3.1-flash-lite
freefall run --voice-file hola.wav --stt whisper-local --stt-language es   # 语音留在本机（见下文）
freefall replay runs/                                                  # 最近一次运行的耗时表
```

<a id="voice-that-stays-on-your-mac"></a>
### 语音留在本机

`--stt whisper-local`（应用里：设置 > 语音 > “语音留在本机”）在本机的 Whisper 服务器上把语音转成文字。Freefall 只会把音频发到字面意义上的回环地址（127.0.0.1 或 ::1），绝不跟随重定向，本次调用忽略代理设置，也不发送任何密钥。开启期间会拒绝实时模式，因为实时模式会把麦克风串流给模型。你请求的文字仍然会发给你选择的模型。不内置任何模型；请先安装一次服务器（用 whisper.cpp v1.9.5 测试，commit `d1be6fde11ac6e0407606b4e42fe72d34add8037`）：

```bash
git clone --depth 1 --branch v1.9.5 https://github.com/ggml-org/whisper.cpp
cmake -S whisper.cpp -B whisper.cpp/build -DCMAKE_BUILD_TYPE=Release -DWHISPER_BUILD_SERVER=ON -DWHISPER_SDL2=OFF -DWHISPER_CURL=OFF
cmake --build whisper.cpp/build -j 8 --target whisper-server
curl -L --fail -o whisper.cpp/models/ggml-base.bin \
  https://huggingface.co/ggerganov/whisper.cpp/resolve/5359861c739e955e79d9a303bcbc70fb988958b1/ggml-base.bin
shasum -a 256 whisper.cpp/models/ggml-base.bin   # 60ed5bc3dd14eea856493d334349b405782ddcaf0028d4b5df4088345fba2efe
whisper.cpp/build/bin/whisper-server --host 127.0.0.1 --port 8178 \
  --inference-path /v1/audio/transcriptions -l auto -m whisper.cpp/models/ggml-base.bin
freefall doctor --stt whisper-local --stt-language es   # 本地服务器有响应吗？
```

其他语言请用多语言模型（不是 `.en`），并加 `-l auto`（服务器默认是英语）。换端口：`FREEFALL_WHISPER_LOCAL_BASE_URL=http://127.0.0.1:PORT/v1`。`--stt-language` 接受 ISO 639-1 代码（`es`、`fr`、`de`、`pt-BR`、`ar`、`hi`、`zh`、`ja`、`ko`、`ru` ...）。

单应用备注是只针对一个应用、让模型遵循的指令。只有当该应用是目标应用或处于前台时才会随请求发送，绝不发给其他应用，也绝不会关闭确认。最多 10 个应用，每个 5 条备注；保存在 `~/.freefall/app-notes.json`。在应用里：设置 > 隐私 > 单个应用的备注，会列出正在运行的应用在本机显示的名字（比如法语 Mac 上邮件显示为 Courrier）。在配置里设 `app_notes = false` 就永不发送：

```bash
freefall notes add Mail "Sign emails with 'Best, Sam'"
freefall notes                                        # 列出所有备注
freefall notes remove Mail                            # 或：freefall notes clear
```

<a id="live-mode-preview"></a>
## 实时模式（预览）

实时模式保持连接一个实时多模态模型：它持续听你说话，屏幕一变就能看到（你说话时大约每秒一帧，空闲时更少），并在你还在说话时通过工具调用行动。它和 `--live` 参数是两回事，后者只是关闭试运行。

- **工具。** `act` 执行命令行，`find` 先通过目标应用的无障碍树解析你描述的目标，找不到再退回视觉定位模型，`check` 问决策模型某件事是否完成，`say` 在气泡里显示文字，`task` 把更长的多步工作交给常规规划模型。
- **同样的安全机制。** 每个操作都经过 Freefall 其他部分同样的闸门：发送、删除、付款和凭据需要确认，支持试运行、后台和驾驶模式，连按两次 Esc 停止。原始坐标只在 `find` 返回过的位置附近才会被接受。
- **隐私。** 实时模式开启时会把你语音和整个屏幕串流给实时模型。私密模式下只采集和读取你选的那个应用：无障碍查询只读该应用，其窗口外的内容会在画面里被遮掉。两种模式下都不会读取密码框的值。
- **服务商。** `freefall.toml` 里的 `live_provider`：`gemini-live:<model>`（默认）或 `openai-realtime:<model>`。`qwen:<model>`（Qwen Omni 实时）是实验性的，未测试：CLI 能用，应用不提供。`fake:fixture` 用于离线测试。

在应用弹窗里点 **实时** 开启，或无界面运行 `app/build/freefall-client connect --target-app FixtureApp --mode background --live`。`freefall bench live` 在 `FixtureApp` 上对比实时模式和规划循环，报告运行次数、成功率以及中位数和 p95 延迟。对第一个动作还会拆分为采集到模型响应、模型响应到输入投递、投递到结果返回。加 `--clients headless,overlay` 可以用应用显示的伙伴浮层跑同样的请求。每次运行（包括失败）都写入 `results.json`。

实时模式是预览功能。真实模型上的结果还在测量中，OpenAI Realtime 后端也还没有对着真实 API 跑过。

<a id="the-macos-app"></a>
## macOS 应用

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/freefall-app-popover-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/freefall-app-popover-light.png">
    <img src="assets/freefall-app-popover-light.png" alt="Freefall 菜单栏弹窗：一个让 Freefall 做事的输入框和 Control-Space 提示，试运行、后台、驾驶模式切换，以及一个进行中的任务“搜索 Jev”，带着已完成步骤、等待 3 秒的“按下搜索”步骤和停止按钮。" width="360">
  </picture>
  <img src="assets/freefall-app-onboarding-light.png" alt="Freefall 引导流程第 4/6 步：选择模型，有服务商菜单、模型名、粘贴密钥到钥匙串的输入框，以及改用 Demo 模型的链接。" width="440">
</p>

Freefall for Mac 是 `app/` 里的菜单栏应用（Swift，macOS 14 或更高）。它采集屏幕，和你的语音一起串流给 Freefall brain，并执行 brain 的命令。用 Command Line Tools 就能构建，不需要 Xcode。

```bash
make app                             # .venv brain + app/build/Freefall.app，ad-hoc 签名
make app-debug                       # 同上，但用更快的 debug 构建
```

每次 ad-hoc 构建签名都会变，而 macOS 把“屏幕录制”、“辅助功能”、“输入监控”和“麦克风”权限绑定在签名上，所以重新构建后这些权限会悄悄失效（系统设置里仍显示对旧构建开启）。如果你经常重新构建，用 `make app-stable`：首次运行会在自己的钥匙串里创建自签名证书（`app/scripts/local-identity.sh`），之后每次都用它签名，这样授权一次就能一直保留。这个证书留在你的 Mac 上，不是 Developer ID。从 ad-hoc 切换到 `make app-stable` 时，已有安装需要最后重新授权一次。

当 brain 地址（默认 `ws://127.0.0.1:8765/v1/session`）没有响应时，应用会用你选的模型从本目录的 `.venv`（或用 `uv run`）启动 brain，退出时把它停掉。你在引导或设置里粘贴的密钥保存在登录钥匙串，只作为环境变量传给这个 brain 进程：绝不经网络，绝不写文件或日志。保存密钥或切换模型会重启 brain，所以粘贴的密钥立刻生效。如果缺什么，弹窗会告诉你该跑什么。brain 日志在 `~/Library/Logs/Freefall/brain.log`。

想自己运行 brain（换端口、远程机器、环境变量里放自己的密钥），可以先启动它，应用会直接使用；或在设置里关掉“自动启动 brain”。应用里保存的密钥不会发给你自己启动的 brain；在 `freefall serve` 前先 export：

```bash
freefall serve --provider openrouter:anthropic/claude-haiku-5.5 --decider openai:gpt-6-luna
```

**说话：按住 ⌃Space**（Control + 空格），在任意应用里都行，说完松手。如果 Mac 上有多个键盘布局，默认是 ⌃⇧Space（Control + Shift + 空格），因为 macOS 在那儿用 ⌃Space 切换输入法。也可以在弹窗里打字。快捷键显示在引导最后一页、弹窗输入框下方以及设置 > 快捷键里。还没有模型密钥时，可以在引导的试运行里试试“向下滚动”这类即时命令。

如果短按说话的片段被转写成错误语言，在 brain 的 `~/.config/freefall/config.toml` 顶层加一个 ISO 639-1 语言代码（法语 `fr`、中文 `zh` 等）：

```toml
stt_language = "fr"
```

重启 brain 生效（如果是应用帮你启动的 brain，退出重开应用即可）。自己启动的 brain 也可以设 `FREEFALL_STT_LANGUAGE=fr`。这个代码会传给语音识别（OpenAI、Groq、兼容服务器、whisper-local 或 Gemini），并告诉规划模型怎么理解你；实时模式自己检测语言。不设或留空则保持自动检测。

本机的 Canary 模型在英语（`en`）、法语（`fr`）、德语（`de`）和西班牙语（`es`）时使用这个设置。设为 `auto` 或其他语言时，Canary 保持它自己的语言偏好。本机的 Parakeet 和 Whisper 仍然自己检测语言。

**权限。** 引导会带你逐项授权，并打开对应的系统设置页面。

| 权限 | 用途 |
|---|---|
| 屏幕录制 | 给模型的画面帧 |
| 辅助功能 | 按按钮、聚焦输入框、插入文字；投递输入；感知你碰了鼠标或键盘 |
| 麦克风 | 按住说话，只在按住说话快捷键（默认 ⌃Space）时打开 |
| 输入监控 | 仅当 macOS 在缺少它时拒绝只监听输入 tap |

如果屏幕采集启动不了，浮层会说明原因。到“系统设置 > 隐私与安全性”检查 Freefall 的屏幕录制权限；授权后退出并重开 Freefall，因为 macOS 只在新启动时应用权限。私密模式下，选一个应用并让它的窗口停留在当前桌面，然后重新连接。私密模式永远不会退回到共享整个屏幕。

**四种模式。** 在弹窗里选。

<p align="center">
  <img src="assets/freefall-feature-modes.png" alt="四种模式。试运行只展示会做什么，不点任何东西。后台在目标应用里操作，指针不动。驾驶使用真实鼠标键盘，你一动就接管。连按两次 Esc 停止一切。">
</p>

| 模式 | 做什么 | 你的指针 | 你碰鼠标或键盘时 |
|---|---|---|---|
| 试运行 | 规划输入并在目标位置显示伙伴。不投递任何输入。 | 不动 | 当前命令停止 |
| 后台（应用默认） | 通过辅助功能在目标应用里操作（按、聚焦、插入文字），否则只向该应用发送输入。别的应用可以留在前台。 | 永不移动 | 无：继续在其他应用里工作 |
| 驾驶 | 像人一样使用真实鼠标和键盘。需要在设置里允许“驾驶模式”。 | 会移动 | 你接管：命令停止，按住的键和按钮被释放 |
| 引导 | 口头回答“这个怎么做？”，然后让伙伴飞到正确位置并带标签，还能圈出、高亮或画箭头。绝不点击或输入：此模式下应用拒绝所有操作命令。 | 永不移动 | 无：本来就让你跟着做 |

在驾驶和试运行模式下，模型还在规划时移动鼠标或打字就可能打断请求。Freefall 请求批准时，照常使用确认提示。

所有模式下，一秒内连按两次 **Esc** 停止一切。需要你确认的操作会显示带“取消”和“立即”的倒计时胶囊：

<p align="center">
  <img src="assets/freefall-app-confirm-light.png" alt="通讯录窗口上的确认胶囊：30 秒后按下搜索，带取消和立即按钮，暂停的 Freefall 伙伴等着搜索按钮。" width="600">
</p>

伙伴一眼就能看出 Freefall 在做什么：

<p align="center">
  <img src="assets/freefall-app-states-dark.png" alt="Freefall 伙伴的七种状态：空闲跟随光标，聆听显示随声音跳动的圆环，思考闪烁，工作飞行并留下轨迹，暂停是琥珀色且静止，出错抖动一次并带简短信息，完成已落地并验证。">
</p>

后台模式下，Freefall 会确认 Cmd+A 确实选中了整个输入框，才替换内容。

后台模式在 `FixtureApp`（包里的小测试应用）上做了端到端测试：Freefall 在它的搜索框里输入并按下搜索，通过辅助功能读回结果标签“Results for Jev”，前台应用保持不变。

给脚本和 CI 用的话，有一个不带界面的无头客户端，同样的栈：

```bash
app/build/freefall-client doctor           # 权限、显示器、键盘布局
app/build/freefall-client connect --brain ws://127.0.0.1:8765 --mode background --target-app FixtureApp
```

Swift 测试离线运行（不采集、不麦克风、不投递输入；有一个测试会在 `.venv` 存在时于空闲本地端口启动 brain）：

```bash
cd app && ./scripts/test.sh                # 只用 Command Line Tools 时请用它，而不是直接 `swift test`
```

<a id="use-it-from-other-agents-mcp"></a>
## 从其他代理使用（MCP）

`freefall mcp` 通过 stdio 提供 MCP。HTTP 的话，把 `FREEFALL_MCP_TOKEN` 设成用 `openssl rand -hex 32` 生成的随机密钥，启动 `freefall mcp --http 127.0.0.1:8766`，并给发往 `http://127.0.0.1:8766/mcp` 的每个请求带上 `Authorization: Bearer <token>`。服务商密钥请放在服务器启动时的环境里。如果客户端找不到 `freefall`，用 `command -v freefall` 得到的完整路径。

Claude Code：

```bash
claude mcp add freefall -- freefall mcp
```

Codex（`~/.codex/config.toml`）：

```toml
[mcp_servers.freefall]
command = "freefall"
args = ["mcp"]
```

Cursor（`.cursor/mcp.json`）：

```json
{ "mcpServers": { "freefall": { "command": "freefall", "args": ["mcp"] } } }
```

工具：

| 工具 | 作用 |
|---|---|
| `freefall_observe` | 最新画面帧，加上标签、模式和任务 |
| `freefall_run_task` | 启动任务（`text`、`mode`，可选 `provider` 和 `decider`）；返回任务 id |
| `freefall_task_status`、`freefall_tasks` | 跟进单个任务或列出所有任务 |
| `freefall_act` | 发送命令行，经校验并通过安全闸门 |
| `freefall_decide` | 就当前画面向决策模型提问有类型的问题 |
| `freefall_point` | 把单个鼠标步骤（`Click the "Apply" button`）交给可选的指针通道 |
| `freefall_stop` | 停止规划模型并取消待执行命令 |
| `freefall_set_mode` | 空闲时在 `dry-run`、`background`、`drive` 和 `guide` 间切换 |

应用已连接时运行 `freefall serve`，MCP 服务器就能通过同一个 brain 驱动应用。没有应用连接时，它自己采集屏幕，并且只能试运行。

## 使用任意模型

| 服务商字符串 | 用途 |
|---|---|
| `openai:<model>` | OpenAI Responses API，流式 |
| `openai-realtime:<model>` | 基于 WebSocket 的 OpenAI Realtime |
| `anthropic:<model>` | Anthropic Messages API，流式 |
| `gemini:<model>` | Google Gemini，流式 |
| `gemini-live:<model>` | Gemini Live API（输入音频和画面） |
| `gemini-computer-use:<model>` | Gemini Computer Use，动作转换为命令 |
| `openrouter:<model id>` | OpenRouter 上任意模型，例如 `openrouter:anthropic/claude-haiku-5.5` |
| `deepseek:<model>` | DeepSeek Chat Completions，流式并关闭思考，例如 `deepseek:deepseek-flash`（`deepseek-v4-pro` 不能读图） |
| `ollama:<model>`、`lmstudio:<model>`、`vllm:<model>`、`openai-compatible:<model>` | 本地或自建服务器 |
| `chatgpt:` 或 `chatgpt:<model>` | 你的 ChatGPT 订阅，无需 API Key：运行你已安装并登录的 Codex CLI（`codex login`），并锁定（无 shell、应用、网页搜索或 MCP 服务器，只读，临时会话）为只有一个返回命令行的工具。应用中：设置 > 模型 > 使用我的 ChatGPT 订阅 |

决策模型（`--decider`）：`openai:gpt-6-luna`（OpenAI Decisions API）、`structured:<provider string>`（上面任意服务商的 JSON 回答）、`jev`（TypeSafe）、`jev:openrouter:typesafe/jev-1.14`（经 OpenRouter Decisions API 调 Jev，与规划模型用同一个 OpenRouter 密钥）、`nemotron`（你自己 vLLM 或 SGLang 服务器上的 NVIDIA Nemotron 3.5 Decision 8B，无需密钥，仅文本：不发画面，安全闸门保留离线检查作为底线，格式错误或空回复时会询问而不是执行，实时模式的 `check` 工具和 MCP 的 `decide` 不可用；`FREEFALL_NEMOTRON_BASE_URL`，默认 `http://127.0.0.1:8000/v1`）、`local`（离线启发式，未设密钥时使用）。

用 `run --voice` 时，如果语音识别失败或决策模型判断不了你是不是在跟它说话，Freefall 会继续听。在等待第一个请求时，每种失败只报告一次，并提示你用 `--stt` 或 `--decider`。

用 `run --voice-file` 时，决策模型会检查你是不是在跟 Freefall 说话。模型不给回答时，Freefall 跳过这段语音继续听。文件结束时如果还没有被接受的请求，转写或决策失败则退出码 3，只有静音或背景人声则退出码 1。

按住说话的语音识别（`--stt`）：默认 `openai:gpt-4o-mini-transcribe`，也可以 `deepseek:asr`、`gemini:<model>`，或本机无密钥的模型（见下表）。当 DeepSeek 是模型且没设置 OpenAI 密钥时，`freefall serve` 和应用会自动用 `deepseek:asr`。

| 模型 | 下载大小 | 说明 |
|---|---|---|
| `parakeet:v3` | 670 MB | 推荐，25 种欧洲语言 |
| `canary:180m-flash` | 580 MB | 英语、法语、德语或西班牙语，通过 `stt_language` 或系统偏好选择 |
| `whisper:small` | 250 MB | 99 种语言，对单个词较弱 |
| `whisper:turbo` | 1.1 GB | 99 种语言，在 Intel Mac 上慢 |

在应用里到设置 > 语音下载并选择。命令行：`freefall speech-model install parakeet:v3`，然后 `freefall serve --stt parakeet:v3`。语音引擎（ONNX Runtime，约 121 MB）随 Freefall.dmg 一起提供；源码安装时如果 Python 是 3.12 或 3.13 会一起装（`make app`，或 `pip install -e '.[local-stt]'`）。之后不会再安装 Python 包：设置 > 语音只下载模型。本机模型使用期间，你的语音留在本机，实时模式保持关闭。文件来自 Hugging Face，固定 revision 并用 SHA-256 校验；Handy 已经下载过的副本会复用。之后转写完全离线。Parakeet 和 Canary 来自 NVIDIA（CC BY 4.0），Whisper 来自 OpenAI；ONNX 文件来自 istupakov 和 onnx-community。

要删除已下载的模型，运行 `freefall speech-model remove <model>`，例如 `freefall speech-model remove parakeet:v3`。如果 Windows 提示文件被占用，关闭正在使用该模型的程序再重试。模型文件夹删除后该命令会打印 `missing`。

密钥在调用时从环境变量读取（`OPENAI_API_KEY`、`ANTHROPIC_API_KEY`、`GEMINI_API_KEY`、`OPENROUTER_API_KEY`、`DEEPSEEK_API_KEY` ...），绝不写入磁盘。想换变量名用 `--key-env anthropic=MY_CLAUDE_KEY`。见 `.env.example`。

指针通道（可选）：设置 `FREEFALL_POINTER=dexter` 和 `FREEFALL_DEXTER_URL=ws://host:port/ws` 指向运行中的 Dexter-1 服务器，规划模型就能写 `point "Click the \"Apply\" button"`，由一个小型指针模型找出目标。它返回的点击、滚动和拖动走同样的安全闸门和模式。它只看客户端目标的那一个应用的画面。在 M1 Pro（MLX）上一步约 0.95 秒；4090 级 GPU 设计目标约 0.13 秒。`freefall doctor` 会检查连接。指令文本和应用画面会发到该服务器：远程服务器请用 `wss://` 或 SSH 隧道，并设 `DEXTER_SERVER_KEY`（服务器端）和 `FREEFALL_DEXTER_KEY`（Freefall 端）；除非设 `FREEFALL_DEXTER_ALLOW_CLEARTEXT=1`，否则连其他主机的 `ws://` 会被拒绝。

## 为什么它这么快

- **持续屏幕，而不是一回合一张截图。** 屏幕一变就流入画面帧，规划模型总能看到最新画面，不用等一次采集。
- **命令逐行派发。** 模型还在写第二行，第一次点击已经执行了。
- **快速判断交给决策模型。** 是非题和单选题交给专门的模型，而不是规划模型。同一张截图上，五个有类型的判断在 OpenAI Decisions API 上用 736 ms，而在 Responses API 上等到第一段文字要 2,619 ms（单次运行，不是基准测试）。
- **风险检查与流式输出重叠。** 一行命令一到就立刻评估风险，安全不等整个回复结束。

从说话结束到反馈、到第一个动作、到第一个回答的实测数据见 [BENCHMARKS.md](BENCHMARKS.md)。基准测试离线运行，不需要模型或网络（`make bench-speed`），页面由提交的原始运行数据渲染。

## Freefall 对比

<p align="center">
  <img src="assets/freefall-feature-compare.png" alt="Freefall 和下表两款产品在开源、模型、平台和价格上的对比。Freefall：MIT、任意模型、macOS，除模型用量外免费。">
</p>

| | Freefall | OpenAI Skydive | HeyClicky |
|---|---|---|---|
| 开源 | 是，MIT | 否 | 否（有一份旧的 MIT 快照） |
| 模型 | 任意：OpenAI、Anthropic、Gemini、OpenRouter、本地 | 仅 OpenAI | 由厂商挑选 |
| 平台 | macOS；Windows 和 Linux 为预览 | macOS | macOS 和 Windows |
| 价格 | 免费，模型用量自付 | ChatGPT Pro，每月 100 美元起 | 免费档，20 和 100 美元套餐 |

其他产品信息截至 2026 年 12 月。

<a id="command-grammar"></a>
## 命令语法

```
move X Y            click X Y [left|right|middle] [xN]     double X Y
drag X1 Y1 X2 Y2    scroll X Y DX DY                        type "text"
press KEY[+KEY]     hold KEY | release KEY                  wait MS
hold mouse [left|right|middle] | release mouse
inspect X Y W H     say "short spoken reply"                done "summary"
task add "..." | task activate ID | task done ID | note "..."
point "Click the \"Apply\" button"   (pointer lane, when configured)
press #N            type #N "text"      focus #N             (accessibility element N)
open "Safari"       open "Downloads"                        (open an app or a folder)
open "https://example.com"   open "mailto:hello@example.com"  (Mac app, web page or mail draft)
point X Y ["label"] | point #N ["label"]                     (Guide mode: show, never act)
circle X Y R        arrow X1 Y1 X2 Y2   highlight X Y W H    clear   (ink on the overlay)
```

**即时命令。** 这些请求跳过模型：brain 先匹配它们，然后按同样的安全闸门和模式发送上面的命令行。

| 说或输入 | 执行 |
|---|---|
| 向上/向下滚动 [N]、往下滚一点 | 在指针位置（按住说话）或屏幕中心 `scroll` |
| 下一个标签页、上一个标签页 | `press control+tab`、`press control+shift+tab` |
| 放大、缩小 | `press cmd+=`、`press cmd+-` |
| 按 cmd+t、按回车 | `press ...` |
| 点击、双击、右键 | 松开说话快捷键（默认 ⌃Space）时在指针位置 |
| 输入 hello、输入 "see you at 5, ok" | `type "..."`（像任务的文字要加引号） |
| 打开 Safari、打开下载文件夹 | `open "..."`：后台模式不抢焦点打开，驾驶模式带到前台，试运行只检查名字 |
| 打开 example.com、打开 github.com/trending | Mac 应用会给裸域名加 `https://` 并用默认浏览器打开。私密模式要求共享的是同一个浏览器。 |
| 打开 mailto:hello@example.com?subject=Hello%20there | 在默认邮件应用里新建草稿。只支持 `subject` 和 `body`。私密模式拒绝邮件草稿。 |
| 再来一次、多一点 | 15 秒内重复上一次滚动（或一半） |

在 macOS 上，`open` 可以使用应用本地化的显示名，即使 Mac 用的是另一种语言。在尝试文件名和运行中的应用之后，Freefall 会检查常用“应用程序”文件夹里的名称和 bundle identifier。翻译名永远不会盖过另一个应用的文件名、bundle identifier 或 Info.plist 名称。同级有多个已安装应用匹配时，什么都不打开：请用准确的文件名或 bundle identifier。私密模式下，不管用哪个名字，`open` 仍然只打开共享的那个应用。

坐标是截图像素；执行器会映射到屏幕点。当应用限制为单个目标应用时，每一轮还会把该应用的无障碍元素列为 `#N`，模型可以按编号操作元素而不用猜像素。应用在操作前会再次检查该元素，变了就拒绝。

对于使用 0–1000 网格的模型，引导模式会把笔或标记的每个点缩放到截图。框、高亮、椭圆和橡皮擦的范围会裁剪到画面内。如果一条线或箭头的两端落在同一个像素上，引导模式会拒绝它。

<a id="what-leaves-your-computer"></a>
## 什么东西会离开你的电脑

Freefall 运行时会像其他屏幕代理一样把你的屏幕串流给你选的模型。第一次会在发送任何画面前由一屏说明：“Freefall 在运行时会把你的屏幕、语音和正在使用的应用文字发送给 <provider>。”你接受一次即可。连接期间菜单栏会显示去向：工作时的“屏幕 → OpenAI”，空闲时的“你提问时与 OpenAI 共享”，以及路由器转发时的“OpenRouter (Google 模型)”。

| 内容 | 整个屏幕（默认） | 私密模式（单个应用） |
|---|---|---|
| 屏幕画面 | 你所用显示器上的每个窗口 | 仅该应用的窗口，其余涂黑 |
| 语音 | 按住说话快捷键（默认 ⌃Space）时，或实时模式开启时一直 | 相同 |
| 辅助功能文字 | 正在被操作的应用；绝不读密码框 | 仅该应用；绝不读密码框 |

| 接收方 | 收到什么 | 频率 |
|---|---|---|
| 你的模型（OpenRouter、OpenAI、Anthropic、Google、DeepSeek） | 最新画面、任务、辅助功能文字、你为正在使用的应用写的备注 | 每轮规划一次 |
| 实时模型（默认 Google，或 OpenAI） | 语音和屏幕 | 实时模式开启期间：说话时约每秒 1 帧 |
| DeepSeek（如果它是你的模型，没保存 OpenAI 密钥，也没选择本机语音模型） | 按住说话的音频 | 每次按住说话 |
| OpenAI（如果保存了它的密钥） | 按住说话的音频（除非选了本机语音模型）；安全检查用的动作和画面 | 每次按住说话；每次点击或输入文字 |

本地模型会把一切留在你的 Mac 上。设置 > 隐私 可切换整个屏幕和私密模式。

<a id="safety"></a>
## 安全

Freefall 替你操作，同时不挡你，而且你随时能停下它：

- **应用默认后台模式。** 它在你的应用里操作，指针不动。试运行（只规划，不投递）和驾驶（真实鼠标键盘，需在设置里主动开启）一步之遥。命令行默认试运行，除非传 `--live` 并确认。
- **只在无法撤销的事情前询问。** 发送消息或邮件、删除、购买和付款、输入凭据会先询问。其他都直接执行。设置 > 安全 可以完全关闭确认。
- **连按两次 Esc 停止一切。** 一秒内按两次；按住的键会被释放。如果监听不了这个，`--live` 会拒绝启动。
- **你的输入优先。** 在 CLI 以及应用的驾驶和试运行模式下，移动鼠标或打字会停掉代理。后台模式下你可以在别的应用里继续工作，连按两次 Esc 仍然能停。用手柄、头控指针或其他辅助指针时，把设置 > 安全 > 指针容差设为“辅助”：指针漂移不再算接管，但刻意移动、点击或按键仍然算。
- **密码不出去。** 密码框和安全输入框的值绝不读取或发送。
- **无遥测。** 耗时日志只留在本机 `runs/` 下。画面只发给你选的服务商；不能接受就用本地模型。
- **MCP 留在本地。** HTTP 绑定 `127.0.0.1` 并要求 bearer token。任何有 token 的人都能用同一个 brain 并看到屏幕画面，请只分享给可信客户端。

安全漏洞请私下报告；见 [SECURITY.md](SECURITY.md)。

## 常见问题

**需要 API 密钥吗？** 试用不需要：Demo 模型是脚本化的，离线运行；通过 Ollama 跑本地模型也不需要密钥。真正干活时，一个 OpenRouter 密钥就能用大多数模型；OpenAI、Anthropic 和 Gemini 的密钥可以直接用。

**我的密钥去哪了？** 应用把密钥存在登录钥匙串，只把 brain 需要的（你的模型密钥、实时模型密钥、OpenAI 的语音密钥）作为那个进程的环境变量传给它启动的 brain。你自己启动的 brain 和命令行则读你的环境变量。密钥绝不写入文件或日志，服务商返回里若回显了密钥，显示或记录前会被擦掉。

**什么东西会离开我的 Mac？** Freefall 运行时你的整个屏幕（或私密模式下一个应用的窗口）、你按住说话快捷键（默认 ⌃Space）或实时模式开启时的语音，以及正在使用的应用文字，会发送给你选的服务商。见 [什么东西会离开你的电脑](#what-leaves-your-computer)。没有遥测。如果什么都不该离开机器，请选本地模型。

**它会接管我的鼠标吗？** 只在驾驶模式下，而且必须先在设置里允许。试运行不投递任何东西，后台模式在你的应用里操作而指针不动。任何模式下连按两次 Esc 都能停止一切。

**`freefall models` 里的 `network (cache write failed)` 是什么意思？** 列表是新的，但 Freefall 无法把它存下来离线使用。检查你配置的 `data_dir` 下的 `catalog` 文件夹是否可写，然后用 `--refresh` 重试。

**需要 Xcode 吗？** 不需要。Command Line Tools 就能构建和测试一切。

**应用说找不到它的 brain。** 在 Freefall 文件夹里运行 `make app`（它会记录 brain 在哪），然后点“重试”。其他缺失用 `make doctor` 看。

**Windows 或 Linux？** 预览版。Freefall 运行在 macOS 14 及以上，v0.2.0 在 [Releases 页面](https://github.com/walidboulanouar/freefall/releases) 增加了 Windows 预览（MSI 安装包，尚未签名）和 Linux 预览（适用于 X11 和 Wayland 的 AppImage）。两者还需要在真机上做更多测试，请预期有些粗糙，发现问题欢迎反馈。

<a id="intel-mac"></a>**Intel Mac？** v0.2.0 不支持，也没测试过。`Freefall-macOS.dmg` 只为 Apple 芯片构建。源码安装（`make app`）会卡在 `cryptography` 包：从 49 版起它不再为 Intel Mac 提供现成 wheel，pip 需要自己编译，而这要求 Rust 工具链和 OpenSSL 3（macOS 只有 LibreSSL）。Freefall 不会固定旧版 `cryptography`，因为那些版本有已知的安全公告。实在想试，风险自负：用 [rustup](https://rustup.rs) 装 Rust，再装 OpenSSL 3（例如 Homebrew 的 `openssl@3`），然后 `export OPENSSL_DIR="$(brew --prefix openssl@3)"` 并 `make app`（细节见 [cryptography 安装文档](https://cryptography.io/en/latest/installation/#building-cryptography-on-macos)）。其他部分在 Intel Mac 上也可能无法工作。

## 路线图

- 签名并公证的应用下载，这样你不用自己构建应用。
- MCP 服务器：更多工具和远程 brain。
- 更多服务商和决策后端。
- 发布跨模型的延迟基准。

## 参与贡献

欢迎 Pull Request。测试离线运行，不联网也不注入真实输入。搭建方法和保证在别人机器上安全运行的规则见 [CONTRIBUTING.md](CONTRIBUTING.md)。

```bash
make test                     # 先 Python 测试，再 Swift 测试（CI 在 macOS 上跑同样的）
```

## 许可证

MIT。见 [LICENSE](LICENSE)。

可选的指针通道会与 Steelman Labs 的 [Dexter-1 0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B) 通信，其模型和[服务器代码](https://github.com/Steelman-Labs/dexter)使用 Apache 2.0 许可。两者都不随包提供；服务器需要你自己运行。