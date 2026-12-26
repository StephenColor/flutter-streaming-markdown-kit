**English** | [简体中文](README_ZH.md)

# StreamKit for Flutter ⚡

> ### 🎮 [Try the interactive live demo →](https://stephencolor.github.io/flutter-ai-starter-kit/)
>
> A clickable HTML demo of the kits in this series — streamed markdown chat, a full voice turn and a kanban board — and all ten kits in one place. No install, no signup.

**The AI chat surface for Flutter: streamed markdown that never flickers, code
blocks with syntax highlighting, tool-call cards and thinking panels — with zero
third-party dependencies.**

[![StreamKit screens](showcase/screens-overview.png)](https://stephencolor.gumroad.com/l/flutter-streaming-markdown-kit)

> This repository is the product page. It contains the README and screenshots,
> not the source. The full Flutter source is sold with a commercial licence:
>
> **[Gumroad — $1.90](https://stephencolor.gumroad.com/l/flutter-streaming-markdown-kit)**
> · **[Codester — $15](https://www.codester.com/items/77177/streamkit-flutter-streaming-chat-ui-kit)**

> **v1.1.1** (2026-12-26): the thinking panel header and the message action
> bar stay inside a 320 dp screen through 3.0× text, code-block line boxes and
> line numbers scale with the text, and the typewriter is code-point safe.
> Free update for existing licence holders.
>
> **v1.1** (2026-12-01): `pause()` / `resume()` and audio-clock sync for the
> typewriter; the "Streaming" label on an unclosed code block now clears as soon
> as the stream stops. Free update for existing licence holders.
>
> Full history: [CHANGELOG.md](CHANGELOG.md)

![Streaming answer](showcase/screen-1-chat-streaming.png)

## What it is

A streaming answer arrives as bursts: four tokens, a 400 ms pause, then sixty.
Put that straight into a `Text` widget and you get three problems — text that
jumps, `**` markers that flash before their closing partner, and a layout that
shifts every time a code fence opens.

StreamKit splits the surface into layers that each solve one of them:

| Layer | What it does |
| --- | --- |
| `TypewriterController` | Vsync typewriter at 320 chars/s that accelerates when the backlog passes ~0.9 s, so a fast model never outruns the screen. `pause()` / `resume()` for a paused voice, `syncTo()` to follow a TTS audio clock. |
| `MarkdownParser` | Block-level parser — headings, nested and hard-wrapped lists, task lists, quotes, fenced code, tables — that never throws on a prefix. |
| `InlineParser` | Bold/italic/code/strike/links; in tolerant mode an unclosed `**` styles the rest of the line instead of showing asterisks. |
| `StreamingMarkdownView` | Paints the blocks, keeps the caret on the last text block. |
| `CodeBlockView` | 14 grammars, line numbers, horizontal scrolling, soft-wrap toggle, one-tap copy. A half-typed fence is labelled "Streaming" only while the message really is streaming. |
| `ToolCallCard` | Queued → running → done/failed with duration, expandable arguments and results. |
| `ThinkingPanel` | Collapsible reasoning trace with a live pulse. |
| `StreamKitTheme` | Light and dark palettes as a `ThemeExtension`, matched status-bar brightness. |

## Screens

| Code blocks | Tool calls | Light theme |
| --- | --- | --- |
| ![Code](showcase/screen-3-code.png) | ![Tools](showcase/screen-4-tools.png) | ![Light](showcase/screen-2-answer-light.png) |

![Demo](showcase/demo-stream.gif)

## Verified

- **89 tests** (`flutter test`) — parser on every prefix of a mixed document,
  highlighter on partial input, clipboard copy, the streaming label on an
  unclosed fence (on and off), typewriter pause / resume / audio-clock sync and
  code-point-safe reveal, 320 dp through 3.0× text scale with no overflow in
  the message, thinking panel header, action bar, code block, table and composer.
- `flutter analyze`: **0 issues** on Flutter 3.50 / Dart 3.14.
- No packages beyond the Flutter SDK: no `flutter_markdown`, no
  `flutter_highlight`, no `google_fonts`, no state management.
- The demo app runs offline from a scripted stream — no API key needed.

The screenshots above are rendered from the real widgets with Flutter's own
rasteriser, not mocked up in an image editor.

## Requirements

Flutter 3.35+ (tested on 3.50) · Dart 3 · no third-party packages.

## Licence

Commercial, one licence per developer: unlimited apps, client work, closed-source
modifications. No resale or redistribution of the source. Full terms in
[`LICENSE-COMMERCIAL.md`](LICENSE-COMMERCIAL.md).

---

## The Flutter Production Suite

Ten zero-dependency Flutter kits, 1,731 tests between them. This one is part of the series — the
[10-in-1 bundle](https://stephencolor.gumroad.com/l/flutter-production-suite) is all ten for **$14.90**, against $19.00 bought one at a time.

<p align="center">
  <a href="https://stephencolor.gumroad.com/l/flutter-production-suite">
    <img src="showcase/series-cover-1280x720.png" alt="The ten kits of the Flutter Production Suite" width="880">
  </a>
</p>

| # | Kit | What it does |
|---|-----|--------------|
| 01 | [AI Starter Kit](https://github.com/StephenColor/flutter-ai-starter-kit) | streaming AI chat plus the subscription paywall behind it |
| 02 | [VoiceMode Kit](https://github.com/StephenColor/flutter-voice-mode-kit) | full-screen voice assistant: waveform, states and barge-in |
| 03 | **StreamKit** *(this kit)* | streamed Markdown chat UI with code blocks and tool-call cards |
| 04 | [PaywallFlow Kit](https://github.com/StephenColor/flutter-paywall-flow-kit) | six paywall and trial-funnel layouts on one purchase machine |
| 05 | [SyncSpool Kit](https://github.com/StephenColor/flutter-syncspool-kit) | offline-first sync queue and the sync-status UI for it |
| 06 | [FirstRun Kit](https://github.com/StephenColor/flutter-firstrun-kit) | first-run onboarding, permission priming and a spotlight tour |
| 07 | [FormCraft Kit](https://github.com/StephenColor/flutter-formcraft-kit) | multi-step forms: async validation, branching and draft resume |
| 08 | [PaletteKit](https://github.com/StephenColor/flutter-palette-kit) | command palette with fuzzy, ranked, faceted search |
| 09 | [SlotForge Kit](https://github.com/StephenColor/flutter-slotforge-kit) | booking slots, agenda and time-zone-safe wall-clock time |
| 10 | [BoardForge Kit](https://github.com/StephenColor/flutter-boardforge-kit) | kanban engine: fractional rank keys, WIP limits, batch undo |

The licence in each repository is the same one: use it in unlimited apps, modify it, ship it closed
source. Bundle buyers get the same ten packages, with a bundle README and a manifest listing every
kit's version and test count.
