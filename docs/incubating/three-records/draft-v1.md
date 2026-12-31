# Blog post idea: Three records, one film

Captured 2026-12-31. Jigar: "perfect principle, hold this for blog post idea. with content."

## The principle

A project needs only three records, one per tense:

1. **Todo** — future. Features still to build.
2. **Dev-log** — past. Raw, day-to-day record of what actually happened: decisions, dead ends, what broke, in the order it happened. Not polished.
3. **Current-state** — now. A snapshot of where the project stands at this moment: what exists, what is verified, what is coded but unverified, what is blocked, what is next.

Everything else is a duplicate wearing a different name. "Implemented features" and "live features" turned out to be the same content twice; both are just the current-state snapshot described at different lengths. If two documents answer the same question, one of them is lying eventually.

## The metaphor: a film

1. **Todo** — the script. Scenes not shot yet.
2. **Dev-log** — the shooting diary. Raw, day by day, what actually happened on set.
3. **Current-state** — the latest frame. Freeze it and you see exactly what exists now.

Git log is the raw footage timecode: every take, in order, no story. The dev-log is that footage compressed into the story of the shoot. Commits tell you what changed; the diary tells you why, what it cost, and what was tried and abandoned — the parts git cannot hold because they never became code.

## Path to the principle

- Started with a request for two files: a raw dev-log and a current-state, both in docs/.
- Correction: current-state is now, dev-log is past, todo is future features. Three tenses, three files.
- "Implemented-state?" — the existing implemented-features and live-features docs were the same content under confusing names.
- Resolution: implemented is not a fourth record. It is a snapshot of current state, so current-state carries it: verified vs coded-not-verified, blocked, next.
- Only three records are critical: todo, dev-log, current-state.

## Blog angles

1. Documentation rots by duplication, not by absence. Every extra status doc is a future contradiction.
2. Name documents by tense, not by topic. Past, now, future never overlap; "features", "live", "implemented" always do.
3. Working with AI agents makes this sharper: the agent reads the records to know where it is. Three unambiguous files beat ten overlapping ones — the agent cannot reconcile what the human could not.
4. The dev-log is the one git cannot replace: abandoned directions, rejected designs, and the reasons. Future you (and future agent) needs the why, and the why never gets committed.

## Source project

Came from code-mirror-power (goal: code-mirror-power editor, repo jigargosar/code-mirror-ultra). Link the post back to that project when published.
