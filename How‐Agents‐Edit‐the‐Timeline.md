# How Agents Edit the Timeline

CutVoke's MCP server is local stdio. The agent and the human editor share one project library, one revision counter, and one undo history. This page is a short map of that contract. The full guides are [external-agent-editing.md](https://github.com/frankShan001/CutVoke/blob/main/docs/user/external-agent-editing.md) and [LOCAL_DELIVERY_MCP.md](https://github.com/frankShan001/CutVoke/blob/main/docs/user/LOCAL_DELIVERY_MCP.md).

On first connect, the server's MCP `instructions` tell the agent to call `editor_help({})`. That returns the working order, help topics, and review requirements — you do not have to install a skill for ordinary editing.

## Recommended working order

| Step | Tools | What to expect |
| :--- | :--- | :--- |
| Orient | `editor_help({})`, `runtime`, `project_list` | Confirm the data directory and find the project by name. |
| Summarize | `project_summary`, `project_lookup`, `project_query` | Use the summary first. Look up a caption or clip by text, time, or id. Read the full JSON only when you need it. |
| Import / inspect media | `media_import`, `media_list`, `media_inspect`, `preview_frames` | Import copies local files into the project library and returns an `assetId` for `clip.insert`. `preview_frames` returns real PNGs (at most 6 timestamps). |
| Discover commands | `commands_list`, `effects_list`, `resources_list`, `editor_help({topic:"command", command:"…"})` | Do not guess payload fields or preset ids. `commands_list({includeSchemas:false})` is the light catalog. |
| Take a lease | `edit_lock` | Acquire before a group of writes; renew on long jobs; release when finished or after failure. |
| Dry-run, then commit | `command_preview`, `command_apply` | Preview only when `previewSupported` is true. Commits carry `expectedRevision`, `editLeaseId`, and a stable `commandId`. Group related edits with `edit.batch` so they undo as one step. |
| Review pictures | `preview_frames` | Check cuts, transitions, and caption intervals. The PNGs include text and captions, and they are stamped with the render revision. |
| Export | `command_apply` with `export.enqueue`, then `export_job` | Long renders return a `jobId` immediately. Poll `export_job` (status or cancel) until it succeeds, then read `result.output_path`. A leftover synchronous `export` tool exists for short clips. |
| Hand off | `project_events`, `project_package` | Release the lease, then continue in the UI on the same project, or pack a `.cutvokepack` / `.cvkpkg` with the media. |

Versioning a different cut uses `project_clone` (the original is unchanged; the copy starts at revision 0). Before export, `project.preflight` is a read-only readiness check — it does not create a new revision.

## Edit leases and human takeover

