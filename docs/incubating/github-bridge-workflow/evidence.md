Source: `docs/devlog.md` in the Vimish repo, https://github.com/jigargosar/vimish (private, branch `claude/vim-keys-1x8ej1`).

Raw notes for a post about building software with an AI assistant that can't touch the files on your PC. No draft yet. All of it is from 2026-12-31, from building a personal Chrome extension called Vimish.

=============== The situation

- The extension runs in Chrome on a Windows PC, and only there can it really be tested.
- The assistant works in a cloud Linux container. It can't read or write files on the PC, and it has no real Chrome.
- Copying and pasting code was ruled out from the start.
- Both sides can reach GitHub. So GitHub is the bridge.

=============== The rules that came out of it

1. One branch, one push per testable idea, no new branches. Nothing to merge.
2. One command on the PC: `pnpm start`.
3. Talk through the plan first, build after a go. Start with a small mock that tests the riskiest part.
4. The PC side tests and pastes back what it sees.
5. The assistant says what it checked and what only the PC can show.

=============== How `pnpm start` grew

1. Pull, install, start the dev server, open Chrome with the extension loaded.
2. If the pull fails (offline, local changes in the way, a branch with no upstream), warn and start with the code that is there. Never switch branches, stash or reset.
3. Restarting by hand for every push got tiresome. The dev server, WXT, already reloads when a file changes, so the only gap was fetching the pushes. It now checks the branch every 15 seconds and fast-forwards.
4. The background check must never open a sign-in prompt. If it can't pull, it says why once and keeps running.
5. A push with new packages isn't pulled live. It asks for a restart. Guess: on Windows, packages that are in use can't be replaced safely.
6. It also starts an AutoHotkey script on the PC, and reloads it when a push changes it. So a push can change more than the extension.

=============== What went wrong

1. A lockfile made with pnpm 10 was refused by pnpm 12, because one package in it was less than a day old.
2. A lockfile made on the PC, not yet in Git, blocked the pull that brought the same file.
3. The biggest time sink: a second clone was made while things looked broken, and the everyday Chrome kept loading the extension from the first folder. The shortcut behaved in one window and not in the other, with nothing on screen to show why.
4. When the dev server stops, a Chrome that is already running loses its connection to it, and the extension has to be reloaded there.

=============== The version number

After the two-folder mix-up, the extension got a version on screen. It is counted from Git: how many commits changed more than docs, plus the last such commit. Nobody bumps it, so it can't be forgotten. The popup shows what Chrome has loaded, not what is on disk, so an old copy gives itself away.

In dev mode, WXT doesn't rebuild the manifest when only a popup changes, so the version would go stale. After a pull, the background file is saved again, which makes it rebuild.

=============== Testing without the real thing

- The assistant tested the start command on Linux with a stand-in for Chrome: a small script that logs its flags and answers the debugging pipe. That covered pulls, conflicts, being offline, restarts and stopping.
- It couldn't cover how keys behave on Windows. That took real logs from the PC, pasted back. They changed the design (see ../chrome-extension-alt-release/evidence.md).

=============== Open questions for the post

- Who is it for: people who use a cloud assistant from a phone or another machine, or anyone?
- What is the shortest version someone could copy? Probably the auto-pull loop alone.
