# Home storage: which way to host my own files

## Question

Which of three options should I use to host part of my PC disk as my own NAS-like store, so I can move off other cloud platforms: Nextcloud or Syncthing on Fedora, a Samba share with a Git remote, or a server and app I build myself?

## Answer

Nextcloud is the closest to a cloud replacement that I can run myself, with sync apps already on desktop and phone. Syncthing is the lightest, but it syncs between devices and is not a server. A Samba share is the simplest for a home network. Building my own is possible but I would own all the security work. Private remote access is a separate piece in every case.

## Findings

Search results were thin on current official pages. Several sources below are old, and I mark that where it matters.

**Nextcloud**
- It is open-source client-server software for file hosting. A tutorial installs it on Fedora with Apache, PHP and MariaDB, but the example is written for Fedora 34, so the steps need updating. [Atlantic.net guide](https://www.atlantic.net/dedicated-server-hosting/how-to-install-nextcloud-on-fedora.md)
- The Nextcloud desktop client is packaged for Fedora (`dnf install nextcloud-client`, from an older forum post, so confirm it). Android and iOS apps exist; the iOS app was a paid app at the time of that post. [Nextcloud forum](https://help.nextcloud.com/t/install-nextcloud-client-for-opensuse-arch-linux-fedora-ubuntu-based-android-ios/13657)
- On Linux the client needs a keyring such as GNOME Keyring or KWallet for automatic login. [Nextcloud desktop docs (old version)](https://git.chylex.com/chylex/Nextcloud-Desktop/src/tag/v2.6.3/doc/installing.rst)
- The server requirements I found are from the Nextcloud 23 docs: 64-bit CPU and OS, MariaDB with InnoDB. Current requirements need checking. [Nextcloud 23 requirements](https://docs.nextcloud.com/server/23/admin_manual/installation/system_requirements.html)

**Syncthing**
- It is peer-to-peer file synchronization with no cloud and no server to run. Devices pair by exchanging device IDs or scanning a QR code. [Opensource.com, 2018](https://opensource.com/article/18/9/take-control-your-data-syncthing), [Syncthing getting started](https://docs.syncthing.net/intro/getting-started)
- There is an Android app, but Syncthing does not run on iOS. [It's FOSS](https://itsfoss.com/syncthing/)
- It copies between devices, so it is not a backup on its own. Treat that as my reading of the sources, not a claim they make directly.

**Samba share with a Git remote**
- Fedora documents creating a Samba share: install `samba`, enable `smb`, open the firewall service, and create a matching Samba user because Samba keeps its own user database. [Fedora quick-docs](https://docs.fedoraproject.org/fr/quick-docs/samba/) (reviewed Dec 2020 per the search summary)
- With SELinux on, the shared directory needs the `samba_share_t` label. [Xmodulo](https://www.xmodulo.com/share-directory-samba-fedora-centos.html)
- The share needs a Linux filesystem with POSIX ACLs, not NTFS or FAT32. [Fedora Magazine](https://fedoramagazine.org/fedora-32-simple-local-file-sharing-with-samba/)
- This covers a home network only. Git would hold the plain-file records, as the roadmap already plans.

**Remote access (applies to all three)**
- Tailscale, built on WireGuard, connects devices without port forwarding, because connections are outbound. If a direct path fails, traffic relays through its servers. The free plan was reported at 100 devices; check the pricing page. [Tailscale homelab page](https://tailscale.com/use-cases/homelab), [overview comparing Tailscale, Cloudflare Tunnel and WireGuard](https://homelabstarter.substack.com/p/remote-access-without-port-forwarding)
- Tailscale's Funnel feature can expose a service publicly, which would work against a private setup, so use it only on purpose. Same overview.

## Options

| Option | Good for | Cost to me |
| --- | --- | --- |
| Nextcloud on Fedora | Replacing cloud storage with sync apps on desktop and phone | Run and update a web stack (web server, PHP, database); protect it myself |
| Syncthing | Keeping folders in step across my own devices, nothing hosted | No iOS; not a backup; no web interface for fetching on demand |
| Samba share + Git remote | Simple file access at home; Git for the plain-file records | Home network only unless I add remote access; no phone sync |
| Build my own server and app | Exactly what I want, strong CV material | I own authentication, encryption, updates and backups; most effort |

## Recommendation

Start with Nextcloud on Fedora, reached through a private network such as Tailscale, with the data on its own allotted volume and a separate backup. It gives the "my own cloud" result now with apps that already exist. Build my own app later as a front end for TwentyOne that talks to Nextcloud's file interface, rather than writing the storage server from scratch. I make the decision.

Uncertain: current Nextcloud requirements, the Fedora package names, and Tailscale's current free-plan limits were not confirmed on current official pages.

## Sources

- [Atlantic.net: install Nextcloud on Fedora](https://www.atlantic.net/dedicated-server-hosting/how-to-install-nextcloud-on-fedora.md) (Fedora 34 era)
- [Nextcloud 23 system requirements](https://docs.nextcloud.com/server/23/admin_manual/installation/system_requirements.html) (old)
- [Nextcloud desktop install doc, v2.6.3](https://git.chylex.com/chylex/Nextcloud-Desktop/src/tag/v2.6.3/doc/installing.rst) (old)
- [Nextcloud forum: clients](https://help.nextcloud.com/t/install-nextcloud-client-for-opensuse-arch-linux-fedora-ubuntu-based-android-ios/13657) (old)
- [Syncthing getting started](https://docs.syncthing.net/intro/getting-started)
- [Opensource.com on Syncthing](https://opensource.com/article/18/9/take-control-your-data-syncthing) (2018)
- [It's FOSS on Syncthing](https://itsfoss.com/syncthing/)
- [Fedora quick-docs: Samba share](https://docs.fedoraproject.org/fr/quick-docs/samba/) (Dec 2020)
- [Fedora Magazine: Samba on Fedora 32](https://fedoramagazine.org/fedora-32-simple-local-file-sharing-with-samba/)
- [Xmodulo: Samba on Fedora](https://www.xmodulo.com/share-directory-samba-fedora-centos.html)
- [Tailscale homelab](https://tailscale.com/use-cases/homelab)
- [Remote access without port forwarding](https://homelabstarter.substack.com/p/remote-access-without-port-forwarding)
