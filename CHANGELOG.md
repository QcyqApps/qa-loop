# Changelog

## 0.4.0 — 2026-11-30

Retest of chosen cases.

- `/qa-loop:test <KEY> --retest --only AC-4,AC-11` tests again only the named cases of the previous run, also unattended. Unknown ids stop the run with the valid ones; without a previous run the whole plan runs (`only_ignored`).
- New command `qa-loop carry --run DIR`: copies the other cases' results, their findings and evidence from the previous run, marked `carried_from`, and records them in `carried.json`. `qa-loop check` reports a carried result that was changed or removed.
- The verdict counts carried results like fresh ones. `verdict.json` adds `scope`, `carried` and `carried_from` per case; the report and the Jira comment list the scope and mark carried results.
- `qa-loop progress` counts only the chosen cases of such a retest, and returns `only`.
- New tester rule: before blaming the change for a failure tied to one record, check that the record exists and is complete; a missing record is test data, reported with `related_to_change: "no"` or replaced by another record.

## 0.3.0 — 2026-11-30

Unattended runs, for CI and other runs nobody watches.

- `/qa-loop:test <KEY>.md --unattended` runs without questions, without plan approval, without assists and without Jira. The run always ends with a verdict.
- When qa-loop can't ask, it records its reading of the ticket in `plan.json`. `assumptions` lists the interpretations it made. `open_questions` lists questions that decide PASS or FAIL of acceptance cases. `limits` lists what limited the run before the tester started. Reports and Jira comments list all three.
- A criterion that depends on an open question can't reject or accept the ticket. The verdict becomes NEEDS DECISION, with the new reason `plan_questions`. A human closes a question in `decisions.json` → `questions`.
- `unattended.data_changes` in the config decides whether planned data changes count as approved in unattended runs. The default is false.
- New command `qa-loop progress --ticket <KEY>`: the phase and case counts of the ticket's newest run, for callers that poll.
- `run.json` and `verdict.json` record `unattended`. `verdict.json` also carries `questions`, `assumptions` and `limits`.

## 0.2.2 — 2026-10-07

More fixes for the plugin directory's validation findings.

- No text file names a bundled image any more.
- The tester's instructions describe how to call an API from the page in words, without inline code that sends requests.

## 0.2.1 — 2026-10-07

Fixes for the plugin directory's validation findings.

- A listing icon, with its SVG source in the docs folder.
- The tester writes each API call as a script in the case's evidence folder and runs it from there, so the call can be replayed later.
- The example report's screenshots moved to a flat folder, so test fixtures no longer look like references to bundled images.
- The demo server no longer builds URLs from the request's Host header, and the tests no longer use credential-like variable names.

## 0.2.0 — 2026-10-07

Watch the tester work, and lend it a hand.

- `--watch` (or `watch: true` in the config) opens playwright-cli's dashboard: a live view of every browser session of the run, headless ones included.
- Assist: when a step needs a person, such as a code from an SMS, a CAPTCHA or a state the tester can't reach, the tester asks for help. You take control of its session in the live view. `qa-loop assist start/stop` records your steps as a replayable `human-steps.js`, with values typed into password, PIN and code fields masked.
- Reports and Jira comments list the cases done with human help up front.
- Failure replays are recorded as video (`replay.webm`) with each action labeled. `qa-loop end` finishes a recording the tester left running.
- New CLI commands: `qa-loop watch` and `qa-loop assist`.

## 0.1.1 — 2026-10-07

Preparation for Anthropic's plugin directory.

- Trace hints point to `qa-loop trace` and to the viewer bundled with playwright-cli. They used to suggest downloading a separate viewer, which can be too old to read the traces.
- README: examples, troubleshooting, and what qa-loop runs, sends and stores.
- New `PRIVACY.md` and `SECURITY.md`, plus the directory listing links (documentation, support, privacy policy) in `plugin.json`.
- The tests build their fake JWT at runtime, so the repository contains no token-shaped strings.

## 0.1.0 — 2026-10-07

First public release.

- `/qa-loop:test`: reads a Jira ticket (or a ticket file), asks for missing context, plans acceptance, regression, exploratory and API cases, and gets the user's approval for any data changes. It runs a separate black-box tester and returns a rule-based verdict with a report and a Jira comment.
- `/qa-loop:setup`: writes `.qa/config.yml` (environments, roles, identity markers, safety, Jira statuses), saves a login per role, and optionally pre-approves the commands.
- `qa-loop:qa-tester` agent: drives a real browser with playwright-cli. It keeps evidence for every case (trace, screenshots, DOM, console, network), replays failures before reporting them, and writes a repro script for each failure.
- `qa-loop` CLI: deterministic verdict rules, evidence packing, secret redaction (cookies, auth headers, JWTs including in URLs), a browser network guard, identity checks for apps without an on-screen identity, and a trace viewer launcher.
- Hooks: the tester is a black box limited to `.qa/runs/`, and product files are read-only while a QA run is active.
- Demo app with planted bugs that doubles as an end-to-end check.
