# Assurance Case

This page states NCode.Extensions.DataProtection's security requirements, the threats it considers, and why the design
and the way it is built meet them. [architecture.md](architecture.md) describes the components;
[README.md](../README.md) is the user-facing summary.

## Security Requirements

- **R1.** Every protect and unprotect call goes to the `IDataProtector` the application configured: the library adds
  no cryptography, keys or key storage of its own, so its output is exactly what that protector produces.
- **R2.** `DataProtectorFactory<T>` creates each protector with `T`'s full type name as its purpose string, so data one
  component protects can't be unprotected through another component's factory.
- **R3.** An unprotect that fails, because the data was tampered with or protected under another purpose, throws the
  protector's `CryptographicException` and writes nothing to the caller's buffer.
- **R4.** Before .NET 11, the span methods pin the plaintext copy they pass to the protector, and clear the plaintext an
  unprotect returns with `CryptographicOperations.ZeroMemory` once it is written to the caller's buffer.
- **R5.** The registration methods use `TryAdd`, so an application's own `IDataProtectorFactory<T>` registration is
  never replaced.

Users must not rely on it for anything else: the key ring, its storage and its protection at rest are the application's
Data Protection configuration; the caller's buffer writer owns the plaintext it receives, and clears it itself; and
before .NET 11, the garbage collector can copy the array `IDataProtector.Unprotect` returns before the library pins
it, as the README's Known Limitations say.

## Threat Model

The library runs in its caller's process, with its caller's rights. The trust boundary is its public API: the protected
data it unprotects is untrusted, and the protector, the plaintext and the buffer writer the caller passes it are the
caller's.

| Threat | In scope | Countered by |
| --- | --- | --- |
| Tampered or forged protected data is accepted | Yes | R1 and R3: the configured protector authenticates it |
| Data protected for one component is unprotected by another | Yes | R2 |
| Plaintext lingers in managed memory after an unprotect | Partly | R4, with the limitation above |
| A library registration replaces the application's own factory | Yes | R5 |
| A tampered package reaches a consumer | Yes | Release integrity, under Evidence |
| The key ring is stolen or weakly protected at rest | No | The application's Data Protection configuration |

## Secure Design Principles Applied

- **Economy of mechanism:** three small types over ASP.NET Core Data Protection, with no cryptography of their own.
- **Fail-safe defaults:** a failed unprotect throws and writes nothing; purposes are derived from types, never empty.
- **Complete mediation:** every span call goes through the configured `IDataProtector`, which authenticates every
  payload it unprotects.
- **Least privilege:** no I/O, reflection beyond `typeof(T)`, global state or key access.
- **Open design:** the algorithms are ASP.NET Core Data Protection's, and the source is public.

## Common Weaknesses Countered

- CWE-226, Sensitive Information in Resource Not Removed Before Reuse: R4.
- CWE-345, Insufficient Verification of Data Authenticity: R1 and R3.
- CWE-668, Exposure of Resource to Wrong Sphere: R2.

## Evidence

- **Tests:** `NCode.Extensions.DataProtection.Tests` covers the factory's purpose strings and the span fallbacks'
  writes, buffer advances and exceptions, and `./build/dod.ps1` runs them.
- **Gate:** `./build/dod.ps1` builds in Release with warnings as errors
  ([ADR-0100](decisions/project-template/0100-warnings-are-errors-in-every-project.md)), runs the analyzers and the
  banned-API list in `build/BannedSymbols.txt`
  ([ADR-0102](decisions/project-template/0102-disallowed-apis-are-banned-at-build-time.md)), and runs the tests; CI runs
  the commands on every pull request.
- **Static analysis:** with `.github/workflows/codeql.yml`, which runs CodeQL on every pull request, a fork's too, or
  else CodeQL's default setup configured and analyzing at least one language, the repository ruleset blocks a pull
  request that adds a CodeQL alert at warning level or above, or a security alert of any severity
  ([ADR-0005](decisions/project-template/0005-the-default-branch-accepts-changes-only-through-pull-requests.md),
  [ADR-0030](decisions/project-template/0030-the-code-scanning-rule-is-added-only-where-codeql-analyzes-a-language.md),
  [ADR-0044](decisions/project-template/0044-a-fork-pull-request-merges-without-a-bypass.md)).
- **Review:** every change reaches the default branch through a pull request with passing CI and every conversation
  resolved, and the ruleset refuses force pushes and deletion
  ([ADR-0005](decisions/project-template/0005-the-default-branch-accepts-changes-only-through-pull-requests.md),
  [ADR-0014](decisions/project-template/0014-every-pull-request-discussion-is-remediated-and-replied-to-before-it-merges.md)).
  NCode Review reviews each pull request and approves a clean one.
- **Dependencies:** pinned, and moved by reviewed updates
  ([ADR-0008](decisions/project-template/0008-external-inputs-are-pinned-and-kept-current.md)) that wait three days for
  a new version ([ADR-0009](decisions/project-template/0009-new-dependency-versions-wait-a-cooldown.md)). Dependabot
  proposes the updates. Central package management keeps one version of each package
  ([ADR-0101](decisions/project-template/0101-central-package-management.md)).
- **Release integrity:** packages are deterministic and source-linked
  ([ADR-0130](decisions/project-template/0130-source-link-and-symbol-packages.md)). The `publish` job of the project's
  own workflow, `.github/workflows/main.yml`, pushes them to nuget.org from a published GitHub release, with an API key
  stored as a repository secret. [SECURITY.md](../SECURITY.md#verify-a-package) says how to verify a package.
- **Response:** [SECURITY.md](../SECURITY.md) defines private reporting, coordinated disclosure and credit.

## Security Reviews

[//]: # "Maintainers: record each security review, newest first: its date, who did it, what it covered (the security requirements and the trust boundary above) and what it found. The OpenSSF Best Practices gold level asks for one in the last five years."

None recorded yet.
