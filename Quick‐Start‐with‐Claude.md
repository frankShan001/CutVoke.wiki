# Quick Start with Claude

Connect Claude Desktop or Claude Code to a local CutVoke editor over MCP, then let the agent make a first cut you can finish by hand. These steps follow the [v0.3.5 install guide](https://github.com/frankShan001/CutVoke/blob/main/docs/user/installation.md), the [integrations README](https://github.com/frankShan001/CutVoke/blob/main/docs/integrations/README.md), and the [Claude Code guide](https://github.com/frankShan001/CutVoke/blob/main/docs/integrations/claude-code.md).

## 1. Download and launch CutVoke

Download the archive that matches your machine from **[CutVoke v0.3.5](https://github.com/frankShan001/CutVoke/releases/tag/v0.3.5)** and verify it against that release's [SHA256SUMS](https://github.com/frankShan001/CutVoke/releases/download/v0.3.5/SHA256SUMS). Then:

| Platform | What to download | How to start |
| :--- | :--- | :--- |
| **Windows x64** | `CutVoke-0.3.5-windows-x64-portable.zip` | Extract the whole ZIP to a writable folder and double-click `CutVoke.exe`. No installer or admin rights. The package is unsigned, so SmartScreen may warn. |
| **macOS Apple Silicon** | `CutVoke-0.3.5-macos-arm64.zip` | Extract, move `CutVoke.app` to `/Applications` or `~/Applications`, then open it. Declared minimum is macOS 13. |
| **macOS Intel** | `CutVoke-0.3.5-macos-x64.zip` | Same as above, with the Intel build. |
| **Linux x64** | `CutVoke-0.3.5-linux-x64.tar.gz` | `tar -xzf CutVoke-0.3.5-linux-x64.tar.gz`, `cd CutVoke-0.3.5-linux-x64`, then `./cutvoke`. Baseline is Ubuntu 22.04 / glibc 2.35+ with desktop libraries. Do not launch with `--no-sandbox`. |

macOS packages have an **ad-hoc integrity signature only** — no Apple Developer ID and no notarization. After you confirm the source and the SHA256, if Gatekeeper blocks the first launch, use Apple's app-specific **System Settings → Privacy & Security → Open Anyway**. Stop if you cannot establish trust. Keep system security protections enabled.

Packaged builds include the editor, a frozen backend, and FFmpeg/ffprobe. Basic local import, editing, preview, and MP4 export do not need an AI account, and they do not need a system Python, Node.js, or FFmpeg install. Optional speech/person models and external AI clients are configured separately.

Launch the app **once** so it can write the MCP config and your data folder.

## 2. Open the generated MCP config

The desktop app writes `profile/mcp-config.json` in the CutVoke data folder. It already contains the bundled engine command, so no system Python is required.

| Platform | Data folder |
| :--- | :--- |
| Windows (portable) | `CutVoke Data` next to `CutVoke.exe` |
| macOS | `~/Library/Application Support/CutVoke/` |
| Linux | `${XDG_DATA_HOME:-~/.local/share}/CutVoke/` |

Copy the `cutvoke` entry — `command`, `args`, and `env` — from **your** file. Values are absolute paths on your machine. The sketch below only shows the shape:

```json
{
  "mcpServers": {
    "cutvoke": {
      "command": "/path/to/CutVoke/resources/engine/cutvoke-engine",
      "args": ["mcp", "--data", "/path/to/CutVoke Data/data/projects.sqlite"],
      "env": {
        "CUTVOKE_HOME": "...",
        "CUTVOKE_FONT_CACHE": "...",
        "CUTVOKE_GPU_ACCELERATION": "1"
      }
    }
  }
}
```

On Windows the bundled command is `cutvoke-engine.exe`. `CUTVOKE_GPU_ACCELERATION` is `"1"` unless you turned GPU acceleration off in the app, which writes `"0"`. If you move the app, launch it once more so this file refreshes, then update the client entry.

`--data` must point at the same `projects.sqlite` the desktop app uses, or the agent will not see the projects you have open in the editor.

## 3. Add it to Claude Code

The Claude Code guide recommends `claude mcp add-json`. Replace the placeholders with the values from your `mcp-config.json`:

```bash
claude mcp add-json cutvoke --scope user '{
  "type": "stdio",
  "command": "/absolute/path/to/cutvoke-engine",
  "args": ["mcp", "--data", "/absolute/path/to/data/projects.sqlite"],
  "env": {
    "CUTVOKE_HOME": "/absolute/path/to/data-folder",
    "CUTVOKE_FONT_CACHE": "/absolute/path/to/data-folder/data/font-cache",
    "CUTVOKE_GPU_ACCELERATION": "1"
  }
}'
```

Or, with flags:

```bash
claude mcp add cutvoke --scope user \
  -e CUTVOKE_HOME="/absolute/path/to/data-folder" \
  -e CUTVOKE_FONT_CACHE="/absolute/path/to/data-folder/data/font-cache" \
  -e CUTVOKE_GPU_ACCELERATION=1 \
  -- "/absolute/path/to/cutvoke-engine" mcp --data "/absolute/path/to/data/projects.sqlite"
```

`--scope user` makes CutVoke available in every project. Omit it to add the server only to the current project. On Windows, the engine path ends in `cutvoke-engine.exe`; in PowerShell, keep the paths in quotes.

Check with `claude mcp list`, then start a new Claude Code session (or run `/mcp`) so it loads the CutVoke tools.

## 4. Or paste the same entry into Claude Desktop

For Claude Desktop and other MCP clients, paste the `mcpServers` block from `profile/mcp-config.json` into the client's MCP config (the README names `claude_desktop_config.json` as the Claude Desktop file). Use the client's own documentation for where that file lives. Restart the client after saving.

Cursor and Codex have their own short guides: [Cursor](https://github.com/frankShan001/CutVoke/blob/main/docs/integrations/cursor.md) · [Codex](https://github.com/frankShan001/CutVoke/blob/main/docs/integrations/codex.md).

## 5. Optional: add the cutvoke-editor skill

Copy the whole [`skills/cutvoke-editor/`](https://github.com/frankShan001/CutVoke/tree/main/skills/cutvoke-editor) folder to `~/.claude/skills/cutvoke-editor/` so Claude Code can load CutVoke's editing workflow on demand. Without it, Claude can still read the same guides through the `editor_help` tool. See the [Agent Skill Guide](https://github.com/frankShan001/CutVoke/blob/main/docs/user/agent-skill.md).

## 6. Try a first edit

Keep the CutVoke editor open on the same project so you can watch the timeline change. Then ask, for example:

- *"Create a CutVoke project from the clips in ~/Videos/trip, cut the silences, and add captions."*
- *"Make a 9:16 version of this project for Shorts and show me a few frames before you export."*
- *"Find the sentence where I say 'pricing' in the transcript, remove it, and export a new MP4 next to the original."*

Automatic captions use an optional local speech model that downloads on first use ([Local ASR](https://github.com/frankShan001/CutVoke/blob/main/docs/user/LOCAL_ASR.md)). That model is not part of the basic install.

For what the agent is doing under the hood — leases, frame review, export jobs — see [How Agents Edit the Timeline](https://github.com/frankShan001/CutVoke/wiki/How%E2%80%90Agents%E2%80%90Edit%E2%80%90the%E2%80%90Timeline).

## Troubleshooting

- **Tools don't appear:** restart the Claude session after adding the server, and confirm the `command` path exists.
- **The agent can't see projects from the editor:** `--data` must be the same `projects.sqlite` the desktop app uses. Copy it from `mcp-config.json` rather than typing it.
- **You moved the app:** launch CutVoke once to regenerate `mcp-config.json`, then update the Claude entry.
- **macOS will not open the app:** verify the SHA256, then use Open Anyway for this app only, as described above. Do not turn off Gatekeeper globally.
- **Linux sandbox errors:** the package expects a normal desktop user and a working Chromium sandbox. Do not work around this with `--no-sandbox`.

More detail: [Installation and troubleshooting](https://github.com/frankShan001/CutVoke/blob/main/docs/user/installation.md) · [External agent editing](https://github.com/frankShan001/CutVoke/blob/main/docs/user/external-agent-editing.md). Developers who prefer a source checkout (Python 3.10+, Node.js 20+, FFmpeg on PATH) can follow Option 3 in the [README](https://github.com/frankShan001/CutVoke#option-3-run-from-source-for-developers--power-users).

---

*Verified against CutVoke v0.3.5 / `main` at `e45af6d`.*