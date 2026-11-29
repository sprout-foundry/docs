---
title: MCP tools
description: Every tool Sprout's MCP server offers, with its inputs and the token scope it needs.
sidebar:
  order: 1
---

Sprout's MCP server is at `/mcp` on the app's address, authenticated with an
[access token](/reference/access-tokens/) as a bearer token. A project can be
named by its id, its name, or its repository URL (from `list_projects`).

## Projects

### `list_projects`

The account's projects: id, name, repository URL, and whether its dev space is
running. **Scope:** `projects:read`. **Inputs:** none.

### `list_repos`

The repositories on your connected git hosts (GitHub, GitLab, …) and Sprout's
own, newest push first: name, repository URL, and the dev space id when there
is one. A repository is a project whether or not it has a dev space: tasks can
go on it by its URL or owner/name. **Scope:** `projects:read`. **Inputs:**
`query` (only repositories whose name contains it).

## Workspaces

### `list_workspaces`

Your workspaces (several projects worked on together, with one board across
them): each one's id, name, brief and projects, and whether it is shared with
your team. It also says whether your plan lets you make or change one.
**Scope:** `projects:read`. **Inputs:** none.

### `save_workspace`

Make a workspace, or change one: its name, its brief, and which projects it
holds (at most 20). A project is any of your projects or a repository on your
connected git hosts; a repository becomes a project when it is added.
**Scope:** `tasks:write`.

| Input | Description |
|---|---|
| `workspace` | The workspace to change (its id or name); leave it out to make a new one. |
| `name` | The name (needed to make one). |
| `brief` | What the product is and how the projects fit together (`""` clears it). |
| `add_projects` | Projects to add. |
| `remove_projects` | Projects to take out; their cards and runs stay. |
| `team` | Only when making one: share it with your team (you must be its owner or an admin). It cannot be changed afterwards. |

## Adding work

### `add_tasks`

Hand one or more tasks to a project. The first starts now if the project is
idle; the rest wait their turn in order. Returns each task's id (started) or
queue id and position (waiting). **Scope:** `tasks:write`.

