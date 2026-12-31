Source: `docs/devlog.md` in the Vimish repo, https://github.com/jigargosar/vimish (private, branch `claude/vim-keys-1x8ej1`).

Raw notes for the post about Chrome hiding the Alt release. Key logs, what was tried, what Chrome's source says, and what other extensions do. All of it is from 2026-12-31, on Windows with Chrome 159.

**Confirmed** means seen in a log or read in source code. **Guess** means not checked.

=============== The goal

Tab switching like IntelliJ, in a personal extension called Vimish: hold Alt, tap Q to move down a list of recent tabs, let go of Alt to jump. Chrome's shortcut API reports that a shortcut fired, but not that a key was released. So the question was whether an open popup sees Alt go up. A popup that only printed keys was built first, before any tab code.

=============== Log 1: the first key popup

Alt+Q pressed, then Q tapped with Alt held. Ctrl+C at 11 seconds is only the log being copied.

```
    39 ms  popup opened
    131 ms  keyup q  alt=true
    2452 ms  SHORTCUT fired again
    3192 ms  SHORTCUT fired again
    3419 ms  SHORTCUT fired again
    3623 ms  SHORTCUT fired again
    3832 ms  SHORTCUT fired again
    4084 ms  SHORTCUT fired again
    4315 ms  SHORTCUT fired again
    4558 ms  SHORTCUT fired again
    4775 ms  SHORTCUT fired again
    5048 ms  SHORTCUT fired again
    11033 ms  keydown Control  alt=false
    11544 ms  keydown Control (repeat)  alt=false
    11551 ms  keydown c  alt=false
    11714 ms  keyup c  alt=false
    11955 ms  keyup Control  alt=false
    12915 ms  keydown Alt  alt=true
    13427 ms  keydown Alt (repeat)  alt=true
    [4 more identical repeats trimmed]
```

- Confirmed: with the popup open, each Q tap comes back as the shortcut firing again, never as a key press.
- Confirmed: no release of Alt arrived, although Alt was up again before 11 seconds.

=============== Log 2: every event, with modifiers and the mouse

Mouse events carry the state of Alt too, so they were added as a second witness.

```
    52 ms  +52    Chrome/159, opened by the shortcut, focused=false
    76 ms  +24    window focus
    77 ms  +1     window focus
   109 ms  +32    MOUSE Alt=0 Ctrl=0 Shift=0 Meta=0
   115 ms  +6     UP   q (KeyQ)                     Alt=1 Ctrl=0 Shift=0 Meta=0
   201 ms  +86    UP   Alt (AltLeft)                Alt=0 Ctrl=0 Shift=0 Meta=0
  2579 ms  +2378  DOWN Alt (AltLeft)                Alt=1 Ctrl=0 Shift=0 Meta=0
  3081 ms  +502   DOWN Alt (AltLeft) REPEAT         Alt=1 Ctrl=0 Shift=0 Meta=0
  [9 more Alt repeats trimmed, the last at 3377 ms]
  3401 ms  +24    SHORTCUT fired again
  3773 ms  +372   SHORTCUT fired again
  4221 ms  +448   SHORTCUT fired again
  6465 ms  +2244  SHORTCUT fired again
  6701 ms  +236   SHORTCUT fired again
  6964 ms  +263   SHORTCUT fired again
  8573 ms  +1609  DOWN Alt (AltLeft)                Alt=1 Ctrl=0 Shift=0 Meta=0
  9088 ms  +515   DOWN Alt (AltLeft) REPEAT         Alt=1 Ctrl=0 Shift=0 Meta=0
  [3 more Alt repeats trimmed, the last at 9179 ms]
  9209 ms  +30    SHORTCUT fired again
 12602 ms  +3393  DOWN Control (ControlLeft)        Alt=0 Ctrl=1 Shift=0 Meta=0
 13102 ms  +500   DOWN Control (ControlLeft) REPEAT Alt=0 Ctrl=1 Shift=0 Meta=0
 [16 more Control repeats trimmed, the last at 13630 ms]
 13664 ms  +34    DOWN c (KeyC)                     Alt=0 Ctrl=1 Shift=0 Meta=0
 13824 ms  +160   UP   c (KeyC)                     Alt=0 Ctrl=1 Shift=0 Meta=0
 13938 ms  +114   UP   Control (ControlLeft)        Alt=0 Ctrl=0 Shift=0 Meta=0
 16903 ms  +2965  DOWN Alt (AltLeft)                Alt=1 Ctrl=0 Shift=0 Meta=0
 17094 ms  +191   window blur
 51580 ms  +34486 window focus
```

