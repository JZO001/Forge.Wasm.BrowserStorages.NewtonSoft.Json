# Forge.Wasm.BrowserStorages.NewtonSoft.Json
Forge.Wasm.BrowserStorages.NewtonSoft.Json is a library extension that provides a Newtonsoft.Json serialization provider for the Forge.Wasm.BrowserStorages library.


## Installing

To install the package add the following line to you csproj file replacing x.x.x with the latest version number:

```
<PackageReference Include="Forge.Wasm.BrowserStorages.NewtonSoft.Json" Version="x.x.x" />
```

You can also install via the .NET CLI with the following command:

```
dotnet add package Forge.Wasm.BrowserStorages.NewtonSoft.Json
```

If you're using Visual Studio you can also install via the built in NuGet package manager.

## Setup

You will need to register the local storage services with the service collection in your _Startup.cs_ file in Blazor Server.

```c#
public void ConfigureServices(IServiceCollection services)
{
	// ... preinitialization steps

	// always add this code after the "Forge.Wasm.BrowserStorages" library initialization
	services.AddForgeLocalStorageWithNewtonsoftSerializer();
	services.AddForgeSessionStorageWithNewtonsoftSerializer();
}
``` 

Or in your _Program.cs_ file in Blazor WebAssembly.

```c#
public static async Task Main(string[] args)
{
    var builder = WebAssemblyHostBuilder.CreateDefault(args);
    builder.RootComponents.Add<App>("app");

	// ... preinitialization steps

	// always add this code after the "Forge.Wasm.BrowserStorages" library initialization
    builder.Services.AddForgeLocalStorageWithNewtonsoftSerializer();
    builder.Services.AddForgeSessionStorageWithNewtonsoftSerializer();

    await builder.Build().RunAsync();
}
```

### Registering services as Singleton
If you would like to register the serialization provider as singletons, it is possible by using the following method:

```csharp
builder.Services.AddForgeLocalStorageAsSingletonWithNewtonsoftSerializer();
builder.Services.AddForgeSessionStorageAsSingletonWithNewtonsoftSerializer();
```

This method is not recommended in the most cases, try to avoid using it.

Please also check the following projects in my repositories:
- Forge.Yoda
- Forge.Security.Jwt.Service
- Forge.Security.Jwt.Service.Storage.SqlServer
- Forge.Security.Jwt.Client
- Forge.Security.Jwt.Client.Storage.Browser
- Forge.Wasm.BrowserStorages
- Forge.Wasm.BrowserStorages.NewtonSoft.Json

## Support the Project

**Forge.Wasm.BrowserStorages.NewtonSoft.Json** is developed and maintained independently and provided free of charge.

If this library saves you development time, helps your business, or makes your daily work easier, please consider giving the repository a ⭐ on GitHub.

- ⭐ Star the repository on GitHub
- 💬 Share your feedback and experiences
- 🐛 Report bugs and suggest improvements
- 📢 Recommend the library to other developers
- ☕ Consider sponsoring its continued development

Even a simple GitHub star is a meaningful way to say thank you.

**Open source is free to use, but it is not free to create and maintain.**
