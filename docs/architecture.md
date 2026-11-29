# Architecture

How NCode.Extensions.DataProtection is built. [assurance-case.md](assurance-case.md) explains why the design meets its
security requirements.

## Components

NCode.Extensions.DataProtection is one package, `NCode.Extensions.DataProtection`, a thin layer over ASP.NET Core Data
Protection's `IDataProtectionProvider` and `IDataProtector`. It holds no keys and does no cryptography of its own: every
protect and unprotect call goes to the `IDataProtector` the application configured.

| Component | Role |
| --- | --- |
| `IDataProtectorFactory<T>` and `DataProtectorFactory<T>` (`DataProtectorFactory.cs`) | Create an `IDataProtector` whose purpose string is `T`'s full type name, so each component gets its own protector; `GetPurpose` is virtual for a custom purpose. |
| `DataProtectorExtensions` (`DataProtectorExtensions.cs`) | `ProtectSpan` and `UnprotectSpan`: protect a `ReadOnlySpan<byte>` into an `IBufferWriter<byte>`. On .NET 11 and later they call `ISpanDataProtector` when the protector implements it; otherwise they pin the plaintext and, after unprotecting, clear it with `CryptographicOperations.ZeroMemory`. |
| `Registration` (`Registration.cs`) | `AddDataProtectorFactory()` registers the open generic factory, and `AddDataProtectorFactory<T, TImplementation>()` a custom one, both with `TryAdd`, so an application's own registration wins. |
| `NCode.Extensions.DataProtection.Tests` | xUnit tests with Moq for the factory's purpose strings and the span fallbacks' writes, buffer advances and exceptions. |

## Design Rules

- No cryptography of its own: the keys, algorithms and key ring are ASP.NET Core Data Protection's, which the
  application configures.
- Plaintext the library copies is pinned, and the plaintext an unprotect returns is cleared once it is written to the
  caller's buffer.
- Decisions the design rests on are recorded in [decisions/](decisions/README.md).
- Warnings are errors ([ADR-0100](decisions/project-template/0100-warnings-are-errors-in-every-project.md)), and
  disallowed APIs are banned at build time
  ([ADR-0102](decisions/project-template/0102-disallowed-apis-are-banned-at-build-time.md)).
- The public API is tracked and evolves compatibly
  ([ADR-0131](decisions/project-template/0131-public-api-is-tracked-and-evolves-compatibly.md)), and each package is
  validated against the last published package
  ([ADR-0147](decisions/project-template/0147-packages-are-validated-against-the-last-published-package.md)).

## Build and Release

CI runs the project's commands on every pull request (`.github/workflows/ci.yml`). `AGENTS.md`'s Landing section
sets `release: none`, so a maintainer tags each release and publishes its GitHub release
([ADR-0016](decisions/project-template/0016-releases-are-tagged-and-published-when-their-pull-request-merges.md)
records the `tag+release` alternative). Publishing the GitHub release runs the project's own workflow,
`.github/workflows/main.yml`, whose `publish` job pushes the packages it built from the tagged commit to nuget.org.
Nerdbank.GitVersioning takes each package's version from `version.json`
([ADR-0138](decisions/project-template/0138-package-versions-come-from-version-json-through-nerdbank-gitversioning.md)).
