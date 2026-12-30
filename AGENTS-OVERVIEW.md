# AGENTS-OVERVIEW

Status: draft for review. Not signed off.

## 1. Agents

| agent | job | read-only or write | write scope | call in Claude Code | call in Cursor |
|---|---|---|---|---|---|
| shopware-analyst | Turns a requirement into a brief: standard Shopware found, gap, assumptions, open questions | Read-only | None | `claude --agent shopware-analyst` run from `AI Session/`, or `@agent-shopware-analyst` in a session there (documented, not tested here) | UNVERIFIED (Cursor not installed here) |
| shopware-planner | Writes the implementation plan from the brief; stops if the brief has open questions | Read-only | None | Same as above, with `shopware-planner` | UNVERIFIED |
| shopware-developer | Implements an approved plan, nothing more; refuses without a human approval | Write | `{CUSTOM_ADDONS_PATH}` only | Same as above, with `shopware-developer` | UNVERIFIED |
| shopware-tester | Writes and runs tests inside `tests/` folders, against `{TEST_DB}` only | Write | `tests/` folders inside `{CUSTOM_ADDONS_PATH}`; `{TEST_DB}` | Same as above, with `shopware-tester` | UNVERIFIED |
| shopware-reviewer | Reviews a diff against rules 00–09 and gives a verdict; never fixes | Read-only | None | Same as above, with `shopware-reviewer` | UNVERIFIED |

Placeholders `{CUSTOM_ADDONS_PATH}`, `{COMMUNITY_PATH}`, `{ENTERPRISE_PATH}` and `{TEST_DB}` have no values yet. Until they do, the agents stop and write UNCERTAIN where they need one.

## 2. Workflow

1. A person gives a requirement. **shopware-analyst** runs Understand and Check standard, and writes the brief.
2. **shopware-planner** writes the plan from the brief. If the brief has open questions, the planner stops and asks.
3. **HUMAN GATE 1:** a person approves the plan in writing, or asks for changes. No work starts without this.
4. **HUMAN GATE 2:** a person confirms the approved plan is still current, if the analysis has changed since approval.
5. **shopware-developer** implements the plan, changing only the files it lists, inside `{CUSTOM_ADDONS_PATH}`.
6. **shopware-tester** runs Verify: writes tests and runs them against `{TEST_DB}`.
7. **HUMAN GATE 4:** a person approves any install or database step before it runs.
8. **shopware-reviewer** runs Report: reviews the diff and writes the final report with a verdict.
9. **HUMAN GATE 3:** a person decides whether to commit or push, and accepts the report. No agent commits or pushes.

## 3. Where the files live

- `AI Session/.claude/agents/`: the five `shopware-*` agent files. Claude Code reads this folder when started from `AI Session/`.
- `AI Session/claude-setup/.claude/agents/`: the earlier template agents (`investigator.md`, `reviewer.md`) and the design document `AGENTS-DESIGN.md`. `AGENTS-DESIGN.md` has no frontmatter, so Claude Code should skip it (from the docs, not tested here).
- `ext-dev-template/.claude/agents/`: two other agents, `investigator.md` and `reviewer.md`, that this repo already had.
- `.cursor/agents/`: **stays empty, and currently does not exist** in `ext-dev-template`, `AI Session`, `AI Session/claude-setup` or home. Keep it that way. The stated reason is that a file there with the same name would override ours in Cursor. That is unverified: Cursor is not installed here, so it has not been tested.

## 4. Adding or changing an agent

1. Edit the agent file in `AI Session/.claude/agents/`. Keep the frontmatter to name, description, tools, readonly and model. Keep the body to 30–80 lines with the sections Role, Inputs, Steps, Output format and Never.
2. Run **Step 07 and Step 08**. **UNKNOWN:** no document in this repo defines these steps. Until one does, use the structure check in `AGENTS-VALIDATION-REPORT.md` (Part 1) and the test method in `AGENTS-TEST-REPORT.md`.
3. Get written approval from a person before the change is used or committed.

## 5. Owner

**Divyesh.** A person must be named before this overview is signed off.
