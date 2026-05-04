# Sync Claude Code Sessions Across Machines

Keep your **Claude Code Desktop** conversation history in sync between multiple Windows
computers using [Syncthing](https://syncthing.net/) — free, open-source, peer-to-peer,
no cloud account required.

> **The problem this solves:** the Claude desktop app (with Claude Code / agent mode)
> stores its chat history locally per machine. If you use it on a desktop *and* a laptop,
> your conversations don't automatically follow you. This repo shows you how to fix that.

## Scope — what this works with

| | Supported? |
|---|---|
| **Claude Code Desktop** (Claude desktop app, folder `%APPDATA%\Claude\claude-code-sessions\`) | ✅ Yes — this is what the skill targets |
| **Claude Code CLI** (`claude` command in terminal, folder `~/.claude\projects\`) | ⚠️ Not yet — different file format (`.jsonl` per project instead of `local_*.json` per session). The Syncthing setup still applies, but the merge script would need rewriting. PRs welcome. |
| **macOS / Linux** | ❌ Not yet — PRs very welcome |

---

## What's in this repo

| File | Purpose |
|---|---|
| [`SKILL.md`](./SKILL.md) | A Claude [Agent Skill](https://www.anthropic.com/news/agent-skills) — drop it in Claude Code and ask it to set up the sync for you |
| [`README.md`](./README.md) | This file — instructions for manual setup |

You can use either path:
- **Easiest — let Claude Code walk you through it:** paste this repo's URL into Claude Code Desktop and ask *"can you help me set this up?"* Claude will read the skill and guide you step by step. ⚠️ See "Sandbox gotcha" below before you start.
- **Install the skill:** drop `SKILL.md` into Claude Code as an Agent Skill, then trigger it with *"sync my Claude Code Desktop sessions between my laptop and desktop."*
- **Do it yourself:** follow the steps in `SKILL.md` manually — every command is a PowerShell one-liner you can copy/paste.

## ⚠️ Sandbox gotcha (please read)

The Claude desktop app installs from the Microsoft Store and runs inside an MSIX
sandbox. When Claude Code Desktop runs PowerShell on your behalf, **writes to
`%LOCALAPPDATA%` and `%APPDATA%` get silently redirected** into a Claude-only sandbox
folder.

This means: if you let Claude run the install commands inside its own session, you may
end up with two Syncthing installations — a real one (empty, never started) and a
sandbox one (running but with no folders, fresh Device ID). The startup shortcut may
also point to the sandbox version, so on the next Windows reboot, the broken sandbox
copy starts up automatically and the real one stays cold.

**Two ways to avoid this:**

1. **Run the setup yourself in a regular PowerShell window** (Win+R → `powershell`).
   Copy commands from `SKILL.md` and paste them into that window. Nothing gets
   sandboxed.
2. **If you do let Claude run them inside Claude Code Desktop**, after every step that
   creates files or shortcuts, ask Claude to verify nothing was redirected. The skill
   has built-in checks that detect `\Packages\Claude_*` paths in shortcut targets and
   warn you when they appear. Don't ignore that warning.

If you've already run into this and your auto-start is broken, see "Troubleshooting"
in `SKILL.md` — the fix is to edit the shortcut's Target path to point to
`C:\Users\<user>\AppData\Local\Syncthing\syncthing.exe`.

---

## Quick start (manual, ~10 minutes)

On **both machines**:

1. **Install Syncthing** — run the PowerShell block in [`SKILL.md` → Step 1](./SKILL.md#step-1--install-syncthing-on-both-machines). It downloads the latest release, extracts it to `%LOCALAPPDATA%\Syncthing\`, and starts it.
2. **Add to startup** — [Step 2](./SKILL.md#step-2--add-syncthing-to-windows-startup) creates a shortcut so Syncthing launches at login.
3. **Pair the devices** — open `http://localhost:8384` on each machine, exchange Device IDs, accept the connection ([Step 3](./SKILL.md#step-3--get-device-ids-and-pair-the-machines)).
4. **Share the sessions folder** — point Syncthing at `%APPDATA%\Claude\claude-code-sessions` on both sides ([Step 4](./SKILL.md#step-4--add-the-shared-folder-in-syncthing)).
5. **Install the merge script** — [Steps 5–6](./SKILL.md#step-5--create-the-uuid-merge-script) install a small PowerShell script that combines the per-machine workspace folders at login.

Done. Open Claude Code on either machine and your chats from the other should appear.

---

## How it works

Claude Code stores sessions like this:

```
%APPDATA%\Claude\claude-code-sessions\
└── <account-UUID>\
    ├── <workspace-UUID-machine-A>\
    │   ├── local_<session-1>.json
    │   └── local_<session-2>.json
    └── <workspace-UUID-machine-B>\
        └── local_<session-3>.json
```

Syncthing replicates the `claude-code-sessions` folder as-is. After sync, both workspace
UUID subfolders exist on both machines, but Claude Code only reads from its *own* workspace
UUID. The included **merge script** (`merge-claude-sessions.ps1`) runs at login and copies
session files from the "other" workspace into the one Claude is actually using, so nothing
gets lost.

---

## Requirements

- **Windows 10 or 11** on both machines
- PowerShell 5.1+ (ships with Windows)
- Both machines online at the same time at least occasionally (Syncthing is peer-to-peer;
  it doesn't need the cloud, but it does need both ends to be reachable to sync)

---

## Caveats — please read before using

This is a **community workaround**, not an official Anthropic feature:

- **Claude Code Desktop only.** Built and tested against the Claude desktop app's
  `claude-code-sessions` folder. The standalone `claude` CLI stores history differently
  (`~/.claude\projects\` with `.jsonl` files per project) and the merge script won't work
  as-is for it.
- **Windows only.** No Mac/Linux instructions yet — contributions welcome.
- **Local file format.** The merge script assumes session files are named `local_*.json`.
  If the Claude desktop app changes its on-disk format, the script will need updating.
- **No conflict resolution beyond "newest wins".** If you edit the *same* conversation on
  two machines while offline, Syncthing may flag a conflict. In practice this is rare —
  you're usually only active on one machine at a time.
- **VDI / roaming profiles.** If `%APPDATA%` is already being roamed by your organization
  (e.g. Azure Virtual Desktop, FSLogix), adding Syncthing on top can cause conflicts.
  Don't use this on corporate-managed machines without checking with IT first.
- **No secrets in sessions, but still.** Session JSON files can contain code snippets,
  file paths, and anything you've pasted into Claude. Only sync between machines you
  trust, and don't commit the synced folder to a public repo by accident.

---

## Troubleshooting

See the [troubleshooting table in `SKILL.md`](./SKILL.md#troubleshooting) — it covers the
gotchas we actually hit when building this (silent `Expand-Archive` failures, the
`%APPDATA%` vs `%LOCALAPPDATA%` confusion, firewall blocking port 8384, etc.).

---

## Contributing

Pull requests welcome — especially for:
- A variant that handles the Claude Code **CLI** sessions (`~/.claude/projects/`, `.jsonl` format) alongside the desktop app
- macOS / Linux versions of the setup scripts
- A version that uses [Resilio Sync](https://www.resilio.com/) or [SyncTrayzor](https://github.com/canton7/SyncTrayzor) instead of raw Syncthing

If you try this on a fresh setup and something doesn't work, open an issue with the exact
error — the SKILL.md gets better every time someone hits a new edge case.

---

## License

MIT — do whatever you want with it, no warranty.

## Credits

Built and debugged in a Claude Code session on **2026-04-21**, on the actual problem of
moving chat history between a laptop and a desktop. The SKILL.md encodes every dead-end
we hit along the way, so you don't have to hit them too.
