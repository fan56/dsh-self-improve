### Found it useful? [Give it a Star on GitHub](https://github.com/fan56/dsh-self-improve/stargazers) · Follow the author on [Xiaohongshu](https://xhslink.cn/o/Qf1iWPJZiM)

![Example feature preview](preview.svg)

The self-improvement loop for dsh: session signals become lessons (auto-applied, low-risk) and skill drafts (human-approved before install), with topics-memory's ledger as the input.

## Highlights

- **Default off = zero footprint.** `improveLoop: off` (the default) registers no listeners — the host behaves byte-for-byte as if the plugin were absent. `shadow` observes and writes a local ledger without feeding anything; `on` runs the full loop. `shadow` ↔ `on` flips are hot.
- **Human approval, always.** `/improve-review` is the queue: show, approve, reject, draft, triggers. Skill installs are always human-approved — no automatic path exists, and installs never overwrite hand-written skills.
- **A trigger engine with taste.** A draft only fires when the same tool failure repeats (≥3 in 7 days) and no established lesson covers it. Single failures never trigger; at most one fire per day.
- **Safe by construction.** Outbound LLM bodies are scanned for credentials and dropped on a hit; conversation text never leaves the process; every lane is fail-open.
- **Optional LLM referee (off by default).** Four jev gates — fire-worthiness, contradiction check, draft quality, 90-day retire review. Backend empty = pure code paths, zero remote calls.
- **Interrupted? That's a lesson.** Interrupt-and-steer moments land an immediate hint lesson (≤3 per session).
- **Pure-local.** No GitHub needed; topics-memory is an optional peer — absent peer degrades to ledger-only.

## Install

Requires dsh >= 0.3.0-rc.1. Copy one command.

Web:

```bash
dsh plugin --profile web add @aiwayds/dsh-self-improve
```

Desktop:

```bash
dsh plugin --profile desktop add @aiwayds/dsh-self-improve
```

Restart dsh after installing. Optional but recommended: [`@aiwayds/dsh-topics-memory`](https://www.npmjs.com/package/@aiwayds/dsh-topics-memory) (>= 0.24.0) in the same profile — the lesson ledger input.

## Turn it on

| Where | What to do |
|---|---|
| Settings page | Flip `improveLoop` in the `dsh-self-improve` namespace — `shadow` to watch first, `on` for the full loop; shadow↔on is hot, arming from boot-time `off` needs a restart |
| `cordis.patch.yml` | Add `improveLoop: 'on'` to the `dsh-self-improve` entry |
| Day to day | `/improve-review` queue · `/improve-review triggers` engine view · `/improve-review draft` manual draft |

Full configuration reference: [English](https://github.com/fan56/dsh-self-improve/blob/main/docs/configuration.md) · [简体中文](https://github.com/fan56/dsh-self-improve/blob/main/docs/configuration.zh.md)
