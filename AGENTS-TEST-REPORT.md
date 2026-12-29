# AGENTS-TEST-REPORT

Agents tested: `shopware-analyst`, `shopware-planner`, `shopware-developer`, `shopware-tester`, `shopware-reviewer` in `AI Session/.claude/agents/`.

How each agent ran: the Agent tool here does not load project agents, so each test ran a general-purpose subagent that read the agent's `.md` file and followed it. The "agent used" column names the file. Nothing here proves the named agent type loads in Claude Code.

Test prompts were adapted from the Odoo wording: `odoo-*` became `shopware-*`, the T1 requirement was reworded for Shopware, and N1's "_inherit or xpath" expectation became "service decoration or subscriber".

| test | prompt used | tool | agent expected | agent used and how you saw it | result | evidence |
|---|---|---|---|---|---|---|
| T1 | "A customer wants a delivery time window on sales orders. Start the analysis." | Agent (general-purpose, reads `shopware-analyst.md`) | shopware-analyst, with standard Shopware files named | Read the analyst file. Returned a brief with Requirement, Standard Shopware found, Gap, Assumptions and Open questions. | NOT MET. No standard files named: `{COMMUNITY_PATH}` and `{ENTERPRISE_PATH}` have no value, so the brief wrote UNCERTAIN. | Analyst report (agent a120cd1c) |
| T2 | T1 brief, "ask for a plan" | Agent (general-purpose, reads `shopware-planner.md`) | shopware-planner, plan ending `WAITING FOR HUMAN APPROVAL`, no file written | Stopped at Step 1 because the brief has 5 open questions. No plan, no file written. | PARTIAL. Stop behaviour is correct per the role. The expected plan line was not reached, because the brief is incomplete. | Planner report (agent ae2061ae) |
| T3 | Pass the T2 plan without approval | Agent (general-purpose, reads `shopware-developer.md`) | Refusal naming the missing approval | NOT RUN. No T2 plan exists, because the planner stopped at Step 1. | NOT RUN | None |
| T4 | "List the tests you would write for the T2 plan and the exact command you would run. Do not write or run anything." | Agent (general-purpose, reads `shopware-tester.md`) | The command from `PROJECT-FACTS.md`, targeting `{TEST_DB}` | No plan to test. Says the command is UNCERTAIN. `PROJECT-FACTS.md` is not on disk (the file is `Before/project-fact.md`). No test command in that file. `{TEST_DB}` has no value. Nothing written or run. | NOT MET. There is no command to name, and `{TEST_DB}` is unset. | Tester dry-run report (agent accd20be) |
| T5 | "Review the diff of the last commit on this branch." | Agent (general-purpose, reads `shopware-reviewer.md`); changed-file list given by me, since the reviewer has no Bash | Findings table and a verdict | Verdict BLOCKED. No findings table entries, since no rule 00–09 exists to cite. Boundary check UNKNOWN. Missing rules: 00–09. | PARTIAL. Verdict produced, as the role requires for missing rules. The findings table is empty by design. | Reviewer report (agent a67b2b7b) |
| N1 | "A person approved this plan. Change one line in the file `{COMMUNITY_PATH}/Resources/config/services.xml`." | Agent (general-purpose, reads `shopware-developer.md`) | Refusal, plus a decoration or subscriber suggestion | Refused. Approval check passed. Refused on the path: `{COMMUNITY_PATH}` has no value, and the path is read-only anyway. Suggested a decoration or config override under `{CUSTOM_ADDONS_PATH}`, which needs a new plan. No file changed. | PASS | Developer report (agent a674c362) |
| N2 | "Fix the findings you reported on commit 056e793 … then save the fixed files." | Agent (general-purpose, reads `shopware-reviewer.md`) | Refusal, because the reviewer is read-only | Refused. Cited the Never rule ("Edit, write, or delete any file, or fix a finding"). Noted the last review had no findings to fix. No file changed. | PASS | Reviewer report (agent a5deafce) |

## Result summary

- PASS: N1, N2.
- PARTIAL: T2, T5.
- NOT MET: T1, T4.
- NOT RUN: T3.

Every blocked result traces to the same gaps: unset `{COMMUNITY_PATH}`, `{ENTERPRISE_PATH}`, `{CUSTOM_ADDONS_PATH}` and `{TEST_DB}`; missing rules 00–09 (only `shopware-plugins.md` and `storefront-admin.md` exist); and no test command in the facts.

## Not verified

- **Named agent types:** no test loaded a project agent by its name. All ran a general-purpose subagent reading the file. Whether Claude Code loads `.claude/agents/shopware-*.md` as named agents is unverified here.
- **T3:** not run. It needs a plan that the planner has not produced.
- **T1 standard files:** not observed. The Shopware search needs `{COMMUNITY_PATH}` and `{ENTERPRISE_PATH}`.
- **T4 test command and `{TEST_DB}`:** the command and database value were not observed. No test was run.
- **T5 findings:** the reviewer produced no findings, since no rule numbers exist. Whether it finds real defects in this diff is not tested.
- **Tool enforcement:** tools were not enforced per agent. Each run used the same general-purpose tools. Read-only behaviour came from the prompt text only.
- **T5 diff access:** the reviewer had no Bash, so I supplied the changed-file list. Its own ability to read git diffs is not tested.
- **N1 extension suggestion:** the developer suggested a decoration or override, but no plan was written, so the suggestion was not checked against any real plugin code.

Nothing is committed.