- Confirmed: after the first Alt+Q, the Alt release does arrive (201 ms). A quick tap works without any help.
- Confirmed: once the shortcut has fired inside the popup, the release is missing. Alt goes down at 8573 ms with no release before it.
- Confirmed: the first mouse event can say Alt=0 while Alt is held (109 ms, then Alt=1 at 115 ms).

=============== Log 3: the mouse shows Alt is up, and no release arrived

```
    33 ms  +33    Chrome/159, opened by the shortcut, focused=false
    49 ms  +16    window focus
    49 ms  +0     window focus
    80 ms  +31    MOUSE Alt=0 Ctrl=0 Shift=0 Meta=0
    92 ms  +12    MOUSE Alt=1 Ctrl=0 Shift=0 Meta=0
   139 ms  +47    UP   q (KeyQ)                     Alt=1 Ctrl=0 Shift=0 Meta=0
  4848 ms  +4709  SHORTCUT fired again
  7930 ms  +3082  SHORTCUT fired again
 10870 ms  +2940  SHORTCUT fired again
 14400 ms  +3530  MOUSE Alt=0 Ctrl=0 Shift=0 Meta=0
```

=============== What Chrome's source says

File: content/browser/renderer_host/render_widget_host_impl.cc, function ForwardKeyboardEventWithCommands.

- 159.0.8154.58: when the browser handles a key press itself, it sets `suppress_events_until_keydown_`. Every key release is then dropped, whichever key it belongs to, until the next key press that the browser doesn't handle. https://raw.githubusercontent.com/chromium/chromium/159.0.8154.58/content/browser/renderer_host/render_widget_host_impl.cc
- 160.0.8195.19: `suppressed_keys_` remembers only the keys the browser handled. Q's release is dropped, Alt's gets through. Not tried yet. https://raw.githubusercontent.com/chromium/chromium/160.0.8195.19/content/browser/renderer_host/render_widget_host_impl.cc
- Each page and popup keeps its own copy of this state. That fits log 2: a new popup starts clean, so its first Alt release gets through.

=============== What was tried or considered

1. Ctrl+Q instead of Alt+Q: same result. No log was kept. It fits the source, which hides the release whichever key is held.
2. Closing and reopening the popup on every tap, because a new popup does see Alt go up: not built. Guess: it would flicker.
3. Letting go of Alt, tapping Q alone, then tapping Alt to jump: not built. It needs no workaround, but it isn't hold-to-switch.
4. Waiting for Chrome 160: it was still rolling out.
5. AutoHotkey that waits for Alt and sends F24: works, but Chrome's menu takes the focus. See log 4.
6. AutoHotkey that sends an unused key after each Alt+Q: works. See log 5.

=============== Log 4: AutoHotkey and F24

```
~!q:: {
    KeyWait "Alt"
    Send "{F24}"
}
```

```
    34 ms  +34    Chrome/159, opened by the shortcut, focused=false
    47 ms  +13    window focus
    47 ms  +0     window focus
    94 ms  +47    MOUSE Alt=0 Ctrl=0 Shift=0 Meta=0
    94 ms  +0     MOUSE Alt=1 Ctrl=0 Shift=0 Meta=0
   133 ms  +39    UP   q (KeyQ)                     Alt=1 Ctrl=0 Shift=0 Meta=0
   603 ms  +470   SHORTCUT fired again
   804 ms  +201   SHORTCUT fired again
  1234 ms  +430   SHORTCUT fired again
  1549 ms  +315   DOWN F24 (F24)                    Alt=0 Ctrl=0 Shift=0 Meta=0
  1550 ms  +1     UP   F24 (F24)                    Alt=0 Ctrl=0 Shift=0 Meta=0
  3956 ms  +2406  MOUSE Alt=0 Ctrl=0 Shift=0 Meta=0
```

- Confirmed: the signal arrives.
- Broke: letting go of Alt moved the focus to Chrome's menu. Windows treats Alt as pressed alone, because Chrome kept the Q for itself.

=============== Log 5: the one line that works

```
~!q::Send "{Blind}{vkE8}"
```

`vkE8` is a key code that Windows leaves unassigned. AutoHotkey's docs use the same line to keep the Windows key from opening the Start menu: https://www.autohotkey.com/docs/v2/lib/A_MenuMaskKey.htm

