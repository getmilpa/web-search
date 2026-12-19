# Changelog

## [0.1.0](https://github.com/getmilpa/web-search/compare/v0.3.2...v0.1.0) (2026-12-19)


### Features

* declare the capability type, because a contract nobody enumerates is never fetched ([#8](https://github.com/getmilpa/web-search/issues/8)) ([f218368](https://github.com/getmilpa/web-search/commit/f21836877505913228f8f97a55b01c4f217a1304))
* declare web:search instead of hand-writing its contract ([#2](https://github.com/getmilpa/web-search/issues/2)) ([7f1e7f0](https://github.com/getmilpa/web-search/commit/7f1e7f07f9211bc202b100dabfe5dd5d9966c4e6))
* governed web:search capability over a LAN SearXNG ([db2ae83](https://github.com/getmilpa/web-search/commit/db2ae832978061439f45ca28c71b98a3b11b5833))


### Bug Fixes

* admit every minor of milpa/command, not just 0.23 ([#6](https://github.com/getmilpa/web-search/issues/6)) ([67c444f](https://github.com/getmilpa/web-search/commit/67c444fb47637e369401e5e8fe9a907b4799657e))
* **manifest:** upgrade capability briefing, contracts, and metadata ([#17](https://github.com/getmilpa/web-search/issues/17)) ([43b0a74](https://github.com/getmilpa/web-search/commit/43b0a74f54a4bb79fd442b21c9123b9b2da47b55))
* the provider takes no constructor argument, because that slot is the host's ([#4](https://github.com/getmilpa/web-search/issues/4)) ([ded49d6](https://github.com/getmilpa/web-search/commit/ded49d620e7b1c263332fdfd604640d3958e906b))


### Miscellaneous Chores

* bootstrap the first release at 0.1.0 ([3a620b0](https://github.com/getmilpa/web-search/commit/3a620b0cf64e5eb57b814f3acd48aef045ce8efb))

## [0.3.2](https://github.com/getmilpa/web-search/compare/v0.3.1...v0.3.2) (2026-12-19)

### Bug Fixes

* Run the release guard directly when Release Please creates a release and exclude the publishing run from the wait.
* Reject incomplete checks or active workflows when the release guard times out.

## [0.3.1](https://github.com/getmilpa/web-search/compare/v0.3.0...v0.3.1) (2026-12-16)


### Bug Fixes

* **manifest:** upgrade capability briefing, contracts, and metadata ([#17](https://github.com/getmilpa/web-search/issues/17)) ([43b0a74](https://github.com/getmilpa/web-search/commit/43b0a74f54a4bb79fd442b21c9123b9b2da47b55))

## [0.3.0](https://github.com/getmilpa/web-search/compare/v0.2.1...v0.3.0) (2026-09-08)


### Features

* declare the capability type, because a contract nobody enumerates is never fetched ([#8](https://github.com/getmilpa/web-search/issues/8)) ([f218368](https://github.com/getmilpa/web-search/commit/f21836877505913228f8f97a55b01c4f217a1304))


### Bug Fixes

* admit every minor of milpa/command, not just 0.23 ([#6](https://github.com/getmilpa/web-search/issues/6)) ([67c444f](https://github.com/getmilpa/web-search/commit/67c444fb47637e369401e5e8fe9a907b4799657e))

## [0.2.1](https://github.com/getmilpa/web-search/compare/v0.2.0...v0.2.1) (2026-09-06)


### Bug Fixes

* the provider takes no constructor argument, because that slot is the host's ([#4](https://github.com/getmilpa/web-search/issues/4)) ([ded49d6](https://github.com/getmilpa/web-search/commit/ded49d620e7b1c263332fdfd604640d3958e906b))

## [0.2.0](https://github.com/getmilpa/web-search/compare/v0.1.0...v0.2.0) (2026-09-06)


### Features

* declare web:search instead of hand-writing its contract ([#2](https://github.com/getmilpa/web-search/issues/2)) ([7f1e7f0](https://github.com/getmilpa/web-search/commit/7f1e7f07f9211bc202b100dabfe5dd5d9966c4e6))

## 0.1.0 (2026-08-30)


### Features

* governed web:search capability over a LAN SearXNG ([db2ae83](https://github.com/getmilpa/web-search/commit/db2ae832978061439f45ca28c71b98a3b11b5833))


### Miscellaneous Chores

* bootstrap the first release at 0.1.0 ([3a620b0](https://github.com/getmilpa/web-search/commit/3a620b0cf64e5eb57b814f3acd48aef045ce8efb))

## [Unreleased]

### Added
- `web:search` — a governed web search capability over a LAN SearXNG, declaring
  `Externality::ThirdParty` so the session gate governs the outbound crossing.
- `extra.milpa.capability` metadata, so `capabilities:enable web-search` installs and declares it.
