# KakaoTalk Mac 26.3 Compatibility Patch

**Author:** cskwork
**Branch:** `fix/kakaotalk-26.3-compat`
**Tested on:** macOS 14, KakaoTalk Mac **26.3.0**, kakaocli upstream `0.6.0`

## TL;DR

`kakaocli send` (and any flow that calls `AppLifecycle.detectState`) hung
silently for 30+ seconds on KakaoTalk Mac 26.3 with hundreds of chat rows.
This patch fixes the hang and three latent selector mismatches, then bumps
the binary version to `0.6.1-cskwork` so a patched build self-identifies.

## Symptoms (upstream 0.6.0 on KT 26.3)

| Command | Behavior |
|---|---|
| `kakaocli send "가족" "..."` | Hangs > 30s, then silently times out. No clean error. |
| `kakaocli send x --me "test"` | Same hang on self-chat. |
| `kakaocli inspect` | Returns 0 lines in 5s — chat-list scan returns nothing. |
| `kakaocli chats` (DB read) | Works — only UI automation is affected. |

## Root cause

`AppLifecycle.classifyWindow` walked the entire window AX tree to depth 10
looking for an `AXImage(id="Logo")` that **only exists on the login
screen**. On a logged-in user with a long chat list, this scan walked
~10K+ AX nodes (each requiring a Mach-OOP-style AX query) before
returning `nil`. Total wall time scaled linearly with chat count: 100
chats ≈ 5s, 381 chats ≈ 30s.

Three additional selector mismatches were silent failures rather than
hangs, but kept `send` from succeeding even when the hang was avoided:

1. The chatrooms tab is now `AXButton` (was `AXCheckBox`).
2. The chat-name `AXStaticText` identifier is now `_NS:40` (was `_NS:18`).
3. The self-chat row no longer carries the `badge me` image description.

## Changes

### `Sources/KakaoCore/Automation/AppLifecycle.swift`
- **Reorder `classifyWindow`** so the cheap `chatListTable` 2-deep
  iteration resolves logged-in state before any recursive Logo scan.
  Bound the residual Logo scan to `maxDepth=4` (Logo lives high in the
  login view tree).
- **Add `runOsaScript(_:timeout:)` helper** that wraps `Process.run()`
  with a hard wall-clock deadline and `terminate()` on overrun.
- **Apply timeout to `checkStatusBarMenu`** (3s) — defends against future
  status-bar menu structure changes that would otherwise hang
  `osascript`'s click resolution forever.
- **Apply timeout to `showMainWindow`** (3s) — same defense for the
  "Open KakaoTalk" / "카카오톡 열기" menu item lookup.

### `Sources/KakaoCore/Automation/AXHelpers.swift`
- **`findChatRow`** now matches `AXStaticText` whose identifier is in
  `{_NS:40, _NS:18}`. Centralizes the candidate set in a private
  `chatNameIdentifiers` constant for easy future extension.
- **`findSelfChatRow`** keeps the legacy `badge me` image marker as a
  fast path, then falls back to a name match against
  `["나와의 채팅", "Self chat", "Notes"]` using the same chat-name
  identifier set. Resilient to image-asset renames in newer KakaoTalk
  builds.
- **Add `findFirstByIdentifier`** — role-agnostic identifier lookup.
  Useful for elements that flip role between KakaoTalk versions.

### `Sources/KakaoCore/Automation/KakaoAutomator.swift`
- **Use `findFirstByIdentifier`** for the chatrooms tab so the role
  flip from `AXCheckBox` (≤25.x) to `AXButton` (26.x, possibly future)
  is absorbed without source changes.

### `Sources/KakaoCLI/KakaoCLI.swift`
- **Bump `version: "0.4.1"` → `"0.6.1-cskwork"`**. The previous string
  was stale across multiple upstream releases — patched binaries now
  self-identify so users can verify the right build is on PATH.

## Verification

KakaoTalk Mac 26.3.0 with 381 active chats:

```
$ time .build/release/kakaocli send x --me "patched build self-chat"
Message sent to 'self-chat'.
real    0m5.28s
```

Compared to upstream 0.6.0 on the same setup: 30+ seconds, no message
sent, command terminated by SIGALRM.

## Install (for end users)

The fork's release build sits at
`.build/release/kakaocli` after `swift build -c release`. To put it
on your PATH replacing the Homebrew copy:

```bash
cd ~/Downloads/Code/kakaocli
swift build -c release

CELLAR=/opt/homebrew/Cellar/kakaocli/0.6.0/bin/kakaocli
chmod u+w "$CELLAR"
cp .build/release/kakaocli "$CELLAR"
chmod -w "$CELLAR"

kakaocli --version  # → 0.6.1-cskwork
```

`brew reinstall kakaocli` will revert to upstream 0.6.0 if needed.

## Upstream PR plan

Open against `silver-flight-group/kakaocli` from
`cskwork:fix/kakaotalk-26.3-compat`. The two reorder + timeout changes
in `AppLifecycle` are independently valuable even on older KakaoTalk
versions — they convert a class of "infinite hang" failures into
"degrade to unknown state" failures, which is universally better
agent UX.
