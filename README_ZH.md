# StreamKit for Flutter ⚡

> ### 🎮 [在线交互试玩 →](https://stephencolor.github.io/flutter-ai-starter-kit/)
>
> 这一系列套件的可点击 HTML 演示：流式 Markdown 对话、一次完整语音回合、一块看板，十款套件一页看完。不用安装、不用注册。

[English](README.md) | **简体中文**

**Flutter 的 AI 聊天渲染层**：流动的 Markdown 不抖不闪、代码块带语法高亮、工具调用卡片、思考过程面板 —— **零第三方依赖**。

> 本仓库是产品展示页 —— 只放说明文档、商业许可和截图，**不含任何源代码**。完整 Flutter 源码（`flutter_streaming_markdown_kit` 1.1.1，`lib/` 下 25 个 Dart 文件、约 4,970 行）作为付费套件出售。
>
> **v1.1.1（2026-12-26）**：思考面板标题与消息操作栏在 320dp 下 3.0 倍字号内不再溢出；代码块行框与行号随字号缩放；打字机改为按码点推进，不会把 emoji 劈成两半。已购买者的免费更新。
>
> **v1.1（2026-12-01）**：打字机新增 `pause()` / `resume()` 与音频时钟同步；未闭合代码块停止流式后不再残留 `Streaming` 标记。已购买者的免费更新。
>
> 版本历史：[CHANGELOG.md](CHANGELOG.md)

