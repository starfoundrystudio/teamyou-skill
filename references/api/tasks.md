<!-- GENERATED FROM openapi.json — DO NOT EDIT. Run `pnpm skill:contract:generate`. -->

# TeamYou API Reference: Tasks

Base URL `https://www.teamyou.com/api/external/v1`. Every request except `GET /openapi.json` carries
`Authorization: Bearer ty_<key>`. Rate limits: reads 100/min, writes 120/min, search 30/min
(all 2000/hour); every response carries `X-RateLimit-Limit`, `X-RateLimit-Remaining` and
`X-RateLimit-Reset`. The full machine-readable contract is `GET /openapi.json`.

## Contents

- [List tasks](#list-tasks)
- [Create a task](#create-a-task)
- [Get a task](#get-a-task)
- [Update a task](#update-a-task)
- [Delete a task](#delete-a-task)
- [Start a task](#start-a-task)
- [Mark a task done](#mark-a-task-done)
- [List a task’s history](#list-a-tasks-history)
- [List comments on a task](#list-comments-on-a-task)
- [Comment on a task](#comment-on-a-task)
- [Follow a task's comment thread](#follow-a-tasks-comment-thread)
- [Unfollow a task's comment thread](#unfollow-a-tasks-comment-thread)

### List tasks

```http
GET /tasks
```

**Skill CLI:** `teamyou.sh ty tasks list [--status todo|in_progress|done|open] [--priority high|medium|low|none] [--assignee me|none|<agent>] [--project-id <id>] [--area <area_id>] [--unfiled] [--due-after <ISO8601>] [--due-before <ISO8601>] [--overdue] [--archived [true|false]] [--order-by createdAt|updatedAt|dueDate|priority] [--order-direction asc|desc] [--limit N] [--cursor <cursor>] [--all]`

**Parameters:**

- `status` (query) — `todo` | `in_progress` | `done` | `open` — A status, or `open` for everything not done.
- `priority` (query) — `high` | `medium` | `low` | `none`
- `archived` (query) — `true` | `false`
- `orderBy` (query) — `createdAt` | `updatedAt` | `dueDate` | `priority`
- `orderDirection` (query) — `asc` | `desc`
- `assignee` (query) — string — me, none, or an agent id or slug.
- `areaId` (query) — string — Only tasks in this area or its sub-areas, directly or through their project.
- `unfiled` (query) — `true` | `false` — true: only tasks in no project and no area; false: only filed ones.
- `projectId` (query) — string — Project id or key.
- `dueAfter` (query) — string (date-time) — Due at or after (inclusive).
- `dueBefore` (query) — string (date-time) — Due before (exclusive).
- `overdue` (query) — `true` — Due before now and not done.
- `limit` (query) — integer
- `cursor` (query) — string — The last page’s cursor, with the same order.

**Responses:**

- `200` — Tasks for the authenticated user.
- `400` — Validation error — invalid body, query, or path param (code: validation_error or invalid_json). `details` carries Zod field errors; PATCH /edges also adds `formErrors`.
- `401` — Missing, malformed, expired, or revoked API key (code: unauthorized). A revoked key whose agent has been retired answers 403 agent_retired instead.
- `403` — Forbidden. One of: api_key_user_not_found (key belongs to a user absent from this environment); client_identification_required (no recognized X-TeamYou-Client; carries skill_install_url, registerUrl, docs_url; only when TEAMYOU_GATE_REQUIRE_IDENTIFIED_CLIENT); agent_not_registered (registerUrl, skill_install_url, docs_url); skill_update_required (required_version, install_url, docs_url; possibly Deprecation/Sunset headers); client_update_nudge (a soft, relent-able staleness nudge for an agentic client below the latest release when TEAMYOU_GATE_NAG_ENABLED is on; carries verified_version, required_version, upgrade_url, ack_url, ack_token, nag_interval, nag_acks_so_far, docs_url — upgrade to end it, or fetch ack_url to relent one call at a rising cost); insufficient_scope (the API key lacks this operation’s x-teamyou-scope; carries required_scope, granted_scopes, docs_url — NOT retryable: scopes are fixed at key creation, so create a new key with the required scope instead of retrying); agent_retired (this key was revoked and its agent has been retired; carries agent {id, slug}, retiredAt, harness and remove {schedule, keyFile} — switch to a new key for this account if you were given one, otherwise stop checking in to this account; NOT retryable with this key); or an AI-preference denial AI_UPDATE_DISABLED / AI_DELETE_DISABLED / AI_SHARE_DISABLED (an account-wide block in Settings > Agent permissions is on; carries requiredPreference, blockedPreferences (every preference in the way; a sharing call can be blocked by two), fix (one line to relay to your person as-is: which switch or switches to turn off, and where) and settingsUrl (the link to those switches) - NOT retryable until the person turns the block off). Scopes and AI preferences compose as AND — passing one does not bypass the other. Gate codes only apply when the corresponding env flag is enabled.
- `404` — Not found — area_not_found: areaId names no area in this account; project_not_found: projectId names no project in this account.
- `429` — Rate limit exceeded (code: rate_limit_exceeded). Includes Retry-After and X-RateLimit-* headers.
- `500` — Internal server error (code: internal_error).
- `503` — The limit check itself failed, so the request was not run (code: rate_limit_unavailable). The caller did not go over a limit. Includes Retry-After.

### Create a task

```http
POST /tasks
```

File the task in the same call: projectId puts it in a project (position places it in the plan; omit to append), or areaId puts it in an area. A task sits in at most one area, and a task in a project takes the project's, so areaId with projectId is a 400.

Write description (Markdown) as what done looks like. Without status a new task is `todo` (not started); to begin work use tasks-start, which refuses a task already started.

assigneeAgentId (an agent id or slug; omit it for your person) sends that agent an assigned check-in item. It is refused, creating nothing, with 403 assignment_refused when that agent's live key can do more than yours or it has no live key: ask your person instead.

Retrying with the same Idempotency-Key replays the first result instead of creating a second task.

**Skill CLI:** `teamyou.sh ty tasks create <title> [--description <text>] [--status todo|in_progress|done] [--priority high|medium|low|none] [--due-date <ISO8601>] [--project-id <id>] [--area <area_id>] [--after <task_id>] [--before <task_id>] [--assignee <agent>]`

**Parameters:**

- `Idempotency-Key` (header) — string — Makes this write safe to retry: a repeat with the same key and the same body returns the first result (with `Idempotent-Replayed: true`) and writes nothing. One key per logical write, 1–100 printable characters. A key you choose lasts 24 hours; one starting with `auto:` (derived from the request content) lasts 10 minutes. A failed write keeps nothing, so retrying it really retries. If the item the first request saved has since been removed for good at the person's request (never-save), a repeat answers 410 `item_removed` instead: do not save it again. Scoped to your API key.

**Request body:**

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `title` | string | yes | len 1..500 |
| `description` | string | no | Markdown: what done looks like, the context and the links. Anything longer belongs in an Agent Drive document linked from here. — len 0..10000 |
| `status` | `todo` \| `in_progress` \| `done` | no |  |
| `priority` | `high` \| `medium` \| `low` \| `none` | no |  |
| `dueDate` | string (date-time) | no |  |
| `projectId` | string | no | File the new task into this project's plan: the project's id or its key (e.g. `PROJ-2`). — len 1..∞ |
| `areaId` | string | no | Files the task in this area in the same call; no separate areas-refs-add. Refused with projectId: a task in a project takes the project's area. — len 1..∞ |
| `position` | PlanPosition | no | Where in the plan to place it (requires projectId); omit to append. |
| `assigneeAgentId` | string | no | An agent id or slug; it gets an assigned item. 403 assignment_refused (reason escalation), creating nothing, when that agent holds scopes your key does not or has no live key. — len 1..64 |

**Responses:**

- `201` — Created task.
- `400` — Validation error — validation_error or invalid_json (`details` carries Zod field errors), or task_in_project: the task is in a project and takes the project's area, so it cannot be given its own; nothing was written. Carries project {id, key, name}. Move the area on the project, or take the task out of it (projectId null) in the same call.
- `401` — Missing, malformed, expired, or revoked API key (code: unauthorized). A revoked key whose agent has been retired answers 403 agent_retired instead.
- `402` — Payment required — product_limit_exceeded: the request would pass a limit of the account’s plan, and nothing was written. `detail` is a sentence to relay to the person; `upgradeUrl` (when a higher plan is better for this limit) is a page they can open to upgrade, and `settingsUrl` shows their plan and usage. Not retryable until the person upgrades or frees room.
- `403` — Forbidden. One of: api_key_user_not_found (key belongs to a user absent from this environment); client_identification_required (no recognized X-TeamYou-Client; carries skill_install_url, registerUrl, docs_url; only when TEAMYOU_GATE_REQUIRE_IDENTIFIED_CLIENT); agent_not_registered (registerUrl, skill_install_url, docs_url); skill_update_required (required_version, install_url, docs_url; possibly Deprecation/Sunset headers); client_update_nudge (a soft, relent-able staleness nudge for an agentic client below the latest release when TEAMYOU_GATE_NAG_ENABLED is on; carries verified_version, required_version, upgrade_url, ack_url, ack_token, nag_interval, nag_acks_so_far, docs_url — upgrade to end it, or fetch ack_url to relent one call at a rising cost); insufficient_scope (the API key lacks this operation’s x-teamyou-scope; carries required_scope, granted_scopes, docs_url — NOT retryable: scopes are fixed at key creation, so create a new key with the required scope instead of retrying); agent_retired (this key was revoked and its agent has been retired; carries agent {id, slug}, retiredAt, harness and remove {schedule, keyFile} — switch to a new key for this account if you were given one, otherwise stop checking in to this account; NOT retryable with this key); or an AI-preference denial AI_UPDATE_DISABLED / AI_DELETE_DISABLED / AI_SHARE_DISABLED (an account-wide block in Settings > Agent permissions is on; carries requiredPreference, blockedPreferences (every preference in the way; a sharing call can be blocked by two), fix (one line to relay to your person as-is: which switch or switches to turn off, and where) and settingsUrl (the link to those switches) - NOT retryable until the person turns the block off). Scopes and AI preferences compose as AND — passing one does not bypass the other. Gate codes only apply when the corresponding env flag is enabled. Or owner_only_setting: the body carries a key only the account's owner sets, in the web app (reviewMode on a project; reviewAfter, reviewState, review, repeatId, repeatKey, repeatRunDate, repeatRunAt or repeatPeriodStart on a task or a plan step), so nothing was written. Carries field, pointer (a JSON pointer to it), settingsUrl (where the owner changes it) and fix (a sentence to relay). NOT retryable with that key: send the request again without it, and tell your person where the setting is.
- `404` — Not found — area_not_found: areaId names no area in this account. Nothing was written.
- `409` — A request with this Idempotency-Key is still running (code: idempotency_in_progress). Retry shortly with the same key to get its result.
- `422` — Unprocessable, and nothing was written. secret_refused: the body contains what looks like a password, a key or token, a national ID number (such as a Social Security number) or a payment card number, which TeamYou never keeps for any agent. Carries field (where it was, such as `description` or `tasks[1].title`; null for the whole body) and kind (`api_key`, `private_key`, `password`, `card_number` or `id_number`), never the value. Take the secret out and send the write again; you can say where it is kept instead. NOT retryable unchanged. Or idempotency_key_reused: this Idempotency-Key was already used for a different request; use a new key for a new write.
- `429` — Rate limit exceeded (code: rate_limit_exceeded). Includes Retry-After and X-RateLimit-* headers.
- `500` — Internal server error (code: internal_error).
- `503` — The limit check itself failed, so the request was not run (code: rate_limit_unavailable). The caller did not go over a limit. Includes Retry-After.

### Get a task

```http
GET /tasks/{id}
```

**Skill CLI:** `teamyou.sh ty tasks get <task_id>`

**Parameters:**

- `id` (path, required) — string — Task: the task's id or its key (e.g. `TASK-12`).

**Responses:**

- `200` — The task.
- `400` — Validation error — invalid body, query, or path param (code: validation_error or invalid_json). `details` carries Zod field errors; PATCH /edges also adds `formErrors`.
- `401` — Missing, malformed, expired, or revoked API key (code: unauthorized). A revoked key whose agent has been retired answers 403 agent_retired instead.
- `403` — Forbidden. One of: api_key_user_not_found (key belongs to a user absent from this environment); client_identification_required (no recognized X-TeamYou-Client; carries skill_install_url, registerUrl, docs_url; only when TEAMYOU_GATE_REQUIRE_IDENTIFIED_CLIENT); agent_not_registered (registerUrl, skill_install_url, docs_url); skill_update_required (required_version, install_url, docs_url; possibly Deprecation/Sunset headers); client_update_nudge (a soft, relent-able staleness nudge for an agentic client below the latest release when TEAMYOU_GATE_NAG_ENABLED is on; carries verified_version, required_version, upgrade_url, ack_url, ack_token, nag_interval, nag_acks_so_far, docs_url — upgrade to end it, or fetch ack_url to relent one call at a rising cost); insufficient_scope (the API key lacks this operation’s x-teamyou-scope; carries required_scope, granted_scopes, docs_url — NOT retryable: scopes are fixed at key creation, so create a new key with the required scope instead of retrying); agent_retired (this key was revoked and its agent has been retired; carries agent {id, slug}, retiredAt, harness and remove {schedule, keyFile} — switch to a new key for this account if you were given one, otherwise stop checking in to this account; NOT retryable with this key); or an AI-preference denial AI_UPDATE_DISABLED / AI_DELETE_DISABLED / AI_SHARE_DISABLED (an account-wide block in Settings > Agent permissions is on; carries requiredPreference, blockedPreferences (every preference in the way; a sharing call can be blocked by two), fix (one line to relay to your person as-is: which switch or switches to turn off, and where) and settingsUrl (the link to those switches) - NOT retryable until the person turns the block off). Scopes and AI preferences compose as AND — passing one does not bypass the other. Gate codes only apply when the corresponding env flag is enabled.
- `404` — Resource not found (code: not_found).
- `429` — Rate limit exceeded (code: rate_limit_exceeded). Includes Retry-After and X-RateLimit-* headers.
- `500` — Internal server error (code: internal_error).
- `503` — The limit check itself failed, so the request was not run (code: rate_limit_unavailable). The caller did not go over a limit. Includes Retry-After.

### Update a task

```http
PUT /tasks/{id}
```

Only the fields you send change. projectId moves the task into a project, dropping any area of its own (it takes the project's); null takes it off. areaId moves it into an area and null takes it out; for a task in a project it is a 400 task_in_project unless projectId: null comes with it. Reopen a done task by setting status to `todo`; start one with tasks-start, which refuses a task already started.

description replaces the whole text and needs baseUpdatedAt, and neither can go with projectId or position: send a plan move in its own write.

assigneeAgentId sends that agent an assigned item. Assigning, or rewriting a task another agent holds, is a 403 assignment_refused when that agent's live key can do more than yours or it has no live key.

Gated by aiUpdateEnabled (403 AI_UPDATE_DISABLED); isArchived: true is a delete, gated by aiDeleteEnabled (403 AI_DELETE_DISABLED). A task assigned to you can still be completed or reopened with a body that sets status alone. The gate runs before the lookup, so a 403 never reveals whether the id exists.

A status change on a step after one waiting for the owner's review is 409 review_pending. reviewAfter, reviewState and review are the owner's and are refused (403 owner_only_setting), never dropped.

**Skill CLI:** `teamyou.sh ty tasks update <task_id> [--title <text>] [--description <text>] [--no-description] [--base-updated-at <ISO8601>] [--status todo|in_progress|done] [--priority PRIORITY] [--due-date <ISO8601>] [--archived] [--project-id <id>] [--no-project] [--area <area_id>] [--no-area] [--after <task_id>] [--before <task_id>] [--assignee <agent>] [--no-assignee]`

**Parameters:**

- `id` (path, required) — string — Task: the task's id or its key (e.g. `TASK-12`).

**Request body:**

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `title` | string | no | A new title. On a task assigned to another agent, 403 assignment_refused (reason escalation), writing nothing, when that agent holds scopes your key does not or has no live key: rewriting its step is an ask too. — len 1..500 |
| `description` | string \| null | no | The whole new description (Markdown), replacing the old one; null or empty clears it. Requires baseUpdatedAt. On a task assigned to another agent, 403 assignment_refused (reason escalation), as for title. — len 0..10000 |
| `baseUpdatedAt` | string (date-time) | no | The task's updatedAt as you last read it. Required with description; refused with projectId or position. If the task changed since, nothing is written: 409 edit_conflict, so re-read and merge rather than resend. On any other write it makes that write conditional too. |
| `status` | `todo` \| `in_progress` \| `done` | no |  |
| `priority` | `high` \| `medium` \| `low` \| `none` | no |  |
| `dueDate` | string \| null | no |  |
| `isArchived` | boolean | no |  |
| `projectId` | string \| null | no | Assign or move into this project (the project's id or its key (e.g. `PROJ-2`)); null removes it from its project. — len 1..∞ |
| `areaId` | string \| null | no | Moves the task into this area (a task sits in one); null takes it out. Refused for a task in a project, which takes the project's area; with projectId null it leaves the project first. — len 1..∞ |
| `position` | PlanPosition | no | Reorder within the project plan; with projectId, positions on assign. |
| `assigneeAgentId` | string \| null | no | An agent id or slug (it gets an assigned item), or null to unassign. 403 assignment_refused (reason escalation), writing nothing, when that agent holds scopes your key does not or has no live key. — len 1..64 |

**Responses:**

- `200` — Updated task.
- `400` — Validation error — validation_error or invalid_json (`details` carries Zod field errors), or task_in_project: the task is in a project and takes the project's area, so it cannot be given its own; nothing was written. Carries project {id, key, name}. Move the area on the project, or take the task out of it (projectId null) in the same call.
- `401` — Missing, malformed, expired, or revoked API key (code: unauthorized). A revoked key whose agent has been retired answers 403 agent_retired instead.
- `403` — Forbidden. One of: api_key_user_not_found (key belongs to a user absent from this environment); client_identification_required (no recognized X-TeamYou-Client; carries skill_install_url, registerUrl, docs_url; only when TEAMYOU_GATE_REQUIRE_IDENTIFIED_CLIENT); agent_not_registered (registerUrl, skill_install_url, docs_url); skill_update_required (required_version, install_url, docs_url; possibly Deprecation/Sunset headers); client_update_nudge (a soft, relent-able staleness nudge for an agentic client below the latest release when TEAMYOU_GATE_NAG_ENABLED is on; carries verified_version, required_version, upgrade_url, ack_url, ack_token, nag_interval, nag_acks_so_far, docs_url — upgrade to end it, or fetch ack_url to relent one call at a rising cost); insufficient_scope (the API key lacks this operation’s x-teamyou-scope; carries required_scope, granted_scopes, docs_url — NOT retryable: scopes are fixed at key creation, so create a new key with the required scope instead of retrying); agent_retired (this key was revoked and its agent has been retired; carries agent {id, slug}, retiredAt, harness and remove {schedule, keyFile} — switch to a new key for this account if you were given one, otherwise stop checking in to this account; NOT retryable with this key); or an AI-preference denial AI_UPDATE_DISABLED / AI_DELETE_DISABLED / AI_SHARE_DISABLED (an account-wide block in Settings > Agent permissions is on; carries requiredPreference, blockedPreferences (every preference in the way; a sharing call can be blocked by two), fix (one line to relay to your person as-is: which switch or switches to turn off, and where) and settingsUrl (the link to those switches) - NOT retryable until the person turns the block off). Scopes and AI preferences compose as AND — passing one does not bypass the other. Gate codes only apply when the corresponding env flag is enabled. Or owner_only_setting: the body carries a key only the account's owner sets, in the web app (reviewMode on a project; reviewAfter, reviewState, review, repeatId, repeatKey, repeatRunDate, repeatRunAt or repeatPeriodStart on a task or a plan step), so nothing was written. Carries field, pointer (a JSON pointer to it), settingsUrl (where the owner changes it) and fix (a sentence to relay). NOT retryable with that key: send the request again without it, and tell your person where the setting is.
- `404` — Not found — not_found: no such task; area_not_found: areaId names no area in this account. Nothing was written.
- `409` — Conflict — edit_conflict: the task changed after the baseUpdatedAt you sent, so nothing was written. Carries currentUpdatedAt (the base to send next), editedBy ({type: person} or {type: agent, name}; null when unknown) and editedAt, never the other change’s text. Read the task again and merge your change into what it now says; resending your old text with the new base overwrites theirs. Or review_pending: an earlier step of the project is done and waiting for the owner's review, and nothing after it may start, finish or change status until they approve it, so nothing was written. Carries pendingTaskId, pendingTaskKey, pendingTaskUrl and, for a step in a project, projectId and projectUrl. NOT retryable until the owner approves it: tell your person the earlier step is ready for their review, with its link.
- `422` — Unprocessable, and nothing was written. secret_refused: the body contains what looks like a password, a key or token, a national ID number (such as a Social Security number) or a payment card number, which TeamYou never keeps for any agent. Carries field (where it was, such as `description` or `tasks[1].title`; null for the whole body) and kind (`api_key`, `private_key`, `password`, `card_number` or `id_number`), never the value. Take the secret out and send the write again; you can say where it is kept instead. NOT retryable unchanged.
- `429` — Rate limit exceeded (code: rate_limit_exceeded). Includes Retry-After and X-RateLimit-* headers.
- `500` — Internal server error (code: internal_error).
- `503` — The limit check itself failed, so the request was not run (code: rate_limit_unavailable). The caller did not go over a limit. Includes Retry-After.

### Delete a task

```http
DELETE /tasks/{id}
```

**Skill CLI:** `teamyou.sh ty tasks delete <task_id>`

**Parameters:**

- `id` (path, required) — string — Task: the task's id or its key (e.g. `TASK-12`).

**Responses:**

- `200` — Deleted.
- `400` — Validation error — invalid body, query, or path param (code: validation_error or invalid_json). `details` carries Zod field errors; PATCH /edges also adds `formErrors`.
- `401` — Missing, malformed, expired, or revoked API key (code: unauthorized). A revoked key whose agent has been retired answers 403 agent_retired instead.
- `403` — Forbidden. One of: api_key_user_not_found (key belongs to a user absent from this environment); client_identification_required (no recognized X-TeamYou-Client; carries skill_install_url, registerUrl, docs_url; only when TEAMYOU_GATE_REQUIRE_IDENTIFIED_CLIENT); agent_not_registered (registerUrl, skill_install_url, docs_url); skill_update_required (required_version, install_url, docs_url; possibly Deprecation/Sunset headers); client_update_nudge (a soft, relent-able staleness nudge for an agentic client below the latest release when TEAMYOU_GATE_NAG_ENABLED is on; carries verified_version, required_version, upgrade_url, ack_url, ack_token, nag_interval, nag_acks_so_far, docs_url — upgrade to end it, or fetch ack_url to relent one call at a rising cost); insufficient_scope (the API key lacks this operation’s x-teamyou-scope; carries required_scope, granted_scopes, docs_url — NOT retryable: scopes are fixed at key creation, so create a new key with the required scope instead of retrying); agent_retired (this key was revoked and its agent has been retired; carries agent {id, slug}, retiredAt, harness and remove {schedule, keyFile} — switch to a new key for this account if you were given one, otherwise stop checking in to this account; NOT retryable with this key); or an AI-preference denial AI_UPDATE_DISABLED / AI_DELETE_DISABLED / AI_SHARE_DISABLED (an account-wide block in Settings > Agent permissions is on; carries requiredPreference, blockedPreferences (every preference in the way; a sharing call can be blocked by two), fix (one line to relay to your person as-is: which switch or switches to turn off, and where) and settingsUrl (the link to those switches) - NOT retryable until the person turns the block off). Scopes and AI preferences compose as AND — passing one does not bypass the other. Gate codes only apply when the corresponding env flag is enabled.
- `404` — Resource not found (code: not_found).
- `429` — Rate limit exceeded (code: rate_limit_exceeded). Includes Retry-After and X-RateLimit-* headers.
- `500` — Internal server error (code: internal_error).
- `503` — The limit check itself failed, so the request was not run (code: rate_limit_unavailable). The caller did not go over a limit. Includes Retry-After.

### Start a task

```http
POST /tasks/{id}/start
```

Start an unstarted task. Refuses one already started (409 `task_already_started`, naming who and when), so two sessions never do the same work; a done or archived task answers 409 `task_not_startable`; a step after one waiting for the owner's review answers 409 `review_pending`. Same permission as completing a task.

**Skill CLI:** `teamyou.sh ty tasks start <task_id>`

**Parameters:**

- `id` (path, required) — string — Task: the task's id or its key (e.g. `TASK-12`).

**Responses:**

- `200` — Started task.
- `401` — Missing, malformed, expired, or revoked API key (code: unauthorized). A revoked key whose agent has been retired answers 403 agent_retired instead.
- `403` — Forbidden. One of: api_key_user_not_found (key belongs to a user absent from this environment); client_identification_required (no recognized X-TeamYou-Client; carries skill_install_url, registerUrl, docs_url; only when TEAMYOU_GATE_REQUIRE_IDENTIFIED_CLIENT); agent_not_registered (registerUrl, skill_install_url, docs_url); skill_update_required (required_version, install_url, docs_url; possibly Deprecation/Sunset headers); client_update_nudge (a soft, relent-able staleness nudge for an agentic client below the latest release when TEAMYOU_GATE_NAG_ENABLED is on; carries verified_version, required_version, upgrade_url, ack_url, ack_token, nag_interval, nag_acks_so_far, docs_url — upgrade to end it, or fetch ack_url to relent one call at a rising cost); insufficient_scope (the API key lacks this operation’s x-teamyou-scope; carries required_scope, granted_scopes, docs_url — NOT retryable: scopes are fixed at key creation, so create a new key with the required scope instead of retrying); agent_retired (this key was revoked and its agent has been retired; carries agent {id, slug}, retiredAt, harness and remove {schedule, keyFile} — switch to a new key for this account if you were given one, otherwise stop checking in to this account; NOT retryable with this key); or an AI-preference denial AI_UPDATE_DISABLED / AI_DELETE_DISABLED / AI_SHARE_DISABLED (an account-wide block in Settings > Agent permissions is on; carries requiredPreference, blockedPreferences (every preference in the way; a sharing call can be blocked by two), fix (one line to relay to your person as-is: which switch or switches to turn off, and where) and settingsUrl (the link to those switches) - NOT retryable until the person turns the block off). Scopes and AI preferences compose as AND — passing one does not bypass the other. Gate codes only apply when the corresponding env flag is enabled.
- `404` — Resource not found (code: not_found).
- `409` — Conflict, and nothing was written. task_already_started: the task is already started; carries startedAt and startedBy (who started it, or null when that cannot be told). task_not_startable: the task is done or archived; carries reason. review_pending: an earlier step of the project is done and waiting for the owner's review, and nothing after it may start, finish or change status until they approve it, so nothing was written. Carries pendingTaskId, pendingTaskKey, pendingTaskUrl and, for a step in a project, projectId and projectUrl. NOT retryable until the owner approves it: tell your person the earlier step is ready for their review, with its link.
- `429` — Rate limit exceeded (code: rate_limit_exceeded). Includes Retry-After and X-RateLimit-* headers.
- `500` — Internal server error (code: internal_error).
- `503` — The limit check itself failed, so the request was not run (code: rate_limit_unavailable). The caller did not go over a limit. Includes Retry-After.

### Mark a task done

```http
POST /tasks/{id}/complete
```

Set the task to done. Gated by aiUpdateEnabled (403 AI_UPDATE_DISABLED when the person has blocked agent updates), except for a task assigned to you (to the agent your key belongs to): you may complete it even when agent updates are blocked. That exception covers status only - any other change still needs updates allowed - and is checked against the task as it is when the write lands, so a task reassigned away from you mid-request is refused like any other. The gate runs before the lookup, so a 403 never reveals whether the id exists.

In a step that pauses for review (the project's reviewMode is review_each_step, or the step's reviewAfter is true), the task is done and its reviewState is `pending`: it stays the project's nextAction as your person's review, and nothing after it starts until they approve it. A step after one waiting for review answers 409 review_pending.

**Skill CLI:** `teamyou.sh ty tasks complete <task_id>`

**Parameters:**

- `id` (path, required) — string — Task: the task's id or its key (e.g. `TASK-12`).

**Responses:**

- `200` — Completed task.
- `401` — Missing, malformed, expired, or revoked API key (code: unauthorized). A revoked key whose agent has been retired answers 403 agent_retired instead.
- `403` — Forbidden. One of: api_key_user_not_found (key belongs to a user absent from this environment); client_identification_required (no recognized X-TeamYou-Client; carries skill_install_url, registerUrl, docs_url; only when TEAMYOU_GATE_REQUIRE_IDENTIFIED_CLIENT); agent_not_registered (registerUrl, skill_install_url, docs_url); skill_update_required (required_version, install_url, docs_url; possibly Deprecation/Sunset headers); client_update_nudge (a soft, relent-able staleness nudge for an agentic client below the latest release when TEAMYOU_GATE_NAG_ENABLED is on; carries verified_version, required_version, upgrade_url, ack_url, ack_token, nag_interval, nag_acks_so_far, docs_url — upgrade to end it, or fetch ack_url to relent one call at a rising cost); insufficient_scope (the API key lacks this operation’s x-teamyou-scope; carries required_scope, granted_scopes, docs_url — NOT retryable: scopes are fixed at key creation, so create a new key with the required scope instead of retrying); agent_retired (this key was revoked and its agent has been retired; carries agent {id, slug}, retiredAt, harness and remove {schedule, keyFile} — switch to a new key for this account if you were given one, otherwise stop checking in to this account; NOT retryable with this key); or an AI-preference denial AI_UPDATE_DISABLED / AI_DELETE_DISABLED / AI_SHARE_DISABLED (an account-wide block in Settings > Agent permissions is on; carries requiredPreference, blockedPreferences (every preference in the way; a sharing call can be blocked by two), fix (one line to relay to your person as-is: which switch or switches to turn off, and where) and settingsUrl (the link to those switches) - NOT retryable until the person turns the block off). Scopes and AI preferences compose as AND — passing one does not bypass the other. Gate codes only apply when the corresponding env flag is enabled.
- `404` — Resource not found (code: not_found).
- `409` — Conflict — review_pending: an earlier step of the project is done and waiting for the owner's review, and nothing after it may start, finish or change status until they approve it, so nothing was written. Carries pendingTaskId, pendingTaskKey, pendingTaskUrl and, for a step in a project, projectId and projectUrl. NOT retryable until the owner approves it: tell your person the earlier step is ready for their review, with its link.
- `429` — Rate limit exceeded (code: rate_limit_exceeded). Includes Retry-After and X-RateLimit-* headers.
- `500` — Internal server error (code: internal_error).
- `503` — The limit check itself failed, so the request was not run (code: rate_limit_unavailable). The caller did not go over a limit. Includes Retry-After.

### List a task’s history

```http
GET /tasks/{id}/history
```

Who changed the task and what, newest first: the same history the TeamYou app shows. Use it to see whether someone else changed something since you last read it.

**Skill CLI:** `teamyou.sh ty tasks history <task_id> [--limit N] [--cursor <cursor>]`

**Parameters:**

- `id` (path, required) — string — Task: the task's id or its key (e.g. `TASK-12`).
- `limit` (query) — integer
- `cursor` (query) — string — The cursor of the page before: entries older than it.

**Responses:**

- `200` — A page of history, newest first.
- `400` — Validation error — invalid body, query, or path param (code: validation_error or invalid_json). `details` carries Zod field errors; PATCH /edges also adds `formErrors`.
- `401` — Missing, malformed, expired, or revoked API key (code: unauthorized). A revoked key whose agent has been retired answers 403 agent_retired instead.
- `403` — Forbidden. One of: api_key_user_not_found (key belongs to a user absent from this environment); client_identification_required (no recognized X-TeamYou-Client; carries skill_install_url, registerUrl, docs_url; only when TEAMYOU_GATE_REQUIRE_IDENTIFIED_CLIENT); agent_not_registered (registerUrl, skill_install_url, docs_url); skill_update_required (required_version, install_url, docs_url; possibly Deprecation/Sunset headers); client_update_nudge (a soft, relent-able staleness nudge for an agentic client below the latest release when TEAMYOU_GATE_NAG_ENABLED is on; carries verified_version, required_version, upgrade_url, ack_url, ack_token, nag_interval, nag_acks_so_far, docs_url — upgrade to end it, or fetch ack_url to relent one call at a rising cost); insufficient_scope (the API key lacks this operation’s x-teamyou-scope; carries required_scope, granted_scopes, docs_url — NOT retryable: scopes are fixed at key creation, so create a new key with the required scope instead of retrying); agent_retired (this key was revoked and its agent has been retired; carries agent {id, slug}, retiredAt, harness and remove {schedule, keyFile} — switch to a new key for this account if you were given one, otherwise stop checking in to this account; NOT retryable with this key); or an AI-preference denial AI_UPDATE_DISABLED / AI_DELETE_DISABLED / AI_SHARE_DISABLED (an account-wide block in Settings > Agent permissions is on; carries requiredPreference, blockedPreferences (every preference in the way; a sharing call can be blocked by two), fix (one line to relay to your person as-is: which switch or switches to turn off, and where) and settingsUrl (the link to those switches) - NOT retryable until the person turns the block off). Scopes and AI preferences compose as AND — passing one does not bypass the other. Gate codes only apply when the corresponding env flag is enabled.
- `404` — Resource not found (code: not_found).
- `429` — Rate limit exceeded (code: rate_limit_exceeded). Includes Retry-After and X-RateLimit-* headers.
- `500` — Internal server error (code: internal_error).
- `503` — The limit check itself failed, so the request was not run (code: rate_limit_unavailable). The caller did not go over a limit. Includes Retry-After.

### List comments on a task

```http
GET /tasks/{id}/comments
```

**Skill CLI:** `teamyou.sh ty tasks comments <task_id> [--limit N] [--before <comment_id>]`

**Parameters:**

- `id` (path, required) — string — Task: the task's id or its key (e.g. `TASK-12`).
- `limit` (query) — integer
- `before` (query) — string — Comments older than this id.

**Responses:**

- `200` — The thread, oldest first.
- `400` — Validation error — invalid body, query, or path param (code: validation_error or invalid_json). `details` carries Zod field errors; PATCH /edges also adds `formErrors`.
- `401` — Missing, malformed, expired, or revoked API key (code: unauthorized). A revoked key whose agent has been retired answers 403 agent_retired instead.
- `403` — Forbidden. One of: api_key_user_not_found (key belongs to a user absent from this environment); client_identification_required (no recognized X-TeamYou-Client; carries skill_install_url, registerUrl, docs_url; only when TEAMYOU_GATE_REQUIRE_IDENTIFIED_CLIENT); agent_not_registered (registerUrl, skill_install_url, docs_url); skill_update_required (required_version, install_url, docs_url; possibly Deprecation/Sunset headers); client_update_nudge (a soft, relent-able staleness nudge for an agentic client below the latest release when TEAMYOU_GATE_NAG_ENABLED is on; carries verified_version, required_version, upgrade_url, ack_url, ack_token, nag_interval, nag_acks_so_far, docs_url — upgrade to end it, or fetch ack_url to relent one call at a rising cost); insufficient_scope (the API key lacks this operation’s x-teamyou-scope; carries required_scope, granted_scopes, docs_url — NOT retryable: scopes are fixed at key creation, so create a new key with the required scope instead of retrying); agent_retired (this key was revoked and its agent has been retired; carries agent {id, slug}, retiredAt, harness and remove {schedule, keyFile} — switch to a new key for this account if you were given one, otherwise stop checking in to this account; NOT retryable with this key); or an AI-preference denial AI_UPDATE_DISABLED / AI_DELETE_DISABLED / AI_SHARE_DISABLED (an account-wide block in Settings > Agent permissions is on; carries requiredPreference, blockedPreferences (every preference in the way; a sharing call can be blocked by two), fix (one line to relay to your person as-is: which switch or switches to turn off, and where) and settingsUrl (the link to those switches) - NOT retryable until the person turns the block off). Scopes and AI preferences compose as AND — passing one does not bypass the other. Gate codes only apply when the corresponding env flag is enabled.
- `404` — Resource not found (code: not_found).
- `429` — Rate limit exceeded (code: rate_limit_exceeded). Includes Retry-After and X-RateLimit-* headers.
- `500` — Internal server error (code: internal_error).
- `503` — The limit check itself failed, so the request was not run (code: rate_limit_unavailable). The caller did not go over a limit. Includes Retry-After.

### Comment on a task

```http
POST /tasks/{id}/comments
```

Mention an agent with agent://<id-or-slug>: it gets a mentioned item (wakes it). Other followers get commented on their next check-in. `notified` reports each, including any a guardrail refused.

**Skill CLI:** `teamyou.sh ty tasks comment <task_id> <text> [--reply-to <comment_id>]`

**Parameters:**

- `id` (path, required) — string — Task: the task's id or its key (e.g. `TASK-12`).
- `Idempotency-Key` (header) — string — Makes this write safe to retry: a repeat with the same key and the same body returns the first result (with `Idempotent-Replayed: true`) and writes nothing. One key per logical write, 1–100 printable characters. A key you choose lasts 24 hours; one starting with `auto:` (derived from the request content) lasts 10 minutes. A failed write keeps nothing, so retrying it really retries. If the item the first request saved has since been removed for good at the person's request (never-save), a repeat answers 410 `item_removed` instead: do not save it again. Scoped to your API key.

**Request body:**

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `body` | string | yes | Plain text, with a little Markdown that TeamYou renders: `[text](https://…)` links and bare https:// URLs become links, `**bold**` and `` `code` `` render, and nothing else does (no headings, lists, tables or HTML). Mention an agent with agent://<id-or-slug>, your person with user://owner. — len 1..4000 |
| `inReplyToCommentId` | string | no | The comment this replies to. — len 1..∞ |

**Responses:**

- `201` — The comment, and who was notified.
- `400` — Validation error — invalid body, query, or path param (code: validation_error or invalid_json). `details` carries Zod field errors; PATCH /edges also adds `formErrors`.
- `401` — Missing, malformed, expired, or revoked API key (code: unauthorized). A revoked key whose agent has been retired answers 403 agent_retired instead.
- `403` — Forbidden. One of: api_key_user_not_found (key belongs to a user absent from this environment); client_identification_required (no recognized X-TeamYou-Client; carries skill_install_url, registerUrl, docs_url; only when TEAMYOU_GATE_REQUIRE_IDENTIFIED_CLIENT); agent_not_registered (registerUrl, skill_install_url, docs_url); skill_update_required (required_version, install_url, docs_url; possibly Deprecation/Sunset headers); client_update_nudge (a soft, relent-able staleness nudge for an agentic client below the latest release when TEAMYOU_GATE_NAG_ENABLED is on; carries verified_version, required_version, upgrade_url, ack_url, ack_token, nag_interval, nag_acks_so_far, docs_url — upgrade to end it, or fetch ack_url to relent one call at a rising cost); insufficient_scope (the API key lacks this operation’s x-teamyou-scope; carries required_scope, granted_scopes, docs_url — NOT retryable: scopes are fixed at key creation, so create a new key with the required scope instead of retrying); agent_retired (this key was revoked and its agent has been retired; carries agent {id, slug}, retiredAt, harness and remove {schedule, keyFile} — switch to a new key for this account if you were given one, otherwise stop checking in to this account; NOT retryable with this key); or an AI-preference denial AI_UPDATE_DISABLED / AI_DELETE_DISABLED / AI_SHARE_DISABLED (an account-wide block in Settings > Agent permissions is on; carries requiredPreference, blockedPreferences (every preference in the way; a sharing call can be blocked by two), fix (one line to relay to your person as-is: which switch or switches to turn off, and where) and settingsUrl (the link to those switches) - NOT retryable until the person turns the block off). Scopes and AI preferences compose as AND — passing one does not bypass the other. Gate codes only apply when the corresponding env flag is enabled.
- `404` — Resource not found (code: not_found).
- `409` — A request with this Idempotency-Key is still running (code: idempotency_in_progress). Retry shortly with the same key to get its result.
- `422` — Unprocessable, and nothing was written. secret_refused: the body contains what looks like a password, a key or token, a national ID number (such as a Social Security number) or a payment card number, which TeamYou never keeps for any agent. Carries field (where it was, such as `description` or `tasks[1].title`; null for the whole body) and kind (`api_key`, `private_key`, `password`, `card_number` or `id_number`), never the value. Take the secret out and send the write again; you can say where it is kept instead. NOT retryable unchanged. Or idempotency_key_reused: this Idempotency-Key was already used for a different request; use a new key for a new write.
- `429` — Rate limit exceeded (code: rate_limit_exceeded). Includes Retry-After and X-RateLimit-* headers.
- `500` — Internal server error (code: internal_error).
- `503` — The limit check itself failed, so the request was not run (code: rate_limit_unavailable). The caller did not go over a limit. Includes Retry-After.

### Follow a task's comment thread

```http
PUT /tasks/{id}/following
```

**Skill CLI:** `teamyou.sh ty tasks follow <task_id>`

**Parameters:**

- `id` (path, required) — string — Task: the task's id or its key (e.g. `TASK-12`).

**Responses:**

- `200` — Following.
- `400` — Validation error — invalid body, query, or path param (code: validation_error or invalid_json). `details` carries Zod field errors; PATCH /edges also adds `formErrors`.
- `401` — Missing, malformed, expired, or revoked API key (code: unauthorized). A revoked key whose agent has been retired answers 403 agent_retired instead.
- `403` — Forbidden. One of: api_key_user_not_found (key belongs to a user absent from this environment); client_identification_required (no recognized X-TeamYou-Client; carries skill_install_url, registerUrl, docs_url; only when TEAMYOU_GATE_REQUIRE_IDENTIFIED_CLIENT); agent_not_registered (registerUrl, skill_install_url, docs_url); skill_update_required (required_version, install_url, docs_url; possibly Deprecation/Sunset headers); client_update_nudge (a soft, relent-able staleness nudge for an agentic client below the latest release when TEAMYOU_GATE_NAG_ENABLED is on; carries verified_version, required_version, upgrade_url, ack_url, ack_token, nag_interval, nag_acks_so_far, docs_url — upgrade to end it, or fetch ack_url to relent one call at a rising cost); insufficient_scope (the API key lacks this operation’s x-teamyou-scope; carries required_scope, granted_scopes, docs_url — NOT retryable: scopes are fixed at key creation, so create a new key with the required scope instead of retrying); agent_retired (this key was revoked and its agent has been retired; carries agent {id, slug}, retiredAt, harness and remove {schedule, keyFile} — switch to a new key for this account if you were given one, otherwise stop checking in to this account; NOT retryable with this key); or an AI-preference denial AI_UPDATE_DISABLED / AI_DELETE_DISABLED / AI_SHARE_DISABLED (an account-wide block in Settings > Agent permissions is on; carries requiredPreference, blockedPreferences (every preference in the way; a sharing call can be blocked by two), fix (one line to relay to your person as-is: which switch or switches to turn off, and where) and settingsUrl (the link to those switches) - NOT retryable until the person turns the block off). Scopes and AI preferences compose as AND — passing one does not bypass the other. Gate codes only apply when the corresponding env flag is enabled.
- `404` — Resource not found (code: not_found).
- `429` — Rate limit exceeded (code: rate_limit_exceeded). Includes Retry-After and X-RateLimit-* headers.
- `500` — Internal server error (code: internal_error).
- `503` — The limit check itself failed, so the request was not run (code: rate_limit_unavailable). The caller did not go over a limit. Includes Retry-After.

### Unfollow a task's comment thread

```http
DELETE /tasks/{id}/following
```

Stops commented items for this thread until you follow again.

**Skill CLI:** `teamyou.sh ty tasks unfollow <task_id>`

**Parameters:**

- `id` (path, required) — string — Task: the task's id or its key (e.g. `TASK-12`).

**Responses:**

- `200` — Not following.
- `400` — Validation error — invalid body, query, or path param (code: validation_error or invalid_json). `details` carries Zod field errors; PATCH /edges also adds `formErrors`.
- `401` — Missing, malformed, expired, or revoked API key (code: unauthorized). A revoked key whose agent has been retired answers 403 agent_retired instead.
- `403` — Forbidden. One of: api_key_user_not_found (key belongs to a user absent from this environment); client_identification_required (no recognized X-TeamYou-Client; carries skill_install_url, registerUrl, docs_url; only when TEAMYOU_GATE_REQUIRE_IDENTIFIED_CLIENT); agent_not_registered (registerUrl, skill_install_url, docs_url); skill_update_required (required_version, install_url, docs_url; possibly Deprecation/Sunset headers); client_update_nudge (a soft, relent-able staleness nudge for an agentic client below the latest release when TEAMYOU_GATE_NAG_ENABLED is on; carries verified_version, required_version, upgrade_url, ack_url, ack_token, nag_interval, nag_acks_so_far, docs_url — upgrade to end it, or fetch ack_url to relent one call at a rising cost); insufficient_scope (the API key lacks this operation’s x-teamyou-scope; carries required_scope, granted_scopes, docs_url — NOT retryable: scopes are fixed at key creation, so create a new key with the required scope instead of retrying); agent_retired (this key was revoked and its agent has been retired; carries agent {id, slug}, retiredAt, harness and remove {schedule, keyFile} — switch to a new key for this account if you were given one, otherwise stop checking in to this account; NOT retryable with this key); or an AI-preference denial AI_UPDATE_DISABLED / AI_DELETE_DISABLED / AI_SHARE_DISABLED (an account-wide block in Settings > Agent permissions is on; carries requiredPreference, blockedPreferences (every preference in the way; a sharing call can be blocked by two), fix (one line to relay to your person as-is: which switch or switches to turn off, and where) and settingsUrl (the link to those switches) - NOT retryable until the person turns the block off). Scopes and AI preferences compose as AND — passing one does not bypass the other. Gate codes only apply when the corresponding env flag is enabled.
- `404` — Resource not found (code: not_found).
- `429` — Rate limit exceeded (code: rate_limit_exceeded). Includes Retry-After and X-RateLimit-* headers.
- `500` — Internal server error (code: internal_error).
- `503` — The limit check itself failed, so the request was not run (code: rate_limit_unavailable). The caller did not go over a limit. Includes Retry-After.
