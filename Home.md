# CutVoke

**An open-source, local-first video editor your AI agent can drive over MCP — and you can open the same timeline and finish it by hand.**

CutVoke is a real multi-track editor, not a one-shot MP4 generator. The desktop UI, the MCP server, the HTTP API, and the CLI all read and write the same persistent project. The agent can import media, cut, caption, review rendered frames, and export; you can take over the same project at any time.

- **License:** [MIT](https://github.com/frankShan001/CutVoke/blob/main/LICENSE)
- **Platforms:** Windows x64, macOS Apple Silicon, macOS Intel, Linux x64
- **Current download:** [v0.3.5 prerelease](https://github.com/frankShan001/CutVoke/releases/tag/v0.3.5) (8 November 2026)
- **Repository:** [github.com/frankShan001/CutVoke](https://github.com/frankShan001/CutVoke)

This is still an early prerelease. The Windows package is unsigned (SmartScreen may warn). macOS builds have only an ad-hoc signature — no Developer ID and no notarization — so Gatekeeper may ask you to [Open Anyway](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac) after you verify the [SHA256SUMS](https://github.com/frankShan001/CutVoke/releases/download/v0.3.5/SHA256SUMS). The project format may still change; keep originals and backups.

## Wiki pages

- [Quick Start with Claude](https://github.com/frankShan001/CutVoke/wiki/Quick%E2%80%90Start%E2%80%90with%E2%80%90Claude) — install the desktop app, connect Claude Desktop or Claude Code over MCP, and make a first edit
- [How Agents Edit the Timeline](https://github.com/frankShan001/CutVoke/wiki/How%E2%80%90Agents%E2%80%90Edit%E2%80%90the%E2%80%90Timeline) — MCP tools, edit leases, preview frames, and export jobs
- [CutVoke vs Instagram Edits MCP](https://github.com/frankShan001/CutVoke/wiki/CutVoke%E2%80%90vs%E2%80%90Instagram%E2%80%90Edits%E2%80%90MCP) — an honest comparison
- [FAQ](FAQ) — answers to questions people have already asked, with issue links for planned work
- [中文介绍](中文介绍) — a short Chinese overview you can reuse or link to

## How it works

```
Human in the CutVoke editor          AI agent (Claude, Codex, Cursor, …)
        │                                         │
        │  drag, trim, restyle                    │  MCP tools / CLI / HTTP
        └──────────────────┬──────────────────────┘
                           ▼
              Shared editable timeline (tracks, clips,
              captions, effects, keyframes, revisions)
                           ▼
              Local FFmpeg render → MP4/WebM + project file
```

CutVoke does **not** ship a built-in LLM or a video-generation model. You bring your own agent. Footage stays on the machine; optional speech and person-cutout models are separate downloads and are not required for basic import, edit, preview, or export.

## Start here

1. Download the archive for your OS from [v0.3.5](https://github.com/frankShan001/CutVoke/releases/tag/v0.3.5). Packaged builds bundle the editor, the engine, and FFmpeg — no system Python, Node.js, or FFmpeg install is needed for basic editing.
2. Launch the app once, then follow [Quick Start with Claude](https://github.com/frankShan001/CutVoke/wiki/Quick%E2%80%90Start%E2%80%90with%E2%80%90Claude).
3. Ask the agent to work on a local folder of clips, review a few rendered frames, and leave you an editable timeline.

Example prompt:

> Cut the silences, add captions, make a 9:16 version, and show me a few frames before you export.

## See it

<p align="center">
  <img src="https://raw.githubusercontent.com/frankShan001/CutVoke/main/examples/showcases/chase-the-light/previews/motorcycle-case_en.gif" alt="Raw AI-generated shots, then the finished CutVoke edit" width="92%" />
</p>

- Overview videos: [YouTube](https://www.youtube.com/watch?v=2--4_XO15RI) · [Bilibili](https://www.bilibili.com/video/BV18VHA62EZ1/)
- Showcases with raw footage and editable `.cutvokepack` projects: [Chase the Light](https://github.com/frankShan001/CutVoke/tree/main/examples/showcases/chase-the-light) · [Coastal Joy](https://github.com/frankShan001/CutVoke/tree/main/examples/showcases/travel-vlog)
- Full README and user docs: [CutVoke repository](https://github.com/frankShan001/CutVoke)

---

*This wiki describes CutVoke v0.3.5 on `main` at `e45af6d` (10 November 2026, America/New_York). Planned items are marked as planned and linked to issues; they are not in this release.*