| 渠道 | 价格 | 商品页 |
| --- | --- | --- |
| **Gumroad**（一次买断，含源码 ZIP） | **$1.90** | [stephencolor.gumroad.com/l/flutter-streaming-markdown-kit](https://stephencolor.gumroad.com/l/flutter-streaming-markdown-kit) |
| **Codester**（一次买断，含源码） | **$15** | [codester.com/items/77177](https://www.codester.com/items/77177/streamkit-flutter-streaming-chat-ui-kit) |

[![StreamKit 全部界面](showcase/screens-overview.png)](https://stephencolor.gumroad.com/l/flutter-streaming-markdown-kit)

## 它解决什么问题

模型吐字是“一阵一阵”来的：先来 4 个 token，停 400 ms，再冲 60 个。把这串原始文本直接丢给 `Text`，必然出现三个问题：

1. **文字在跳** —— 每来一个片段就整段重排，行高和断行位置反复变动；
2. **星号半截闪现** —— 加粗的 `**` 收尾标记还没到，屏幕上先露出一串星号；
3. **布局在弹** —— 代码围栏一开、表格一出现，整个气泡高度突然跳一段。

StreamKit 把聊天表面拆成八层，每层只解决其中一个问题：

| 分层 | 做什么 |
| --- | --- |
| `TypewriterController` | 跟随 vsync 的打字机控制器，320 字符/秒；积压超过约 0.9 秒自动提速。`pause()` / `resume()` 供语音暂停时原地停住，`syncTo()` 让 TTS 音频时钟逐字驱动显示 |
| `MarkdownParser` | 块级解析：标题、嵌套列表与硬换行列表、任务列表、引用、代码围栏、表格；即使输入只有半个语法前缀也绝不抛异常 |
| `InlineParser` | 粗体 / 斜体 / 行内代码 / 删除线 / 链接；宽容模式下，未闭合的 `**` 会把本行剩余文字直接加粗，而不是露出星号 |
| `StreamingMarkdownView` | 绘制块级结果，光标始终停在最后一个文本块上 |
| `CodeBlockView` | **14 种语言**语法高亮、行号、横向滚动、软换行开关、一键复制；半截代码块只在真正流式时带 `Streaming` 标记 |
| `ToolCallCard` | 排队 → 执行中 → 完成 / 失败，显示耗时，参数与结果可展开 |
| `ThinkingPanel` | 可折叠的推理过程，带呼吸式实时指示 |
| `StreamKitTheme` | 明暗两套色板（`ThemeExtension`），状态栏字色自动匹配 |

## 代码高亮：14 种语言

内置专用语法：**Dart、JavaScript、TypeScript、Python、JSON、Bash、YAML、SQL、HTML、CSS、Kotlin、Swift、Go、Rust**。

围栏标记的常见别名（`js`、`jsx`、`ts`、`tsx`、`py`、`sh`、`yml` 等）会自动映射到对应语法；**认不出的语言不会崩** —— 回退到中性语法，照样有行号和代码样式。代码里的长行默认不折行、横向滚动，需要时一个按钮切换为软换行（此时行号栏自动隐藏）。

一键复制拿到的是**纯代码**，不含行号和语言标签，可以直接粘进编辑器。

## 界面

| 代码块 | 工具调用 | 浅色主题 |
| --- | --- | --- |
| ![代码块](showcase/screen-3-code.png) | ![工具调用](showcase/screen-4-tools.png) | ![浅色主题](showcase/screen-2-answer-light.png) |

流式输出全过程（打字机、代码围栏、工具卡片依次出现）：

![流式演示](showcase/demo-stream.gif)

![流式回答](showcase/screen-1-chat-streaming.png)

## 用法

把上游的增量拼进一条 `ChatMessage`，交给 `AssistantMessage` 渲染：

```dart
import 'package:flutter_streaming_markdown_kit/streaming_markdown_kit.dart';

ChatMessage message = ChatMessage(
  id: 'msg-1',
  role: ChatRole.assistant,
  isStreaming: true,
);

// 每个 SSE / chunk 到达时累加：
message = message.copyWith(
  markdown: message.markdown + delta,
  thinking: message.thinking + reasoningDelta,
);

// 在列表里渲染：
AssistantMessage(message: message);
```

想让打字机节奏自己控制（而不是来多少画多少），接一个 `TypewriterController`：

```dart
final controller = TypewriterController(vsync: this);

controller.push(delta);        // 收到片段就推
controller.visibleText;        // 当前应该绘制的文本
controller.skipToEnd();        // 用户点击“跳过动画”时立即完成

// 语音朗读时，文字跟着声音走：
controller.pause();             // 播放暂停，已到的文字留在缓冲区
controller.resume();            // 继续播放，从原处接着显示
controller.syncTo(spokenChars); // 或 syncToPosition(音频位置, charIndexAt: ...)
```

`ToolCallCard` 接收一个 `ToolCall`（名称、状态、耗时、参数与结果 JSON），`ThinkingPanel` 接收累积的思考文本；两者都能挂在同一条 assistant 消息下面，顺序与流式到达的顺序一致。

## 质量基线与实测数据

- **89 项测试**（`flutter test`，8 个测试文件）全部通过，覆盖：混合文档的**每一个前缀**都能解析、高亮器处理半截输入、剪贴板复制、未闭合代码块的 `Streaming` 标记（流式中显示 / 停止后消失）、打字机暂停 / 恢复与音频位置同步、打字机按码点推进（不拆 emoji 代理对）、320 dp 宽 + 3.0 倍字号下消息、思考面板标题、操作栏、代码块、表格与输入框无溢出
- `flutter analyze`：**0 issues**（Flutter 3.50.0 / Dart 3.14.0）
- 除 Flutter SDK 外**没有任何依赖**：没有 `flutter_markdown`、没有 `flutter_highlight`、没有 `google_fonts`、没有状态管理库
- 演示 App 用脚本化数据流，离线可跑，不需要 API Key
- 上面的截图全部由 Flutter 自己的光栅化器从真实组件渲染，不是图片编辑器里拼的

## 环境要求

Flutter 3.35+（实测 3.50）· Dart 3 · 无第三方包。

## 商业授权

商业许可：一位开发者一份许可，可用于无数量限制的 App 与闭源修改；不得转售或再分发源码。完整条款见 `LICENSE-COMMERCIAL.md`。

## 常见问题

**必须接 OpenAI / 某个特定模型吗？**
不是必须。套件只消费“增量文本 + 工具调用状态”，任何能吐出流的后端（OpenAI、Claude、Gemini、本地模型、自建网关）都一样用。

**能只用一个组件吗？**
能。八个分层都是独立导出的，只要 `CodeBlockView` 或只要 `ThinkingPanel` 都可以，不必引入整套聊天页。

**支持表格、任务列表、嵌套列表吗？**
支持。块级解析覆盖标题、嵌套与硬换行列表、任务列表、引用、代码围栏和表格；还没写完的语法前缀不会让解析器抛异常。

## 链接

- Gumroad：https://stephencolor.gumroad.com/l/flutter-streaming-markdown-kit
- Codester：https://www.codester.com/items/77177/streamkit-flutter-streaming-chat-ui-kit
- 商店主页：https://stephencolor.gumroad.com
- 同系列：https://stephencolor.gumroad.com/l/flutter-voice-mode-kit · https://stephencolor.gumroad.com/l/flutter-paywall-flow-kit
- 开发手记：https://dev.to/stephencolor/streaming-markdown-in-flutter-without-the-jitter-i3k

---

## Flutter Production Suite 全家桶

十款零依赖 Flutter 套件，合计 1,731 项测试。本仓是其中之一——[10-in-1 全家桶](https://stephencolor.gumroad.com/l/flutter-production-suite) 一次拿到全部十款，**$14.90**，逐款单买则要 $19.00。

<p align="center">
  <a href="https://stephencolor.gumroad.com/l/flutter-production-suite">
    <img src="showcase/series-cover-1280x720.png" alt="Flutter Production Suite 十款套件" width="880">
  </a>
</p>

| # | 套件 | 它解决什么 |
|---|------|-----------|
| 01 | [AI Starter Kit](https://github.com/StephenColor/flutter-ai-starter-kit) | 流式 AI 对话 + 订阅付费墙 |
| 02 | [VoiceMode Kit](https://github.com/StephenColor/flutter-voice-mode-kit) | 全屏语音助手：波形、聆听与打断 |
| 03 | **StreamKit**（本套件） | 流式 Markdown 聊天界面：代码块与工具调用卡片 |
| 04 | [PaywallFlow Kit](https://github.com/StephenColor/flutter-paywall-flow-kit) | 六套付费墙与试用漏斗，共用一套购买状态机 |
| 05 | [SyncSpool Kit](https://github.com/StephenColor/flutter-syncspool-kit) | 离线优先同步队列与同步状态 UI |
| 06 | [FirstRun Kit](https://github.com/StephenColor/flutter-firstrun-kit) | 首启引导、权限预热与聚光灯导览 |
| 07 | [FormCraft Kit](https://github.com/StephenColor/flutter-formcraft-kit) | 多步向导表单：异步校验、分支与草稿续填 |
| 08 | [PaletteKit](https://github.com/StephenColor/flutter-palette-kit) | 命令面板：模糊搜索、排序与标签分面 |
| 09 | [SlotForge Kit](https://github.com/StephenColor/flutter-slotforge-kit) | 预约时段、日程与跨时区墙钟时间 |
| 10 | [BoardForge Kit](https://github.com/StephenColor/flutter-boardforge-kit) | 看板引擎：分数排序键、WIP 上限、批量撤销 |

每个仓库的授权一致：可用于任意数量的 App、可修改、可闭源发布。购买全家桶拿到的是同样的十个包，
外加一份总览 README 和一个列明每款版本与测试数的清单。
