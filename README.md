<p align="center"><a href="#ports">Ports</a> · <a href="#features">Features</a> · <a href="#overview">Overview</a> · <a href="#choose">Why Choose</a> · <a href="#install">Install</a> · <a href="#backup">Backups</a> · <a href="#fix">Fixes</a> · <a href="#faq">FAQ</a> · <a href="#keywords">Keywords</a></p>

<h1 align="center">🖧 Project Zomboid Server Setup</h1>

<p align="center"><a href="https://h1.nu/1K0jQ"><img src="https://img.shields.io/badge/Download-Project_Zomboid_Server_Setup-blue?style=for-the-badge" alt="Download Project Zomboid Server Setup" height="52"></a></p>

<p align="center"><b>Ports, mods, backups and restarts — the four things that decide whether a Project Zomboid server stays up.</b></p>
<p align="center"><sub>Server toolkit · 2026 edition · Windows 10 / 11 · Windows Server</sub></p>

Running a Project Zomboid server is not hard, it is just unforgiving about details. A UDP range forwarded as TCP leaves the server invisible. A client mod on version 1.2 joining a server on 1.1 fails with a message that does not mention versions. An uptime measured in weeks ends in a crash that a daily restart would have prevented. This toolkit exists for those four failure modes and nothing else.

> **What this is:** a dedicated server toolkit for **Project Zomboid** — a generated port table, startup command preview, service installation, scheduled restarts with a countdown broadcast, and timestamped backups with a tested restore path.

| | |
|---|---|
| Product | Project Zomboid Server Setup |
| Type | Dedicated server toolkit |
| Game | Project Zomboid |
| Players | up to 32 |
| Platform | Windows 10 / 11, Windows Server |
| Status | Concept build |

---

<a id="ports"></a>
## 🔌 Ports and mods at a glance

| What | Value | Note |
|---|---|---|
| Ports | UDP 16261 for the game, 16262 for direct connections | Forward these on the router and allow them in the firewall |
| Mods | Workshop mod IDs in the server ini, with a load order that matches the client | Mismatched client and server mods are the most common join failure |
| Players | up to 32 | Player count drives RAM far more than map size |
| Restart | Scheduled | A daily restart prevents slow memory growth from becoming a crash |

---

<a id="features"></a>
## ✨ Key Features

Four tab groups, eight options each.

<details>
<summary><b>🧟 Sandbox & mods</b> — 8 options</summary>

- Per-preset config snapshots
- Server time and day length
- Restart with a countdown broadcast
- Save backup before a mod change
- Player whitelist and safehouse rules
- Map cell list and modded map order
- Sandbox settings reference — loot, zombies, time
- Mod ID list with version pinning

</details>

<details>
<summary><b>🚀 Operations</b> — 8 options</summary>

- Scheduled restart with a countdown broadcast
- Console output tailed in a panel tab
- Ports table generated per server, copyable as text
- Startup command preview before the first boot
- Firewall rule check with a pass or fail result
- Public IP detection with a copy button
- Service installation so the server survives a logout
- Crash detection with an automatic restart policy

</details>

<details>
<summary><b>💾 Backups</b> — 8 options</summary>

- Retention count so the folder does not grow unbounded
- Backup verification by reading the archive back
- Size report per backup
- Timestamped backup before every restart
- Separate schedule for world and configuration
- Manual backup with a label
- One-click restore from any dated backup
- Restore preview showing what will be overwritten

</details>

<details>
<summary><b>🎛️ Manager & profiles</b> — 8 options</summary>

- Crash bundle with the last 200 console lines
- Scheduled task integration for updates
- Live console with severity filtering
- Restart and stop buttons with a confirmation step
- Player list with join and leave timestamps
- Portable folder layout — move it, back it up, delete it
- Plain-text config you can diff and back up
- No account, no key, no subscription screen

</details>

---

<a id="overview"></a>
## 📖 Overview

The premise is that server administration is mostly repetition with high stakes. Ports do not change, mod lists change once a month, and backups matter exactly once — on the day something breaks. A manager is worth having because it makes the repetition a button and the one bad day recoverable.

The second premise is that the failure messages lie less than they seem to. A join failure almost always means a version mismatch, a memory crash almost always means uptime, and an invisible server almost always means UDP. The troubleshooting table below is ordered by how often each of those is actually the cause.

The honest boundary: this is a concept build. Server behaviour follows the game's own updates, and a patch can change a port, a config key or a mod loading rule. Check the changelog after an update rather than assuming last month's setup still applies.

---

<a id="choose"></a>
## 🏆 Why Choose Project Zomboid Server Setup?

