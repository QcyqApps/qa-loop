# Run directory files

`qa-loop run new` creates `.qa/runs/<KEY>/<YYYYMMDD-HHMMSS>/` with `run.json` and `evidence/`. Paths inside JSON files are relative to the run directory, except the login state files in `env.json`, which are absolute.

| File | Written by | Purpose |
|---|---|---|
| `run.json` | `qa-loop run new`, `qa-loop context` | ticket, mode, language, `unattended`, git and PR context |
| `ticket.md` | orchestrator | the requirement: the tester's only source of expected behavior |
| `context.json` | `qa-loop context` | changed files and the areas they touch (orchestrator only) |
| `plan.json` | orchestrator | the cases |
| `env.json` | orchestrator | environment, roles and safety, for the tester |
| `results.json` | tester | facts with evidence (schema in the qa-tester agent) |
| `decisions.json` | orchestrator | the human's decisions on findings and unresolved cases |
| `carried.json` | `qa-loop carry` | retest of chosen cases only: fingerprints of the results carried from the previous run, which `qa-loop check` compares against |
| `verdict.json`, `report.md`, `jira-comment.md` | `qa-loop verdict` | the outcome |

## plan.json

```json
{
  "ticket": "SHOP-142",
  "key": "SHOP-142",
  "title": "Orders list for store managers",
  "mode": "standard",
  "base_url": "https://shop-staging.example.com",
  "budget_min": 25,
  "cases": [
    {
      "id": "AC-3",
      "level": "acceptance",
      "source": "AC 3: A store manager sees only their store's orders in status New by default.",
      "title": "Default store view: only the store's own orders in status New",
      "role": "store_manager",
      "setup": "Orders of store Berlin in statuses New and Shipped; orders of another store",
      "steps_outline": ["Open /orders as the store manager of Berlin"],
      "expected": "The list contains only orders of store Berlin in status New; the status filter shows New; an order of another store opened by ID is refused",
      "budget_min": 5
    },
    {
      "id": "AC-4",
      "level": "acceptance",
      "surface": "api",
      "source": "AC 4: After the status changes to Shipped, the order disappears from the default view.",
      "title": "A shipped order leaves the default view",
      "role": "store_manager",
      "setup": "An order QA-… of store Berlin in status New",
      "mutations": ["Creates order QA-<run> for store Berlin", "Changes its status to Shipped"],
      "expected": "After the status change, the default list request no longer returns the order; its details show the new status and a history entry",
      "budget_min": 6
    },
    {
      "id": "EX-1",
      "level": "exploratory",
      "source": "heuristic: lists and filters",
      "title": "Filters under fast changes, refresh and empty results",
      "charter": "Explore the list filters with rapid changes, refresh/back and empty results to discover stale or inconsistent states",
      "role": "store_manager",
      "expected": "The last selection wins; no blank screens or console errors; a clear empty state",
      "budget_min": 8
    }
  ]
}
```

Required: `cases[].id` (unique), `level` (`acceptance` | `exploratory` | `regression`) and `title`. Acceptance cases also need `expected`. Optional: `surface` (`browser`, the default, or `api`) and `mutations` (the data changes the user approved). Use the IDs `AC-n`, `RG-n` and `EX-n`.

### Plan notes (unattended runs)

An unattended run can't ask, so it records in `plan.json` what it would have asked. All three fields are optional, and `qa-loop check` validates them:

```json
{
  "assumptions": [
    { "id": "A-1", "text": "\"Disabled\" users exclude archived ones, as in the user list legend", "cases": ["AC-2"] }
  ],
  "open_questions": [
    {
      "id": "Q-1",
      "question": "Should the default view also show orders in status Paid?",
      "cases": ["AC-3"],
      "assumed": "No: only status New, as the ticket says",
      "options": ["Only New", "New and Paid"]
    }
  ],
  "limits": ["Role restricted has no saved login: its cases are blocked"]
}
```

- **`assumptions`**: interpretations made in place of a question. A plain string works too. They change nothing in the verdict, and the report and the Jira comment list them.
- **`open_questions`**: questions only a human can answer. `cases` names the acceptance cases whose PASS or FAIL depends on the answer. While a question is open, those cases can't reject or accept the ticket, and the verdict is NEEDS_DECISION (`plan_questions`). A question without `cases` still needs an answer. `assumed` is the interpretation that was tested.
- **`limits`**: what limited the run before the tester started, e.g. an unreachable app or a missing login. They are listed under "Not tested and limits".

`verdict.json` repeats them as `questions` (with `state`), `assumptions` and `limits`, next to `unattended`.

## env.json

