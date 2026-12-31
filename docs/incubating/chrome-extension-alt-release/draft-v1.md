---
title: '[working title] Chrome never tells your extension that Alt was released'
date: '2026-12-31'
intro: I wanted to hold Alt, tap Q through my recent tabs, and let go to land on one. Chrome kept the last step to itself. Here is why, and the one line that brings it back.
slug: 'chrome-extension-alt-release'
tag: 'deep-dive'
---

> **Draft, not published.** Every open point is marked TODO.

<!--
Draft notes, remove before publishing:
- Hero image still missing.
- Other titles: "Hold Alt, tap Q: IntelliJ-style tab switching in Chrome" (says what you get),
  "The Alt release that Chrome swallowed" (story first, weaker for search).
- The key logs are trimmed. The full ones are in evidence.md.
-->

I wanted one thing from IntelliJ in my browser. Hold Alt, tap Q to walk through recent tabs, let go, and land on the selected one. No aiming, no Enter.

It looked simple. An extension can register Alt+Q as a shortcut, open its toolbar popup, and list tabs by last use. The hard part is the last step: knowing when I let go of Alt.

## The question that decides the design

Chrome's `commands` API tells an extension that a shortcut fired. It says nothing about keys being released. But an open popup is a normal page with keyboard focus, so it should get a `keyup` for Alt.

Should. Before writing any tab code, I made a popup that only printed the keys it received. I pressed Alt+Q, tapped Q three more times with Alt held, and let go. Trimmed:

```
  139 ms  UP   q                 Alt=1
 4848 ms  SHORTCUT fired again
 7930 ms  SHORTCUT fired again
10870 ms  SHORTCUT fired again
14400 ms  MOUSE                  Alt=0
```

Two things stand out. The later Q taps never arrive as keys, because Chrome handles Alt+Q itself and only reports the shortcut. That's fine, since each report can move the selection.

The last line is the problem. Mouse events carry the state of the modifier keys, and this one says Alt is up. No `keyup` for Alt ever came.

It isn't always missing. In another run I pressed Alt+Q once and let go:

```
  115 ms  UP   q                 Alt=1
  201 ms  UP   Alt               Alt=0
```

So a quick tap works, and holding Alt while tapping Q again breaks it.

## What didn't help

1. **Ctrl+Q instead of Alt+Q.** Same result, so it isn't about Alt.
2. **Trusting the mouse.** The first mouse event after the popup opened sometimes said `Alt=0` while I was still holding it. It also needs the mouse to move.
3. **An AutoHotkey script that waits for Alt, then sends F24.** AutoHotkey reads keys from Windows, so it sees the release. The F24 arrived. But letting go of Alt also moved the focus to Chrome's menu.

## The cause

The answer is in [Chromium's source](https://raw.githubusercontent.com/chromium/chromium/159.0.8154.58/content/browser/renderer_host/render_widget_host_impl.cc), in `ForwardKeyboardEventWithCommands`. When the browser handles a key press itself, it sets a flag called `suppress_events_until_keydown_`. The idea is sensible: a page that never saw Q go down shouldn't see it come up.

In Chrome 159, though, the flag drops every key release until the next key press that the browser doesn't handle. Alt's release goes with it.

Each page and popup has its own flag. That explains the quick tap: the first Alt+Q goes to the web page, and the new popup starts with a clean one.

## One line that fixes it

The flag clears on the next ordinary key press. So I need a key press that nothing reacts to, right after each Alt+Q:

```
#Requires AutoHotkey v2.0
#HotIf WinActive("ahk_exe chrome.exe")
~!q::Send "{Blind}{vkE8}"
```

`~` lets Alt+Q through to Chrome. `{Blind}` leaves Alt held down. `vkE8` is a key code that Windows doesn't assign to anything.

It does a second job too. Windows opens a menu when Alt goes down and up with no other key in between, and Chrome had kept the Q for itself. The extra key counts as one in between. [AutoHotkey's docs](https://www.autohotkey.com/docs/v2/lib/A_MenuMaskKey.htm) use the same line to keep the Windows key from opening the Start menu.

The log now ends the way I wanted:

```
 3956 ms  SHORTCUT fired again
 3957 ms  DOWN Unidentified      Alt=1
 3958 ms  UP   Unidentified      Alt=1
 4067 ms  UP   q                 Alt=1
 9111 ms  UP   Alt               Alt=0
```

TODO: confirm that Chrome's menu stays closed every time.

## Chrome 160

[Chrome 160's source](https://raw.githubusercontent.com/chromium/chromium/160.0.8195.19/content/browser/renderer_host/render_widget_host_impl.cc) remembers which keys the browser handled, in `suppressed_keys_`, and drops only their releases. Q's release disappears and Alt's gets through. By that reading, the script is no longer needed for the release.

TODO: test on Chrome 160 with the script off, and check whether the menu takes focus.

## What other extensions do

I read what each one says about itself. I haven't run them side by side.

| Extension | Moving | Jumping | Notes |
| --- | --- | --- | --- |
| [QuicKey](https://chromewebstore.google.com/detail/quickey-%E2%80%93-the-quick-tab-s/ldlghkoiihaelfnggonhjnfiabmaficg) | Alt+Q, then Q with Alt held | Release Alt | Up to 50 recent tabs, plus search. Its [older GitHub page](https://github.com/fwextensions/QuicKey) says W, "due to limitations in the Chrome platform" |
| [Popup Tab Switcher](https://chromewebstore.google.com/detail/popup-tab-switcher/cehdjppppegalmaffcdffkkpmoflfhkc) | Alt+Y, then Y with Alt held | Release Alt | Doesn't work on Chrome Web Store pages. On Settings, New tab and History it goes to the previous tab without a list. Uses a timer when the page has no focus |
| [CLUT](https://chromewebstore.google.com/detail/clut-cycle-last-used-tabs/cobieddmkhhnbeldhncnfcgcaccmehgn) | Alt+W or Alt+S | Timers between presses | Its page mentions no list |
| [AltCue](https://chromewebstore.google.com/detail/altcue-tab-switcher/kdlbchidplmkbcihfjgambelnaaaienc) | Alt+Q, then Q | Not stated | 5 recent tabs, more or fewer with the arrow keys |
| Vimish (mine) | Alt+Q, then Q with Alt held | Release Alt | Needs the script on Chrome 159 |

Checked on December 31, 2026. For QuicKey, Popup Tab Switcher and CLUT, I read store pages as saved in October 2026.

QuicKey describes the same gesture as mine, with no helper script, so check it first if you want something ready-made.

TODO: run QuicKey on Chrome 159, hold Alt, tap Q several times and let go. Its page doesn't say how it deals with the missing release.

TODO: open the live store pages again before publishing.

## Limits

1. The script needs Windows and AutoHotkey v2.
2. The list opens under the toolbar, at the top right. A toolbar popup can't be moved.
3. With several windows open, the order can be off, because Chrome records when a tab became active in its window, not when I moved to that window.
4. The popup asks nothing of the page, so it should also work on `chrome://` pages. TODO: confirm.

## What I'd do again

Log first. The popup that only printed keys was about ten lines, and it changed the whole plan. Guessing would have had me debugging tab code for a key that never arrived.
