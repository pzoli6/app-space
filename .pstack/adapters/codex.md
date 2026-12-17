# pstack in Codex

ai-stack adaptation, modeled on upstream [`pstack/docs/harness/claude-code.md`](../../pstack/docs/harness/claude-code.md). Upstream ships no Codex adapter. These mappings have not yet been exercised in live Codex runs; correct a row when Codex behaves differently.

pstack skills use Cursor names. Read this file once per session, then map each Cursor name in a skill with the tables below. `<pstack>` means the folder that holds `skills/` and `docs/`. If a Cursor name has no row and no equivalent in your tool list, drop that part of the step and say so in one line. Never call a tool your session does not list, and never pass a field its schema rejects.

## Tools

| Cursor | Codex |
| --- | --- |
| `Task` | The subagent tool your session lists, if it lists one. Otherwise do the work yourself, in sequence. Label your own review as self-review: a step that requires an independent reviewer stays unmet, and you say so. |
| `AskQuestion` | Ask in plain text and end your turn. In a non-interactive `codex exec` run, apply the step's default and report it. |
| Open a todolist | `update_plan` if your session lists it. Otherwise keep the list in your reply and update it at each phase. |
| Run another pstack skill (`/name` or "the **name** skill") | Read `<pstack>/skills/<name>/SKILL.md` and follow it. pstack skills are not Codex skills, so `$name` does not reach them. When you tell the user to run one, tell them to ask `$potato` for it. |
| `Grep`, `Glob`, `Read` | The shell: `rg`, `rg --files`, and the OS's file reader (`cat` on Linux and macOS, `Get-Content` in PowerShell). |
| File edits | `apply_patch` if your session lists it, else the session's editing tool. |

## Subagent fields

These apply only when your session has a subagent tool.

| Cursor | Codex |
| --- | --- |
| `subagent_type: generalPurpose`, `poteto-agent`, `comment-sicko` | A general worker. For `poteto-agent` and `comment-sicko`, the brief tells it to read `<pstack>/agents/<name>.md` first. |
| `readonly: true` | The brief says "do not edit files". Check `git status` afterward. |
| `environment: "cloud"` | A separate git worktree: `git worktree add <path> <branch>`. Name the branch or commit the worker checks out. |
| `environment: "local"`, `run_in_background` | Omit. |
| `resume` | Spawn a new worker and paste the earlier result into its brief. |
| `file_attachments` | List the paths in the brief. |

## Models

Codex runs every turn on the session's model. Omit each pstack model slug (`claude-*`, `grok-*`, `gpt-*`, `auto`, `inherit-parent`), run that role on the session model, and say once which roles fell back. A multi-model panel run on one model is a set of self-reviews, not independent reviewers; say so when a skill relies on model diversity.

`setup-pstack` writes a Cursor or Claude Code rule that Codex does not read. Skip it with the line in Cursor-only features.

## Paths

| Cursor | Codex |
| --- | --- |
| `.cursor/skills/`, `~/.cursor/skills/` | `.agents/skills/`, `~/.agents/skills/` |
| `.cursor/rules/*.mdc`, always-applied rules | `AGENTS.md`. Codex never reads `.mdc` files. |
| `https://github.com/cursor/plugins/blob/main/pstack/<path>` | `<pstack>/<path>` when that file exists. Read the local copy. Give the user the URL when they need a link. |
| Transcripts in `~/.cursor/projects/<slug>/agent-transcripts/` | Codex keeps session logs under `~/.codex/sessions/` (or `$CODEX_HOME/sessions/`). Read them only when the user asks for recall, and only sessions whose working directory is this project. |

## Sandbox and approvals

Codex's sandbox and approval mode decide which commands, writes, and network calls run. When a step is blocked by them, say which step and what it needs. Do not work around the sandbox.

## Cursor-only features

Codex has no Cursor Automations, Bugbot, Cursor cloud agents, `/goal`, `/loop`, or Cursor's built-in PR tool. When a step needs one, put one line in your reply, `Skipped in Codex: <step>. <reason>.`, then go on to the next step. When a later step needs what the skipped step made, leave a placeholder and name it in that line. Bugbot comments on a GitHub PR are ordinary review threads: triage them with the forge command the step gives. A step that uses a PR tool uses that forge command, such as `gh pr create`, and needs no skip line.
