# 1000. The package is deprecated for ASP.NET Core Data Protection's own APIs

- **Status:** Accepted
- **Date:** 2026-12-04
- **Deciders:** the NCode.Extensions.DataProtection maintainers

## Context

The package has two capabilities. `IDataProtectorFactory<T>` creates a protector whose purpose is `typeof(T).FullName`
([DataProtectorFactory.cs](../../NCode.Extensions.DataProtection/DataProtectorFactory.cs)). `ProtectSpan` and
`UnprotectSpan` ([DataProtectorExtensions.cs](../../NCode.Extensions.DataProtection/DataProtectorExtensions.cs)) protect
a span into a buffer writer; before .NET 11 they pass plaintext through a `byte[]` that the garbage collector can copy
before it is pinned.

ASP.NET Core Data Protection has `ISpanDataProtector` from .NET 11 on. A purpose derived from a type's name changes when
the type is renamed or moved, which makes the payloads it protected unreadable.

No NCodeGroup repository references the package.
[NCodeGroup/identity#1014](https://github.com/NCodeGroup/identity/issues/1014) removed the last reference (GitHub code
search over NCodeGroup, read 2026-12-04).

## Decision

The package is deprecated and the repository archived,
as [#46](https://github.com/NCodeGroup/Extensions.DataProtection/issues/46) tracks. 1.0.2 is the last release:
unchanged code and target frameworks, with a deprecation notice opening `README.md`, the package readme and the package
description.

The replacements:

- For span-to-buffer protection, `ISpanDataProtector` (.NET 11 and later). On earlier .NET,
  `IDataProtector.Protect(byte[])` and `Unprotect(byte[])` read and write the same payloads.
- For a component's own protector, `IDataProtectionProvider.CreateProtector` with an explicit, stable purpose string, or
  a keyed service that registers that protector. Passing the full name of `T` as a literal keeps reading what
  `IDataProtectorFactory<T>` protected.

A package owner deprecates every version on nuget.org as legacy, naming
`Microsoft.AspNetCore.DataProtection.Abstractions` as the alternative; no version is unlisted or deleted. Open issues
and pull requests are closed as not planned.

## Options considered

- Keep maintaining it: no NCodeGroup consumer exists, and the framework covers both capabilities.
- `[Obsolete]` on the public API in 1.0.2: a consumer building with warnings as errors fails on the upgrade, and 1.0.2 is
  meant for every consumer.
- Unlist the versions: it hides the package and its notice from people searching for it, and gains nothing deprecation
  does not.
- Drop target frameworks in 1.0.2: it strands consumers on them.

Deprecation with notices wins.

## Consequences

- No version gets fixes, security fixes included.
- Consumers move to the replacements, and keep their payloads readable by keeping the purpose string.
- nuget.org shows every version as deprecated.
- The archived repository stays readable.

## References

- [#46](https://github.com/NCodeGroup/Extensions.DataProtection/issues/46)
- [NCodeGroup/identity#1014](https://github.com/NCodeGroup/identity/issues/1014)
- [DataProtectorFactory.cs](../../NCode.Extensions.DataProtection/DataProtectorFactory.cs)
- [DataProtectorExtensions.cs](../../NCode.Extensions.DataProtection/DataProtectorExtensions.cs)