| Input | Description |
|---|---|
| `project` (required) | The project. |
| `tasks` (required) | The tasks, in the order they should run. Each is a brief (a string), or an object with `brief` (what to do), `done_when` (what must be true when done), `after` (indexes of earlier tasks in this list that must finish first) and `parallel` (it touches different parts of the project, so it may run beside other parallel tasks, up to the plan's run limit). |
| `state` | `ready` (default) — they run in turn; or `shaping` — they go on the board for a person to look at, and nothing starts. |
| `feature` | A name for the feature these tasks build together: one card on the board, run in order, sharing a budget (and a branch and pull request on GitHub or GitLab). |
| `budget_credits` | A credit budget for the feature (needs `feature`). |

## Following work

### `list_tasks`

A project's board as the page shows it: its steps (newest first) and the cards
waiting their turn. A step is one piece of work shown by its latest run, with a
retry or a continuation counted as another run of the same step. Each step is in
its lane: `running`, `needs_you` (with what it needs: a `question` answered, a
`failed` run looked at, more `time`, or a `stopped` run restarted, and the
reason when there is one) or `done`. Steps you dismissed from the board are
left out unless you ask for them.
**Scope:** `tasks:read`. **Inputs:** `project` (required); `status` (only steps
whose latest run is in this [state](/concepts/tasks/#task-states)); `limit`
(1–50, default 20); `include_dismissed` (also list dismissed steps).

### `get_task`

A task's state, what it was asked, the plain-words summary of what it did, the
files it changed, where its changes landed, and the credits it used. Given a
card's queue id (from `list_tasks` or `list_open_cards`), it reads the card:
its state, kind, whole request, feature and what it waits for. A card that has
started reads as its task. **Scope:** `tasks:read`. **Inputs:** `task_id`
(required; a task id or a card's queue id).

### `get_task_diff`

The unified diff of a finished task's changes, cut at about 100 KB (with a note
when cut). **Scope:** `tasks:read`. **Inputs:** `task_id` (required).

### `get_task_logs`

The end of what the agent wrote while it worked on the task — its own report,
for when the summary isn't enough. Cut to the last 16 KB, with a note when cut.
**Scope:** `tasks:read`. **Inputs:** `task_id` (required).

### `wait_for_tasks`

Wait (up to about a minute) until any of the given tasks changes state or
finishes, then return their states. Call it again to keep waiting; use it
instead of polling `get_task`. A task that stops to ask you something counts as
finished here, so check the returned states for `needs_input` before assuming
the work is done. **Scope:** `tasks:read`. **Inputs:** `task_ids` (required,
1–50); `timeout_seconds` (1–55, default 55).

### `list_open_cards`

Your cards that are not finished, on every project: each card's id, title,
project, kind and state. **Scope:** `tasks:read`. **Inputs:** none.

## Steering work

### `steer_task`

Tell a running task something while it works: its agent reads the message at
its next step, as if you had said it. Use it to correct course, not to start
new work. A message the run does not read before it ends goes to the step's
next run. **Scope:** `tasks:write`. **Inputs:** `task_id` (required), `message`
(required; at most 8 KB).

### `retract_task_steer`

Take back a message sent with `steer_task` that the run has not read yet.
**Scope:** `tasks:write`. **Inputs:** `task_id` (required), `steer_id`
(required; from `steer_task`).

### `dismiss_task`

Clear a step that needs you (it failed, stopped or ran out of time) from the
board once it is dealt with. Nothing is deleted, a later retry brings it back,
and the project's queue no longer waits on it. **Scope:** `tasks:write`.
**Inputs:** `task_id` (required; the step's latest run).

### `cancel_task`

Stop a task that is starting or running. **Scope:** `tasks:write`. **Inputs:**
`task_id` (required).

### `retry_task`

Run a task that didn't work again, ahead of the project's queue. A task that
stopped partway (out of time) continues from the work it had done.
**Scope:** `tasks:write`. **Inputs:** `task_id` (required).

### `answer_task`

A task that stopped to ask (state `needs_input`; its question is in
`get_task`) continues with this answer. **Scope:** `tasks:write`. **Inputs:**
`task_id`, `answer` (both required).

### `move_queued`

Move a card that hasn't started (by its queue id) to `shaping` (it waits for a
person) or `ready` (it runs in turn; on an idle project it starts).
**Scope:** `tasks:write`. **Inputs:** `queue_id`, `state` (both required).

### `remove_queued`

Take a task that hasn't started out of the project's queue, by its queue id.
**Scope:** `tasks:write`. **Inputs:** `queue_id` (required).

### `start_queued`

Start a waiting task now, by its queue id — for when the queue has stopped after
a task that didn't work. On a project hosted on Sprout Foundry it never starts
beside a running task: the card is made ready instead and runs in turn. To start
drafts, use
`move_queued` with `state: ready`. **Scope:** `tasks:write`. **Inputs:**
`project`, `queue_id` (both required).

### `set_budget`

Set the credits a feature or a task may spend, including its retries, fixes and
answered continuations. When it's used up the work pauses with the reason
shown: waiting tasks in the feature don't start, and a running task's next model
call is refused. `0` removes the budget. **Scope:** `tasks:write`. **Inputs:**
`project`, `credits` (both required); `feature` or `task_id`.

### `open_change_request`

For a project on GitHub, GitLab or Codeberg, open the pull request (or merge
request) for a finished task's changes. **Scope:** `tasks:write`. **Inputs:**
`task_id` (required).

## Project settings

These change what every later task on the project does, so an agent should
change them only when you asked or agreed, and say what changed.

### `get_project_needs`

A project's needs: the services a run starts, the setup steps before it, the
checks that verify it, the network hosts it may reach and its resources, each
with where it came from (a repository file, a person, or an agent).
**Scope:** `tasks:read`. **Inputs:** `project` (required; its id, name, repository URL, or a repository from `list_repos`).

### `set_project_needs`

Change a project's needs. Each part sent replaces that part; a part left out
keeps its values. Raising the time limit, adding a network host or opening a
locked project is refused unless `confirmed_by_user` is true.
**Scope:** `tasks:write`. **Inputs:** `project` (required; its id, name, repository URL, or a repository from `list_repos`); `services`, `setup`,
`checks`, `network`, `network_mode` (`open` or `locked`), `resources`
(`time_limit_minutes`), `confirmed_by_user`.

### `get_project_agent`

A project's own additions to its tasks' agent: instructions added to every
task's prompt, skills the agent can load, MCP servers its tasks may use, the
model its tasks run on (empty is Auto) and the reasoning setting per model.
The repository's `AGENTS.md` and `.sprout/skills` are read from the checkout
as well. **Scope:** `tasks:read`. **Inputs:** `project` (required; its id, name, repository URL, or a repository from `list_repos`).

### `set_project_agent`

Change those additions. `instructions` (up to 8 KB) and `skills` (up to 8)
replace what is stored when sent, so read `get_project_agent` first. Refused
without `confirmed_by_user: true`. **Scope:** `tasks:write`. **Inputs:**
`project` (required; its id, name, repository URL, or a repository from `list_repos`); `confirmed_by_user` (required); `instructions`, `skills`,
`mcp_servers`, `model`, `reasoning`, `no_subagents`.

## Git host

Reads and actions on the project's git host (GitHub, GitLab, Forgejo), as you.
GitLab and Forgejo answer the combined check state, the lists and a request's
mergeability, and say what they do not give.

### `git_requests` and `git_request`

The project's pull (merge) requests, newest first (`state`: which to list,
default open); or one of them (`number`) with its state, branches, whether it
can be merged and why not, its reviews, its diff comments and its
conversation. **Scope:** `projects:read`.

### `git_checks` and `git_check_log`

A branch's, commit's or pull request's checks (give `ref` or `number`): the
combined state, which failed, and each check with its outcome and link; or the
failing part of their logs, ending at the failure, with secrets taken out
(`check`: only that one). **Scope:** `projects:read`.

### `git_issues` and `git_issue`

The project's issues (`state`, default open), or one issue (`number`) with its
description and comments. **Scope:** `projects:read`.

### `git_comment`, `git_rerun_checks` and `git_merge`

Post a comment on a pull request or issue (`number`, `body`; GitLab: merge
requests only); re-run the failed checks on a branch, commit or pull request
(GitHub Actions only; it can spend your CI minutes); or merge a pull request
(`number`, `head_sha` from `git_request` so a newer push is never merged unseen,
`method`). Each acts outside Sprout, so each is marked to need your approval
on every call; an MCP client that supports the mark asks you each time.
**Scope:** `tasks:write`.

## Reporting a problem

### `report_platform_issue`

Report a problem in Sprout itself — a tool that errors when it shouldn't, a
task that failed for a reason outside your project's code, or behavior that
contradicts these tools' descriptions — to the Sprout team. It's filed as a
support case on your account: you can follow it, and any reply, under
**Account → Support**. Your saved environment variable values are masked in the
report. **Scope:** any valid token. **Inputs:** `title` (required, 3–200
characters); `description` (required, 10–5000 characters: what was done, what
happened, what was expected, how to reproduce it); `project`; `task_id`.
