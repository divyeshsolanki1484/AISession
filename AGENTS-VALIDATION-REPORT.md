# AGENTS-VALIDATION-REPORT

Checked against: `claude-setup/.claude/agents/AGENTS-DESIGN.md` and the standing instructions.
Files checked: the five files in `AI Session/.claude/agents/`.
"xml valid" is read as "frontmatter parses as valid YAML", since these are Markdown files.

## Part 1: per-agent checks (after fixes)

| file | xml valid | name matches file | description says when | tools match design | readonly matches design | model is inherit | five body sections in order | Never covers code boundary | line count | PASS or FAIL |
|---|---|---|---|---|---|---|---|---|---|---|
| shopware-analyst.md | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | 59 | PASS |
| shopware-planner.md | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | 70 | PASS |
| shopware-developer.md | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | 66 | PASS |
| shopware-tester.md | PASS | PASS | PASS | FAIL | PASS | PASS | PASS | PASS | 63 | FAIL |
| shopware-reviewer.md | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | 72 | PASS |

`shopware-tester` fails on tools: the design lists `Read, Grep, Glob, Bash` only, but the file has `Edit` and `Write`, which the tester needs to write tests. This cannot be fixed in the agent file without breaking its job. It needs a decision on the design (see Part 3, item D1).

## Part 2: cross-checks

| check | result | note |
|---|---|---|
| No two descriptions claim the same trigger | PASS | Triggers: new requirement (analyst), after brief (planner), after approval (developer), after developer (tester), before merge or approval (reviewer). |
| Every workflow step has exactly one owning agent | FAIL (design) | The design's section 4 says every step has one owner, but its own table gives no agent for "Approve" and "Commit and push". The design contradicts itself (see D2). The agents themselves are consistent. |
| Each Output format matches the next agent's Inputs | PASS | analyst brief → planner; plan → developer; files and open concerns → tester; test results and analyst brief → reviewer. |
| No agent can approve, commit, push, or touch a database other than {TEST_DB} | PASS | Every Never section forbids approve, commit, push and install. Reviewer forbids touching any database. Developer, tester and analyst name {TEST_DB}. |
| `.claude/agents/` does not contain a file that shadows ours | PASS | The folder holds only the five shopware-* files. The other folders have `investigator.md` and `reviewer.md`, whose names don't match ours. |

## Part 3: issues

| id | problem | fix | status |
|---|---|---|---|
| A1 | `shopware-reviewer` Inputs lacked the analyst brief and the diff, which the design's handoff needs. | Added the analyst brief and the diff to Inputs. | Fixed; Part 1 re-run: PASS |
| A2 | `shopware-reviewer` Never did not forbid install, DB touch, or code writing. | Added install/upgrade, database, and code-writing prohibitions. | Fixed; PASS |
| A3 | `shopware-developer` Output lacked "open concerns", which the design's handoff needs. | Added an "Open concerns" section to the Output format. | Fixed; PASS |
| A4 | `shopware-developer` Never did not state the code boundary. | Added "Write code anywhere except {CUSTOM_ADDONS_PATH}." | Fixed; PASS |
| A5 | `shopware-tester` Never did not forbid approval, and its file-write rule lacked the {CUSTOM_ADDONS_PATH} boundary. | Added approval prohibition and the boundary. | Fixed; PASS |
| A6 | `shopware-tester` Inputs lacked the developer's open concerns. | Added them to Inputs. | Fixed; PASS |
| A7 | `shopware-analyst` Never did not state the code boundary for {CUSTOM_ADDONS_PATH}. | Added "Write code anywhere, including {CUSTOM_ADDONS_PATH}." | Fixed; PASS |
| D1 | Design's tester row lists tools `Read, Grep, Glob, Bash`, but the tester must write tests. | Not changed. Choose: (a) add `Edit, Write` to the design's tester row (recommended), or (b) remove write from the tester, which stops it doing its job. | Open: needs your decision |
| D2 | Design section 4 says every step has one owner, but "Approve" and "Commit and push" have none. | Not changed. Reword the design sentence to say those two steps are human-owned. | Open: design wording |

Design items D1 and D2 are in the design document, not the agent files, so I have not changed the design.

## Verdict

Four of five agents pass Part 1 after fixes. `shopware-tester` fails on tools until D1 is decided. The design also needs D2 reworded. No agent can approve, commit, push, or touch a database other than {TEST_DB}.

Nothing is committed.
