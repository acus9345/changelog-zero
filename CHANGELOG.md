# Changelog

All notable changes to this project are documented here. This project follows [Semantic Versioning](https://semver.org/).

## [0.1.1] - 2026-12-27

### Fixed

- A hand-written `## [Unreleased]` section keeps its heading when a release is written.
- After a release, pre-release tags such as `v2.0.0-beta.1` no longer count as newer than `v2.0.0`.
- `--bump` changes only the package's own version, not a `version` script that comes before it.
- `BREAKING CHANGE:` text that spans several lines is kept whole.
- `--write` also recognizes existing headings like `## [1.2.0](https://...)`, and refuses to add a second Unreleased section.
- The entry count includes breaking changes, and a repository without commits gets a clear message.

## [0.1.0] - 2026-10-18

### Added

- `changelog-zero` CLI: groups Conventional Commits since the last version tag into Breaking Changes, Features, Bug Fixes, Performance and Reverts, and picks the next version.
- `--write` inserts the release into `CHANGELOG.md` (Keep a Changelog layout, link definitions kept together) and refuses duplicate versions; `--bump` updates `package.json` and `package-lock.json`.
- `--history` builds a full changelog from every version tag.
- Commit, issue and compare links for GitHub, GitLab and Bitbucket.
- `--release`, `--from`, `--to`, `--style keepachangelog`, `--all`, `--tag-prefix`, `--no-links`, `--json`, `--file`, `--cwd`.
- Library API: `getCommits`, `parseCommit`, `nextVersion`, `renderRelease`, `insertRelease` and more.

[0.1.1]: https://github.com/acus9345/changelog-zero/releases/tag/v0.1.1
[0.1.0]: https://github.com/acus9345/changelog-zero/releases/tag/v0.1.0