```json
{
  "key": "SHOP-142",
  "environment": "staging",
  "base_url": "https://shop-staging.example.com",
  "api_base_url": "https://api.shop-staging.example.com",
  "local": false,
  "allowed_hosts": ["shop-staging.example.com", "api.shop-staging.example.com", "sso-staging.example.com"],
  "blocked_hosts": ["shop.example.com", "api.shop.example.com"],
  "strict_hosts": false,
  "roles": {
    "admin": { "description": "Full access", "state": "/abs/project/.qa/auth/admin.json", "marker": "Admin" },
    "store_manager": {
      "description": "Store manager of Berlin",
      "state": "/abs/project/.qa/auth/store_manager.json",
      "marker": { "jwt_storage_key": "token", "claim": "email", "equals": "manager.berlin@example.com" }
    }
  },
  "safety": { "never": ["real payments", "emails to customers", "bulk deletes"], "test_data_prefix": "QA-" },
  "data_notes": "Staging has orders of store Berlin in statuses New and Shipped.",
  "language": "en"
}
```

Copy only what the tester needs from `.qa/config.yml` for the chosen environment: `blocked_hosts` and `strict_hosts` come from `config.safety`, `marker` from `config.roles.<role>.marker`, and `state` is the absolute path to `.qa/auth/<role>.json`. Never put passwords here. Roles log in through their saved state files.

- **`local`** is true only for localhost, 127.0.0.1, ::1 and `*.localhost` / `*.test` hosts. Anywhere else, data changes need approved `mutations`.
- **`marker`** is the tester's positive proof of identity. It takes one of two forms:
  - text visible only when that role is logged in, e.g. the user name in the header,
  - for apps that show no identity on screen, a token check: `{ "jwt_storage_key": "token", "claim": "email", "equals": "manager.berlin@example.com" }`. For this form, `qa-loop env --run` writes `identity-<role>.js`, and the tester runs it.
- **`api_base_url`** (optional) is where the API lives when it differs from `base_url`.
- **`blocked_hosts`** (production) are blocked in the browser for every run. **`strict_hosts: true`** also blocks everything outside `allowed_hosts`. Use it when the app loads nothing from CDNs or other domains.

## decisions.json

```json
{
  "findings": {
    "F-2": { "decision": "expected", "note": "The filter doesn't need to survive a refresh, confirmed by the product owner" },
    "F-3": { "decision": "follow_up", "note": "Separate ticket: the message shown on a 500" },
    "F-4": { "decision": "block" }
  },
  "cases": {
    "AC-6": { "decision": "waive", "note": "CSV export checked manually by the product owner" },
    "AC-2": { "decision": "fail", "note": "The counter shows the count before filtering" }
  }
}
```

A human answers an open plan question with `"questions": { "Q-1": { "decision": "resolved", "note": "Only New, confirmed by the product owner" } }`. The cases that depend on it then count by their own results and decisions.

Findings take one of three decisions:
- `block`: rejects the ticket,
- `follow_up`: a real issue for a separate ticket,
- `expected`: behaves as intended.

Cases take one of two:
- `waive`: the human accepts the risk,
- `fail`.

## Progress while a run works

`qa-loop progress --ticket <KEY> [--from <dir>]` reads the ticket's newest run and prints `{ "run_dir", "phase", "done", "total", "verdict", "mode", "unattended", "retest", "started_at" }`. The phases are:

- `planning`: no `plan.json` yet;
- `testing`: the tester is saving results (`done` of `total` planned cases have one);
- `verdict`: the tester finished (`results.json` → `finished_at`), and the verdict isn't computed yet;
- `done`: `verdict.json` exists, and `verdict` holds it.

Without a run, it exits with `ok: false` and the error `no run for ticket <KEY>`.

## Retest of chosen cases

`qa-loop run new --retest --only AC-4,AC-11` records `"only": ["AC-4", "AC-11"]` in `run.json` (`null` otherwise). `qa-loop carry --run DIR` then writes into `results.json`:

- every case of the previous run that is not in `only` (and is still in `plan.json`), unchanged, plus `"carried_from": "<previous run stamp RRRRMMDD-GGMMSS>"`;
- the previous findings whose `case` is one of those carried cases, the same way;
- `"carried": { "from": "<stamp>", "cases": [...], "findings": [...] }`;
- the evidence directories those results point to, copied to the same paths in the new run.

`verdict.json` adds `scope` (the `only` list, empty for a full run), `carried` (as in `results.json`) and `carried_from` on each carried entry of `cases`. `qa-loop progress` counts only the `only` cases in `done` and `total`.

## results.json additions

Besides the fields shown in the qa-tester agent:

- `hypothesis` on cases and findings: a suspected cause, kept apart from the observed `actual`.
- `repro`: `evidence/<ID>/repro.js`, a playwright-cli `run-code` function that replays the failure and returns `{ reproduced, observed, expected }`.
- `category` on findings.
- `created_data`: everything the run created or changed.
- `assisted` on cases: what a human did in the tester's session during an assist, in one sentence.
- `human_steps`: `evidence/<ID>/human-steps.js`, the recorded steps of that assist, written by `qa-loop assist stop`. It is a `run-code` function, and typed secrets are masked.
- `evidence/<ID>/replay.webm`: a video of a failure's replay, listed in `evidence` like screenshots.