- ✅ **Ports generated, not memorised** — copyable table per server instance.
- ✅ **Mod parity checked** — client and server lists compared before boot.
- ✅ **Backups before restarts** — timestamped, with retention and a restore preview.
- ✅ **Runs as a service** — survives a logout, restarts after a crash.
- ✅ **Scheduled restarts** — with a countdown broadcast to players.
- ✅ **Plain config** — read it, diff it, back it up in a text editor.

| | Project Zomboid Server Setup | Manual setup |
|---|---|---|
| Port reference | Generated per instance | Looked up each time |
| Mod parity | Checked before boot | Found on join failure |
| Backups | Automatic before restart | Remembered, or not |
| Service mode | Built in | Shortcut in startup folder |
| Restart broadcast | Yes | Manual |

---

<a id="install"></a>
## 📥 How to Install

```text
1. Use the Download button at the top of this page
2. Extract outside Program Files, on a drive with room for world saves
3. Right-click ServerManager.exe -> Run as Administrator
4. Point it at the server folder on first run
5. Copy the generated port table into your router and firewall
6. Start the server, then install the service
```

- Forward the **UDP** range, not just TCP — that single mistake accounts for most invisible servers.
- Pin mod versions on both sides; a mismatch fails at join, not at boot.
- Take one manual backup before the first public session, so the clean state exists.

---

<a id="backup"></a>
## 💾 Backup policy

| Layer | Frequency | Retention |
|---|---|---|
| World save | Before every restart | 14 copies |
| Configuration | On every change | 30 copies |
| Full archive | Weekly | 4 copies |

Test the restore path once, on a copy, before you need it for real.

---

<a id="fix"></a>
## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| Players cannot connect | Forward the UDP range, not only TCP; check the firewall rule too |
| Server not listed publicly | Query port is blocked or differs from the game port |
| Join fails with a mod error | Client and server mod lists differ — pin versions on both |
| Server crashes after hours | Schedule a daily restart; check the crash bundle for the last mod loaded |
| World resets unexpectedly | A save path pointed at the wrong folder; restore from backup |
| High RAM usage | Player count and view distance are the two levers that matter |
| Cannot run as a service | Use the service installer rather than a shortcut in the startup folder |

---

<a id="faq"></a>
## ❓ FAQ

**How much RAM does it need?**
For Project Zomboid at up to 32 players, plan 4 GB as a floor and 8 GB to be comfortable. Player count and simulation distance drive usage far more than map size, so a bigger world is usually the cheaper upgrade.

**Which ports do I forward?**
Exactly these: UDP 16261 for the game, 16262 for direct connections. Forward them as UDP where the game uses UDP — forwarding only TCP is the single most common reason a server stays invisible.

**How do mods work on the server?**
Workshop mod IDs in the server ini, with a load order that matches the client. The rule that matters is parity: any mod the server loads must be present on the client at the same version, or the join fails with a version mismatch rather than a helpful message.

**Should I run it as a service?**
Yes if the machine is also your desktop. A service survives a logout and can restart itself after a crash; a shortcut in the startup folder does neither.

**How often should it restart?**
Daily is the usual answer. Long uptimes accumulate state, and a scheduled restart with a countdown broadcast costs a few seconds instead of a surprise crash at an inconvenient hour.

**What about backups?**
Timestamp the archive before every restart and keep a retention count. A backup you never tested restoring is a file, not a backup — the restore path here shows what will be overwritten first.

**Does it work on a rented VPS?**
Yes. The same ports apply; the difference is that the firewall is usually configured in the provider panel rather than in Windows.

**Where is the config stored?**
In `config/` beside the manager, as plain text you can diff and back up.

---

<a id="keywords"></a>
## 🔍 SEO Keywords

project zomboid server, project zomboid server setup, project zomboid dedicated server, project zomboid server hosting, project zomboid server ports, project zomboid server guide, project zomboid server 2026, project zomboid server config

project zomboid server mods, project zomboid server backup, project zomboid server restart, project zomboid server ram, project zomboid server windows, project zomboid server vps, project zomboid server firewall, project zomboid server not showing

project zomboid server join failed, project zomboid server mod mismatch, project zomboid server manager, project zomboid server tool, project zomboid server tutorial, project zomboid server setup guide, project zomboid server admin

---

<p align="center"><a href="https://h1.nu/1K0jQ"><img src="https://img.shields.io/badge/Download-Project_Zomboid_Server_Setup-blue?style=for-the-badge" alt="Download Project Zomboid Server Setup" height="52"></a></p>

<p align="center"><sub>Project Zomboid Server Setup · 2026 edition</sub></p>
