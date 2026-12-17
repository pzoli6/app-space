# pstack in Hermes Agent

ai-stack adaptation for [Hermes Agent](https://hermes-agent.nousresearch.com/docs/) by Nous Research, modeled on upstream [`pstack/docs/harness/claude-code.md`](../../pstack/docs/harness/claude-code.md). Upstream ships no Hermes adapter. Tool names come from the Hermes documentation; these mappings have not yet been exercised in live Hermes runs. Correct a row when Hermes behaves differently.

pstack skills use Cursor names. Read this file once per session, then map each Cursor name in a skill with the tables below. `<pstack>` means the folder that holds `skills/` and `docs/`. If a Cursor name has no row and no equivalent in your tool list, drop that part of the step and say so in one line. Never call a tool your session does not list.

## Tools

| Cursor | Hermes |
| --- | --- |
| `Task` | `delegate_task`. Put the work in `goal` and everything the child needs in `context`: absolute paths, the branch, the acceptance check. A child knows nothing else about this conversation. For parallel workers, pass a `tasks` array. Children cannot ask the user questions, and leaf children cannot delegate further. |
| `AskQuestion` | `clarify` if your session lists it, else ask in plain text and end your turn. |
| Open a todolist | Your session's todo tool if it lists one. Otherwise keep the list in your reply and update it at each phase. |
| Run another pstack skill (`/name` or "the **name** skill") | `read_file` on `<pstack>/skills/<name>/SKILL.md`, then follow it. pstack skills are not Hermes skills, so `skill_view` and `/name` do not reach them. When you tell the user to run one, tell them to ask `/potato` for it. |
| `Grep`, `Glob` | `search_files`, or `terminal` with `rg`. |
| Shell commands | `terminal`. |
| File edits | `patch` or `write_file`, whichever your session lists. |

## Subagent fields

| Cursor | Hermes |
| --- | --- |
| `subagent_type: generalPurpose`, `poteto-agent`, `comment-sicko` | `delegate_task`. For `poteto-agent` and `comment-sicko`, the `context` tells the child to read `<pstack>/agents/<name>.md` first. |
| `readonly: true` | The `goal` says "do not edit files". Check `git status` afterward. |
| `environment: "cloud"` | A separate git worktree made with `terminal`: `git worktree add <path> <branch>`. Name the path and branch in the child's `context`. |
| `environment: "local"` | Omit. |
| `run_in_background: true` | `background=true` when the parent has other work to do meanwhile; otherwise omit. |
| `resume` | A new `delegate_task` with the earlier result pasted into `context`. |
| `file_attachments` | List the paths in `context`. |

## Models

`delegate_task` takes no per-call model. Children run on `delegation.model` and `delegation.provider` from `~/.hermes/config.yaml`, or on the parent's model when those are unset. Omit each pstack model slug, and say once which roles ran on which model. A multi-model panel run on one model is a set of self-reviews, not independent reviewers; say so when a skill relies on model diversity.

`setup-pstack` writes a Cursor or Claude Code rule that Hermes does not read. Skip it with the line in Cursor-only features. To route delegates to another model, the user edits `delegation.model` in the Hermes config.

## Paths

| Cursor | Hermes |
| --- | --- |
| `.cursor/skills/`, `~/.cursor/skills/` | `.hermes/skills/` or `.agents/skills/` in the project, `~/.hermes/skills/` for the user |
| `.cursor/rules/*.mdc`, always-applied rules | The project context file Hermes loads, such as `AGENTS.md`. Hermes never reads `.mdc` files. |
| `https://github.com/cursor/plugins/blob/main/pstack/<path>` | `<pstack>/<path>` when that file exists. Read the local copy. Give the user the URL when they need a link. |
| Transcripts in `~/.cursor/projects/<slug>/agent-transcripts/` | A session-history tool, only if your session lists one. Otherwise ask the user for the context. |

## Memory and skills

pstack steps that create or edit skills (`reflect`, `automate-me`, `correct`, authoring playbooks) write files in the repository the user named. Do not write them with `skill_manage` or save them to Hermes memory unless the user asks for that.

## Cursor-only features

Hermes has no Cursor Automations, Bugbot, Cursor cloud agents, `/goal`, `/loop`, or Cursor's built-in PR tool. When a step needs one, put one line in your reply, `Skipped in Hermes: <step>. <reason>.`, then go on to the next step. When a later step needs what the skipped step made, leave a placeholder and name it in that line. Bugbot comments on a GitHub PR are ordinary review threads: triage them with the forge command the step gives. A step that uses a PR tool uses that forge command, such as `gh pr create`, and needs no skip line. Hermes scheduling (`cronjob`) is not a substitute for `/loop` unless the user sets it up.
