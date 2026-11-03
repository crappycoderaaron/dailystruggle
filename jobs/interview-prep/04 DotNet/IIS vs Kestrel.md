---
title: IIS vs Kestrel
tags: [dotnet, hosting, iis, kestrel, interview]
aliases: [Kestrel, IIS, IIS Express, HTTP.sys, local servers, hosting models]
---
# IIS vs Kestrel (local and production servers)

> [!abstract] Definition (brief)
> **Kestrel** is ASP.NET Core's built-in, cross-platform web server. **IIS** (Internet Information Services) is Windows' web server; it hosts classic **ASP.NET Framework** apps natively and can host ASP.NET Core as a front-end or in-process host. On Linux the usual setup is **Kestrel behind a reverse proxy** such as Nginx.

## Comparison

| | Kestrel | IIS / IIS Express |
|---|---|---|
| Platform | Windows, Linux, macOS, containers | Windows only |
| Hosts | ASP.NET Core | ASP.NET Framework (System.Web) and ASP.NET Core |
| Role | Application server (can face the internet, usually doesn't) | Full web server: process management, app pools, Windows auth, TLS, logging |
| Config | `appsettings.json` / code | IIS Manager, `web.config` |
| Process management | You (systemd, Docker, Windows service) | IIS recycles and restarts app pools |
| Typical dev use | `dotnet run` | IIS Express in Visual Studio |

## How ASP.NET Core runs on IIS
The **ASP.NET Core Module (ANCM)** is an IIS module with two hosting models:

| Model | What happens | Notes |
|---|---|---|
| **In-process** (default since ASP.NET Core 3.0) | App runs **inside** the IIS worker process (`w3wp.exe`) using IIS HTTP Server | Fastest; no Kestrel hop |
| **Out-of-process** | IIS reverse-proxies to the app on Kestrel (`dotnet.exe`) | Needed for some setups; extra hop |

`dotnet publish` generates a minimal `web.config` for IIS. Install the **.NET Hosting Bundle** on the server so IIS knows ASP.NET Core.

Other servers: **HTTP.sys** (Windows-only kernel-mode server, useful for Windows auth without IIS) and **Nginx / Apache / YARP** as reverse proxies in front of Kestrel.

## Local development

```bash
dotnet run                                  # Kestrel, uses Properties/launchSettings.json
dotnet run --launch-profile https
dotnet watch                                # hot reload
dotnet dev-certs https --trust              # local HTTPS certificate (Windows/macOS)
ASPNETCORE_URLS="http://0.0.0.0:5000" dotnet run
```

```json
// launchSettings.json (profiles)
"profiles": {
  "https":  { "commandName": "Project", "applicationUrl": "https://localhost:7001;http://localhost:5001" },
  "IIS Express": { "commandName": "IISExpress", "launchBrowser": true }
}
```

```json
// appsettings.json: Kestrel endpoints
"Kestrel": { "Endpoints": { "Http": { "Url": "http://0.0.0.0:5000" } } }
```

## Why put a reverse proxy in front of Kestrel?
TLS termination, load balancing, static files and compression, request buffering, protection from slow clients, multiple apps on one host, and process isolation. See [[Reverse Proxy]].

## .NET Framework needs IIS
Framework web apps depend on `System.Web` and run inside IIS (or IIS Express in development). They cannot run on Kestrel, which is one reason migrations rewrite the web layer. See [[System.Web is gone]].

## Interview Q&A

> [!question]- What is Kestrel?
> A fast, cross-platform HTTP server built into ASP.NET Core. It's the server your app actually listens on, even when IIS or Nginx sits in front.

> [!question]- Do you need IIS to run ASP.NET Core?
> No. On Linux you run Kestrel (behind Nginx). On Windows you can run Kestrel as a service, or use IIS for its management features and Windows auth.

> [!question]- In-process vs out-of-process on IIS?
> In-process hosts the app inside `w3wp.exe` (better performance). Out-of-process forwards requests to a separate Kestrel process.

> [!question]- Why isn't Kestrel exposed directly to the internet?
> It can be, but a hardened reverse proxy adds TLS handling, buffering, rate limiting and routing, and decouples deployment from the app process.

> [!question]- What does the Hosting Bundle install?
> The .NET runtime, the ASP.NET Core runtime and the IIS module (ANCM).

> [!tip] Your experience
> You've run Framework apps (IIS-bound) at NAF and .NET 6/8/10 apps elsewhere. A good one-liner: "Framework needed IIS and System.Web; Core runs on Kestrel, so the same app can run on IIS, Nginx or a container."

Related: [[Reverse Proxy]] · [[Linux Build and Deploy]] · [[Framework vs Core]] · [[System.Web is gone]]
