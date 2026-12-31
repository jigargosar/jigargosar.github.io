---
title: "[working title] Building with an AI assistant that can't touch your PC"
date: '2026-12-31'
intro: My coding assistant runs in the cloud, and the thing we build only runs on my PC. No copying and pasting code. GitHub sits in the middle, and one command on my side does the rest.
slug: 'github-bridge-workflow'
tag: 'how-to'
---

> **Draft, not published.** Every open point is marked TODO.

<!--
Draft notes, remove before publishing:
- Hero image still missing.
- Other titles: "GitHub as the bridge to a cloud coding assistant" (clearer for search, drier),
  "One branch, one command: letting a cloud assistant push to my PC" (says what you get, longer).
- The script was tested on Linux. The raw notes are in evidence.md.
-->

I was building a small Chrome extension with an AI assistant. The extension has to be tried in Chrome on my Windows PC. The assistant works in a Linux container in the cloud. It can't read my files, and it has no Chrome with my tabs in it.

The obvious answer is copy and paste. I ruled that out from the start. It's slow, and it's easy to miss a file.

Both of us can reach GitHub, though. So GitHub became the bridge.

## The loop

1. The assistant pushes to one branch.
2. A command I leave running on my PC pulls the push within about 15 seconds.
3. The dev server sees the changed files and reloads the extension.
4. I try it, and paste back what I see.

One branch, always the same one. No pull requests and no merging while we're trying things out. One push holds one idea that I can test.

## The part that pulls

Most dev servers already reload when a file changes. Mine is [WXT](https://wxt.dev), a tool for building browser extensions. The only gap was getting the push onto my disk.

This is the shortest version that does it. It needs Node and Git, and nothing else. Save it as `auto-pull.mjs`:

```js
// auto-pull.mjs: fast-forwards the current branch when something new is pushed
import { execFile } from 'node:child_process'
import { promisify } from 'node:util'

const run = promisify(execFile)
// Fail instead of opening a sign-in prompt in the background
const env = { ...process.env, GIT_TERMINAL_PROMPT: '0', GIT_ASKPASS: '', GCM_INTERACTIVE: 'never' }
const git = async (...args) => (await run('git', args, { env })).stdout.trim()

let warned = ''
while (true) {
  try {
    await git('fetch', '--quiet')
    if (await git('rev-list', 'HEAD..@{upstream}')) {
      await git('merge', '--ff-only', '--no-autostash', '--quiet', '@{upstream}')
      console.log('Pulled:', await git('log', '-1', '--format=%s'))
    }
    warned = ''
  } catch (error) {
    const reason = (error.stderr || error.message).trim()
    if (reason !== warned) console.warn("Can't pull for now:", reason)
    warned = reason
  }
  await new Promise((resolve) => setTimeout(resolve, 15_000))
}
```

Run it in your project folder, next to your dev server, on a branch that tracks one on GitHub:

```
node auto-pull.mjs
```

My own version lives inside the dev server, so one command starts everything. It also restarts a helper script when a push changes it, and it doesn't pull new packages into a running server. It asks me to restart instead.

TODO: run this short version on Windows. So far it has been tested on Linux only.

## Why it never forces anything

A script that changes your files while you aren't looking should be boring. This one only fast-forwards: it moves my branch ahead when there is nothing to merge. It never stashes, resets or switches branches.

If I've edited a file that the push also changes, Git refuses, the script says why once, and my edit stays. Once I've sorted it out, the next round pulls. The same goes for being offline.

It also never asks for a password. The `env` lines make Git fail instead, because a sign-in window that pops up from a background loop is worse than a missed pull.

## Which copy am I running?

The biggest waste of time wasn't in the code. While something looked broken, I made a second clone to start fresh. The command ran in the new folder. My everyday Chrome still loaded the extension from the old one.

So the same shortcut worked in one window and not in the other, and nothing on screen told me why.

The fix was a version number I can see. Git counts it, so nobody has to remember to raise it:

```
git rev-list --count HEAD -- . ':!docs' ':!*.md'
git log -1 --format=%h -- . ':!docs' ':!*.md'
```

The first line counts the commits that changed more than docs. The second gives the last of those commits. The build puts both into the extension, and its popup shows them. What matters is that it shows what Chrome has loaded, not what is on the disk. An old copy gives itself away.

If you take one thing from this post, take that number.

## Other things that broke

1. **The lockfile.** pnpm 12 refused one made with pnpm 10, because a package in it was less than a day old. Using the same pnpm version on both sides avoids the surprise.
2. **A file Git didn't know.** I had a lockfile on my PC that was never committed. It blocked the pull that brought the same file.
3. **Stopping the server.** A Chrome that is already open loses its connection to the dev server. After a restart, I have to reload the extension there.

## Who checks what

The assistant can check a lot without my PC: types, the build, even the pull command, with a small stand-in for Chrome. It can't see how Windows and Chrome handle a key press.

So each push says what was checked and what only I can see. My half is to paste back what happened, not what I think it means. In one case, pasted key logs changed the whole design.

TODO: link the Alt release post here once it is live.

Two more rules helped. We talk through the plan before any code, and the first push for an idea is a mock that tests the riskiest part.

## Limits

1. Whatever lands on that branch runs on your PC seconds later. Use a repo where only you and your assistant can push, and read what comes in.
2. It's slower than an assistant that works on your disk. If yours can do that, you don't need this.
3. Keep one clone. The version number shows a mix-up, but it doesn't prevent one.

TODO: decide who this is for. People with a cloud assistant only, or anyone who tests on another machine?
