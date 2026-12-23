# Changelog

## [Unreleased]

### Changed

- Strip Unicode line endings and vertical tabs before logging; preserve horizontal-tab replacement and cover warning and scope regressions.
- Update Microsoft.AspNetCore.Mvc.Testing to 11.0.1 and Microsoft.CodeAnalysis.NetAnalyzers to 11.0.101.
- Simplify log-value sanitization so every nonempty value follows the same CR/LF/tab replacement path, preserving correlation propagation and log contents.
- Add regression coverage for isolated/repeated log delimiters and sanitization at both middleware logging sinks.
- Update HoneyDrunk.Transport from 0.7.3 to 0.8.0 and Microsoft.CodeAnalysis.NetAnalyzers from 10.0.403 to 11.0.100 without changing public contracts or target frameworks.

## [0.5.2] - 2026-11-05

### Changed

- Refresh NuGet dependencies and adopt upstream package releases in dependency order. Preserve target frameworks and public contracts.

| Dependency | Previous | Updated |
| --- | --- | --- |
| HoneyDrunk.Auth.AspNetCore | 0.6.1 | 0.6.2 |
| HoneyDrunk.Kernel.Abstractions | 0.8.1 | 0.8.2 |
| HoneyDrunk.Standards | 0.3.0 | 0.4.3 |
| HoneyDrunk.Standards.Tests | 0.3.0 | 0.4.3 |
| HoneyDrunk.Transport | 0.7.2 | 0.7.3 |
| HoneyDrunk.Vault.EventGrid | 0.8.1 | 0.8.2 |
| HoneyDrunk.Vault.Providers.AppConfiguration | 0.8.1 | 0.8.2 |
| HoneyDrunk.Vault.Providers.AzureKeyVault | 0.8.1 | 0.8.2 |
| Microsoft.AspNetCore.Mvc.Testing | 10.0.12 | 10.0.14 |
| Microsoft.CodeAnalysis.NetAnalyzers | 10.0.401 | 10.0.403 |

## [0.5.1] - 2026-09-26

### Changed

- Refresh stable NuGet dependencies; preserve target frameworks and HoneyDrunk public contracts.

| Dependency | Previous | Updated |
| --- | --- | --- |
| Microsoft.AspNetCore.Mvc.Testing | 10.0.5 | 10.0.12 |
| Microsoft.CodeAnalysis.NetAnalyzers | 10.0.201 | 10.0.401 |


All notable changes to the HoneyDrunk.Web.Rest repository are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

For per-release and per-package detail, see:

- [Solution changelog](HoneyDrunk.Web.Rest/CHANGELOG.md)
- [HoneyDrunk.Web.Rest.Abstractions changelog](src/HoneyDrunk.Web.Rest.Abstractions/CHANGELOG.md)
- [HoneyDrunk.Web.Rest.AspNetCore changelog](src/HoneyDrunk.Web.Rest.AspNetCore/CHANGELOG.md)





### Verified HoneyDrunk dependencies

- HoneyDrunk.Auth.AspNetCore: 0.4.0 -> 0.6.1 (verified on NuGet.org).
- HoneyDrunk.Kernel.Abstractions: 0.7.0 -> 0.8.1 (verified on NuGet.org).
- HoneyDrunk.Standards: 0.2.9 -> 0.3.0 (verified on NuGet.org).
- HoneyDrunk.Standards.Tests: 0.2.9 -> 0.3.0 (verified on NuGet.org).
- HoneyDrunk.Transport: 0.6.0 -> 0.7.2 (verified on NuGet.org).
- HoneyDrunk.Vault.EventGrid: 0.5.0 -> 0.8.1 (verified on NuGet.org).
- HoneyDrunk.Vault.Providers.AppConfiguration: 0.5.0 -> 0.8.1 (verified on NuGet.org).
- HoneyDrunk.Vault.Providers.AzureKeyVault: 0.5.0 -> 0.8.1 (verified on NuGet.org).

## [Unreleased]

### Added

- Root `CHANGELOG.md` for repository-level change tracking (2026-06-19 docs-sync remediation).

### Internal