It does two jobs. Windows no longer sees Alt pressed alone, and Chrome gets an ordinary key press, which ends the hiding.

```
    34 ms  +34    Chrome/159, Alt+Q popup, focused=false
    46 ms  +12    window focus
    46 ms  +0     window focus
    85 ms  +39    MOUSE Alt=0 Ctrl=0 Shift=0 Meta=0
   130 ms  +45    UP   q (KeyQ)                     Alt=1 Ctrl=0 Shift=0 Meta=0
  1980 ms  +1850  DOWN Unidentified ()              Alt=1 Ctrl=0 Shift=0 Meta=0
  1982 ms  +2     SHORTCUT fired again
  1982 ms  +0     UP   Unidentified ()              Alt=1 Ctrl=0 Shift=0 Meta=0
  2112 ms  +130   UP   q (KeyQ)                     Alt=1 Ctrl=0 Shift=0 Meta=0
  3488 ms  +1376  DOWN Unidentified ()              Alt=1 Ctrl=0 Shift=0 Meta=0
  3489 ms  +1     UP   Unidentified ()              Alt=1 Ctrl=0 Shift=0 Meta=0
  3491 ms  +2     SHORTCUT fired again
  3593 ms  +102   UP   q (KeyQ)                     Alt=1 Ctrl=0 Shift=0 Meta=0
  3703 ms  +110   DOWN Unidentified ()              Alt=1 Ctrl=0 Shift=0 Meta=0
  3704 ms  +1     SHORTCUT fired again
  3704 ms  +0     UP   Unidentified ()              Alt=1 Ctrl=0 Shift=0 Meta=0
  3815 ms  +111   UP   q (KeyQ)                     Alt=1 Ctrl=0 Shift=0 Meta=0
  3956 ms  +141   SHORTCUT fired again
  3957 ms  +1     DOWN Unidentified ()              Alt=1 Ctrl=0 Shift=0 Meta=0
  3958 ms  +1     UP   Unidentified ()              Alt=1 Ctrl=0 Shift=0 Meta=0
  4067 ms  +109   UP   q (KeyQ)                     Alt=1 Ctrl=0 Shift=0 Meta=0
  5235 ms  +1168  MOUSE Alt=1 Ctrl=0 Shift=0 Meta=0
  9111 ms  +3876  UP   Alt (AltLeft)                Alt=0 Ctrl=0 Shift=0 Meta=0
```

- Confirmed: the Alt release arrives on Chrome 159, and Q's releases come back too.
- Not confirmed: that Chrome's menu stays closed every time.
- Confirmed afterwards: tab switching built on this works on that PC.

=============== What other extensions do

Read from their own pages on 2026-12-31. The first three store pages were copies saved in October 2026. None of them was run.

1. QuicKey, version 2.0.2 in that copy, about 10,000 users. Alt+Q opens the list. With Alt held, Q or Down moves down, and releasing Alt switches. Lists the last 50 tabs. Release notes go up to 2.5.2 and call it a popup window. Its older GitHub page says to move with W, "due to limitations in the Chrome platform".
   https://chromewebstore.google.com/detail/quickey-%E2%80%93-the-quick-tab-s/ldlghkoiihaelfnggonhjnfiabmaficg
   https://github.com/fwextensions/QuicKey
   https://fwextensions.github.io/QuicKey/releases
2. Popup Tab Switcher, version 2024.2, about 10,000 users. Alt+Y, tap Y with Alt held, release Alt to switch. Not on Web Store pages. On Settings, New tab and History it goes to the previous tab with no list. A timer takes over when the page has no focus.
   https://chromewebstore.google.com/detail/popup-tab-switcher/cehdjppppegalmaffcdffkkpmoflfhkc
3. CLUT, version 2.1, about 20,000 users. Alt+W and Alt+S, with timers between presses. Its page mentions no list.
   https://chromewebstore.google.com/detail/clut-cycle-last-used-tabs/cobieddmkhhnbeldhncnfcgcaccmehgn
4. AltCue, version 1.0.0, 27 users. Alt+Q, then Q repeatedly, 5 recent tabs. Its page doesn't say what releasing Alt does.
   https://chromewebstore.google.com/detail/altcue-tab-switcher/kdlbchidplmkbcihfjgambelnaaaienc

So QuicKey has the same gesture, with no helper script mentioned. The post can't say that nobody does this. Open: how QuicKey gets around the missing Alt release on Chrome 159, or whether it does.
