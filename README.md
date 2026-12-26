<div align="center">

  # dsh-self-improve

  **The self-improvement loop for [dsh](https://github.com/deepseek-ai/deepseek-harness): session signals become lessons (auto-applied, low-risk) and skill drafts (human-approved before install) — your assistant gets better from its own mistakes.**

  [![npm version](https://img.shields.io/npm/v/@aiwayds/dsh-self-improve.svg?label=npm)](https://www.npmjs.com/package/@aiwayds/dsh-self-improve)
  [![requires dsh](https://img.shields.io/badge/dsh-%3E%3D0.3.0--rc.1-2A7BFF.svg)](https://github.com/deepseek-ai/deepseek-harness)

  [English](README.md) | [简体中文](README.zh.md)
</div>

<div align="center">
  <h3>Found it useful? <a href="https://github.com/fan56/dsh-self-improve/stargazers">Give it a Star on GitHub</a><br>Follow the author on <a href="https://xhslink.cn/o/Qf1iWPJZiM">Xiaohongshu</a></h3>
</div>

## Highlights

- **Two learning outputs, one gate.** Repeated pain becomes a skill draft you approve with `/improve-review`; low-risk lessons flow into [topics-memory](https://github.com/fan56/dsh-topics-memory) automatically. **Skill installs are always human-approved — no automatic path exists.**
- **Default off = zero footprint.** With `improveLoop: off` (the default) the plugin registers no listeners at all — the host behaves exactly as if the plugin were absent. `shadow` observes and writes a local ledger without feeding anything; `on` runs the full loop. `shadow` ↔ `on` flips are hot.
- **A trigger engine with taste.** A skill draft only fires when the same tool failure repeats (≥3 in a 7-day window) AND no established lesson covers it — a single bad experience never triggers, and the engine fires at most once per day.
- **Safe by construction.** Every outbound LLM body is scanned for credentials and dropped on a hit; conversation text never leaves the process (feature-shaped records only); every lane is fail-open — a broken loop costs telemetry, never your session.
- **Optional LLM referee, off by default.** The jev enhancement layer adds four judgment gates (fire-worthiness, contradiction check, draft quality, 90-day retire review). With `improveJevBackend: ''` (the default) the code paths are pure code with zero remote calls.
- **Interrupted? That's a lesson.** When you interrupt the assistant and steer it, an immediate hint lesson is recorded (≤3 per session) so the correction isn't lost to the next distillation batch.
- **Auto assets are revertible.** Every generated skill carries a machine-stamped `source: auto-generated` marker, installs never overwrite hand-written skills, and every install/reject keeps a rollback backup.
- **Pure-local by design.** The whole loop runs without GitHub; topics-memory is an optional peer — without it the plugin degrades gracefully to local-ledger-only.

## Install

Requires **dsh >= 0.3.0-rc.1** (the plugin's dsh peer packages target the 0.3.0 RC line) and Node `^24.22.3 || >=26.13.1`. Pick your build and copy one command.

**Web**

```bash
dsh plugin --profile web add @aiwayds/dsh-self-improve
```

**Desktop**

```bash
dsh plugin --profile desktop add @aiwayds/dsh-self-improve
```

Restart dsh after installing, then start it with `dsh --profile <your-profile>`.

Optional but recommended: install [`@aiwayds/dsh-topics-memory`](https://www.npmjs.com/package/@aiwayds/dsh-topics-memory) (>= 0.24.0) into the same profile — its ledger is the loop's lesson input. Without the peer the loop still runs locally and skips only the feeding.

## Turn it on

| Where | What to do |
|---|---|
| Settings page | Flip `improveLoop` in the `dsh-self-improve` namespace — `shadow` to watch first, `on` for the full loop. `shadow` ↔ `on` flips take effect immediately; arming from a boot-time `off` needs one dsh restart |
| `cordis.patch.yml` | Add `improveLoop: 'on'` to the `dsh-self-improve` entry of your profile patch |
| Recommended ramp | `off` → `shadow` (watch the local action ledger) → `on` |
| Day to day | `/improve-review` for the approval queue · `/improve-review triggers` to see what the engine is thinking · `/improve-review draft` for a manual draft |

## More details

- **Configuration, commands, trigger engine, jev gates, ledgers, red lines and the pure-local checklist** — [English](docs/configuration.md) · [简体中文](docs/configuration.zh.md)
- **Settings page** — the plugin projects three keys (`improveLoop` / `improveJevBackend` / `improveJevModel`) into the `dsh-self-improve` settings namespace; all three are volatile and hot-reload on edit.

<div align="center">
  <h3>Found it useful? <a href="https://github.com/fan56/dsh-self-improve/stargazers">Give it a Star on GitHub</a><br>Follow the author on <a href="https://xhslink.cn/o/Qf1iWPJZiM">Xiaohongshu</a></h3>
</div>

---

Licensed under the [Apache 2.0-NC License](./LICENSE) (identifier: LicenseRef-Apache-2.0-NC; NC = No Claude, not Non-Commercial). Source-available, not OSI-approved open source. The license text comes from [try-works/apachenc](https://github.com/try-works/apachenc) with its optional automated-agent notice removed. Copyright 2026 fan56.
