# Forge.Wasm.BrowserStorages.NewtonSoft.Json

> **Power your Blazor browser storage with Newtonsoft.Json — flexible, familiar and seamlessly integrated.**

[![NuGet](https://img.shields.io/nuget/v/Forge.Wasm.BrowserStorages.NewtonSoft.Json)](https://www.nuget.org/packages/Forge.Wasm.BrowserStorages.NewtonSoft.Json)
[![NuGet downloads](https://img.shields.io/nuget/dt/Forge.Wasm.BrowserStorages.NewtonSoft.Json)](https://www.nuget.org/packages/Forge.Wasm.BrowserStorages.NewtonSoft.Json)
[![License](https://img.shields.io/github/license/JZO001/Forge.Wasm.BrowserStorages.NewtonSoft.Json)](https://github.com/JZO001/Forge.Wasm.BrowserStorages.NewtonSoft.Json/blob/main/LICENSE)
[![.NET](https://img.shields.io/badge/.NET-8%20%7C%209%20%7C%2010%20%7C%2011-512BD4?logo=dotnet)](https://github.com/JZO001/Forge.Wasm.BrowserStorages.NewtonSoft.Json/blob/main/Forge.Wasm.BrowserStorages.NewtonSoft.Json.csproj)
[![.NET Standard](https://img.shields.io/badge/.NET%20Standard-2.0-512BD4)](https://github.com/JZO001/Forge.Wasm.BrowserStorages.NewtonSoft.Json/blob/main/Forge.Wasm.BrowserStorages.NewtonSoft.Json.csproj)
[![C#](https://img.shields.io/badge/C%23-Library-239120)](https://github.com/JZO001/Forge.Wasm.BrowserStorages.NewtonSoft.Json)
[![Blazor Server](https://img.shields.io/badge/Blazor-Server-512BD4?logo=blazor)](https://github.com/JZO001/Forge.Wasm.BrowserStorages.NewtonSoft.Json)
[![Blazor WebAssembly](https://img.shields.io/badge/Blazor-WebAssembly-512BD4?logo=blazor)](https://github.com/JZO001/Forge.Wasm.BrowserStorages.NewtonSoft.Json)
[![Newtonsoft.Json](https://img.shields.io/badge/JSON-Newtonsoft.Json-A52A2A)](https://www.nuget.org/packages/Newtonsoft.Json)
[![GitHub stars](https://img.shields.io/github/stars/JZO001/Forge.Wasm.BrowserStorages.NewtonSoft.Json?style=flat)](https://github.com/JZO001/Forge.Wasm.BrowserStorages.NewtonSoft.Json)
[![Support the project](https://img.shields.io/badge/Support%20the%20project-%E2%98%95%20Sponsor-EA4AAA)](https://github.com/JZO001/Forge.Wasm.BrowserStorages.NewtonSoft.Json#support-the-project)

Forge.Wasm.BrowserStorages.NewtonSoft.Json is an open-source JSON serialization extension for Blazor Server and Blazor WebAssembly applications. It provides a Newtonsoft.Json (Json.NET) serialization provider for [Forge.Wasm.BrowserStorages](https://github.com/JZO001/Forge.Wasm.BrowserStorages), replacing the default `System.Text.Json` provider for browser `localStorage` and `sessionStorage` through .NET dependency injection (DI).

## Features

- Newtonsoft.Json serialization and deserialization for browser storage.
- Support for both `localStorage` and `sessionStorage`.
- Integration with Blazor Server and Blazor WebAssembly (WASM).
- Simple registration through `IServiceCollection`.
- Optional singleton serializer registration.
- Reuse of the existing Forge.Wasm.BrowserStorages storage APIs without changing application-level storage calls.
- Multi-targeted .NET library released under the MIT license.

## Why Newtonsoft.Json?

Newtonsoft.Json is a widely used JSON library in the .NET ecosystem. This extension is useful when your application already uses Json.NET, relies on its serialization attributes or converters, or needs to maintain consistent serialization behavior across existing .NET components.

When switching from `System.Text.Json`, verify that previously stored JSON data remains compatible with your models and serialization settings.

## Use Cases

- Persisting user preferences and UI settings in browser local storage.
- Keeping temporary application state in browser session storage.
- Integrating existing Newtonsoft.Json-based data models into Blazor applications.
- Migrating browser storage serialization from System.Text.Json to Newtonsoft.Json.

## Supported Frameworks

The current source project targets the following frameworks. See [NuGet](https://www.nuget.org/packages/Forge.Wasm.BrowserStorages.NewtonSoft.Json) for the frameworks available in each published package version.

| Framework | Target framework moniker |
| --- | --- |
| .NET 8 | `net8.0` |
| .NET 9 | `net9.0` |
| .NET 10 | `net10.0` |
| .NET 11 | `net11.0` |
| .NET Standard 2.0 | `netstandard2.0` |

## Installing

### .NET CLI

```bash
dotnet add package Forge.Wasm.BrowserStorages.NewtonSoft.Json
```

### PackageReference

Add the following reference to your `.csproj` file, replacing `x.x.x` with the desired package version:

```xml
<PackageReference Include="Forge.Wasm.BrowserStorages.NewtonSoft.Json" Version="x.x.x" />
```

You can also install the package through the built-in NuGet Package Manager in Visual Studio.

## Setup

Register the base [Forge.Wasm.BrowserStorages](https://github.com/JZO001/Forge.Wasm.BrowserStorages) storage services before registering the Newtonsoft.Json serialization providers.

### Blazor Server — Program.cs

Add the following registrations to your existing `Program.cs`, before building the application:

```csharp
// Register asynchronous browser storage services.
builder.Services.AddForgeLocalStorageAsyncOnly();
builder.Services.AddForgeSessionStorageAsyncOnly();

// Replace the default serialization providers.
builder.Services.AddForgeLocalStorageWithNewtonsoftSerializer();
builder.Services.AddForgeSessionStorageWithNewtonsoftSerializer();
```

Browser storage access requires JavaScript interop. In server-side Blazor, do not access browser storage during prerendering; perform the initial access after interactive rendering, for example in `OnAfterRenderAsync`.

### Blazor Server — Startup.cs (legacy hosting model)

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // ... other service registrations

    services.AddForgeLocalStorageAsyncOnly();
    services.AddForgeSessionStorageAsyncOnly();

    services.AddForgeLocalStorageWithNewtonsoftSerializer();
    services.AddForgeSessionStorageWithNewtonsoftSerializer();
}
```

### Blazor WebAssembly — Program.cs

```csharp
var builder = WebAssemblyHostBuilder.CreateDefault(args);
builder.RootComponents.Add<App>("#app");

// Register browser storage services.
builder.Services.AddForgeLocalStorage();
builder.Services.AddForgeSessionStorage();

// Replace the default serialization providers.
builder.Services.AddForgeLocalStorageWithNewtonsoftSerializer();
builder.Services.AddForgeSessionStorageWithNewtonsoftSerializer();

await builder.Build().RunAsync();
```

The synchronous storage API requires `IJSInProcessRuntime`. Use the asynchronous-only base registration methods in hosting environments where it is unavailable.

### Registering Services as Singletons

If you need singleton serialization providers, use the following methods after registering the base storage services with compatible service lifetimes:

```csharp
builder.Services.AddForgeLocalStorageAsSingletonWithNewtonsoftSerializer();
builder.Services.AddForgeSessionStorageAsSingletonWithNewtonsoftSerializer();
```

Singleton registration is not recommended for most scenarios. Prefer the default registration methods unless you have a specific requirement and have verified the dependency lifetimes.

## Usage

Continue using the existing local storage and session storage service interfaces from Forge.Wasm.BrowserStorages. The registered Newtonsoft.Json provider handles serialization for typed storage operations.

See the [base library documentation](https://github.com/JZO001/Forge.Wasm.BrowserStorages#usage) for storage API examples.

> Browser storage is accessible to client-side code. Do not treat it as a secure vault for secrets or sensitive information.

## Related Projects

- [Forge.Yoda](https://github.com/JZO001/Forge.Yoda)
- [Forge.Security.Jwt.Service](https://github.com/JZO001/Forge.Security.Jwt.Service)
- [Forge.Security.Jwt.Service.Storage.SqlServer](https://github.com/JZO001/Forge.Security.Jwt.Service.Storage.SqlServer)
- [Forge.Security.Jwt.Client](https://github.com/JZO001/Forge.Security.Jwt.Client)
- [Forge.Security.Jwt.Client.Storage.Browser](https://github.com/JZO001/Forge.Security.Jwt.Client.Storage.Browser)
- [Forge.Wasm.BrowserStorages](https://github.com/JZO001/Forge.Wasm.BrowserStorages)

## Keywords

C#, .NET, .NET Core, .NET Standard, .NET 8, .NET 9, .NET 10, .NET 11, ASP.NET Core, Blazor, Blazor Server, Blazor WebAssembly, WASM, WebAssembly, Newtonsoft.Json, Json.NET, JSON serialization, JSON deserialization, localStorage, sessionStorage, browser storage, client-side storage, dependency injection, NuGet.

## License

This project is licensed under the [MIT License](LICENSE).

## Support the Project

**Forge.Wasm.BrowserStorages.NewtonSoft.Json** is developed and maintained independently and provided free of charge.

If this library saves you development time, helps your business, or makes your daily work easier, please consider giving the repository a ⭐ on GitHub.

- ⭐ [Star the repository on GitHub](https://github.com/JZO001/Forge.Wasm.BrowserStorages.NewtonSoft.Json)
- 💬 Share your feedback and experiences
- 🐛 [Report bugs and suggest improvements](https://github.com/JZO001/Forge.Wasm.BrowserStorages.NewtonSoft.Json/issues)
- 📢 Recommend the library to other developers
- ☕ Consider sponsoring its continued development

Even a simple GitHub star is a meaningful way to say thank you.

**Open source is free to use, but it is not free to create and maintain.**
