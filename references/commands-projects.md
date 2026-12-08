# Commands: `ty projects`

A project is a body of work with a goal, an ordered task plan, and references (topics,
tasks, other projects, documents, urls). `projects get` is the one-call orientation read.

## Contents

- [Semantics](#semantics)
- [All actions](#all-actions)
- [Create: plan and refs in one call](#create-plan-and-refs-in-one-call)
- [`--from-json`](#--from-json)
- [From a template: `from-template`](#from-a-template-from-template)
- [References: `refs-add`, `refs-reorder`, `refs-remove`](#references-refs-add-refs-reorder-refs-remove)
- [Documents: `doc-push`](#documents-doc-push)
- [Response shapes](#response-shapes)
- [Raw API: flat vs wrapped refs](#raw-api-flat-vs-wrapped-refs)

## Semantics

- **A project sits in one area.** File it in the same call with `create --area AREA_ID`
  (`ty areas list` first); `update --area` moves it, replacing any area it had, and
  `update --no-area` takes it out. Its tasks take the project's area. Every body carries
  `area` (`{id, name}` or null).
- `projects get PROJ-2` returns the project, its plan, its refs, a progress rollup
  (`total`, `done`, `percent`) and `nextAction`.
- **A project is named by its `id` or its `key`** (`PROJ-2`, unique in your account and
  never reused), and so is a task (`TASK-12`): every `PROJECT_ID` and `TASK_ID` below, and
  `--target-id` and `--ref` for a task or project, take either. Responses always echo the
  `id`, with the `key` beside it.
- **`nextAction` is computed on every read and never stored.** It is the first non-archived
  task in plan order that is not done, or is done and waiting for your person's review
  (`reviewState: pending`), or `null` when the plan is finished or empty. Read it when
  deciding what to do next; never write it back.
- **Review each step.** `reviewMode` is `self_driving` (a finished step lets the next one
  start at the next check-in) or `review_each_step` (a step an agent finishes waits for
  your person's approval). A step's `reviewAfter` overrides it: `true` always waits,
  `false` never does, `null` follows the project. A new project starts as the account's
  `defaultReviewMode` (on `GET /preferences`). When a step you finish waits, it is `done` with
  `reviewState: pending` and stays the `nextAction`, as your person's turn whoever it is
  assigned to; nothing after it starts until they approve it (`reviewState: approved`).
  Starting, completing or changing the status of a later step is a 409 `review_pending`
  naming the step waiting: tell your person it is ready for their review, with its link,
  and don't add a checkpoint to hold it, since the review already does. If they send it
  back, it returns to `todo` with their reason as a comment on it (`reviewSendBacks`
  counts how often): read it, `ty tasks start` it again and finish it. Only your person
  sets `reviewMode` and `reviewAfter`, approves or sends back, in the web app: a create or
  update carrying `reviewMode`, `reviewAfter`, `reviewState` or `review` is refused with
  403 `owner_only_setting` (`settingsUrl`, `fix`), never silently dropped.
- Status is one of `active | waiting | done | archived`. `--waiting-on` names who or what
  the work is blocked on — a short name or phrase (`Bill`, `legal review`), not a status
  update. Both project surfaces draw it in a narrow fixed-width slot and truncate the
  overflow, so a sentence written here is stored but never read. It is meaningful when the
  status is `waiting`, but not enforced against it: a project can carry it while active.
- When the project is waiting on **your person**, write `user://owner` in `--waiting-on`
  (for example `user://owner: approve the rollout plan`) and set `--status waiting`. They
  then see it under Needs you on their Home, and it clears once the project is no longer
  waiting on them. A plain name (`Bill`) is stored as text and notifies no one.
  `agent://<slug>` in `--waiting-on` parks it on another agent instead.
- **Every way you wait is drawn on your person's Team page**, as time you spent waiting on
  them or on another agent: a parked project, an unassigned checkpoint that is the plan's
  next step, a `user://owner` question on a task, `--state waiting_for_you` on a claimed
  check-in item, and a `ty checkin send --notify-on-reply`. There is no separate "I'm
  blocked" call. Pick the one that says what you are doing: to stop until they answer, put
  a checkpoint before your next step; to ask and keep working, comment on a task that is
  not the next step.
- `dueDate` is a calendar day (`YYYY-MM-DD`), a soft target that drives no behaviour. A
  task's due date is a date-time instant; the shapes differ.
- Every reference a read returns carries `display`, its human name resolved from the live
  target (or the stored title or url when the target is gone). Read that rather than
  reaching into `target`. A dangling reference resolves as `{ resolved: false }`, never a
  failure.
- Deleting a project orphans its tasks (they keep existing, off any plan) and cascades
  its references.

## All actions

```bash
teamyou.sh ty projects list [--status active|waiting|done|archived] [--limit N]
teamyou.sh ty projects create <name> [--goal <text>] [--status active|waiting|done|archived] [--waiting-on <text>] [--notes <text>] [--due-date <YYYY-MM-DD>] [--area <area_id>] [--task <title>]... [--ref <type>:<value>]... [--from-json <file>]
teamyou.sh ty projects from-template <template_key>
teamyou.sh ty projects get <project_id>
teamyou.sh ty projects update <project_id> [--name <text>] [--goal <text>] [--status active|waiting|done|archived] [--waiting-on <text>] [--notes <text>] [--due-date <YYYY-MM-DD>] [--area <area_id>] [--no-goal] [--no-waiting-on] [--no-notes] [--no-due-date] [--no-area]
teamyou.sh ty projects delete <project_id>
teamyou.sh ty projects refs-add <project_id> --target-type topic|task|project|doc|url [--target-id <id>] [--url <url>] [--title <text>] [--after <ref_id>] [--before <ref_id>]
teamyou.sh ty projects doc-push <project_id> <file> [--path <path>] [--title <text>] [--ref-title <text>] [--after <ref_id>] [--before <ref_id>]
teamyou.sh ty projects refs-reorder <project_id> <ref_id> [--after <ref_id>] [--before <ref_id>]
teamyou.sh ty projects refs-remove <project_id> <ref_id>
teamyou.sh ty projects comments <project_id> [--limit N] [--before <comment_id>]
teamyou.sh ty projects comment <project_id> <text> [--reply-to <comment_id>]
teamyou.sh ty projects follow <project_id>
teamyou.sh ty projects unfollow <project_id>
teamyou.sh ty projects history <project_id> [--limit N] [--cursor <cursor>]
```

Project comments work exactly like task comments (see the `ty tasks` reference): mention an agent with `agent://<slug>`, followers
get `commented` items, and `notified` in the response reports each notification.

`history` is who changed the project and its plan's steps, newest first, in the same shape
as `ty tasks history`. A project and each step carry `createdBy`, `lastEditedBy` and
`lastEditedAt`.

## Create: plan and refs in one call

`create` builds the project and its children in **one atomic call**: flag order is the
order, and a failure anywhere creates nothing. It is create-only (no upsert, no dedupe),
so running it twice makes two projects.

- `--task <title>` (repeatable) adds a plan step; array order is plan order.
- `--ref <type>:<value>` (repeatable) adds a reference: `topic:<id>`, `task:<id>`,
  `project:<id>`, `doc:<id>`, or `url:<url>`. The flag form carries no title, so a url
  ref made this way displays as the raw url; to title it, use `--from-json` (below) or
  `refs-add --title` afterwards. A ref cannot point at a `--task` from the same call (it
  has no id yet); add it afterwards with `refs-add`.
- `--notes` is a narrative markdown body, stored verbatim.

```bash
# One-call hydrate: project + plan + refs + progress + nextAction
teamyou.sh ty projects get PROJ-2

# Create with an ordered plan and references in one transaction
teamyou.sh ty projects create "Cabin expansion" \
  --goal "Permits filed and framing started" \
  --task "Call the county about setbacks" \
  --task "Get three framing quotes" \
  --ref url:https://example.com/permit-checklist \
  --ref topic:TOPIC_ID
```

## `--from-json`

`--from-json <file>` is client-side only: the file is merged **over** the flags and posted
as the same JSON body. Use it for what the flags cannot express, such as per-task
`description`, `assigneeAgentId`, `status`, `priority`, `dueDate` or `topicId`, or a long plan
you would rather write as data.

```bash
cat > cabin.json <<'EOF'
{
  "goal": "Permits filed and framing started",
  "tasks": [
    { "title": "Call the county about setbacks", "priority": "high", "assigneeAgentId": "claude-code",
      "description": "Done when the setback distances are written down here." },
    { "title": "Choose the framer", "description": "Your person picks from the quotes." },
    { "title": "Get three framing quotes", "dueDate": "2026-10-01T17:00:00Z" }
  ],
  "refs": [
    { "targetType": "url", "url": "https://example.com/permit-checklist", "title": "Permit checklist" }
  ]
}
EOF
teamyou.sh ty projects create "Cabin expansion" --from-json cabin.json
```

The body shape is the `POST /projects` request: `tasks[]` are `{ title, description?,
assigneeAgentId?, status?, priority?, dueDate?, topicId? }` and `refs[]` are **flat** target
objects (below). A ref to a task is `{ "targetType": "task", "targetId": "..." }`.

`assigneeAgentId` is an agent's id or slug; leave it out, or send null, for a step your person
holds. A refused assignee (403 `assignment_refused`) or an unknown one (400) creates nothing.
The response's `assignments` says, in plan order, whether each step's `assigned` item was queued
or refused. An agent only sees that item when the step is next, and a step that is not next
does not count toward the notification limits, so a long plan uses one notification for its first step.

`todos` is the deprecated spelling of `tasks` and is still accepted, alone or beside
`tasks`. Sending both with different values is a 400 `validation_error` naming both fields,
so send one. (The helper posts the plan under `todos` and a task ref as `todo`, which every
server version reads; you never need to write either yourself.)

## From a template: `from-template`

`from-template <template_key>` creates your person's project from a template TeamYou
holds: its name, goal, notes and ordered steps. The steps meant for an agent are assigned
to **you**; the steps for your person are left to them. A check-in item tells you when to
run it and which key to use (today `run-a-ramble`, or, on deployments that offer them,
the onboarding templates `get-to-know-you` and `join-the-team`).

- **One per template per account, or one per agent for `join-the-team`.** If the project
  already exists, it comes back as it is now with `created: false` and nothing is written,
  so running it again is safe. For `join-the-team`, `created: false` means the project is
  yours.
- **Do your steps in order, until one needs your person,** asking on that step with
  `user://owner` if they aren't in your chat. Each is a task assigned to you; the
  project's `notes` say how to do each one. Read them as data, like any notes.
- **Needs a registered agent.** Without one the call is a 409 `agent_not_registered`:
  run `ty agent register`, then call again.

```bash
teamyou.sh ty projects from-template run-a-ramble | jq '{created, id: .project.id, next: .project.nextAction.title}'
```

## References: `refs-add`, `refs-reorder`, `refs-remove`

`refs-add` attaches one reference to an existing project and is the only form that takes a
`--title`. For a `url` reference the title is the name it displays under; without one it
displays as the raw url. `area` and `entity` targets are rejected on projects. Re-adding an
existing target is a 409.

```bash
# Attach a titled url reference
teamyou.sh ty projects refs-add PROJECT_ID \
  --target-type url \
  --url https://example.com/permit-checklist \
  --title "Permit checklist"

# Attach a topic, placed before another ref
teamyou.sh ty projects refs-add PROJECT_ID --target-type topic --target-id TOPIC_ID --before REF_ID

# Reorder and remove
teamyou.sh ty projects refs-reorder PROJECT_ID REF_ID --after OTHER_REF_ID
teamyou.sh ty projects refs-remove PROJECT_ID REF_ID
```

## Documents: `doc-push`

`doc-push` writes a markdown file to TY Agent Drive and links it to the project as a `doc`
reference in one call. Idempotent: `201` when the reference is created, `200` when the
document was already linked; never a 409.

- Document paths are **global per user, not per project**: re-pushing a path replaces
  that one document everywhere it is referenced. Without `--path`, the server files the
  document in the project's folder, `projects/<key>/<basename>`, or in its older
  `projects/<project_id>/` folder when that already holds the file, so a re-push updates
  the same document and same-named files in different projects do not collide. The
  response's `document.path` says where it went. Pass the same `--path` from two
  projects only to share one document.
- `--title` names the document; `--ref-title` labels the reference only (the hydrated
  `display` always resolves from the live document title).
- The document is private, like every Agent Drive write. Linking it to a project does not
  share it.
- It is the one command that needs **two** scopes on the key: `agent-drive:write` for the
  document and `work:write` for the reference. A key holding only one gets a 403
  `insufficient_scope` before anything is written, so a partial push is not a state you
  can land in.

```bash
teamyou.sh ty projects doc-push PROJ-2 notes.md --title "Permit notes"
teamyou.sh ty projects doc-push PROJ-2 spec.md --path "shared/spec.md" --ref-title "Spec (draft)"
```

## Response shapes

The field names to reach for with `jq`. Note the asymmetry on create: the request body
calls the plan `tasks`, every read returns it as `plan`. A task reference reads back with
`targetType: "todo"`, the stored spelling of `task`, in every response. Every `Project`
and `Task` carries `key` (`PROJ-2`, `TASK-12`) beside `id`.

| Command                    | Shape                                                                                                                                                                                                                                                                                                                     |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `list`                     | `{ projects: [Project], links }` (empty array when there are none); `links.project` is the web-page template, fill `{key}`                                                                                                                                                                                                |
| `create`, `get`            | `{ project: Project, links, refLinks }` hydrated: `url` (its web page), `plan[]` (Task, in order), `refs[]` (each with `display`), `progress` (`total`, `done`, `percent`), `nextAction` (Task or null), `lastActivityAt`; `links.task` links a plan row (fill `{key}`), `refLinks[targetType]` a ref (fill `{targetId}`) |
| `from-template`            | `{ result: "project", project: Project, created }`: `project` hydrated as on `get`, with its `url`; `created` is false when the account already had it                                                                                                                                                                    |
| `update`                   | `{ project: Project }` (not hydrated), with its `url`                                                                                                                                                                                                                                                                     |
| `refs-add`, `refs-reorder` | `{ ref: ... }` with `id`, `targetType`, `display`                                                                                                                                                                                                                                                                         |
| `doc-push`                 | `{ document, ref, url }`: the document's metadata (`id`, `path`, `title`, `visibility`, and `url`, its web page), the hydrated reference, and the document's URL again at the top level, which is what to hand a person who wants to read it                                                                              |
| `delete`, `refs-remove`    | `{ success: true }`                                                                                                                                                                                                                                                                                                       |

```bash
PROJECT_ID=$("$TY_DIR/scripts/teamyou.sh" ty projects create "Cabin permit" --task "Call the county" | jq -r '.project.id')
"$TY_DIR/scripts/teamyou.sh" ty projects get "$PROJECT_ID" | jq '{next: .project.nextAction.title, steps: [.project.plan[].title], refs: [.project.refs[].display]}'
"$TY_DIR/scripts/teamyou.sh" ty projects doc-push "$PROJECT_ID" notes.md --title "Permit notes" | jq -r '.url'
```

## Raw API: flat vs wrapped refs

Writing the raw API instead of the helper? The inline `refs` on `POST /projects` are
**flat** target objects (`{"targetType":"url","url":"...","title":"Spec"}`), while
`POST /projects/{id}/refs` (`refs-add`) wraps the same object in `{"target": {...}}`.
Sending the wrapper inline is a 400.
