# CutVoke vs Instagram Edits MCP

Instagram's Edits for Mac also exposes an MCP server, so an agent such as Claude Code can help edit in that app. CutVoke is aimed at the same idea — let an agent cut a real timeline — with a different set of constraints.

This is an honest comparison, not a claim that CutVoke replaces Edits or any other NLE. CutVoke is an early **prerelease** (current download: [v0.3.5](https://github.com/frankShan001/CutVoke/releases/tag/v0.3.5)).

## Side by side

| | **CutVoke** | **Instagram Edits for Mac (MCP)** |
| :--- | :--- | :--- |
| What it is | Open-source, local-first video editor with a built-in MCP server | Instagram's Mac editor, which also exposes an MCP server |
| Source / license | Public source, [MIT License](https://github.com/frankShan001/CutVoke/blob/main/LICENSE) | Closed, proprietary (Instagram / Meta) |
| Platforms | Windows x64, macOS Apple Silicon, macOS Intel, Linux x64 | macOS only, Apple silicon (as described in the [CutVoke README](https://github.com/frankShan001/CutVoke)) |
| Account | No account required for local import, edit, preview, or MP4 export | Requires an Instagram sign-in |
| Where media is edited | On your machine, through a local FFmpeg pipeline | Inside the Edits app (you will need Instagram's own docs for any cloud behavior) |
| Who the AI is | Bring your own agent: Claude Code, Claude Desktop, Codex, Cursor, or any MCP client. CutVoke does not ship an LLM. | Whatever MCP client you connect to Edits |
| Result | An editable CutVoke project (and, if you want, an exported MP4). You can keep cutting in the UI. | Whatever Edits delivers in that app |
| Maturity | Prerelease. Unsigned Windows build; macOS is ad-hoc signed and not notarized. Project format may still change. | A shipping Instagram product, with its own platform limits |

CutVoke's README states the Edits facts used above: *“Instagram's new Edits for Mac also exposes an MCP server, but it is macOS-only (Apple silicon) and needs an Instagram sign-in.”* This page does not invent further Edits features, pricing, or internals.

## When CutVoke is a better fit

- You are on **Windows or Linux**, or on an **Intel Mac**.
- You want to edit **without an Instagram account**.
- You want an **open, inspectable** editor and effect recipes, and a project you can keep, clone, and pack (`project_package`) as a `.cutvokepack`.
- You already work in Claude Code, Codex, or Cursor and want the agent to share a timeline you can correct by hand — leases, dry-run previews, revision checks, and rendered frame review are part of that contract. See [How Agents Edit the Timeline](https://github.com/frankShan001/CutVoke/wiki/How%E2%80%90Agents%E2%80%90Edit%E2%80%90the%E2%80%90Timeline).

## When Edits may be a better fit

- You already live in Instagram's editor, you are on an Apple-silicon Mac, and you are fine signing in with Instagram.
- You want a polished, vendor-supported consumer app rather than an early open-source prerelease.

## What CutVoke is not

- It is **not** a text-to-video generator (Runway, Kling, and similar). It edits media you already have, or media you imported, and keeps a timeline.
- It is **not** a built-in “AI feature” of a closed NLE. The model stays in your MCP client; CutVoke executes the cut.
- It is **not** a drop-in replacement for a mature human-first NLE such as DaVinci Resolve, Premiere, Kdenlive, or Shotcut. Those tools are older and more complete for many manual workflows. CutVoke is smaller, younger, and designed around a programmable shared project.
- Packaged builds still have signing and notarization gaps, described in the [install guide](https://github.com/frankShan001/CutVoke/blob/main/docs/user/installation.md). Automated CI acceptance is not a substitute for trying it on your own machine.

If you want to try CutVoke, start at [Quick Start with Claude](https://github.com/frankShan001/CutVoke/wiki/Quick%E2%80%90Start%E2%80%90with%E2%80%90Claude).

---

*Comparison last checked against the CutVoke README and docs on `main` at `e45af6d` (10 November 2026, America/New_York).*