# dsh-self-improve configuration reference

Technical reference for `@aiwayds/dsh-self-improve`: settings keys, gate semantics, the `/improve-review` command, the trigger engine, the jev decision layer, on-disk files, and the red lines. Facts below are pinned to the source on `main` (checked 2026-12-21, package version 0.3.3).

简体中文版：[configuration.zh.md](configuration.zh.md)

## Settings namespace

The plugin projects its config into the `dsh-self-improve` settings namespace (same spelling the settings page and `cordis.patch.yml` use). **Three keys, all volatile** — the host hands the plugin live references and swaps them in place on a settings-page edit, so most flips take effect on the next turn end or command call.

| Key | Default | Meaning |
|---|---|---|
| `improveLoop` | `off` | The loop master gate: `off` \| `shadow` \| `on`. Any value that is not exactly one of the three degrades to `off` (a typo can only narrow, never widen, the loop's reach). |
| `improveJevBackend` | `''` | The jev decision layer backend. `''` = layer off (pure code paths); `zen` = the opencode-zen free tier. |
| `improveJevModel` | `''` | Pinned decision model id. `''` is a sentinel that resolves to the backend default at call time (`zen` → `jev-1.13-free`). |

Example `cordis.patch.yml` mount (the bundle patch registers the plugin under the stable id `dsh-self-improve`):

```yaml
- insert:
    - id: dsh-self-improve
      name: '@aiwayds/dsh-self-improve'
```

Set keys on that entry (e.g. `improveLoop: 'on'`).

## Gate semantics (`improveLoop`)

| Gate | Firehose listeners | Action ledger | Feeding |
|---|---|---|---|
| `off` (default) | **Not registered** — byte-for-byte host behavior (guard test pinned) | — | — |
| `shadow` | Registered | One row per signal | **Never** |
| `on` | Registered | One row per signal + one row per feed outcome (accepted/duplicates/rejected) | `feedObservations(obs, { actor: 'dsh-self-improve' })`, one batch per turn end (never per event) |

- **Boot-time `off` = the zero guard.** `apply()` returns before any firehose listener, any peer probe, and any filesystem touch — the guard test pins "zero listeners after apply". Arming from a boot-time `off` always needs a dsh reload; that is the price of the zero-listener guarantee.
- **Hot flips.** `shadow` ↔ `on` switches on the next event (every event re-reads the live gate). Flipping **into** `off` mid-session keeps the already-registered listeners but makes them inert (they re-read the gate per event and exit).
- **Peer degradation.** topics-memory is an optional peer. Absent/unloadable peer is a sticky per-process outcome: collection keeps running, feeding is skipped, one throttled `feed-degraded` row lands in the ledger per key — no retry storm, no backfill.
- **Fail-open is hard-coded** (no key): every loop lane is async, fire-and-forget, and swallows its own errors. A broken feed, ledger, or command costs telemetry, never session function.

## `/improve-review` command reference

Registered under **every** gate (it is a human-initiated surface and only acts when invoked). Under `off` the queue is always empty, draft generation is refused (and ledgered), and mutations are refused.

| Command | What it does |
|---|---|
| `/improve-review` | Queue list: skill drafts + peer hint lessons + jev retire-review suggestions (if any) |
| `/improve-review show <id>` | Full text + evidence summary (machine-assembled always; LLM pro/con one-liners when available, cached per id+digest) |
| `/improve-review approve <id>` | Skill → install into `~/.dsh/skills/<name>/`; lesson → hint becomes established (runs the jev contradiction check first: warnings never block, human review wins) |
| `/improve-review reject <id>` | Skill → draft archived under `.archived/`; lesson → removed; an installed auto skill with no draft → retire uninstall (archived backup, rollback-able; hand-written skills are never touched) |
| `/improve-review draft` | Manual draft: last-7-days action-ledger signals → `SKILL.md` draft (self-check gate, then the jev quality gate). Manual drafts skip the trigger engine but pass all other gates |
| `/improve-review triggers` | Trigger-engine dry run: current candidates + judgment basis. Read-only, zero ledger writes |

Queue sources: skill drafts are `~/.dsh/skills-drafts/<name>/SKILL.md` files stamped `source: auto-generated` (only those queue); lesson hints are file-level reads of the peer bundle's `topics/*.md` (`type: lesson ∧ confidence: hint` — hints are display-only for approval and are never injected).

## Trigger engine (when to learn)

Turns repeated pain into one skill draft, sparingly:

- **Clustering**: action-ledger `tool-error` signals are clustered by `(toolName + errorCode)` within a sliding **7-day window** (`errorName` as fallback). A cluster with **≥3** members becomes a candidate.
- **BL-3 conjunction**: candidate ∧ (no related established lesson ∨ the established lesson is still failing). "Related" = word-surface overlap (ASCII word runs + CJK runs ≥2 chars) between the cluster key and the lessons' triggers/title; "still failing" = a failure in the window newer than the lesson's ledgered approval time.
- **Cadence**: scans ride turn/end, throttled to **≤1 scan per session per minute** (mtime-cached roster reads; not an LLM hot path). Scans with no candidates write nothing.
- **Daily fire cap**: **≤1 per day**. The engine pre-checks its own ledger (`trigger.fired` / `draft-created` rows today) and records `already-fired-today` instead of re-entering the draft lane.
- **Shadow band**: under `improveLoop=shadow` the engine still computes, but rows land as `wouldFire: true, fired: false` — no fire, no draft, no LLM call.
- **Cluster clearance**: only engine-cleared clusters may generate cluster drafts (`cluster-not-cleared` refusals are ledgered); the generation lane itself has no auto-initiation ability.

### Interruption fast lane

An `interruption-pair` signal (you interrupt the assistant, then steer) → an immediate hint-level lesson, bypassing batch distillation (gate `on` only):

- v1 minimum = a **placeholder hint** (`pending-refine`): condition = "the user interrupted the assistant at turn N", action pending cold-read refinement; the transcript itself is never written to any ledger.
- **≤3 hints per session** (the cap gates generation, not effecting); hints never participate in injection — they exist for the approval surface.
- Older peers without the lesson data plane degrade to a ledgered `seam-unavailable` row; other lanes are unaffected.

## Skill drafts and installs

Pipeline: evidence (counts only) → LLM → self-check gate → secret gate → daily cap → jev quality gate → queue.

- **LLM route**: `glm-5.3-flash` via the bigmodel coding endpoint, credential ref `ZAI_CODING_CN_API_KEY`. Outbound bodies carry counts and draft text only — never conversation transcripts.
- **Secret gate**: the full outbound body is scanned against local credential values and generic token shapes; a hit aborts the send. The response is scanned again before anything is written.
- **Self-check gate**: frontmatter parses, name is a legal host kebab-case skill name, `description`/`whenToUse`/body are present, evidence pointers exist. Fail → never queues.
- **Daily draft cap**: **≤1 per day** (counted from ledger `draft-created` rows + a drafts-area scan; over the cap the refusal is ledgered).
- **Jev quality gate** (layer enabled only): a draft answered below 0.10 never queues (archived under `.archived/<name>-<stamp>-quality` + ledgered); a failed call leaves the self-check verdict as final.
- **Install protection**: an install never overwrites an existing directory — a name collision forces the `-auto` suffix (frontmatter `name` rewritten in step); if `-auto` also exists the install is refused with a merge hint. Drafts without the `source: auto-generated` stamp are refused. Install = copy + the draft moved into `.installed/<name>-<stamp>/` as a pre-write backup (rollback pointer ledgered).
- **Reject**: the draft is archived under `.archived/`; lessons become `removed`. For an installed auto skill with no draft, `reject` retires it: the install directory moves to `.archived/<name>-<stamp>-uninstalled/` (rollback-able). Hand-written skills are never touched.

## jev decision layer (optional, default off)

A typed fail-open client over [`@aiwayds/dsh-jev-core`](https://www.npmjs.com/package/@aiwayds/dsh-jev-core). With `improveJevBackend: ''` (the default) the whole layer is skipped: **zero remote calls, zero decision rows, byte-identical pure code paths** (guard-pinned).

- **Backend**: opencode-zen free tier — endpoint `https://opencode.ai/zen/v1/systemone`, model `jev-1.13-free` (the `improveJevModel: ''` sentinel resolves there at call time).
- **Credentials**: key resolution ladder `JEV_ZEN_API_KEY` env → macOS keychain service `opencode-zen-inference`. Values go only into the Authorization header — never printed, logged, or ledgered.
- **Timeout**: 15 s per judgment. Any failure (no key / timeout / HTTP / bad response) is that judgment's fallback band with a machine outcome code — it never throws, never blocks the loop.
- **Bands**: `adopt` ≥ 0.60 · `record` 0.10–0.60 · `fallback` below (or any call failure).
- **24 h recheck window**: a prior judgment for the same target is honored without re-asking (a zen outage must not produce one fallback row per minute).

| Gate | Hookpoint | Question | adopt (≥0.60) | record (0.10–0.60) | fallback |
|---|---|---|---|---|---|
| ① Trigger cluster | before an engine fire (layer on, daily cap unspent) | "Are these N failures the same problem?" | fire | still fire (band kept) | **no fire** (noise first; the only gate where a call failure also means no fire) |
| ② Lesson contradiction | before `/improve-review approve lesson:` | "Contradicts existing established lessons?" | pass silently | warning line + pass | warning line + pass (human review wins; never blocks) |
| ③ Draft quality | after self-check, before queueing | "Good enough for the approval queue?" | queue | queue (verdict kept) | answer <0.10 → **never queues**; call failure → self-check verdict is final |
| ④ 90-day retire review | periodic slot (once per session) | installed auto skills with frontmatter `created` ≥90 days (oldest first, ≤10 per batch): "still worth keeping?" | keep | keep | answer <0.10 → queue suggestion "retire review" (**never auto-uninstalls**); call failure → no suggestion |

Human verdict: a queued retire suggestion is decided by a person — `reject skill:<name>` (when no draft exists) performs the retire uninstall described above; the suggestion clears itself after that disposal or a new adopt row.

### Approval evidence summary

`/improve-review show skill:<name>` adds LLM pro/con one-liners on top of the machine-assembled evidence (distilled `glm-5.3-flash` route, `ZAI_CODING_CN_API_KEY`, 15 s timeout, each line capped at 200 chars). Cached in `meta/improve-summaries.jsonl` keyed by id+content digest to prevent repeat calls; any failure falls back to the machine summary verbatim. This route is separate from the jev layer and does not consume its budget.

## Signals (what gets collected)

Five active signals, all whitelist-shaped (features only, never raw text):

| # | Signal | Seam | Stored features |
|---|---|---|---|
| 1 | `tool-error` | firehose `tool/call` (callId → name) + `tool/result` isError | toolName / errorName / errorCode / turn; `error.reason` is not stored |
| 2 | `turn-end-negative` | `turn/end` reason ∈ {error, max-tokens, aborted} | reason / errorCode / cancelKind / turn; message text is not stored |
| 3 | `repeat-call` | eavesdrops the host `dsh-repeat-tool-reminder` injected message | toolName × count parsed from its bounded summary metadata; unparsable → counted once |
| 4 | `interruption-pair` | aborted turn/end (or interrupted assistant message) + next human message | occurrence + turn position + trigger marker only |
| 5 | `unused-injection` | periodic (≤1 per session, first turn end; dsh-cron friendly) | peer usage aggregate (30-day window): slugs with hits ≥1 and opens = 0, top ≤20 by hits |

## Files on disk

| Path | What |
|---|---|
| `<bundle root>/meta/improve-actions.jsonl` | The action ledger: signal rows, feed outcomes, degradation rows, review rows (with rollback pointers), trigger rows, hint rows. Field-whitelisted typed literals; compacts to the newest three quarters past **512 KB**; write failures are silent. Refusal codes ledger even under `off` (human-initiated refusals count; reads do not) |
| `<bundle root>/meta/improve-decisions.jsonl` | jev decision ledger: `{ at, gate, ref, digest, probability?, band, outcome, latencyMs? }` — bounded ref ids and digests only, never the judged text |
| `<bundle root>/meta/improve-summaries.jsonl` | Evidence-summary cache (`{ at, id, digest, pro, con }`) |
| `~/.dsh/skills-drafts/<name>/SKILL.md` | Draft area (isolated from hand-written skills) |
| `~/.dsh/skills/<name>/` | Install target (never overwrites an existing directory) |
| `~/.dsh/skills-drafts/.installed/<name>-<stamp>/`, `.archived/…` | Pre-write backups and archives (rollback pointers live in the action ledger) |

The bundle root follows the topics-memory resolution: `$DSH_TOPICS_HOME` → `$DSH_HOME/topics` → `~/.dsh/topics`.

## Red lines

1. The fast lane makes zero remote calls by default; fail-open is hard-coded (no key).
2. The secret gate is mandatory: local credential refs + generic token shapes scanned out of every outbound LLM body; responses re-scanned before write.
3. Auto-written assets are always identifiable (`source: auto-generated` machine stamp) and revertible (archive + uninstall + rollback pointers).
4. Conversation text never leaves the process — field whitelists only (tool-call arguments, user/assistant bodies, error reasons, reminder contents never cross the process boundary; guard tests pin this with transcript-bearing mock events).
5. The jev decision ledger stores bounded ids and digests, never the judged text.

## Pure-local mode

Every part of the loop is GitHub-free: signals from the local firehose, lessons/drafts in local bundles and directories, decision ledgers in local `meta/`. GitHub appears only in topics-memory's **optional** sync feature — with no sync configured (or onboarded local-only) the setup is purely local. The regression test `test/pure-local.test.mjs` pins the full local path: observe → feed → hint lesson lands → established.

Second-machine checklist:

1. Install `@aiwayds/dsh-topics-memory` (≥0.24.0) + `@aiwayds/dsh-self-improve` (both npm latest) into the profile.
2. Add the `dsh-self-improve` mount entry to the profile `cordis.patch.yml` with `improveLoop: 'on'` (`improveJevBackend` may stay empty = pure-code judgments).
3. Configure topics-memory's distillation model routing (for lesson extraction); do **not** configure GitHub sync.
4. The zen keychain credential is optional — without it the jev gates fail-open to pure code and the loop keeps running.

Note: if a machine's bundle **is** sync-configured, loop outputs ride along with the (private) repo sync; to keep one machine's outputs local, reset that bundle with `/topics onboard` in local-only mode.

## Requirements

- dsh peer packages `>=0.3.0-rc.1 <0.4.0` (commands / session / settings / skill / tools / util-values), cordis `^4.0.2`, topics-memory `>=0.24.0` (optional), `@aiwayds/dsh-jev-core ^0.2.0` (shipped in the tarball).
- Node `^24.22.3 || >=26.13.1`.
