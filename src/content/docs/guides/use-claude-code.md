---
title: Use your own Claude Code
description: Run Claude Code on your dev space, signed in with your own Claude account, and let it work your project's or workspace's board.
sidebar:
  order: 5
---

If Claude Code is the agent you already use, you can run it here: in your dev
space's terminal, and as the agent that works your board's tasks. Sprout
Foundry provides the machine, your repositories, the checks and the board;
Claude Code signs in with your own Claude account, so its usage is on your
Claude plan, not on your credits. What you pay here is the dev space's
compute ([pricing](/pricing/)).

You need a Claude plan that includes Claude Code, or an Anthropic API key,
and a project (or workspace) you have opened in the Code space once, so it
has a dev space.

## 1. Install Claude Code and sign in

Open your project, choose **⋯ → Work in the code**, and open the terminal
(**Toggle Terminal** in the command palette). Then install Claude Code with
Anthropic's installer and start it:

```sh
curl -fsSL https://claude.ai/install.sh | bash
claude
```

The same steps, with a button that copies the install command, are in your
project's **Settings → Agent** once you choose Claude Code there.

In Claude Code, run `/login` and sign in with your Claude account: open the
link it prints in your browser, approve, and paste the code back if it asks
for one. To pay through the Anthropic API instead of a Claude plan, choose
your Anthropic Console account at `/login`. Sign in through `/login` either
way: board tasks use the sign-in Claude Code keeps, not variables you set in
your terminal.

Your sign-in is kept on your dev space's own disk, so it is still there after
the dev space sleeps, restarts or moves. Sprout Foundry never reads it.

### Your project's tools

Claude Code in a dev space has Sprout Foundry's tools for that project
already set up. Run `/mcp` and you'll see **platform**: it can add tasks to
your board and follow them, open a change request, and read and act on your
git host (pull requests, checks, issues), for this project only. Ask in plain
words, for example *"Add a task to the board to add a contact form, then wait
for it."*

## 2. Let Claude Code work your board

In your project's **Settings → Agent**, choose **Claude Code** and **Save**.
The model, reasoning, subagent, skill and MCP server settings are Sprout's, so
they are hidden while Claude Code is chosen, and kept for when you switch
back.

![The project's Agent settings with Claude Code chosen](../../../assets/guides/claude-code-project-agent.png)

From then on, each task on the project's board runs Claude Code in your dev
space:

- The dev space wakes for the task if it is asleep, and stays up while the
  task runs. When the board has nothing left to run, it goes back to sleep on
  its own.
- Each task works on a fresh copy of your repository at the task's branch, so
  your open files and uncommitted changes are left as they are.
- Tasks run one at a time.
- When it's done, the task shows Claude Code's answer, the change and the
  checks, and the change goes where your project's finished work goes, as it
  does with Sprout.

While it runs, the card shows what Claude Code is doing: what it says and
each tool it uses. It has less than a Sprout task otherwise: it can't stop to
ask you a question, and you can't steer it while it runs. Your project's
**Instructions** are passed to Claude Code with each task; Claude Code also
reads the repository's `CLAUDE.md`.

## 3. Use it across a workspace

A workspace's board can use Claude Code across all of its projects. Sign in
once in the workspace's dev space (the workspace's **⋯ → Work in the code**,
then as in step 1), then in the workspace's **Settings → Agent**, choose
**Claude Code**.

![The workspace's Agent settings with Claude Code chosen](../../../assets/guides/claude-code-workspace-agent.png)

Every task on the workspace's projects then runs in that dev space, with all
of the workspace's projects checked out side by side, whatever each project's
own setting says. One task may change several projects: the change to the
task's own project is the task's change, and each other project's change
becomes a finished task on that project, linked from the first, and goes
where that project's finished work goes.

On a team workspace, each person's tasks run in their own dev space, signed in
with their own Claude account.

## If a task stops

| The task says | Do this |
|---|---|
| Claude Code is not installed in your dev space | Install it (step 1) and retry the task. |
| Claude Code is not signed in in your dev space | Run `claude`, then `/login`, and retry the task. |
| You have none for it yet | Open the project (or workspace) in the Code space once, then retry. |
| Claude Code ran out of time | The change it made so far is kept; split the task or raise the project's time limit in **Settings → Task machine**. |

To go back to Sprout, choose **Sprout** in **Settings → Agent** (on a
workspace, **Each project's own**).
