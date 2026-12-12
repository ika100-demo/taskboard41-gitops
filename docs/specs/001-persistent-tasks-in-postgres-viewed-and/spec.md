---
spec_id: 001-persistent-tasks-in-postgres-viewed-and
title: Persistent tasks in Postgres, viewed and created in the web UI
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks in Postgres, viewed and created in the web UI

## Problem

The Task API of taskboard41 keeps tasks in memory: every restart or redeploy of the API loses all tasks, and two running API instances each hold different tasks. The web UI has no task features yet, so people can only reach tasks through raw HTTP calls. Storing tasks in a Postgres database of the system and offering a page to see and create them turns taskboard41 into something people can actually use.

## Stories

As a taskboard user, I want the tasks I created to still be there after the system was restarted or redeployed, so that I can rely on the board.
**Repos:** taskboard41-api, taskboard41-gitops

As a taskboard user, I want to see all tasks with their due dates in the web UI, so that I know what is open without calling the API by hand.
**Repos:** taskboard41-web, taskboard41-api, taskboard41-gitops

As a taskboard user, I want to create a task with a title and an optional due date in the web UI, so that I can record what I have to do in my browser.
**Repos:** taskboard41-web, taskboard41-api

## Acceptance criteria

- **AC-001.1** Given tasks A, B and C created through `POST /tasks`, when every API instance has been restarted (or the API redeployed with a new image), then `GET /tasks` returns `200` with exactly A, B and C in creation order, each with the same `id`, `title` and `due_date` the create returned.
- **AC-001.2** Given the API running with 2 instances, when a task is created through `POST /tasks`, then every following `GET /tasks` contains it, whichever instance answers.
- **AC-001.3** Given the system running, when a client sends `POST /tasks` with invalid input (missing, empty or whitespace-only `title`, a `title` over 200 characters, or a `due_date` not in the form `YYYY-MM-DD`), then the response is `422` as before and no task is stored, also not after a restart of the API. (guard)
- **AC-001.4** Given tasks exist, when a person opens the start page `/` of the web UI, then the page lists every task in creation order, oldest first, each showing its title and its due date as `YYYY-MM-DD` or the text "No due date"; with no task, the page shows "No tasks yet".
- **AC-001.5** Given the start page of the web UI, when a person enters a title and optionally picks a due date and submits the form, then the new task appears at the end of the list without a manual reload, the form is cleared, and `GET /tasks` of the API contains the task with that title and due date.
- **AC-001.6** Given the create form of the web UI, when a person submits an empty or whitespace-only title or a title over 200 characters, then the form shows the message "Title is required (1 to 200 characters)" next to the title field, keeps the entered values, and no task is created.
- **AC-001.7** Given the database is unreachable, when a client calls `GET /tasks` or `POST /tasks`, then the API answers `503` with a JSON body `{"detail": "Task storage unavailable"}` within 5 seconds and `/ready` answers a non-`200` status; once the database is reachable again, both endpoints work without restarting the API.
- **AC-001.8** Given the API or its database is unavailable, when a person opens the start page or submits the create form, then the web UI shows "Tasks could not be loaded. Please try again." (list) or "The task could not be saved. Please try again." (create, keeping the entered values) instead of an error page.

## Non-goals

- Editing, completing or deleting tasks, and a detail page per task.
- Users, login, ownership or per-person task lists: anyone who can reach the web UI or the exposed API in an environment may see and create all tasks, as today; login comes in a later spec.
- Filtering, sorting options, search and pagination.
- Fields beyond `id`, `title` and `due_date`.
- Live updates of the list when someone else creates a task (a reload shows them).
- Database backups and restore (a separate spec when wanted).

## Assumptions

- **A1** The system gets one Postgres database run inside the cluster by the platform's database operator, used only by the Task API; the web UI never talks to the database (other option: a managed external Postgres; affects AC-001.1, AC-001.2, AC-001.7).
- **A2** The Task API contract of its spec 001 (paths, fields, validation, `422` errors, creation order, UUID ids) stays unchanged; only the storage changes (other option: a versioned `/api/v1/tasks`; affects AC-001.3).
- **A3** No existing tasks are migrated: the in-memory tasks are temporary by definition and are lost once on the switch (other option: export and import them; affects AC-001.1).
- **A4** The database runs in every environment the API runs in, starting with dev; nothing limits the feature to one environment (other option: dev only; affects AC-001.1).
- **A5** The web UI reaches the API inside the environment by its service name, wired through configuration in the system manifest; the browser does not call the API directly (other option: browser calls the exposed API URL; affects AC-001.4, AC-001.5, AC-001.8).
- **A6** The web UI checks the same title rule as the API (1 to 200 characters, not only whitespace) before sending, and also shows the API's `422` as the same message (other option: rely on the API only; affects AC-001.6).
- **A7** The task list is one page at `/` holding both the list and the create form, in creation order like the API (other option: separate `/tasks` and `/tasks/new` pages, or ordering by due date; affects AC-001.4, AC-001.5).
- **A8** Due dates are shown as sent (`YYYY-MM-DD`) and picked with the browser's date input; past dates are allowed as in the API (other option: localized date format; affects AC-001.4, AC-001.5).
- **A9** A database outage gives `503` with `{"detail": "Task storage unavailable"}` and a 5-second limit (other option: `500`, or a longer wait; affects AC-001.7).
- **A10** The 2-instance check in AC-001.2 is a test setup; the replica counts in the environments stay as they are (other option: run 2 API replicas in every environment; affects AC-001.2).

## Notes for the architect

- The database credentials come from the platform's generated database secret through `uses:` on the API component; nothing secret goes into the manifest.

## Open questions

- ~~Without login, anyone who can reach the web UI or the exposed API in an environment can see and create all tasks; is that acceptable for this spec? (suggested: yes, open access as today, login is a later spec; affects AC-001.4, AC-001.5, new criterion if no)~~ Answered 2026-12-12: yes, open access as today; login is a later spec (see Non-goals).

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-12 created
- 2026-12-12 priority P1 proposed: P1: normal bug or feature
- 2026-12-12 amended: open question on access answered (open access, no login), folded into Non-goals
- 2026-12-12 approved
- 2026-12-12 building
- 2026-12-12 done
