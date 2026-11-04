---
title: Framework vs Core
tags: [dotnet, framework, core, interview]
aliases: [.NET Framework vs .NET Core, .NET versions, .NET 6 8 10]
---
# .NET Framework vs .NET (Core)

> [!abstract] Definition (brief)
> **.NET Framework** (2002) is the original **Windows-only** runtime and class library (last version 4.8 / 4.8.1) that includes `System.Web`, WinForms and WPF. **.NET Core** (2016) was a **cross-platform, open-source rewrite**; since .NET 5 it is simply called **.NET**. New work targets .NET (8 or 10 LTS); Framework only gets maintenance and security fixes.

## Differences that come up

| Topic | .NET Framework 4.x | .NET 6 / 8 / 10 |
|---|---|---|
| Platforms | Windows only | Windows, Linux, macOS, containers |
| Web stack | ASP.NET (`System.Web`), IIS only | ASP.NET Core, **Kestrel**, runs behind IIS / Nginx / YARP |
| Config | `Web.config`, `App.config` | `appsettings.json`, env vars, user secrets, Key Vault |
| DI | Third party (Unity, Autofac, Ninject) | **Built in** |
| Startup | `Global.asax` | `Program.cs` (minimal hosting) |
| Pipeline | HttpModules / HttpHandlers | **Middleware** |
| Install | Machine-wide, one version per machine | Side-by-side, even **self-contained** |
| Performance | Heavier request pipeline | Much faster, lower memory |
| Project files | Verbose `.csproj`, `packages.config` | SDK-style `.csproj`, `PackageReference` |
| ORM | EF6 | EF Core |
| CLI | Mostly Visual Studio / MSBuild | `dotnet new / build / run / test / publish` |
| Not available | | Web Forms, server-side WCF, `System.Web`, AppDomains |

## Release timeline

| Version | Type | Released | End of support |
|---|---|---|---|
| .NET 6 | LTS | Nov 2021 | **12 Nov 2024** (already out of support) |
| .NET 8 | LTS | Nov 2023 | **10 Nov 2026** |
| .NET 9 | STS | Nov 2024 | **10 Nov 2026** |
| .NET 10 | LTS | 11 Nov 2025 | **14 Nov 2028** |

> [!note] Why this matters in an interview
> Companies running .NET 8 are about to migrate to 10. Mentioning that you have shipped on .NET 6, 8 and 10 and know the upgrade path is a real plus. Verify dates on dotnet.microsoft.com/platform/support/policy before quoting them.

## .NET Standard
An API contract that let libraries run on both Framework and Core. For new libraries, target the current .NET (e.g. `net8.0`), or multi-target (`net8.0;net48`) when Framework consumers still exist.

## Choosing a deployment mode

| Mode | What it is | Trade-off |
|---|---|---|
| Framework-dependent | Needs the .NET runtime on the server | Small output, shared patches |
| Self-contained | Ships its own runtime | No server dependency, larger |
| Single-file / ReadyToRun / Native AOT | Packaging and startup options | Faster start, some limits (AOT) |

See [[Linux Build and Deploy]].

## Interview Q&A

> [!question]- Why move from .NET Framework to .NET 6+?
> Cross-platform and container support, much better performance, built-in DI and cloud-friendly configuration, a modern pipeline, side-by-side versions, and ongoing support. Framework is in maintenance mode.

> [!question]- What stops you from just retargeting a Framework app?
> Anything tied to `System.Web`, Web Forms, WCF server, AppDomains or Windows-only APIs, plus old NuGet packages. See [[System.Web is gone]].

> [!question]- LTS vs STS?
> LTS (long-term support) gets three years of support; STS originally got 18 months and now 24. Production systems usually stay on LTS.

> [!question]- What is the CLR?
> The Common Language Runtime: it loads assemblies, JIT-compiles IL to machine code, and manages memory (garbage collection), types and security. See [[DLL and Assemblies]].

> [!tip] Your experience
> You can honestly say you have worked on **.NET Framework** (NAF), **.NET 6 Razor Pages** (TNW), **.NET 8** (NAF and NetWallet) and a **.NET 10** timer-scheduled service (NetWallet). That progression is your strongest .NET story.

Related: [[System.Web is gone]] · [[IIS vs Kestrel]] · [[DLL and Assemblies]] · [[Dependency Injection]]
