# Changelog

All notable changes to StreamKit for Flutter (`flutter_streaming_markdown_kit`).
The package follows semantic versioning; minor releases within 1.x are free
updates for existing licence holders.

## 1.1.0 — 2026-12-01

Closes the two gaps developers hit first when they wire StreamKit into a real
product: a "Streaming" label that outlived the stream, and no way to hand the
reveal over to a voice.

### Fixed

- **The "Streaming" label on an unclosed code fence no longer lingers.** The
  label used to follow `MarkdownBlock.incomplete` alone, so a message stopped
  mid-code (Stop tapped, provider cut off, or restored from history) kept a
  code block permanently labelled "Streaming". `CodeBlockView` now takes
  `streaming` as well and shows the label only while `incomplete && streaming`;
  `MarkdownBlockView` and `StreamingMarkdownView` pass the real stream state
  through. The partial code itself still renders — only the label goes.
- `TypewriterController.dispose()` stops an active ticker before disposing it,
  so a controller disposed mid-reveal no longer trips the "Ticker was active"
  assertion.

### Added

- `TypewriterController.pause()`, `resume()` and `isPaused` — hold the reveal
  where it is, e.g. while a TTS voice is paused or the message scrolls out of
  view. Text that arrives while paused is buffered and revealed on `resume`;
  `skipToEnd()` while paused shows everything and keeps the paused state.
- `TypewriterController.syncTo(int charIndex)` — jump the reveal cursor to an
  exact character position without animating, clamped to `0..target.length`.
  This is the hook for an external clock: a TTS player or caption track can
  drive the text directly, without fighting `maxBacklogSeconds`.
- `TypewriterController.syncToPosition(Duration position, {required int
  Function(Duration) charIndexAt})` — the same thing for callers that only know
  an audio position.
- `TypewriterController.revealedCharacters` — how many characters are visible.

### Tests

- 16 new tests (81 total): the unclosed-fence label at `CodeBlockView`,
  `StreamingMarkdownView` and `AssistantMessage` level, both while streaming
  and after the stream stops, plus `pause` / `resume` buffering, repeated calls,
  `skipToEnd` while paused, and `syncTo` / `syncToPosition` (exact jumps,
  clamping, backwards seeks, and syncing while paused or running).

## 1.0.0 — 2026-11-28

First release.

- `TypewriterController`: vsync reveal at 320 chars/s, automatic acceleration
  when the backlog passes ~0.9 s, `skipToEnd()`.
- `MarkdownParser` / `InlineParser`: block and inline parsers that never throw
  on a prefix; unclosed fences render as code blocks marked `incomplete`.
- `StreamingMarkdownView`, `MarkdownBlockView`, `CodeBlockView` (14 language
  grammars, line numbers, wrapping, one-tap copy), `ToolCallCard`,
  `ThinkingPanel`, `AssistantMessage`, `UserMessageBubble`, `ChatComposer`,
  `StreamKitTheme` (light + dark `ThemeExtension`), `ComponentGalleryScreen`.
- Offline scripted demo app and 65 tests.
