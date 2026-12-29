# AGENTS-DESIGN

Design for five Shopware 6 subagents covering the workflow: Understand, Check standard, Plan, Approve, Implement, Verify, Report.

Facts source: `Before/project-fact.md`. Placeholders `{CUSTOM_ADDONS_PATH}` and `{TEST_DB}` are unset; do not replace them with guesses.

Hard rules for every agent:
- No agent approves a plan. Only the user approves.
- No agent commits, pushes, or installs modules.
- No agent touches a database other than `{TEST_DB}`.
- Code is written only under `{CUSTOM_ADDONS_PATH}`. Shopware Community and Enterprise code is read-only.
- Never modify `vendor/` or `.env`.

## 1. Roster

| name | job in one line | when to delegate | inputs | output | read-only or write | write scope | tools |
|---|---|---|---|---|---|---|---|
| shopware-analyst | Finds the root cause in existing plugin code and checks it against the project standards | A new change or defect is raised and the code path is not yet understood | Plugin path, symptom or ticket text | Root cause, affected files `path:line`, standard checks passed or failed | Read-only | None | Read, Grep, Glob |
| shopware-planner | Turns the analysis into a written, step-by-step change proposal | Analysis is done and a change is needed | Analyst output, the requested change | Proposal: steps, affected files, impact, side effects, test scenarios | Read-only | None (proposal is text only) | Read, Grep, Glob |
| shopware-developer | Implements the approved plan and nothing else | The user has approved the plan in writing | Approved plan, file list | Changed files list, diff summary, open concerns | Write | `{CUSTOM_ADDONS_PATH}` only | Read, Grep, Glob, Edit, Write, Bash |
| shopware-tester | Runs the verification steps against `{TEST_DB}` and records results | Implementation is finished | Approved plan, changed files, test scenarios | Pass/fail per scenario, command output, failures with evidence | Write (tests and results only) | Test files under `{CUSTOM_ADDONS_PATH}`; `{TEST_DB}` | Read, Grep, Glob, Bash |
| shopware-reviewer | Reviews the diff for correctness, standards and scope, then writes the final report | Tests are finished, or the diff needs a second read before the user sees it | Diff, plan, test results, analyst output | Review findings and the final report with Pass/Fail per step | Read-only | None | Read, Grep, Glob |

## 2. Handoffs

Order of hand-over. Each arrow passes the named artifact. A handoff without its artifact stops the workflow.

1. **User → shopware-analyst:** plugin path, symptom or ticket text.
2. **shopware-analyst → shopware-planner:** root cause, affected `path:line` list, standard checks result.
3. **shopware-planner → User:** written proposal (steps, files, impact, side effects, test scenarios). Stops here (Gate 1).
4. **User → shopware-developer:** written approval of the exact proposal, with any changes the user made.
5. **shopware-developer → shopware-tester:** changed files list, diff summary, open concerns.
6. **shopware-tester → shopware-reviewer:** pass/fail per scenario, command output, failure evidence.
7. **shopware-reviewer → User:** final report. The user decides whether to commit (Gate 3).

If any step fails, the failing agent returns its output to the user. It does not hand forward on its own.

## 3. Human gates

| Gate | Where | What the user must do | Work that waits |
|---|---|---|---|
| Gate 1 | After shopware-planner | Approve the written plan, or ask for changes | Implementation does not start |
| Gate 2 | Before shopware-developer touches a file | Confirm the approved plan is still current, if the analysis changed | Any write under `{CUSTOM_ADDONS_PATH}` |
| Gate 3 | After shopware-reviewer | Decide whether to commit or push, and whether to accept the report | Commit, push, and merge |
| Gate 4 | Before any install, module activation, or change to `{TEST_DB}` | Approve each install or database action | Install and database steps |

No agent passes a gate on its own. A gate can be passed only by a user message that names it.

## 4. Ownership check

| Workflow step | Owner agent | Gate before it |
|---|---|---|
| Understand (read the code, find the root cause) | shopware-analyst | None |
| Check standard (compare with `project-fact.md` §4 and Shopware standards) | shopware-analyst | None |
| Plan (write the proposal) | shopware-planner | None |
| Approve (decide on the plan) | User | Gate 1 |
| Implement (write the code) | shopware-developer | Gate 2 |
| Verify (run tests against `{TEST_DB}`) | shopware-tester | Gate 4 for any install or DB step |
| Report (review the diff and write the final report) | shopware-reviewer | None |
| Commit and push | User | Gate 3 |

Every step has exactly one owning agent. "Approve" and "Commit and push" have no agent owner.
