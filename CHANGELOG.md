# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

### Changes

- new template https://github.com/robert-koch-institut/mex-template/releases/tag/2.5.0
- new template https://github.com/robert-koch-institut/mex-template/releases/tag/2.4.0
- new template https://github.com/robert-koch-institut/mex-template/releases/tag/2.3.1
- new template https://github.com/robert-koch-institut/mex-template/releases/tag/2.2.0

### Deprecated

### Removed

### Fixed

### Security

## [1.7.0] - 2026-11-17

### Added

- add `get-announcement` command to draft a chat announcement from github release notes
- add `update-template` command to update to the latest cookiecutter template and commit

### Changes

- new template https://github.com/robert-koch-institut/mex-template/releases/tag/2.1.0

## [1.6.1] - 2026-11-09

### Changes

- finalize support for python 3.15

## [1.6.0] - 2026-10-19

### Added

- prepare support for python 3.15

### Changes

- source emoji shortcodes from emojibase v17 (`iamcal` preset), the dataset that
  element uses, instead of googlefonts emoji-metadata
- exclude flags and regional indicators from the emoji pool

## [1.5.0] - 2026-09-09

### Added

- sphinx documentation built by `make docs` and published to github pages

### Changes

- new template https://github.com/robert-koch-institut/mex-template/releases/tag/2.0.1
- new template https://github.com/robert-koch-institut/mex-template/releases/tag/2.0.0
- new template https://github.com/robert-koch-institut/mex-template/releases/tag/1.5.0
- new template https://github.com/robert-koch-institut/mex-template/releases/tag/1.4.0

### Fixed

- drop duplicate pypi publishing step from the release workflow

## [1.4.0] - 2026-07-01

### Changes

- new template https://github.com/robert-koch-institut/mex-template/releases/tag/1.3.0
- switch to annotated tags so we can push tag and commit atomically
- updated template to https://github.com/robert-koch-institut/mex-template/commit/f970f1
- updated template to https://github.com/robert-koch-institut/mex-template/commit/26afa8
- updated template to https://github.com/robert-koch-institut/mex-template/commit/57105a
- updated template to https://github.com/robert-koch-institut/mex-template/commit/dd987e

### Fixed

- stop refreshing packages as part of release process, only lock new version of repo

## [1.3.3] - 2026-04-01

### Changes

- updated template to https://github.com/robert-koch-institut/mex-template/commit/43f715

## [1.3.2] - 2026-03-31

### Changes

- updated template to https://github.com/robert-koch-institut/mex-template/commit/efc70e

## [1.3.1] - 2026-03-31

### Changes

- updated template to https://github.com/robert-koch-institut/mex-template/commit/48ce42
- updated template to https://github.com/robert-koch-institut/mex-template/commit/808f49
- updated template to https://github.com/robert-koch-institut/mex-template/commit/0c16a6
- finalize python 3.14

## [1.3.0] - 2026-02-11

### Added

- prepare support for python 3.14
- added test suite for mex-release

### Changes

- updated template to https://github.com/robert-koch-institut/mex-template/commit/81bc5b
- updated template to https://github.com/robert-koch-institut/mex-template/commit/33ca3a

## [1.2.1] - 2026-01-23

### Changes

- updated template to https://github.com/robert-koch-institut/mex-template/commit/ad26e4

### Fixed

- re-rewrite uv.lock file on release to include the latest version number

## [1.2.0] - 2026-01-22

### Added

- finish support for python 3.11 - 3.13

## [1.1.0] - 2026-01-22

### Added

- prepare support for python 3.13

### Changes

- switch package manager from pdm to uv

## [1.0.0] - 2025-12-11

### Changes

- move from pdm scripts to standalone typer CLI
- updated template to https://github.com/robert-koch-institut/mex-template/commit/7c3e75
- updated template to https://github.com/robert-koch-institut/mex-template/commit/a67c71
- updated template to https://github.com/robert-koch-institut/mex-template/commit/6009e2
- updated template to https://github.com/robert-koch-institut/mex-template/commit/3c389d

## [0.3.5] - 2025-10-16

### Changes

- update cookiecutter template to a287d7
- rollback emoji font version to 15

### Fixed

- remove double colons from shortcode printing

## [0.3.4] - 2025-08-01

### Added

- add `get-version-emoji` command

### Changes

- update mex-template to e886ec

### Fixed

- fix release workflow auth

## [0.3.3] - 2025-05-19

### Changes

- update mex-template to ed5deb

## [0.3.2] - 2025-04-29

### Changes

- update mex-template to 716a58

## [0.3.1] - 2025-01-14

### Changes

- update mex-template to a4f25a

### Fixed

- build current version in release pipeline

## [0.3.0] - 2024-11-07

### Added

- automated setup of commit signing

### Changes

- bump cookiecutter template to 6c467f
- refactor directory structure of mex-release

## [0.2.0] - 2024-06-14

### Added

- pdm release plugin

### Security
