# AGENT-FORMAT-CHECK

Checked: 2026-12-29, on this machine.

## Installed versions

| Tool | Version | How checked |
|---|---|---|
| Claude Code | 2.1.152 (Claude Code) | `claude --version` |
| Cursor | Not installed (not verified) | `cursor` not on PATH; no `~/.cursor` or `~/.config/Cursor`; `dpkg`, `snap`, and `flatpak` list nothing. A full-disk search timed out, so a Cursor install elsewhere is not fully excluded. |

## Format comparison

| item | Claude Code | Cursor | VERIFIED or UNVERIFIED | how you checked |
|---|---|---|---|---|
| Folder each tool reads for project subagents | `.claude/agents/` in the project | Not confirmed | Claude Code: VERIFIED. Cursor: UNVERIFIED | Claude: docs at code.claude.com/docs/en/sub-agents, fetched by a subagent (HTTP 200 after a 301 from docs.claude.com). Cursor: cursor.com/docs/subagents returns 308 to docs.grok.com, which I did not follow. Cursor not installed here. |
| Whether Cursor reads `.claude/agents/`, and which folder wins on a name clash | Claude's own rule: project beats user (`~/.claude/agents/`). Same-name clash: higher-priority location wins. | Not confirmed | Claude Code: VERIFIED. Cursor: UNVERIFIED | Same docs page, quoted by the subagent. Cursor: no usable source. |
| Frontmatter fields each tool supports | 19 fields: name, description, tools, disallowedTools, model, permissionMode, maxTurns, autoCompactWindow, skills, mcpServers, hooks, memory, background, omitClaudeMd, effort, isolation, color, initialPrompt, experimental. `readonly` is not listed. | Not confirmed | Claude Code: VERIFIED. Cursor: UNVERIFIED | Same docs page. |
| What each tool does with a field it does not know | Ignored, no error (per docs). Files missing `name` or `description`, or with bad YAML, are skipped. | Not confirmed | Claude Code: VERIFIED. Cursor: UNVERIFIED | Same docs page. Not tested on the local binary. |
| How to call a subagent explicitly | Natural language ("Use the X agent to ..."); @-mention (`@agent-<name>`); whole session with `claude --agent <name>` or `"agent"` in settings | Not confirmed | Claude Code: VERIFIED. Cursor: UNVERIFIED | Same docs page. The `--agent` flag also appears in local `claude --help`. |
| Whether a subagent can start another subagent | Yes, by default up to three layers below the main conversation (summary only). `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=1` disables it. Removing `Agent` from `tools` or adding it to `disallowedTools` stops a subagent spawning. | Not confirmed | Claude Code: PARTIAL (nesting allowed is VERIFIED; the depth limit of three is UNVERIFIED, from a summary only). Cursor: UNVERIFIED | Same docs page; the exact nesting section was not in the readable text. |

## What this means for our files

- The five files in `AI Session/claude-setup/.claude/agents/` (plugin-analyst, security-auditor, compat-checker, dal-performance-reviewer, test-planner) use `readonly: true`. Claude Code's documented field list does not include it. Per the docs it is ignored, so read-only is enforced only by the `tools:` line (Read, Grep, Glob). The `readonly` key should be removed or left as a note.
- `AGENTS-DESIGN.md` in the same folder has no `name` or `description`. Per the docs, Claude Code skips such files, so it should not load as an agent. This was verified from docs, not by running it.
- Nothing here was tested by running the local binary. Every Claude Code row comes from the docs page.

## Open items

- Cursor: all rows UNVERIFIED. Needs Cursor installed here, or a fetchable Cursor docs page. docs.grok.com is a different host and has not been confirmed as Cursor's docs.
- Claude Code nesting depth: confirm the three-layer limit against the full docs page or by testing.
