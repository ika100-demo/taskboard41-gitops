---
plan_id: 001-persistent-tasks-in-postgres-viewed-and
spec: 001-persistent-tasks-in-postgres-viewed-and
feature: Persistent tasks in Postgres, viewed and created in the web UI
gitops_app: ika100-demo/taskboard41-gitops
status: draft
repos:
  - id: taskboard41-gitops
    shape: gitops-app
    summary: Postgres database for the Task API and the web UI's wiring to the API
    acs: [AC-001.1, AC-001.4, AC-001.5]
    order: before-merge
    gitops:
      - {resource: postgres, type: database}
      - {uses: postgres, component: taskboard41-api}
      - {env: {TASKBOARD41_API_URL: 'http://taskboard41-api'}, component: taskboard41-web}
    depends_on: []
    done: false
  - id: taskboard41-api
    shape: service-python
    summary: Store tasks in Postgres instead of memory
    acs: [AC-001.1, AC-001.2, AC-001.3, AC-001.7]
    criteria:
      - "Given an empty Postgres database reachable through DATABASE_URL, when the API starts, then it creates its task storage itself without a manual step and GET /tasks returns 200 with [] (system AC-001.1)"
      - "Given tasks A, B and C created through POST /tasks, when the API process is stopped and a new process is started against the same database, then GET /tasks returns 200 with exactly A, B and C in creation order, each with the id, title and due_date the create returned (system AC-001.1)"
      - "Given two API instances connected to the same database, when a task is created through POST /tasks on one of them, then GET /tasks on either instance contains it, in creation order after the tasks created before it (system AC-001.2)"
      - "Given a running API, when a client sends POST /tasks with a missing, non-string, empty or whitespace-only title, a title over 200 characters, or a due_date that is not a calendar date in the form YYYY-MM-DD, then the response is 422 with the default validation body (detail[].loc, detail[].type, detail[].msg) and no task is stored, also not in GET /tasks after a restart of the API (system AC-001.3)"
      - "Given the database is unreachable, when a client calls GET /tasks or POST /tasks, then the API answers 503 with the JSON body {\"detail\": \"Task storage unavailable\"} within 5 seconds, GET /ready answers 503 and GET /health keeps answering 200 (system AC-001.7)"
      - "Given the database was unreachable (also when the API started), when it becomes reachable again, then GET /tasks answers 200, POST /tasks answers 201 and GET /ready answers 200 without restarting the API (system AC-001.7)"
    arguments: |
      Connection settings come only from DATABASE_URL (PG* variables are also set by the platform); no secret in the repo.
      Creation order must come from the database (a sequence column), not from instance clocks, because two instances write.
      Keep ids as server-generated UUID strings. Tests need a real Postgres (testcontainers or a devbox service);
      override the contract fixtures in tests/conftest.py so tests/test_contract.py runs against it.
    depends_on: []
    done: false
  - id: taskboard41-web
    shape: web-nextjs
    summary: Task list and create form on the start page
    acs: [AC-001.4, AC-001.5, AC-001.6, AC-001.8]
    criteria:
      - "Given GET /tasks of the API answers 200 with tasks, when a person opens the start page /, then the page lists every task in the order the API returned it (creation order, oldest first), each with its title and its due_date as YYYY-MM-DD or the text \"No due date\"; when the API returns [], the page shows \"No tasks yet\" (system AC-001.4)"
      - "Given the start page, when a person enters a title of 1 to 200 characters that is not only whitespace, optionally picks a due date in the browser's date input, and submits, then the web server sends POST /tasks to TASKBOARD41_API_URL with {\"title\": <as entered>, \"due_date\": <YYYY-MM-DD or null>}, and on 201 the returned task appears at the end of the list without a manual reload and the form is cleared (system AC-001.5)"
      - "Given the create form, when a person submits an empty or whitespace-only title or a title over 200 characters, then the form shows \"Title is required (1 to 200 characters)\" next to the title field, keeps the entered title and due date, and sends no request to the API (system AC-001.6)"
      - "Given the create form with a title the form accepts, when the API answers POST /tasks with 422, then the form shows \"Title is required (1 to 200 characters)\" next to the title field, keeps the entered values and the list is unchanged (system AC-001.6)"
      - "Given GET /tasks answers 503, any status the contract does not list, refuses the connection or gives no answer within 6 seconds, when a person opens the start page, then the page shows \"Tasks could not be loaded. Please try again.\" instead of an error page, together with the create form (system AC-001.8)"
      - "Given POST /tasks answers 503, any status the contract does not list, refuses the connection or gives no answer within 6 seconds, when a person submits the create form, then the form shows \"The task could not be saved. Please try again.\", keeps the entered title and due date, and the list is unchanged (system AC-001.8)"
      - "Given the API is unreachable, when the platform probes /api/health and /api/ready, then both answer 200, so the start page stays reachable and shows the messages above (system AC-001.8)"
    arguments: |
      The browser never calls the API: the page loads the list server-side and the form submits through a server
      action or a route handler of this app, which calls TASKBOARD41_API_URL (server-only variable, never NEXT_PUBLIC_*).
      Render the page dynamically (no build-time caching of the list). Wire tests/contract/adapter.ts to the form.
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard41-api
    overlay: dev
    apply_after: taskboard41-api
    note: the dev pin (the ship's compose PR, else pin-dev) lands the API's sha after its merge; the postgres database and DATABASE_URL are already in place from the gitops entry
  - service: taskboard41-web
    overlay: dev
    apply_after: taskboard41-web
    note: the dev pin (the ship's compose PR, else pin-dev) lands the web's sha after its merge; TASKBOARD41_API_URL is already set and the API contract is unchanged, so it does not wait for the API
---

## taskboard41-gitops — Postgres database for the Task API and the web UI's wiring to the API

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.4, AC-001.5 · **Depends on:** []

Tasks survive restarts (AC-001.1) only when a database outlives the API pods, so this entry declares one Postgres database `postgres` (type `database`, run in the cluster by the platform's CloudNativePG operator, A1) and lets `taskboard41-api` use it: the API gets `DATABASE_URL` and the `PG*` connection variables from the connection object the operator generates (`taskboard41-postgres-app`); no credential is written to git. The database instance exists in every environment the API runs in (today dev, A4), because the renderer creates it where a running component uses it. The web UI reaches the API inside the environment by its Service name (A5), so `TASKBOARD41_API_URL: http://taskboard41-api` is set on `taskboard41-web`; that wiring is the system's part of AC-001.4 and AC-001.5. Replica counts stay as they are (A10). This entry ships before the component PRs merge; the current images ignore the new variables, so nothing breaks in between.

## taskboard41-api — Store tasks in Postgres instead of memory

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.7 · **Depends on:** []

The API replaces its in-memory `TaskStore` with Postgres storage. It owns persistence across restarts (AC-001.1), consistency across instances (AC-001.2, tested with two app instances against one database; A10), the unchanged validation that now also guarantees no row is written (AC-001.3, A2) and the outage behaviour: `503` with the fixed body within 5 seconds, `/ready` not `200`, recovery without restart (AC-001.7, A9). Paths, fields, `422` body, UUID ids and creation order of its spec 001 stay as they are; no in-memory tasks are migrated (A3). It is the provider of the shared title rules below.

## taskboard41-web — Task list and create form on the start page

**Shape:** `web-nextjs` · **Criteria:** AC-001.4, AC-001.5, AC-001.6, AC-001.8 · **Depends on:** []

The web UI gets its first feature: the start page `/` holds the task list and the create form (A7), shows due dates as sent and picks them with the browser's date input (A8), checks the title rule itself before sending and maps the API's `422` to the same message (A6), and shows its two fixed failure messages instead of an error page when the API or its database is down (AC-001.8). It talks to the API only from the server side through `TASKBOARD41_API_URL` (A5). It needs no API change, because the API contract below is the one already live, so it builds in parallel with the API.

**Why this split:** the API owns storage and the HTTP contract, the web UI owns the page, and the gitops entry owns the database and the wiring. The API contract does not change, so neither component waits for the other; only the gitops entry goes first, because the new API image needs `DATABASE_URL` to start serving tasks.

## Contract

Provider: `taskboard41-api`, reached in the cluster at `http://taskboard41-api` (env `TASKBOARD41_API_URL` of `taskboard41-web`). Consumer: `taskboard41-web` (server side only). JSON bodies, `Content-Type: application/json`. The paths, fields and validation are those of taskboard41-api spec 001, unchanged; new is only the `503` outage answer and the readiness behaviour.

**Task object**

| field | type | notes |
|---|---|---|
| `id` | string | server-generated UUID, never chosen by the client |
| `title` | string | stored as sent (not trimmed), 1 to 200 characters, at least one non-whitespace character |
| `due_date` | string or null | calendar date `YYYY-MM-DD`; past dates allowed; `null` when none |

**`GET /tasks`**

- `200`: JSON array of task objects in creation order, oldest first, no limit; `[]` when there is none.
- `503`: `{"detail": "Task storage unavailable"}` when the database is unreachable, answered within 5 seconds.

**`POST /tasks`**

- Request: `{"title": string, "due_date": "YYYY-MM-DD" | null}`; `due_date` may be omitted (same as `null`); unknown fields are ignored.
- `201`: the created task object.
- `422`: validation error (see Errors); nothing is stored.
- `503`: `{"detail": "Task storage unavailable"}` when the database is unreachable, answered within 5 seconds; nothing is stored.

**Probes of the API**

- `GET /health`: `200` while the process runs, independent of the database.
- `GET /ready`: `200` when the database answers, `503` while it does not; it turns `200` again by itself once the database is back.

**Probes of the web UI**

- `GET /api/health` and `GET /api/ready`: `200` independent of the API, so the page stays reachable during an API outage.

No events.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    code: missing
    provider: taskboard41-api
    consumers: [taskboard41-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    code: value_error
    provider: taskboard41-api
    consumers: [taskboard41-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    code: string_too_long
    provider: taskboard41-api
    consumers: [taskboard41-web]
```

Rules no tool checks:

- A `title` of only whitespace is rejected like an empty one (`422`, type `value_error`); the web form rejects it before sending.
- A non-string `title` is rejected with `422` (type `string_type`); the web form always sends a string.
- `due_date` must be a calendar date in the form `YYYY-MM-DD` (`"2027-02-30"`, `"15.01.2027"` and date-times are `422`, type `value_error`); the web form sends the value of the browser's date input (`YYYY-MM-DD`) or `null` when no date is picked, never an empty string.

### Errors

`service-python` provider:

```yaml
errors:
  status: 422
  body: {list: detail, field: loc, rule: type, message: msg}
  unlisted: {message: "The task could not be saved. Please try again."}
  shown: {taskboard41-web: fixed}
```

The `422` body is FastAPI's default: `{"detail": [{"loc": ["body", "title"], "type": "<code>", "msg": "<text>"}]}`. The web UI keeps its own text: any `422` on `POST /tasks` shows "Title is required (1 to 200 characters)" next to the title field and keeps the entered values.

Storage outage: `503` with `{"detail": "Task storage unavailable"}` on both endpoints.

A response the contract does not list (any other status, a body that is not the documented JSON, a refused connection or a timeout) is treated like the `503`: on the list the web UI shows "Tasks could not be loaded. Please try again.", on the create form "The task could not be saved. Please try again." while keeping the entered values; it never renders an error page and never retries on its own. The web UI logs the status (or the connection error) through `@/lib/logger`, never the request body.

### Timeouts

- API to Postgres: connecting and each query give up after at most 4 seconds, so `GET /tasks` and `POST /tasks` answer `503` within 5 seconds while the database is unreachable or hangs. The API keeps no broken connection: after an outage the next request reconnects, without a restart. `/ready` checks the database with the same limit.
- Web server to API, `GET /tasks` (page load) and `POST /tasks` (form submit): 6 seconds each (above the API's 5-second outage answer, so the web UI sees the `503` rather than its own timeout). On timeout, refused connection or `503` the web UI shows the messages above. A `POST /tasks` that timed out may still have stored the task; the next page load shows it, and the web UI does not resend on its own.

## gitops-app PR

The one entry PR (`order: before-merge`) adds the resource `postgres` (type `database`), `uses: [postgres]` on `taskboard41-api` and `TASKBOARD41_API_URL: http://taskboard41-api` on `taskboard41-web`, then re-renders. After Argo reconciles dev: the CloudNativePG `Cluster` of `postgres` is healthy, the Secret `taskboard41-postgres-app` exists, the `taskboard41-api` pod has `DATABASE_URL` from it and the `taskboard41-web` pod has `TASKBOARD41_API_URL`.

Pins: the pin-dev workflow pins each component in dev after its own PR merges (API after `taskboard41-api`, web after `taskboard41-web`); neither component runs in staging or prod yet, so there are no staging pins. After both pins: create tasks through `POST /tasks`, restart the API deployment, and check that `GET /tasks` and the start page of `taskboard41-web` still show them in creation order.