`edit_lock` actions are `acquire`, `renew`, and `release`. The TTL is clamped to **5–300 seconds** (schema default 30; the repo's own demos often acquire a two-minute lease and then release it). Nothing auto-renews. The guide tells agents to renew before expiry and to drop the lease before a long export. If the agent crashes or stops renewing, the lease expires on its own.

While a lease is held, writes that do not present that `editLeaseId` are rejected with `EDIT_LOCKED`. The human can still **view** the project in the editor.

There is **not** yet a "Take over" button to break a live lease early. The worst case today is waiting for the TTL (at most a few minutes). A human break-lease control is planned in [#26](https://github.com/frankShan001/CutVoke/issues/26); draft [PR #27](https://github.com/frankShan001/CutVoke/pull/27) is the first slice of that work and is **not merged**. Track-scoped leases (agent on captions, human on music) are also still planned, not shipped.

## Preview frames (what the agent can actually see)

`preview_frames` returns current-state composited **PNGs only**, up to **6 timestamps** per call, with captions included. That is how the agent reviews pictures instead of trusting a JSON description.

Current limits, all still true on `main`:

- There is no first-class before/after pair for the same timestamp. An agent can call the tool twice, but `command_preview` is a **structural** dry-run (`changedEntities`, `timelineRange.before` / `after`) and does **not** render. A same-timestamp pair is planned in [#29](https://github.com/frankShan001/CutVoke/issues/29).
- A clean still can hide a click or a dropped syllable. `preview_frames` does not return sound. Human transcript audition lives in the editor UI (v0.3.5). `audio.analyze` is a whole-file loudness/BPM read, not a cut-local listen. Agent-facing audio around a cut is planned in [#30](https://github.com/frankShan001/CutVoke/issues/30).
- For audio-only media, `preview_frames` errors and tells the caller to use `media_inspect`.

Related: `transition_preview` can render a few stills of a transition (optionally beside a plain dissolve) without changing the project. Continuous playback uses `preview_prepare` + `preview_job`; those produce a local playable file, and the human editor composites some subtitle overlays on top.

## Export jobs

Long projects should use `export.enqueue` (via `command_apply`) plus `export_job`. Enqueue returns a `jobId` immediately. `export_job` is a non-blocking poll with a `progress` object (`phase`, fraction, processed time) and a cancel action. The built-in guide currently tells agents to poll about once a second with a bounded timeout.

A stable `commandId` makes enqueue **idempotent** at the command/receipt level: retrying the same command does not start a second export of a different snapshot. The job is bound to the project snapshot at submit time; later edits do not change an already queued export.

What is **not** implemented yet:

- No `pollAfterSeconds` (or equivalent) wait hint — planned in [#31](https://github.com/frankShan001/CutVoke/issues/31).
- A timeout and retry does not resume a partial render, and unchanged segments are not cached between cuts — planned in [#32](https://github.com/frankShan001/CutVoke/issues/32).

## Finding a caption without loading the whole project

`project_lookup` can filter by text (`textContains`), time, or `entityId`, and every hit includes a stable `id`. `caption.patch` / `caption.update` / `caption.remove` are ID-only — they never match on text.

If the same line appears more than once (for example, a repeated "Click Save"), `textContains` returns a list (default `limit` 10, plus `hasMore`) **with no uniqueness warning**, so an agent can still pick the wrong id. `expectedRevision` does not catch a correct plan aimed at the wrong object. Disambiguation is planned in [#28](https://github.com/frankShan001/CutVoke/issues/28). Until then, check for multiple hits and narrow by time, or confirm the id in the editor, before patching.

## Conflicts and retries

- Lost responses: retry the **same** `commandId`; do not mint a new id for the same edit.
- `REVISION_CONFLICT`: reread the target and the current revision; do not overwrite someone else's work.
- `IDEMPOTENCY_MISMATCH`: that id was already used for different content — use a new id for a new edit.
- `AUTO_UPDATE_PENDING`: wait for the supervised stdio engine to switch, then retry with the same `commandId`.
- `ENGINE_CONNECTION_LOST`: the result is unknown — read the project revision before deciding whether to retry.
- Successful edits are the only thing that advance revision. Exports and queries do not take an edit revision and do not go on the undo stack.

## Other useful tools

The MCP surface also includes `create_project`, `capabilities`, `preview_cache_status`, `creative_workflow` (recipe discovery and plan/review/repair schemas — it does not judge artistic quality), `generated_media` / `generated_render` (import or request a verified code-video, without executing source), and content-free `effect_module_*` tools for reusable settings-only recipes. Optional local person-matting tools (`local_model_status`, `local_matting_start` / `_job` / `_apply`) require a real local model and a host that can inspect returned images; if that support is unknown, use the manual UI instead. See `editor_help({topic:"local-models"})`.

Clients that support MCP resources can read the same guides at `cutvoke://guide/overview`, `cutvoke://guide/time`, `cutvoke://guide/editing`, `cutvoke://guide/errors`, and `cutvoke://commands`.

## Skill (optional)

[`skills/cutvoke-editor/`](https://github.com/frankShan001/CutVoke/tree/main/skills/cutvoke-editor) teaches an agent to plan, rough-cut, caption, review frames, and export, with genre guides for music video, documentary/travel, narrative, explainer/interview, and product showcase. MCP-only clients can load the same documents through `editor_help({topic:"creative"})`. The skill does not install a model and does not guarantee a beautiful result.

A reproducible 12-second integration demo, from a source checkout with Python 3.10+ and FFmpeg:

```bash
python skills/cutvoke-editor/scripts/demo.py --output .artifacts/agent-demo
cutvoke serve --data .artifacts/agent-demo/data
```

The script uses its own original test media and an isolated library. It does not read your personal project database.

---

*Verified against CutVoke v0.3.5 / `main` at `e45af6d`. Items marked planned are not in this release.*