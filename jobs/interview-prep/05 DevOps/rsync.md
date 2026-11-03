---
title: rsync
tags: [devops, linux, rsync, deployment, interview]
aliases: [rsync, file sync, deploy with rsync]
---
# rsync

> [!abstract] Definition (brief)
> **rsync** is a Linux command-line tool that **copies and synchronizes files** locally or over SSH, transferring only the **differences** (a delta algorithm using rolling checksums) while preserving permissions, timestamps and links. It's the classic tool for deploying build output and for backups.

## Basic syntax

```bash
rsync [options] SOURCE DESTINATION
rsync -avz ./publish/ deploy@server:/var/www/wallet/        # local → remote over SSH
rsync -avz deploy@server:/var/www/wallet/ ./backup/         # remote → local
```

## Flags you should know

| Flag | Meaning |
|---|---|
| `-a` | **Archive**: recursive and preserves permissions, times, symlinks, owner, group (`-rlptgoD`) |
| `-v` | Verbose |
| `-z` | Compress during transfer |
| `-P` | Show progress and keep partial files (resume) |
| `-n` / `--dry-run` | Show what **would** happen, change nothing |
| `--delete` | Remove files on the destination that no longer exist in the source (true mirror) |
| `--exclude 'pattern'` | Skip files (e.g. `appsettings.Production.json`, `*.log`) |
| `-c` | Compare by checksum, not size/time (slower, exact) |
| `-e "ssh -i key -p 2222"` | Choose the remote shell and options |
| `--chmod=...` / `--chown=...` | Set permissions or owner at the destination |
| `--info=progress2` | Overall progress |

## The trailing slash rule
```bash
rsync -a ./publish  server:/app/    # creates /app/publish/...   (copies the directory itself)
rsync -a ./publish/ server:/app/    # copies the CONTENTS into /app/
```
Getting this wrong is the most common rsync mistake. **Always dry-run first** (`-n`), especially with `--delete`.

## Deploying a .NET build

```bash
#!/usr/bin/env bash
set -euo pipefail

HOST=deploy@server
APP=/var/www/wallet
REL=$APP/releases/$(date +%Y%m%d%H%M%S)

dotnet publish -c Release -o ./publish

ssh "$HOST" "mkdir -p $REL"
rsync -az --delete \
  --exclude 'appsettings.Production.json' \
  ./publish/ "$HOST:$REL/"

# atomic switch + restart, keeps previous releases for rollback
ssh "$HOST" "ln -sfn $REL $APP/current && sudo systemctl restart wallet-api"
```
Rollback: point `current` back to the previous release folder and restart the service.

## Setup: SSH keys
```bash
ssh-keygen -t ed25519
ssh-copy-id deploy@server        # passwordless login for automation
```

## rsync vs scp vs cp

| Tool | Behavior |
|---|---|
| `cp` | Local copy, copies everything |
| `scp` | Remote copy, copies everything each time |
| **rsync** | Copies only changed parts, can delete, exclude, resume, and mirror |

## Troubleshooting
- **Permission denied**: check the remote user's write access, or use `--rsync-path="sudo rsync"` sparingly.
- **Files re-transferring every time**: timestamps differ; use `-c` or ensure clocks and `-t` are preserved.
- **Deleted too much**: forgot the trailing slash or a dry run. Use `-n --delete` first.
- **Slow on many small files**: compress (`-z`) helps on slow links; on fast LANs skip it.

## Interview Q&A

> [!question]- Why rsync instead of scp?
> Delta transfer (only changed data), mirroring with `--delete`, excludes, resumable and idempotent, so it suits repeated deployments.

> [!question]- What does `-a` do?
> Archive mode: recursion and preservation of permissions, timestamps, symlinks, owner and group.

> [!question]- How do you deploy without downtime using rsync?
> Upload to a new release directory, switch a `current` symlink atomically, restart or reload the service, and keep the old release for rollback. Behind a load balancer, do it instance by instance.

> [!question]- How do you avoid overwriting config on the server?
> `--exclude` the environment-specific files, or keep them outside the deployed folder and inject via environment variables.

> [!question]- Is rsync a CI/CD tool?
> It's one step. CI (Azure DevOps, GitHub Actions) builds and tests, then a deploy step uses rsync, containers, or a platform service to ship the artifact.

Related: [[Linux Build and Deploy]] · [[Reverse Proxy]] · [[Load Balancing]]
