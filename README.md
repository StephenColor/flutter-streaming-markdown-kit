**English** | [简体中文](README_ZH.md)

# StreamKit for Flutter ⚡

**The AI chat surface for Flutter: streamed markdown that never flickers, code
blocks with syntax highlighting, tool-call cards and thinking panels — with zero
third-party dependencies.**

[![StreamKit screens](showcase/screens-overview.png)](https://stephencolor.gumroad.com/l/flutter-streaming-markdown-kit)

> This repository is the product page. It contains the README and screenshots,
> not the source. The full Flutter source is sold with a commercial licence:
>
> **[Gumroad — $2.90](https://stephencolor.gumroad.com/l/flutter-streaming-markdown-kit)**
> · **[Codester — $15](https://www.codester.com/items/77177/streamkit-flutter-streaming-chat-ui-kit)**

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

- **81 tests** (`flutter test`) — parser on every prefix of a mixed document,
  highlighter on partial input, clipboard copy, the streaming label on an
  unclosed fence (on and off), typewriter pause / resume / audio-clock sync,
  320 dp at 2× text scale with no overflow.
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