- Onboarded Web.Rest to SonarQube Cloud (ADR-0011 D11) via a `sonarcloud` job in `pr.yml`.
- Enabled ADR-0044 Grid Review Runner request generation for repository PRs.
- Adopted HoneyDrunk.Standards / HoneyDrunk.Standards.Tests 0.2.9 for ADR-0047 testing alignment.
- Seeded the Web.Rest coverage baseline and wired the coverage baseline ratchet artifact.

## [0.5.0] - 2026-05-18 - Kernel-required request context

### Changed

- `AddRest()` now requires Kernel request context services from `AddHoneyDrunkNode()` before Web.Rest is registered.
- `CorrelationMiddleware` now requires a live Kernel `IOperationContext` and uses its `CorrelationId`; it no longer falls back to request headers or generated IDs without Kernel context.
- Consolidated duplicated `ApiResult` / `ApiResult<T>` failure factory construction while preserving public factory APIs and response shape.
- Updated Kernel.Abstractions to 0.7.0, Auth.AspNetCore to 0.4.0, Transport to 0.6.0, and Vault integration packages to 0.5.0.

## [0.4.0] - 2026-05-04 - Typed TenantId context

### Changed

- Updated `HoneyDrunk.Kernel.Abstractions` to 0.5.0 for typed `TenantId` context adoption and `HoneyDrunk.Transport` to 0.5.0.
- `RequestLoggingScopeMiddleware` now omits the `TenantId` log-scope property for Internal-tenant requests and emits the sanitized ULID string for non-Internal requests.

## [0.3.0] - 2026-04-25 - Vault and App Configuration bootstrap

### Added

- ADR-0005/0006 Web.Rest bootstrap support for env-var-driven Azure Key Vault and Azure App Configuration through `AddWebRestBootstrap()`.
- `/internal/vault/invalidate` endpoint mapping via `MapHoneyDrunkWebRestVaultInvalidationWebhook()` for Event Grid cache invalidation.
- Canary coverage for Key Vault `SecretNewVersionCreated` invalidation using `{Provider}--{Key}` secret names.

### Changed

- Updated `HoneyDrunk.Web.Rest.AspNetCore` to consume the Vault Azure Key Vault, App Configuration, and Event Grid provider packages.

## [0.2.0] - 2026-02-14 - Exception mapping and auth shaping

### Added

- Exception mapping for Kernel typed exceptions (`ValidationException` -> 400, `NotFoundException` -> 404, `ConcurrencyException` -> 409, `SecurityException` -> 403, `DependencyFailureException` -> 503).
- `JsonException` and `BadHttpRequestException` mapping to 400 Bad Request.
- `ExceptionMappingMiddleware` guard against `Response.HasStarted`.
- `CorrelationMiddleware` warning when Kernel and header correlation IDs differ.
- `RestAuthorizationResultHandler` fallback to `HttpContext.User.Identity.IsAuthenticated` and a `PolicyNotFound` authorization deny code.

### Changed

- Updated Kernel.Abstractions to 0.4.0, Transport to 0.4.0, and Auth.AspNetCore to 0.2.0.

## [0.1.0] - 2026-01-10 - Initial release

### Added

- `ApiResult` / `ApiResult<T>` result envelopes with standard status codes.
- `ApiError`, `ApiErrorCode`, `ApiErrorResponse`, `ValidationError` error types.
- `PageRequest` / `PageResult<T>` pagination primitives.
- Standard header names, media type constants, and telemetry tag constants.
- ASP.NET Core integration: `CorrelationMiddleware`, `ExceptionMappingMiddleware`, `RequestLoggingMiddleware`.
- `RestOptions` for configurable middleware behavior and fluent service registration with Kernel and Auth integration.

[Unreleased]: https://github.com/HoneyDrunkStudios/HoneyDrunk.Web.Rest/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/HoneyDrunkStudios/HoneyDrunk.Web.Rest/releases/tag/v0.5.0
[0.4.0]: https://github.com/HoneyDrunkStudios/HoneyDrunk.Web.Rest/releases/tag/v0.4.0
[0.3.0]: https://github.com/HoneyDrunkStudios/HoneyDrunk.Web.Rest/releases/tag/v0.3.0
[0.2.0]: https://github.com/HoneyDrunkStudios/HoneyDrunk.Web.Rest/releases/tag/v0.2.0
[0.1.0]: https://github.com/HoneyDrunkStudios/HoneyDrunk.Web.Rest/releases/tag/v0.1.0
