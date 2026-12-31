# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.6.1] - 2026-12-31

### Changed

- Composer(deps): Update fast-forward/config requirement from ^1.7.4 to ^1.7.5

  Update dependencies: `fast-forward/config`.

  ([#46](https://github.com/php-fast-forward/framework/pull/46), @dependabot[bot])

## [1.6.0] - 2026-12-28

### Added

- Add Renovate pull requests for GitHub skill-source updates, preserving caret version constraints and keeping updates subject to review. The current Changelog skill constraint remains `^0.7.1`. ([#44](https://github.com/php-fast-forward/framework/pull/44))

## [1.5.7] - 2026-12-28

### Changed

- Update the contributor skill to follow Fast Forward Changelog 0.7.x releases
  starting at 0.7.1.

  ([#42](https://github.com/php-fast-forward/framework/pull/42))

## [1.5.6] - 2026-12-23

### Changed

- Composer(deps-dev): Update llm/skills requirement from ^1.19 to ^1.21

  Update dependencies: `llm/skills`.

  ([#37](https://github.com/php-fast-forward/framework/pull/37), @dependabot[bot])

- Composer(deps-dev): Update llm/skills requirement from ^1.21 to ^1.22

  Update dependencies: `llm/skills`.

  ([#38](https://github.com/php-fast-forward/framework/pull/38), @dependabot[bot])

- Composer(deps-dev): Update llm/skills requirement from ^1.22 to ^1.23

  Update dependencies: `llm/skills`.

  ([#39](https://github.com/php-fast-forward/framework/pull/39), @dependabot[bot])

- Pin the reusable DevTools Wiki workflow to the stable v1.26.0 release so unrelated upstream commits no longer trigger SHA-only dependency updates. ([#35](https://github.com/php-fast-forward/framework/pull/35))

### Fixed

- Grant the auto-assign caller the read access needed for checkout in the shared workflow. ([#41](https://github.com/php-fast-forward/framework/pull/41))

## [1.5.5] - 2026-11-25

### Changed

- Composer(deps-dev): Update llm/skills requirement from ^1.18 to ^1.19

  Update dependencies: `llm/skills`.

  ([#33](https://github.com/php-fast-forward/framework/pull/33), @dependabot[bot])

## [1.5.4] - 2026-11-18

### Changed

- Composer(deps): Update fast-forward/config requirement from ^1.7.3 to ^1.7.4

  Update dependencies: `fast-forward/config`.

  ([#25](https://github.com/php-fast-forward/framework/pull/25), @dependabot[bot])

- GitHub Actions(deps): Bump php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml from 84e154046e07cafa6ac09a9e12434b1ff5dcb5e0 to 1d623bbe24c50b31ee808f84e0c701778ec225ac

  Update dependencies: `php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml`.

  ([#26](https://github.com/php-fast-forward/framework/pull/26), @dependabot[bot])

- GitHub Actions(deps): Bump php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml from 1d623bbe24c50b31ee808f84e0c701778ec225ac to 0dc64e8ce2a53120047c9475a016dce27ac7ecf6 in the github-actions group

  Update dependencies: `php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml`.

  ([#28](https://github.com/php-fast-forward/framework/pull/28), @dependabot[bot])

- Composer(deps-dev): Update llm/skills requirement from ^1.15 to ^1.16

  Update dependencies: `llm/skills`.

  ([#30](https://github.com/php-fast-forward/framework/pull/30), @dependabot[bot])

- Composer(deps-dev): Update llm/skills requirement from ^1.16 to ^1.17

  Update dependencies: `llm/skills`.

  ([#31](https://github.com/php-fast-forward/framework/pull/31), @dependabot[bot])

- Composer(deps-dev): Update llm/skills requirement from ^1.17 to ^1.18

  Update dependencies: `llm/skills`.

  ([#32](https://github.com/php-fast-forward/framework/pull/32), @dependabot[bot])

- Group GitHub Actions version updates in one Dependabot pull request. ([#27](https://github.com/php-fast-forward/framework/pull/27))

## [1.5.3] - 2026-10-26

### Changed

- GitHub Actions(deps): Bump php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml from 2d98b607bf832a82035ddcae3d689aef72842111 to 84e154046e07cafa6ac09a9e12434b1ff5dcb5e0

  Update dependencies: `php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml`.

  ([#23](https://github.com/php-fast-forward/framework/pull/23), @dependabot[bot])

## [1.5.2] - 2026-10-25

### Changed

- Trust Fast Forward Composer skill donors through `fast-forward/*` and register
  the framework's bundled consumer skill as a local source for synchronization.
  Allow Changelog contributor skill updates within the stable `0.4.x` release line.
  Load the project autoloader for PHPDoc checks when DevTools is installed as a
  dependency.
  Render the provider guide with supported reStructuredText instead of unavailable
  PHP domain directives.

  ([#21](https://github.com/php-fast-forward/framework/pull/21))

## [1.5.1] - 2026-10-24

### Changed

- GitHub Actions(deps): Bump php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml from 35d27ee20066fd9e234d228bb866102c64c7ef1a to 2d98b607bf832a82035ddcae3d689aef72842111

  Update dependencies: `php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml`.

  ([#19](https://github.com/php-fast-forward/framework/pull/19), @dependabot[bot])

## [1.5.0] - 2026-10-21

### Added

- Bundle the fast-forward-framework consumer skill with executable examples, optional installation guidance and Composer discovery metadata. ([#16](https://github.com/php-fast-forward/framework/pull/16))
- Restore the Fast Forward Container consumer skill from its installed Composer package through the existing development-only skill manager, alongside the configured contributor skills. ([#15](https://github.com/php-fast-forward/framework/pull/15))

### Changed

- Restore the Changelog contributor skill through the development-only Composer skill manager and its reviewed GitHub source instead of versioning generated skill copies. ([#15](https://github.com/php-fast-forward/framework/pull/15))
- Synchronize the Config consumer skill from the installed Composer dependency through an explicit trusted-package list, preserving other configured skill sources. ([#15](https://github.com/php-fast-forward/framework/pull/15))
- Require fast-forward/container ^1.10 so installed Composer dependencies supply the supported Container consumer skill alongside the runtime library. ([#15](https://github.com/php-fast-forward/framework/pull/15))
- GitHub Actions(deps): Bump php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml from c637e7f9d8ae6059b8655996e56f6d17f874792c to 35d27ee20066fd9e234d228bb866102c64c7ef1a

  Update dependencies: `php-fast-forward/dev-tools/.github/workflows/wiki-direct.yml`.

  ([#18](https://github.com/php-fast-forward/framework/pull/18), @dependabot[bot])
- Raise compatible Fast Forward dependency minimums to current stable releases, use stable DevTools and check Composer and Actions updates daily through Dependabot. ([#16](https://github.com/php-fast-forward/framework/pull/16))
- Synchronize the published Clock, Config, Container, Defer, Enum, Event Dispatcher, Fork, HTTP component, Iterators and documentation template skills through an explicit Composer trust list, requiring skill-bearing dependency versions and moving Enum to the 0.2 line. ([#15](https://github.com/php-fast-forward/framework/pull/15))

## [1.4.1] - 2026-10-20

### Changed

- Adopt Fast Forward Changelog automation through its v0 release channel and its project skill for validated contribution notes and reviewed version pull requests titled with the package name and current/next versions. Remove the legacy automatic conflict-resolution workflow now that pending changes use independent fragments. ([#13](https://github.com/php-fast-forward/framework/pull/13))
- Replace the mascot banner with contextual Dash artwork connecting framework modules and align README and documentation references. ([#9](https://github.com/php-fast-forward/framework/pull/9))
- Publish generated Wiki pages directly without tracking the Wiki as a Git submodule. ([#13](https://github.com/php-fast-forward/framework/pull/13))

### Fixed

- Allow the isolated CI status publisher to read workflow job outcomes without granting write permissions to test jobs. ([#13](https://github.com/php-fast-forward/framework/pull/13))
- Pin Wiki publication to the merged DevTools workflow so a squash merge cannot invalidate its source revision. ([#12](https://github.com/php-fast-forward/framework/pull/12))

## [1.4.0] - 2026-04-25

### Added

- Add changelog history for releases v1.0.0-v1.3.0 during dev-tools asset synchronization. (#3)
- Sync latest Fast Forward dev-tools managed assets (workflow templates, governance metadata, agents, and skills) into this repository. (#3)
- Add repository AGENTS.md for agent task orchestration and local onboarding flow.
- Add ``fast-forward/enum`` as an installed package in the framework metapackage and document its presence in package surface guidance. (#6)

### Changed

- Prefer FrameworkServiceProvider::class in framework README/docs bootstrap snippets instead of instantiating provider objects.

## [1.3.0] - 2026-03-29

### Added

- Add test attribute metadata to FrameworkServiceProviderTest.

### Changed

- Migrate framework baseline to PHP 8.3+ and refresh documentation.
- Update wiki submodule pointer.

## [1.2.1] - 2025-08-01

### Fixed

- Fix test namespace mismatches.
- Fix self-referencing factory behavior.

## [1.2.0] - 2025-08-01

### Added

- Introduce service-provider bootstrapping and registration support.

### Changed

- Finalize first production-ready version baseline.

## [1.1.0] - 2025-04-20

### Added

- Add fast-forward/iterators support and update package configuration.

## [1.0.0] - 2025-04-20

### Added

- Initial package bootstrap, foundational framework scaffolding, and baseline release metadata.


[1.6.1]: https://github.com/php-fast-forward/framework/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/php-fast-forward/framework/compare/v1.5.7...v1.6.0
[1.5.7]: https://github.com/php-fast-forward/framework/compare/v1.5.6...v1.5.7
[1.5.6]: https://github.com/php-fast-forward/framework/compare/v1.5.5...v1.5.6
[1.5.5]: https://github.com/php-fast-forward/framework/compare/v1.5.4...v1.5.5
[1.5.4]: https://github.com/php-fast-forward/framework/compare/v1.5.3...v1.5.4
[1.5.3]: https://github.com/php-fast-forward/framework/compare/v1.5.2...v1.5.3
[1.5.2]: https://github.com/php-fast-forward/framework/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/php-fast-forward/framework/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/php-fast-forward/framework/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/php-fast-forward/framework/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/php-fast-forward/framework/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/php-fast-forward/framework/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/php-fast-forward/framework/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/php-fast-forward/framework/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/php-fast-forward/framework/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/php-fast-forward/framework/releases/tag/v1.0.0
