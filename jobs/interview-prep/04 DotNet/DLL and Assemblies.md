---
title: DLL and Assemblies
tags: [dotnet, dll, assemblies, clr, interview]
aliases: [DLL, assembly, GAC, DLL hell, binding redirect]
---
# DLL and Assemblies

> [!abstract] Definition (brief)
> A **DLL (Dynamic-Link Library)** is a file of compiled code loaded at runtime and shared by programs. In .NET, a managed DLL (or EXE) is an **assembly**: the unit of deployment and versioning, containing **IL code**, **metadata** and a **manifest** (name, version, references). C# compiles to IL; the **CLR** JIT-compiles it to machine code when it runs.

## Build → run pipeline

```mermaid
flowchart LR
    A[C# source] -->|Roslyn compiler| B[Assembly: .dll / .exe<br/>IL + metadata + manifest]
    B -->|CLR loads| C[JIT compiler]
    C --> D[Machine code]
    D --> E[Running process]
```

## What's inside an assembly

| Part | Purpose |
|---|---|
| Manifest | Assembly name, version, culture, referenced assemblies |
| Metadata | Types, members, signatures (powers reflection) |
| IL code | Platform-neutral instructions |
| Resources | Embedded files and strings |

## Managed vs native DLLs
- **Managed** (.NET) DLLs hold IL and run on the CLR.
- **Native** DLLs (C/C++) hold machine code and are called with **P/Invoke** (`[DllImport]`).

## Framework vs Core

| | .NET Framework | .NET (Core) |
|---|---|---|
| Shared location | **GAC** (Global Assembly Cache) | None; each app ships or resolves its dependencies |
| Version conflicts | **Binding redirects** in `Web.config` / `App.config` | `*.deps.json` + NuGet resolution; side-by-side |
| Loading | `AppDomain`, `Assembly.Load` | `AssemblyLoadContext` |
| Strong names | Commonly required | Optional, rarely needed |

## "DLL hell" and version conflicts
Two libraries need different versions of the same dependency, or a dependency is missing at runtime (`FileNotFoundException`, `MissingMethodException`, `BadImageFormatException` for x86/x64 mismatch).

### Troubleshooting routine

```bash
dotnet --info                                   # which SDK/runtime is used
dotnet list package --include-transitive        # full dependency tree
dotnet list package --vulnerable --include-transitive
dotnet nuget why <Project> <Package>            # why a package is pulled in (.NET 9 SDK+)
dotnet clean && dotnet restore --force && dotnet build
```
1. Confirm `TargetFramework` of every project matches (or is compatible).
2. Look for the same package at different versions across projects; unify with **central package management** (`Directory.Packages.props`).
3. On Framework: check `bin/` for the actual DLL version and add/fix a **binding redirect**.
4. Check platform target (AnyCPU / x64) for native dependencies.
5. Isolate: reproduce in a small test project, ask a teammate, then search release notes.

## Packaging options

| Option | Result |
|---|---|
| Framework-dependent | App DLLs only; needs runtime installed |
| Self-contained | App + runtime in one folder |
| Single-file | One executable (can bundle runtime) |
| ReadyToRun | Precompiled to cut JIT startup time |
| Native AOT | Fully native binary; no JIT, some features restricted |

## Interview Q&A

> [!question]- What is an assembly?
> The compiled output of a .NET project (`.dll` or `.exe`) containing IL, metadata and a manifest. It's the unit of deployment, versioning and security.

> [!question]- Difference between DLL and EXE in .NET?
> An EXE has an entry point and can be started; a DLL is a library loaded by another assembly. Both are assemblies.

> [!question]- What is the GAC, and is it in .NET Core?
> A machine-wide store for shared, strong-named assemblies on .NET Framework. .NET Core has no GAC; dependencies are per application.

> [!question]- What does the JIT do?
> It compiles IL to native code the first time a method runs. Tiered compilation then re-optimizes hot methods.

> [!question]- How do you debug a missing or conflicting DLL?
> Read the exact exception, check the dependency tree, align versions and target frameworks, clean and restore, and verify what actually landed in `bin/`.

Related: [[Framework vs Core]] · [[System.Web is gone]] · [[Linux Build and Deploy]]
