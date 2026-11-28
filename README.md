![session-pulse: see which Claude Code sessions are working, which are waiting for you, and which have stalled](assets/banner-light.png#gh-light-mode-only)
![session-pulse: see which Claude Code sessions are working, which are waiting for you, and which have stalled](assets/banner-dark.png#gh-dark-mode-only)

**Run several Claude Code sessions at once without losing track of them. session-pulse shows you, in every
session, which ones are working, which are waiting for you, and which have gone quiet.**

[![version 0.2.0](https://img.shields.io/badge/version-0.2.0-1F3A5F)](.claude-plugin/plugin.json)
[![Claude Code mod](https://img.shields.io/badge/Claude%20Code-mod-2E7D6B)](#install)
[![license MIT](https://img.shields.io/badge/license-MIT-2E7D6B)](LICENSE)
[![by SkillEra](https://img.shields.io/badge/by-SkillEra-22262B)](https://skillera.io)

![A Claude Code session with session-pulse: a dim time under each message, and above the prompt a row listing every open session, one of them flagged in amber as quiet for 12 minutes](assets/preview.png)

## Why you'll want it

You start a refactor in one terminal, a test run in another and a docs update in a third, then switch away to
answer an email. Twenty minutes later you check back. One session finished long ago and has been waiting for
you. Another has been stuck on a permission prompt the whole time. You only find out by clicking through every
window, and the transcript can't tell you when anything happened.

session-pulse fixes both problems with two small additions to the screen:

- **Every session can see the others.** A row above the prompt lists every open Claude Code session on your
  machine and what it is doing: *working*, *replied 3m ago*, or **⚠ quiet 12m**. A quiet session has had no
  model or tool activity for longer than your threshold, so it has probably stalled or is waiting on a
  permission prompt. You find out from whichever window you happen to be in.
- **Every message has a time.** A dim time line sits under each prompt and each block of Claude's reply, so
  you can see how long a step took, when a session last did anything, and what happened while you were away.

## What you get

| | |
|---|---|
| **Stalled sessions are flagged** | A session that has been silent mid-task past your threshold (10 minutes by default) turns amber with ⚠. |
| **Finished sessions show when they finished** | `replied 14:32:05 (34m ago)` shows which session has been waiting longest. |
| **Times on every message** | 24-hour or 12-hour time, with the date if you want it. |
| **Name your sessions** | `/pulse-name billing fix` puts a name you'll recognize in the row. |
| **Costs nothing to run** | No model calls, no network, no tokens. It only reads and writes a few small files on your machine. |
| **Cleans up after itself** | Closed sessions leave the row at once; crashed ones within three minutes. |

## Install

In a Claude Code session:

```
/plugin marketplace add KDavidP1987/session-pulse-mod
/plugin install session-pulse@session-pulse-mod
```

Or from a shell, in one line:

```
claude plugin install session-pulse --marketplace KDavidP1987/session-pulse-mod
```

Choose the **user** scope (the default from the shell), so every session you start loads it. Sessions that
are already open pick it up when they restart. Every session shows the row, but only sessions running
session-pulse appear in it, so install it at user scope rather than in a single project.

In the desktop app, where `/plugin` does not run: click **+** next to the prompt box, then **Plugins**, **Add
marketplace** with `KDavidP1987/session-pulse-mod`, then **Add plugin**.

**Update** to a newer version:

```
claude plugin marketplace update session-pulse-mod
claude plugin update session-pulse@session-pulse-mod
```

## Use

There is nothing to learn. Once installed, the times and the session row appear on their own.

- `/pulse-name <name>` gives this session a name in the row (for example `/pulse-name billing fix`). Run it
  without a name to go back to the folder name. Two sessions in the same folder are told apart by a short id
  until you name them.
- Settings live in `/config` under session-pulse:

| Setting | Default | |
|---|---|---|
| **Quiet warning (minutes)** | 10 | Flag a working session after this many minutes with no model or tool activity. |
| **Time format** | 24-hour | `24-hour` (14:32:05) or `12-hour` (2:32:05 PM). |
| **Show the date** | off | Puts a short date before each time (`Nov 18 14:32:05`). |
| **Show message times** | on | The time under each prompt and reply block. |
| **Show other sessions** | on | The row of your other open sessions. |

### Reading the row

```
⏱ this session: replied 14:32:05 (3m ago)
  ⚠ api-server: quiet 12m (working 25m)
  docs-site: working 2m
  website: replied 14:01:44 (34m ago)
```

- **working Xm**: a turn is running, with model or tool activity in the last few minutes.
- **quiet Xm**: a turn is running but nothing has happened for longer than your quiet warning. It may be
  stalled, or it may be waiting on a permission prompt. Either way, go and look.
- **replied HH:MM:SS (Xm ago)**: the last turn ended at that time; the session is waiting for you.

## Privacy

session-pulse never sends anything anywhere. It makes no model calls and no network requests. Each session
writes one small JSON file holding its id, folder name, status and times, and **nothing from your
conversation**. All sessions on the machine read that folder, and nothing ever leaves it.

## How it works

Each session writes one small JSON file to `~/.claude/session-pulse/` (or `$CLAUDE_CONFIG_DIR/session-pulse/`),
one file per slot, at most 40. The file is rewritten every 30 seconds and whenever a turn starts or ends.
Every session reads the folder every 15 seconds. A slot whose session ended, or whose heartbeat is older than
three minutes, is reused by the next session that starts.

Message times are recorded by the session the moment it first draws each message. Messages loaded from an
earlier session (`--resume`) show no time, because the mod didn't see them arrive. Times are your computer's
local time.

## Questions

**Does it cost tokens or slow Claude down?** No. It never calls a model, and its file reads and writes are tiny.

**Does it see sessions on my other computers?** No. It sees the sessions on the same machine that share the
same Claude config folder.

**Why does a resumed session show no times for its earlier messages?** The times are recorded as messages
appear. Messages from before the mod saw them have no time to show.

## Requirements

Claude Code v2.1.327 or later, which can run mods (function hooks). Works on Windows, macOS and Linux.

## Also from SkillEra

- **[work-lens](https://github.com/KDavidP1987/work-lens-mod)**: turns the transcript into a summarized,
  color-coded, filterable work log, so you can see at a glance what Claude did and what needs you.
- **[dod](https://github.com/KDavidP1987/dod-skill)**: an Agent Skill that plans a feature as a Definition of
  Done before your agent builds it.

session-pulse is built by **[SkillEra](https://skillera.io)**: practical AI for real work, and the help to
use it well. Found a bug or have an idea? [Open an issue](https://github.com/KDavidP1987/session-pulse-mod/issues).

## License

MIT © SkillEra IO, LLC
