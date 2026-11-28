# Changelog

## 0.2.0 (2026-11-18)

- **Time format**: 24-hour (14:32:05, the default) or 12-hour with AM/PM (2:32:05 PM), in `/config`.
- **Show the date**: an optional short date before each time (`Nov 18 14:32:05`), off by default.

## 0.1.0 (2026-11-18)

First release.

- A dim time under every prompt and every block of Claude's reply.
- A row above the prompt listing every open Claude Code session on the machine: *working*, *replied … ago*,
  or **⚠ quiet** when a running turn has had no activity past the quiet warning (10 minutes by default).
- `/pulse-name <name>` to name a session in the row.
- No model calls and no network: sessions share state through small files in `~/.claude/session-pulse/`.
