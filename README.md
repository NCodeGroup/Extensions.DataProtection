<!-- template:readme-header -->
<p align="center">
  <img src="NCodeGroup.png" alt="NCode Group" width="96" height="96">
</p>

<h1 align="center">NCode.Extensions.DataProtection</h1>

<p align="center">
  Extensions and utilities for ASP.NET Core Data Protection, including a type-safe IDataProtector factory and high-performance span-based protection operations.
</p>

<p align="center">
  <a href="https://www.nuget.org/packages/NCode.Extensions.DataProtection/"><img alt="NuGet version" src="https://img.shields.io/nuget/v/NCode.Extensions.DataProtection?logo=nuget"></a>
  <a href="https://www.nuget.org/packages/NCode.Extensions.DataProtection/"><img alt="NuGet downloads" src="https://img.shields.io/nuget/dt/NCode.Extensions.DataProtection?logo=nuget"></a>
  <a href="https://github.com/NCodeGroup/Extensions.DataProtection/actions/workflows/ci.yml?query=branch%3Amain"><img alt="CI" src="https://github.com/NCodeGroup/Extensions.DataProtection/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="https://www.nuget.org/packages/NCode.Extensions.DataProtection#supportedframeworks-body-tab"><img alt="Target framework" src="https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fraw.githubusercontent.com%2FNCodeGroup%2FExtensions.DataProtection%2Fmain%2FNCode.Extensions.DataProtection%2FNCode.Extensions.DataProtection.csproj&query=%2F%2FTargetFramework%20%7C%20%2F%2FTargetFrameworks&label=target&logo=dotnet&color=512BD4"></a>
  <a href="LICENSE.txt"><img alt="License" src="https://img.shields.io/github/license/NCodeGroup/Extensions.DataProtection"></a>
  <a href="https://scorecard.dev/viewer/?uri=github.com/NCodeGroup/Extensions.DataProtection"><img alt="OpenSSF Scorecard" src="https://api.scorecard.dev/projects/github.com/NCodeGroup/Extensions.DataProtection/badge"></a>
</p>
<!-- /template:readme-header -->

Issues and discussion are welcome, and code is by invitation while the design settles, as [CONTRIBUTING.md](CONTRIBUTING.md) says.

A .NET library that provides extensions and utilities for ASP.NET Core Data Protection, including a type-safe factory pattern for creating `IDataProtector` instances and high-performance span-based protection operations.

## Features

- **Type-Safe Data Protector Factory** (`IDataProtectorFactory<T>`)
  - Creates `IDataProtector` instances with purpose strings derived from generic type parameters
  - Ensures cryptographic isolation between different components automatically
  - Supports custom factory implementations for advanced scenarios

- **High-Performance Span Extensions** (`DataProtectorExtensions`)
  - `ProtectSpan<TWriter>` - Protects plaintext data using `ReadOnlySpan<byte>` input and `IBufferWriter<byte>` output
  - `UnprotectSpan<TWriter>` - Unprotects data using `ReadOnlySpan<byte>` input and `IBufferWriter<byte>` output
  - Reduces memory allocations compared to standard array-based methods
  - Leverages native `ISpanDataProtector` on .NET 11.0+ when available
  - Includes security measures like memory pinning and secure memory clearing on older frameworks

- **Dependency Injection Integration**
  - `AddDataProtectorFactory()` - Registers the open generic factory for any `IDataProtectorFactory<T>`
  - `AddDataProtectorFactory<T, TImplementation>()` - Registers a custom factory implementation for a specific type
  - Uses `TryAdd` semantics to avoid overwriting existing registrations

## Installation

Add the package to a project:

```shell
dotnet add package NCode.Extensions.DataProtection
```

## Quick start

Configure Data Protection and register the factory:

```csharp
// Configure Data Protection (your responsibility to set up the keyring)
services.AddDataProtection()
    .PersistKeysToFileSystem(new DirectoryInfo(@"c:\keys"))
    .ProtectKeysWithDpapi();

// Register the data protector factory
services.AddDataProtectorFactory();
```

Then take an `IDataProtectorFactory<T>` where a component needs a protector of its own:

```csharp
public class MyService
{
    private readonly IDataProtector _protector;

    public MyService(IDataProtectorFactory<MyService> factory)
    {
        _protector = factory.CreateDataProtector();
    }

    public string Protect(string data) => _protector.Protect(data);
    public string Unprotect(string data) => _protector.Unprotect(data);
}
```

## Usage

### Using Span Extensions

```csharp
var protector = factory.CreateDataProtector();
var writer = new ArrayBufferWriter<byte>();

// Protect data
ReadOnlySpan<byte> plaintext = "sensitive data"u8;
protector.ProtectSpan(plaintext, ref writer);

// Unprotect data
var unprotectWriter = new ArrayBufferWriter<byte>();
protector.UnprotectSpan(writer.WrittenSpan, ref unprotectWriter);
```

### Requirements

- .NET 8.0, .NET 9.0, or .NET 10.0+
- Microsoft.AspNetCore.DataProtection

### Known Limitations

#### UnprotectSpan Memory Pinning (Pre-.NET 11.0)

> ⚠️ **Security Notice**: On frameworks prior to .NET 11.0, `UnprotectSpan` cannot guarantee that sensitive plaintext data won't be copied by the garbage collector before memory pinning is applied.

When using `UnprotectSpan` on .NET 8.0, 9.0, or 10.0, the implementation:

1. Calls `IDataProtector.Unprotect()` which returns a `byte[]` containing the plaintext
2. Immediately attempts to pin the array using `GCHandle.Alloc(..., GCHandleType.Pinned)`
3. Copies the data to the destination buffer
4. Clears the memory using `CryptographicOperations.ZeroMemory()`

**The limitation**: Between steps 1 and 2, there is a brief window where the GC could relocate the plaintext array, potentially leaving copies of sensitive data in memory that cannot be cleared.

While the likelihood of this occurring is extremely low in practice, applications with strict security requirements should be aware of this limitation. The `ZeroMemory` call remains the primary security measure for clearing sensitive data.

**On .NET 11.0+**, the native `ISpanDataProtector` interface is used when available, which eliminates this limitation entirely.

## Release Notes

* v1.0.0 - Initial release
* v1.0.1 - Fix xmldoc

## Project

<!-- template:readme-project -->
- [Issues](https://github.com/NCodeGroup/Extensions.DataProtection/issues): report a bug or ask for a feature.
- [CONTRIBUTING.md](CONTRIBUTING.md): how to set up, build, test and propose a change.
- [SECURITY.md](SECURITY.md): how to report a vulnerability privately.
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), [GOVERNANCE.md](GOVERNANCE.md) and [ROADMAP.md](ROADMAP.md): how we work together, who decides, and where the project is going.
- [docs/architecture.md](docs/architecture.md) and [docs/assurance-case.md](docs/assurance-case.md): how the project is built, and why it meets its security requirements.
- [docs/decisions/](docs/decisions/README.md): the decisions behind the design, the project's and the template's.
- [docs/replies.md](docs/replies.md): the replies the maintainers post to people outside the project.
- `CHANGELOG.md`: in the Keep a Changelog format, what the product does until its first stable release, and what changed in each release from then on. The first plan creates it.
- [LICENSE.txt](LICENSE.txt): the license.
<!-- /template:readme-project -->

## License

Licensed under the Apache License, Version 2.0. See [LICENSE.txt](LICENSE.txt) for details.
