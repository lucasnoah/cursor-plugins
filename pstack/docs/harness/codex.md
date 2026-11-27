# pstack in Codex

Read this adapter once per session before following a pstack skill. Use it
where a skill or the upstream guide names a Cursor tool, model, command, or
path. `<pstack>` is the installed plugin root containing `skills/`, `docs/`,
and `README.md`. The marketplace source has the same layout.

## Tools and paths

| Cursor | Codex |
| --- | --- |
| `/name`, or “run the name skill” | Select the pstack skill in `/skills` or type `$pstack:name` (for example, `$pstack:poteto-help`). When one skill calls another, read `<pstack>/skills/<name>/SKILL.md` and follow it with this adapter. |
| `Task`, `subagent_type` | Use the session’s supported agent tool and the model rules below. Map `generalPurpose` to the Codex `default` agent. Use the named custom agent for `poteto-agent` or `comment-sicko`. |
| `readonly: true` | For a generic worker use `explorer` when available. State the scope and the read-only constraint in every such brief. Native subagents inherit the parent’s permissions. |
| `environment: "local"`, `run_in_background`, `resume`, `file_attachments` | Use the host’s local spawn and wait controls. Use its supported follow-up or resume mechanism for the same task. Give file paths and the intended base in the brief. |
| `environment: "cloud"`, `cloud_base_branch` | Use supported local worktree isolation when the workflow needs separate checkouts. Name the required base and account for uncommitted changes if the skill needs them. Skip operations that require a Cursor cloud agent. |
| `AskQuestion` | Use the supported user-input tool when available. Otherwise ask in chat if input is needed. |
| Todo list, `Grep`, `Glob` | Use the available plan tool or keep the list in the conversation. Use `rg` and `rg --files` for search. |
| `.cursor/skills/`, `~/.cursor/skills/` | Use `.agents/skills/` and `~/.agents/skills/` for user-authored skills. Edit a separate copy when a workflow calls for customizing an installed skill. |
| Cursor transcripts | Use this thread’s history or Codex’s authorized session history, scoped to the workspace the user asked about. |
| Upstream pstack README, guide, and skill links | Read `<pstack>/README.md`, `<pstack>/docs/guide/`, and `<pstack>/skills/` locally. For omitted upstream files, use the matching source at commit `e58dd043600587dbaf58ba315e7f2b38373eeb43`. |

## Models and service tier

Every pstack delegate uses `gpt-6.2-sol` with `priority` service tier and
`high` or `xhigh` reasoning. Apply this table to all Cursor slugs, including
Fable, Opus, Gemini, and their `-fast` variants. Resolve `auto` and
`inherit-parent` to the same explicit mapping. Never send a Cursor slug to
a Codex tool or route to Fable.

| pstack role | Reasoning effort |
| --- | --- |
| Feature, refactoring, bug-fix, perf-issue, hillclimb, judgment and prose | `xhigh` |
| Arena runners, arena cross-judge pool, swarm workers, interrogate reviewers | `high` per seat |
| `poteto-agent` custom role | `xhigh` |
| `comment-sicko` and other pstack delegates | `high` |

- In the Codex CLI, start with `codex -p pstack-priority` or
  `codex exec -p pstack-priority`. The profile sets Sol, high reasoning,
  and `service_tier = "fast"`, the Codex setting for API tier `priority`.
  Native subagents inherit the root tier. In the desktop app, select Sol
  and Fast before spawning. In a session whose tier is Standard, Ultrafast,
  or unknown, switch the root to Fast before using native delegation.
  Use explicit model and effort where the spawn tool supports them. The
  two user-wide custom agent TOMLs pin their model and effort.
- In T3 Code where delegation requires explicit settings or worktree
  isolation, use its authorized `delegate_task` flow. Check
  `orchestrator_capabilities` and set the Codex provider, model
  `gpt-6.2-sol`, effort `high` or `xhigh`, and service tier `priority`
  explicitly in the target. For a named custom role, include its
  `developer_instructions` from `~/.codex/agents/<role>.toml` in the
  brief if the tool does not load that role. Include this adapter’s path.
- If the host cannot select the required model, effort, and tier, skip the
  delegate step and say why. Keep distinct briefs or seats for independent
  reviews, and report that all ran on Sol. In Arena, skip the
  different-vendor cross-judge if the parent also uses an OpenAI model.
- `~/.cursor/rules/pstack-models.mdc` maps to this fixed table.
  `$pstack:setup-pstack` explains the active mapping and the Fast profile. Skip
  its Cursor model discovery and rule-writing steps. It can still offer
  the optional verification skills. No Cursor model-rule file is needed.

## Cursor-only features

Skip Cursor Automations, routine state updates and wakeups, Cursor webhook and
secret-request steps, Bugbot configuration or runs, Cursor cloud agents, and
benny automations. Report a skipped step in one line and continue with the
applicable steps. Existing GitHub review threads can be read with the available
forge tools. Treat Cursor Custom Modes and `/loop` as unavailable unless the
user explicitly requests a supported Codex equivalent. Installed skills and
guides retain their upstream wording.
