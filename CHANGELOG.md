# Changelog

## Unreleased

### Added
- npm packaged upgrade regression test (pnpm 11 strictDepBuilds, see dsh-subagent-registry#10).

### Changed
- Switch license from Apache-2.0 to Apache 2.0-NC (source-available, No Claude exclusion; see LICENSE).
- dsh `0.3.0-rc.3` host closure adaptation: the 6 `@deepseek-ai/dsh-*` peer ranges move from the bare `>=0.2.0-rc.2` floor (does not match 0.3.0-rc.3 under node-semver prerelease-tuple rules; this fails under npm's strict peer resolution beside the rc.3 host packages; whether the dsh profile installer hits this path is not verified in this repo, optional peers not exempt) to `>=0.3.0-rc.1 <0.4.0`; devDeps exact pins move to the rc.3 closure (`dsh-commands`/`dsh-session`/`dsh-settings`/`dsh-skill`/`dsh-tools`/`dsh-util-values` `0.3.0-rc.3`, `cordis` `4.2.1`, `schemastery` `3.20.1`); CI/release `SUPPORTED` and canary `PIN` move to `0.3.0-rc.3`; `package-lock.json` regenerated. engines unchanged (`^24.22.3 || >=26.13.1`), zero source changes.
- deps `@aiwayds/dsh-jev-core` `^0.1.4` -> `^0.2.0` — the published dsh-jev-core 0.2.0 (this DOES ship in the tarball, unlike the dev-only closure rides). Peer floor on topics-memory (`>=0.24.0`) already accommodates `0.26.0` — untouched.
- devDeps ride the dsh `0.2.2-rc.2` host closure: `@deepseek-ai/dsh-commands`, `dsh-session`, `dsh-settings`, `dsh-skill`, `dsh-tools`, `dsh-util-values` exact pins `0.2.2-rc.1` -> `0.2.2-rc.2`; the topics-memory devDep follows its published line `0.25.0` -> `0.26.0`. Lockfile re-resolved on the official registry. Peer floors untouched (`>=0.2.0-rc.2` already matches the new rc under the host preflight's `includePrerelease` semantics). ci.yml / release.yml already resolve the newest of `latest`/`next` with the prerelease-aware comparator — zero CI change this wave.

## 0.3.0 - 2026-11-06

### Changed
- devDeps `@deepseek-ai/*` closure ride: `0.2.1-rc.5` → `0.2.2-rc.1` (commands, session, settings, skill, tools, util-values; schemastery follows the closure `3.18.5` → `3.19.0` — the rc.1 closure peers `~3.19.0`, keeping one copy and one type graph; the exact-pinned `@deepseek-ai/cordis` devDep rides too `4.0.4` → `4.1.0` — the rc.1 members peer-demand `~4.1.0`, and the stale pin kept the test tree on the 4.0.4 line while the host closure runs 4.1.0; the peer range `^4.0.2` is unchanged). Dev-only — neither ships in the published tarball. Peer floors stay `>= 0.2.0-rc.2` (the host preflight satisfies ranges with `includePrerelease`, so the floor already matches the new rc). ci.yml already resolves the newest of the `latest`/`next` dist-tags with the prerelease-aware comparator; release.yml's leftover `sort -V` pick is now switched to the same compare (see below).
- **release.yml picks the host closure with ci.yml's prerelease-aware compare** — the leftover `sort -V` decision (which ranks an rc above a same-version stable once one lands on `latest`, so the release would ride the older rc after a stable 0.2.x lands on `latest`) is replaced by the same node comparator ci.yml uses, so the release gates against exactly the closure CI installs. Review hardening on top: the rc segments compare NUMERICALLY per dot segment (`rc.10` > `rc.2` — the plain string compare would pick the OLDER rc once an index reaches two digits; latent only, `latest` has always been a stable, and the pre-existing ci.yml copies keep the string form, so the two agree in practice today).

## 0.2.1 - 2026-11-04

### Changed

- **Relicensed to Apache-2.0** — package.json declared `MIT` but the repo shipped no LICENSE file; it now carries the full Apache License 2.0 text (appendix `Copyright 2026 fan56`) and package.json declares `Apache-2.0`. Sole author to date (fan56), so no NOTICE file is needed.
- devDeps `@deepseek-ai/*` closure ride: `0.2.1-rc.2` → `0.2.1-rc.5`, and a test-stability fix (wait for the feed ledger line instead of racing it). Dev-only — neither ships in the published tarball.

## 0.2.0 - 2026-10-18

### Added

- **Pure-local mode guarantee** — a bundle with no git remote and no sync configuration runs the full saveLesson → feed → setLessonStatus improvement loop entirely locally: two new tests pin the three-step loop, and the bundle is guaranteed to never grow a git remote. README gains a "pure-local mode" chapter (install checklist for a second machine, and how to isolate bundles that do have sync configured).

### Changed

- **0.2.1-rc.2 wave**: devDeps `@deepseek-ai/*` pins `0.2.0-rc.2` → `0.2.1-rc.2` and `@deepseek-ai/schemastery` `3.18.4` → `3.18.5` (the version the 0.2.1-rc.2 host closure ships — the dual 3.18.4/3.18.5 copies made `tsc` fail TS2742 on the exported config schema types), package-lock.json advanced against registry.npmjs.org; peer floors unchanged (pre-flight `includePrerelease` already matches 0.2.1-rc.2); CI closure tower restored to newest-of(latest,next) with a prerelease-aware compare (10-17 pin undone); verified against a 0.2.1-rc.2 closure: typecheck clean, 112/0 tests, boot smoke pass.

## 0.1.0 - 2026-10-11

Initial release: the self-improvement loop for dsh — session signals become lessons (auto-applied, low-risk) and skill drafts (human-approved before install), with topics-memory's ledger as the input.
