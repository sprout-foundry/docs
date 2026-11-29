---
title: Runners
description: Your own machine hosting your dev spaces.
sidebar:
  order: 4
---

A **runner** is a machine of yours that hosts your **dev spaces**: the machine
the Developer workspace and its agent work on. By default dev spaces run on
our machines. On paid plans you can link a machine of your own with
`sprout runner` — see [Use your own machine as a runner](/guides/own-runner/).

Tasks always run on our machines, each in its own isolated workspace.

## Where a dev space runs

Under **Account settings → Runners**, **Where dev spaces run** decides where a
new dev space starts: **My runner when it's online** (the default; our
machines otherwise), **Platform machines**, or **Only my runner** (with no
runner online, a new dev space can't start). A runner of your own
can't reach the git server where **projects Sprout hosts** live, so keep those
on our machines.

## How your runner isolates work

Your runner runs dev spaces in one of three modes, chosen on the machine with
`sprout runner mode`:

| Mode | What it does |
|---|---|
| `container` (default) | Each dev space runs in a hardened container. |
| `native` | Your own toolchains, under the operating system's sandbox (Seatbelt on macOS, bubblewrap on Linux). |
| `bare-metal` | Your own toolchains with no sandbox — the work has your full user access. Choose it deliberately. |

## Capacity and status

A runner reports in every 30 seconds. It shows as **online**, **busy** while
it's running dev spaces, and **offline** when it hasn't reported for two
minutes. The Free plan can't link a runner; the paid plans
allow one or more — see the [pricing page](/pricing/).
