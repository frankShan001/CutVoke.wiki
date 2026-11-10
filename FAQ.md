# FAQ

Answers below match CutVoke **v0.3.5** on `main` at `e45af6d`. Planned work is labeled planned and linked to an issue. None of those issues are implemented in this release.

## What is CutVoke?

An open-source, local-first video editor. You and an AI agent edit the **same** non-destructive timeline over MCP (also HTTP or CLI). The result is an editable project, not only a baked MP4. Details: [Home](Home).

## Does it generate video from a prompt?

No. There is no built-in LLM and no video-generation model. You bring footage (and, if you want, your own agent). CutVoke stores the project and runs the cuts, previews, and exports locally with FFmpeg.

## Do I need an Instagram account, or any account, to edit?

No. Basic local import, editing, preview, and MP4 export need no account. Optional external AI clients (Claude, Codex, Cursor, and so on) have their own sign-in requirements. See [CutVoke vs Instagram Edits MCP](https://github.com/frankShan001/CutVoke/wiki/CutVoke%E2%80%90vs%E2%80%90Instagram%E2%80%90Edits%E2%80%90MCP).

## Which platforms are supported?

Windows x64 (portable ZIP), macOS Apple Silicon, macOS Intel, and Linux x64. Current packages: [v0.3.5](https://github.com/frankShan001/CutVoke/releases/tag/v0.3.5). Linux baseline is Ubuntu 22.04 / glibc 2.35+ with desktop libraries. macOS declares a minimum of macOS 13; automated native acceptance ran on macOS 15 runners.

## Is this a stable release?

No. v0.3.5 is a **prerelease**. The Windows package is unsigned (SmartScreen may warn). macOS builds have an ad-hoc signature only — no Developer ID, no notarization. The project format may still change. Keep original media and backups. See the [install guide](https://github.com/frankShan001/CutVoke/blob/main/docs/user/installation.md).

## Does my footage leave the machine?

Local editing, preview, and export run on your computer. The editor does not phone home, and there is no product telemetry to quote. If you connect an external AI client, **tool calls** go to that model; CutVoke's design is that media stays on the local engine and the agent reviews rendered frames the tools return. Uploading, publishing, or sending a project to someone else requires your explicit step. Optional speech and person-cutout models are separate local downloads.

## How do I connect Claude?

Launch CutVoke once, copy `profile/mcp-config.json` from the data folder, and add that `cutvoke` entry to Claude Code or Claude Desktop. Step by step: [Quick Start with Claude](https://github.com/frankShan001/CutVoke/wiki/Quick%E2%80%90Start%E2%80%90with%E2%80%90Claude).

## The agent can't see the project I have open.

The MCP `--data` path must be the same `projects.sqlite` the desktop app uses. Copy it from the generated config; don't type a guessed path. If you moved the app, launch it once to refresh the config, then update the client.

## What is an edit lease? Can I take over if the agent gets stuck?

`edit_lock` is a project-wide lease so a group of agent writes does not collide with human writes. TTL is clamped to 5–300 seconds; nothing auto-renews. While the lease is live, human writes get `EDIT_LOCKED`, but you can still view the timeline. If the agent stops, the lease expires on its own (at most a few minutes).

There is **no** editor button yet to break a live lease early. That take-over control is planned in [#26](https://github.com/frankShan001/CutVoke/issues/26); draft [PR #27](https://github.com/frankShan001/CutVoke/pull/27) is not merged. More in [How Agents Edit the Timeline](https://github.com/frankShan001/CutVoke/wiki/How%E2%80%90Agents%E2%80%90Edit%E2%80%90the%E2%80%90Timeline).

## How does the agent review the picture — and can it hear the cut?

`preview_frames` returns up to six real rendered PNGs, captions included. That is current-state only: there is no built-in before/after pair for the same timestamp ([#29](https://github.com/frankShan001/CutVoke/issues/29) is planned). `command_preview` dry-runs structure, it does not render.

The agent cannot yet hear a cut. `preview_frames` is PNG-only. A short audio snippet or peak around the cut is planned in [#30](https://github.com/frankShan001/CutVoke/issues/30). In v0.3.5, sentence/word audition before `transcript.delete` is available in the human editor. `audio.analyze` measures a whole file (loudness, BPM), not a window around the cut.

## How do I change one subtitle without rebuilding the edit?

Use `project_lookup` to get the caption's stable `id`, then `caption.patch` or `caption.update`. Those write tools require `captionId` and never match on text. If the same sentence appears more than once, lookup-by-text can return several hits with no uniqueness error, and the agent might patch the wrong one. Flagging that ambiguity is planned in [#28](https://github.com/frankShan001/CutVoke/issues/28). Until then, check the hit list (or filter by time) before applying.

## How do long exports work? Will a retry resume?

`export.enqueue` returns a `jobId` immediately; `export_job` polls status (with a `progress` object) or cancels. The guide currently says to poll about once a second. A `pollAfterSeconds` hint is planned in [#31](https://github.com/frankShan001/CutVoke/issues/31).

Retries with the same `commandId` are **idempotent** (they won't start a second, different export), but they are **not resumable**. A timeout does not continue a partial render, and unchanged segments are not cached between cuts. That work is planned in [#32](https://github.com/frankShan001/CutVoke/issues/32).

## Can I cut by transcript?

Yes, in v0.3.5: search, locate, and audition sentence or word ranges, preview the deletion impact, then confirm one undoable edit that stays in sync across picture, audio, and captions. Automatic captions use optional local ASR ([Local ASR](https://github.com/frankShan001/CutVoke/blob/main/docs/user/LOCAL_ASR.md)), which downloads a model on first use and is not required for basic editing.

## Does the agent need the cutvoke-editor skill?

No. Call `editor_help({})` first. The optional [`skills/cutvoke-editor/`](https://github.com/frankShan001/CutVoke/tree/main/skills/cutvoke-editor) package adds a workflow and genre guides; MCP-only clients can load the same guides with `editor_help({topic:"creative"})`.

## Where should I report a problem or ask a question?

Open an issue or start a discussion on [the repository](https://github.com/frankShan001/CutVoke/issues). Security reports: [SECURITY.md](https://github.com/frankShan001/CutVoke/blob/main/SECURITY.md).

---

*If a future release ships one of the planned items above, trust the issue and the release notes over this page until the wiki is updated.*