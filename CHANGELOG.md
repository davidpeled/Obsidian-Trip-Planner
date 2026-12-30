# Changelog

All notable changes to this project are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project follows [Semantic Versioning](https://semver.org/).

Every merge to `main` publishes the next patch release, so each version below lists the pull requests merged since the one before it.

## [Unreleased]

## [0.1.14] - 2026-12-30

### Security
- Dependencies: minimatch 11.0.10 → 11.0.31, which fixes GHSA-p9q2-3w37-w9wr. It is a development dependency and is not in the plugin bundle.

## [0.1.13] - 2026-12-25

### Changed
- Dependencies: typescript-eslint 8.75 → 8.76 (#25).

## [0.1.12] - 2026-12-16

### Changed
- Dependencies: obsidian 1.14.4 → 1.16.0, eslint 10.16 → 10.17, typescript-eslint 8.74 → 8.75, @types/node 22 → 26.
- Replaces Dependabot PRs #22 and #23 (one release instead of two).

## [0.1.10] - 2026-12-02

### Changed
- Dependencies: eslint 9 → 10, globals 16 → 17, eslint-plugin-obsidianmd 0.5 → 0.6.
- CI: actions/checkout v7, setup-node v6, upload-artifact v7, dependency-review-action v5.
- Replaces Dependabot PRs #11, #13, #14 and #16 to #19 (one release instead of seven).

## [0.1.9] - 2026-12-02

### Added
- `.github/dependabot.yml`: weekly npm updates (minor and patch grouped) and monthly GitHub Actions updates (#10).

## [0.1.8] - 2026-12-01

### Added
- `CHANGELOG.md`, built from the merged pull request history.
- CI check `npm run check:changelog`: a pull request fails when `CHANGELOG.md` has no entry for the version in `manifest.json`.

## [0.1.7] - 2026-11-30

### Fixed
- `manifest.json`, `package.json`, `package-lock.json` and `versions.json` now carry the released version, so Obsidian sees new releases on `main` ([#8]).

### Changed
- CI fails a pull request when the version files disagree or are not above the latest release tag (`npm run check:version`); `npm run version:next` stamps the next patch version into all four files ([#8]).

## [0.1.6] - 2026-11-30

### Security
- Fixed all 20 `npm audit` findings in dev tooling (4 critical, 1 high, 15 moderate): vitest 5.1.2, happy-dom 21.0.4, esbuild 0.28.2, typescript-eslint 8.74.0, and an override for `eslint-plugin-n`. The plugin bundle has no third-party code and was unaffected ([#7]).
- New Security workflow: npm audit, PR dependency review and CodeQL, on pushes, pull requests and weekly ([#7]).

## [0.1.5] - 2026-11-29

### Added
- Each new trip gets an `AGENTS.md` guide for AI agents: what to fill in which note, and guardrails (stay in the trip folder, don't open attachments or the files in `Documents/`, don't invent details). Older trips can get one from the robot icon on their card ([#5]).
- CI can be started by hand (`workflow_dispatch`) ([#6]).

## [0.1.4] - 2026-11-11

### Fixed
- `release.spec` no longer depends on the repo's current manifest version ([#4]).

### Changed
- Version bump in `manifest.json` ([#3]).

## [0.1.3] - 2026-11-09

### Fixed
- Errors and warnings from the Obsidian plugin audit. On Obsidian 1.13 and later the settings tab uses the declarative settings API, so its settings show up in settings search; older versions keep the classic tab ([#2]).

## [0.1.2] - 2026-11-09

### Removed
- A stale Claude reviewer plugin entry in `.claude/settings.json`.

## [0.1.1] - 2026-11-09

### Added
- `CODEOWNERS` file ([#1]).

## [0.1.0] - 2026-11-09

### Added
- First release: create a trip with its overview, flights, hotels, transportation, attractions, tickets, packing and documents notes plus one note per day, and a Trips page listing every trip in the vault.

[Unreleased]: https://github.com/davidpeled/Obsidian-Trip-Planner/compare/0.1.8...HEAD
[0.1.8]: https://github.com/davidpeled/Obsidian-Trip-Planner/compare/0.1.7...0.1.8
[0.1.7]: https://github.com/davidpeled/Obsidian-Trip-Planner/releases/tag/0.1.7
[0.1.6]: https://github.com/davidpeled/Obsidian-Trip-Planner/releases/tag/0.1.6
[0.1.5]: https://github.com/davidpeled/Obsidian-Trip-Planner/releases/tag/0.1.5
[0.1.4]: https://github.com/davidpeled/Obsidian-Trip-Planner/releases/tag/0.1.4
[0.1.3]: https://github.com/davidpeled/Obsidian-Trip-Planner/releases/tag/0.1.3
[0.1.2]: https://github.com/davidpeled/Obsidian-Trip-Planner/releases/tag/0.1.2
[0.1.1]: https://github.com/davidpeled/Obsidian-Trip-Planner/releases/tag/0.1.1
[0.1.0]: https://github.com/davidpeled/Obsidian-Trip-Planner/releases/tag/0.1.0
[#1]: https://github.com/davidpeled/Obsidian-Trip-Planner/pull/1
[#2]: https://github.com/davidpeled/Obsidian-Trip-Planner/pull/2
[#3]: https://github.com/davidpeled/Obsidian-Trip-Planner/pull/3
[#4]: https://github.com/davidpeled/Obsidian-Trip-Planner/pull/4
[#5]: https://github.com/davidpeled/Obsidian-Trip-Planner/pull/5
[#6]: https://github.com/davidpeled/Obsidian-Trip-Planner/pull/6
[#7]: https://github.com/davidpeled/Obsidian-Trip-Planner/pull/7
[#8]: https://github.com/davidpeled/Obsidian-Trip-Planner/pull/8
