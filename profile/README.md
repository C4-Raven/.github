<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/C4-Raven/c4raven-server-setup/master/docs/logo.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/C4-Raven/c4raven-server-setup/master/docs/logo-black.png">
    <img src="https://raw.githubusercontent.com/C4-Raven/c4raven-server-setup/master/docs/logo.png" alt="CROW Network by C4 Raven" width="360">
  </picture>
</p>

# CROW: the free, open-source TAK server by C4 Raven

**CROW is a free, open-source, self-hosted TAK (Team Awareness Kit) server** made
by C4 Raven, an Australian company. Run your own TAK server for ATAK, iTAK,
WinTAK and TAKX on Ubuntu or Rocky Linux, managed from a web console, with or
without internet. No TAK.gov account is needed. Some commands, file names and
screens still say Raven: that is CROW too.

<p align="center">
  <a href="https://c4-raven.github.io"><img src="https://img.shields.io/badge/docs-c4--raven.github.io-0b7285?style=flat-square" alt="Documentation"></a>
  <a href="https://github.com/C4-Raven/c4raven-server-setup/releases/latest"><img src="https://img.shields.io/github/v/release/C4-Raven/c4raven-server-setup?style=flat-square&label=latest%20release&color=2ea44f" alt="Latest release"></a>
  <a href="https://github.com/C4-Raven/c4raven-server-setup/releases"><img src="https://img.shields.io/github/downloads/C4-Raven/c4raven-server-setup/total?style=flat-square&label=downloads" alt="Downloads"></a>
  <a href="https://discord.gg/CxwzMQChP3"><img src="https://img.shields.io/badge/Discord-join%20the%20chat-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord"></a>
  <img src="https://img.shields.io/badge/license-GPL--3.0--or--later-blue?style=flat-square" alt="License: GPL-3.0-or-later">
</p>

- **Free and open source:** GPL-3.0-or-later, no licence fee, no telemetry (only an install count you can turn off)
- **One-command install** on Ubuntu 24.04, 25.10 or 26.04 or Rocky / Alma / RHEL 9, in Podman or Docker, or from a fully offline bundle
- **Secure by default:** built-in certificate authority, certificate revocation, login lockout, audit trail, optional two-factor login with an authenticator app
- **One-scan onboarding:** enroll ATAK and WinTAK devices with a QR code; iTAK imports a connection package
- **Groups, data packages, missions, live map and video** from the browser
- **Network tab:** every device and radio network on one live map, with ping and disconnect
- **Federation** with other CROW servers and TAK.gov TAK Servers through Federation Hub, with per-user routing

### Get started

**[Install CROW →](https://github.com/C4-Raven/c4raven-server-setup#install)** one command on a fresh server ([step-by-step guide](https://c4-raven.github.io/install.html))

**[What is a TAK server? →](https://c4-raven.github.io/what-is-a-tak-server.html)** and the [free TAK server options](https://c4-raven.github.io/free-tak-server.html)

**[Documentation and user guide →](https://c4-raven.github.io)** user guide, [comparison with other TAK servers](https://c4-raven.github.io/compare.html), [FAQ](https://c4-raven.github.io/faq.html)

**[Free ATAK plugins →](https://c4-raven.github.io/plugins.html)** FPV Streamer and CROW Remote Clear, signed by TAK.gov

### Repositories

| Repo | What it is |
| --- | --- |
| [c4raven-server-setup](https://github.com/C4-Raven/c4raven-server-setup) | **Start here.** Installers (online, `.deb`, offline, containers), requirements, connecting devices, FAQ |
| [c4raven-server](https://github.com/C4-Raven/c4raven-server) | The CROW TAK server (Python backend) |
| [c4raven-ui](https://github.com/C4-Raven/c4raven-ui) | The CROW web console |
| [c4raven-updater](https://github.com/C4-Raven/c4raven-updater) | Update an existing CROW server in one command |
| [federation-hub-setup](https://github.com/C4-Raven/federation-hub-setup) | Install TAK Server Federation Hub, online or offline |
| [c4raven-clear-plugin](https://github.com/C4-Raven/c4raven-clear-plugin) | CROW Remote Clear, the ATAK plugin to remotely clear a lost or compromised device |
| [c4-raven.github.io](https://github.com/C4-Raven/c4-raven.github.io) | The [documentation site](https://c4-raven.github.io) and the [Plugins page](https://c4-raven.github.io/plugins.html) |

### TAK services

C4 Raven, the company behind CROW, also provides TAK Server hosting, TAK
networking, implementation and integration, and TAK training for government,
defence, emergency services and commercial organisations.

[Website](https://www.c4raven.net) · [Docs](https://c4-raven.github.io) · [Plugins](https://c4-raven.github.io/plugins.html) · [Discord](https://discord.gg/CxwzMQChP3) ·
[Instagram](https://www.instagram.com/c4ravenofficial/) · [support@c4raven.net](mailto:support@c4raven.net)

<sub>Raven began as a fork of <a href="https://github.com/brian7704/OpenTAKServer">OpenTAKServer</a> by Brian Wallen and contributors, and we thank them for the foundation. C4 Raven has since rewritten and extended almost all of the code. The Federation Hub integration is C4 Raven's own work, not part of OpenTAKServer. ATAK, iTAK, WinTAK and TAK are products of the TAK Product Center; C4 Raven is not affiliated with or endorsed by it.</sub>
