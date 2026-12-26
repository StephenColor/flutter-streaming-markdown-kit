# Changelog

All notable changes to StreamKit for Flutter (`flutter_streaming_markdown_kit`).
The package follows semantic versioning; minor releases within 1.x are free
updates for existing licence holders.

## 1.1.1 — 2026-12-26

### Fixed

- **Thinking panel header no longer overflows on a 320 dp phone.** The label
  and duration now share the row inside an `Expanded` `Wrap`, so they move to
  a second run when the text is enlarged and ellipsize at extreme scales; the
  row is clean from 1.0× through 3.0× (it used to overflow from 1.3×).
- **Assistant action bar (Copy + Regenerate) no longer overflows.** The
  actions use a `Wrap` and the Regenerate label is flexible, so the bar wraps
  or ellipsizes instead of overflowing at 320 dp from 1.3× through 3.0×.
- **Code block line boxes scale with the text size.** The fixed 20 dp line
  box clipped and overlapped lines (and their line numbers) at any scale above
  1.0×. The line height is now `12.5 × 1.6` times the text scaler — 60 dp at
  3.0× — shared by the code lines, the gutter numbers and the gutter width.
- **Typewriter reveal is code-point safe.** `TypewriterController` stepped and
  sliced by UTF-16 code unit, so a frame could end on a lone high surrogate
  (half an emoji, for example). Steps now round up to the next code-point
  boundary, `visibleText` / `syncTo` round down to one, and a chunk cut
  between the two halves of a surrogate pair is held back until its other
  half arrives.

### Tests

- 8 new tests (89 total): the thinking header at 320 dp for 1.0×–3.0× (with
  duration and with the pulse), the assistant action bar for 1.0×–3.0×,
  scaled code line boxes vs the natural text height and line-number spacing
  for 1.0×–3.0×, and four typewriter code-point tests (slow reveal, default
  speed, split chunk, `syncTo` snap).
- `flutter analyze` — no issues. `flutter test` — **89 tests** passing.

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
