# Nibble Wiki

This wiki ships with the code under `wiki/`. It covers the extension points you
are most likely to touch.

## Start here

- [Adding scheduled markdown jobs](https://github.com/Vusumzi123/Nibble-agent/wiki/Adding-Scheduled-Markdown-Jobs) — create
  a prompt job in `.opencode/schedule/` and let chron turn it into a user task.
- [Chron fire listeners](https://github.com/Vusumzi123/Nibble-agent/wiki/Chron-Fire-Listeners) — attach to chron's `fire`
  and `fire:<id>` events to react to scheduled jobs.
- [How mission producers work](https://github.com/Vusumzi123/Nibble-agent/wiki/Mission-Producers) — the chron scan, gates,
  priorities, intents, and custom producers.
- [Registering generic missions](https://github.com/Vusumzi123/Nibble-agent/wiki/Registering-Generic-Missions) — add a
  mission file that the chron scan picks up.
- [Registering user tasks](https://github.com/Vusumzi123/Nibble-agent/wiki/Registering-User-Tasks) — queue work with
  `queue_add` and track it to `done/`, `blocked/`, or `failed/`.

## Two schedulers, one queue

- **Missions** (`.opencode/missions/*.md`) are child-session missions with
  candidacy, menus, level gates, and a `mission_result` contract.
- **Scheduled markdown jobs** (`.opencode/schedule/*.md`) are plain prompts. A
  due job becomes a normal user task, then runs through the same consumer.

Both feed the work queue. Chron produces; the heartbeat consumer executes.

## Source of truth

- [`README.md`](https://github.com/Vusumzi123/Nibble-agent/blob/main/README.md) — architecture and setup.
- [`docs/CHRON-SCHEDULER-PLAN.md`](https://github.com/Vusumzi123/Nibble-agent/blob/main/docs/CHRON-SCHEDULER-PLAN.md) — scheduler
  design, config, and phase history.
- [`AGENTS.md`](https://github.com/Vusumzi123/Nibble-agent/blob/main/AGENTS.md) — operating rules for agents working in this
  repo.
