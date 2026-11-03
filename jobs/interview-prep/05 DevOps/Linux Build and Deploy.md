---
title: Linux Build and Deploy
tags: [devops, linux, dotnet, deployment, interview]
aliases: [dotnet publish, systemd, deploy .NET on Linux, Fedora, Docker multi-stage]
---
# How Linux Compiles and Deploys a .NET Project

> [!abstract] Definition (brief)
> On Linux, `dotnet build` compiles C# to **IL assemblies** (the same `.dll` you'd get on Windows). `dotnet publish` gathers the app and its dependencies into a folder. You copy that folder to the server (`rsync`, CI, Docker image), run it with `dotnet App.dll` under **systemd**, and put **Nginx** in front. The **runtime JIT-compiles IL to machine code** when it starts.

## Pipeline

```mermaid
flowchart LR
    S[C# source] -->|dotnet build: Roslyn| IL[App.dll IL + deps.json + runtimeconfig.json]
    IL -->|dotnet publish -c Release| P[publish/ folder]
    P -->|rsync / CI / Docker| SRV[Linux server]
    SRV -->|systemd runs: dotnet App.dll| K[Kestrel :5000]
    K --> N[Nginx :443 reverse proxy]
```

## 1. Install the tools

```bash
# Fedora
sudo dnf install dotnet-sdk-8.0              # build machine (or dotnet-sdk-10.0)
sudo dnf install aspnetcore-runtime-8.0      # server only needs the runtime

# Ubuntu / Debian
sudo apt install dotnet-sdk-8.0
dotnet --info                                # verify
```

## 2. Build and publish

```bash
dotnet restore
dotnet build -c Release
dotnet publish -c Release -o ./publish                    # framework-dependent (needs runtime on server)
dotnet publish -c Release -r linux-x64 --self-contained   # ships its own runtime
dotnet publish -c Release -r linux-x64 -p:PublishSingleFile=true --self-contained
```
You can build for Linux from Windows or macOS by passing `-r linux-x64`. Output includes `App.dll`, `App.deps.json`, `App.runtimeconfig.json`, `appsettings.json`, `wwwroot/`, and an `App` apphost executable.

## 3. How it starts
`dotnet App.dll` → the **host** reads `runtimeconfig.json` to choose the runtime → **CoreCLR** loads the assemblies → the **JIT** compiles methods on first use (tiered compilation re-optimizes hot ones) → Kestrel starts listening.

## 4. Run it as a service (systemd)

```ini
# /etc/systemd/system/wallet-api.service
[Unit]
Description=Wallet API
After=network.target

[Service]
WorkingDirectory=/var/www/wallet/current
ExecStart=/usr/bin/dotnet /var/www/wallet/current/Wallet.Api.dll
Restart=always
RestartSec=5
User=wallet
SyslogIdentifier=wallet-api
Environment=ASPNETCORE_ENVIRONMENT=Production
Environment=ASPNETCORE_URLS=http://127.0.0.1:5000

[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now wallet-api
sudo systemctl status wallet-api
journalctl -u wallet-api -f        # live logs
```

## 5. Reverse proxy and firewall
Nginx forwards `https://app.example.com` to `127.0.0.1:5000` ([[Reverse Proxy]]).

```bash
# Fedora / RHEL specifics
sudo setsebool -P httpd_can_network_connect 1          # let Nginx connect to Kestrel under SELinux
sudo firewall-cmd --permanent --add-service=http --add-service=https
sudo firewall-cmd --reload
```
Keep secrets out of the repo: environment variables, a secrets file readable only by the service user, or a vault.

## 6. Or ship a container

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY *.csproj .
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app .
EXPOSE 8080
ENTRYPOINT ["dotnet", "Wallet.Api.dll"]
```
Official .NET 8+ images listen on port 8080 by default and run as a non-root user. Multi-stage builds keep the SDK out of the final image.

## 7. Deploying the files
Copy the `publish/` folder to the server with `rsync`, then restart the service: see [[rsync]].

## Checklist
- [ ] Runtime version on the server matches `TargetFramework`
- [ ] `ASPNETCORE_ENVIRONMENT` and connection strings set
- [ ] Service user has read access, **not** root
- [ ] App listens on loopback; only Nginx is public
- [ ] Logs visible via `journalctl`; health check endpoint works
- [ ] Rollback plan: keep the previous release folder

> [!tip] Practice lab
> You work on Fedora, so you can practice this end to end on your own machine: install the SDK with `dnf`, publish a small API, create the systemd unit, put Nginx in front, then deploy a change with `rsync`. Being able to say "I've done this on Linux" is worth more than reciting the steps.

## Interview Q&A

> [!question]- Does .NET compile differently on Linux?
> No. The same IL is produced; only the runtime (CoreCLR for Linux) and native hosting differ. You can even build on Windows and deploy to Linux.

> [!question]- Framework-dependent vs self-contained?
> Framework-dependent is small and needs the runtime installed. Self-contained includes the runtime, so the server needs no .NET install but the output is larger.

> [!question]- How do you keep the app running after a crash or reboot?
> systemd with `Restart=always` and `enable`, or an orchestrator (Docker restart policy, Kubernetes).

> [!question]- Where do logs go?
> Console logging captured by systemd (`journalctl`), or a file/centralized sink such as Application Insights.

> [!question]- What is Native AOT?
> Ahead-of-time compilation to a native binary: fast startup and small memory, but restrictions on reflection and dynamic code.

Related: [[rsync]] · [[Reverse Proxy]] · [[IIS vs Kestrel]] · [[Framework vs Core]] · [[DLL and Assemblies]]
