# Changelog

## [2.1.5] - 2026-12-13

### Changed

- Bump MaksIT.Core 1.6.19 and Microsoft.Extensions/AspNetCore packages to clear NU1605 downgrades and GHSA-6527-9fp8-r4x6.


## [2.1.4] - 2026-12-09

### Changed

- Single version carrier layout; strip secondary Version stamps and keep Chart/.env placeholders.


## [2.1.3] - 2026-12-09

### Changed

- Single version carrier layout; strip secondary Version stamps and keep Chart/.env placeholders.


## [2.1.2] - 2026-12-08

### Changed

- Sync RepoUtils 2.0 catalog schema (secretProviders, registry catalogs, BGP subnet+hostOctet).


## [2.1.1] - 2026-12-05

### Changed

- Bump MaksIT.Core dependency; patch release.


All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.0] - 2026-10-28

### Added
- `Result.FromActionResult` / `Result<T>.FromActionResult` - reverse of `ToActionResult` for MaksIT MVC result types.
- `Result.FromHttpResponseAsync` / `Result<T>.FromHttpResponseAsync` - parse HTTP responses in the `ToActionResult` wire shape (JSON, redirect `Location`, `ProblemDetails`).
- Package reference to `MaksIT.Core` for JSON helpers used by the HTTP parse path.

### Changed
- `RedirectResult` accepts an explicit status code; default remains 302 Found.
- README rewritten around the service <-> API <-> client round-trip (`ToActionResult` / `FromActionResult` / `FromHttpResponseAsync`).
- Pruned unused RepoUtils plugins so `utils/plugins` matches the enabled list in `scriptSettings.json`.
- Stopped packaging local `assets/badges` copies; coverage badges remain shields.io URLs in the README.

### Fixed
- `RedirectResult` now sets `StatusCode` and `Location` instead of always using `Response.Redirect` (302).
- `Result<T>.ToActionResult` passes the result status into `RedirectResult`.

## [2.0.6] - 2026-10-27

### Changed
- NuGet publish workflow: bump `actions/checkout` and `actions/setup-dotnet` to v5; use NuGet.org username `maks-it`.

## [2.0.5] - 2026-10-26

### Fixed
- `ObjectResult` no longer serializes with Pascal case when `IOptions<MaksIT.Results.Mvc.JsonOptions>` is unconfigured. Options DI always supplies that type; its default `JsonSerializerOptions` have no naming policy. Unconfigured hosts now keep the camel-case fallback (same as `AddControllers().AddJsonOptions`).

### Changed
- Updated ASP.NET Core and Microsoft.Extensions package references.
- **Tests:** migrate to **xunit.v3** **4.0** + **Microsoft Testing Platform** only (`src/global.json` `test.runner` next to the `.slnx`; no VSTest / **coverlet.collector** / **Microsoft.NET.Test.Sdk** / **xunit.runner.visualstudio**). Use **coverlet.MTP**; **TestRunner** always uses `--coverlet` (scoped to **`[MaksIT.*]*`**).
- Synced repository utilities: plugin dependency resolution, release/test engine updates, coverage collection, and vault support; documented MTP test flow in `CONTRIBUTING.md`.

## [2.0.4] - 2026-08-14

### Changed
- Updated ASP.NET Core, Microsoft.Extensions, and test SDK package references.
- Synced repository utilities: fail-fast external commands, reliable plugin success checks, and discovered plugin dependency groups.

### Removed
- Removed `Update-RepoUtils` bat and tool; utils are maintained via local copy from upstream only.

## [2.0.3] - 2026-06-28

### Added
- `Result<T>.ToActionResult()` now returns `RedirectResult` when the status code is a redirection (300-303, 307-308) and `Value` is a non-empty URL string.
- Added `MaksIT.Results.Mvc.RedirectResult` for HTTP redirect responses.

### Changed
- Updated ASP.NET Core and Microsoft.Extensions package references.

## [2.0.2] - 2026-06-02

### Changed
- Updated ASP.NET Core and Microsoft.Extensions package references.
- Migrated repository utilities to the shared engine and plugin layout; corrected engine `scriptSettings.json` paths for this repo.

## [2.0.1] - 2026-03-08

### Added
- Tests for `AddJsonOptions` integration: `ObjectResult` respects `JsonSerializerOptions.DefaultIgnoreCondition` (e.g. `WhenWritingNull`) when configured via `AddControllers().AddJsonOptions(...)`.
- Test project reorganized to mirror library structure: `ResultTests`, `ResultToActionResultTests`, and `Mvc/ObjectResultTests`.

### Fixed
- `ObjectResult` now uses the app-configured JSON options from `IOptions<JsonOptions>` when serializing response bodies; previously it always used internal defaults.
- `ObjectResult` no longer throws when `HttpContext.RequestServices` is null (e.g. in unit tests without a service provider).

## [2.0.0] - 2026-02-22

### Added
- Added contribution guidelines and documented release workflow.
- Added shared PowerShell utility modules for configuration, logging, git operations, and test execution.
- Added automation scripts for release publishing, force-amending tagged commits, and coverage badge generation.
- Added generated coverage badge assets.
- Added missing client-error factory methods for standard 4xx status codes in `Result` and `Result<T>` APIs.

### Changed
- Updated core and test dependencies, including migration to `xunit.v3`.
- Included `README.md`, `LICENSE.md`, and `CHANGELOG.md` in NuGet package content.
- Added coverage badges to the README and linked badge assets from `assets/badges/`.
- Updated solution metadata for newer Visual Studio format.
- Organized HTTP status factory methods into `Common` and `Extended Or Less Common` regions across informational, success, client-error, and server-error result files for improved readability.
- Updated package target framework to `.NET 10` (`net10.0`).

### Fixed
- Improved RFC 7807 `ProblemDetails` JSON serialization with explicit field names, deterministic output order, null omission for optional fields, and extension-data serialization.

### Removed
- Removed `.NET 8` target support; package now targets `.NET 10` only.

<!-- 
Template for new releases:

## v1.x.x

### Added
- New features

### Changed
- Changes in existing functionality

### Deprecated
- Soon-to-be removed features

### Removed
- Removed features

### Fixed
- Bug fixes

### Security
- Security improvements
-->





