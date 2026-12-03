<div align="center">

# ✈️ Autopost

**Scheduled posts, welcome messages and lead follow-ups on WhatsApp and Telegram, from a desktop app**

[![Latest release](https://img.shields.io/github/v/release/Ovidiu1401/autopost-releases?label=release&color=5B5FE0)](https://github.com/Ovidiu1401/autopost-releases/releases/latest)
![Node.js](https://img.shields.io/badge/Node.js-22-339933?logo=nodedotjs&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-desktop-47848F?logo=electron&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Baileys-25D366?logo=whatsapp&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?logo=telegram&logoColor=white)
![Linux](https://img.shields.io/badge/Server-Debian%20%2B%20systemd-A81D33?logo=debian&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

Windows · macOS (Apple Silicon and Intel) · interface in Romanian, English and French

<img src="docs/today.png" alt="Autopost: the Today page with the next post and the day's schedule" width="900">

</div>

---

## ✨ Highlights

- **A real product with real users**: built from scratch and used every day by small businesses since November 2026
- **Posts go out on time even with the laptop closed**: every client has their own instance on a Linux server, the desktop app is only the remote control
- **WhatsApp and Telegram in one place**: groups, private chats, a Telegram bot, several WhatsApp numbers per account
- **Automation beyond posting**: welcome messages for new group members, leads imported from Excel that automatically get an info pack after they are called
- **55+ releases** shipped through GitHub Actions, with automatic in-app updates and a separate beta channel for testing on real accounts
- **Operated like a service**: health alerts on the phone, backups, one-command restore of a deleted account, verified updates that roll back on their own if the new version does not start

> This repository hosts the **installers and release notes**. The source code is private.
> All screenshots are from the built-in **simulation mode**, with made-up data: nothing is sent to WhatsApp.

## 📸 Screenshots

| Leads from Excel | Welcome messages |
|:---:|:---:|
| <img src="docs/leads.png" alt="Leads: to call, about to receive, got the pack" width="440"> | <img src="docs/welcome.png" alt="Welcome messages per group, with a daily limit" width="440"> |
| **New post with live preview** | **Conversations from all numbers** |
| <img src="docs/new-post.png" alt="New post: message, when, where it goes, phone preview" width="440"> | <img src="docs/conversations.png" alt="Conversations, WhatsApp and Telegram tabs" width="440"> |

## 🧩 Features

| Area | What it does |
|------|--------------|
| **Posts** | Text, photos, videos and documents to many groups and people at once; now, later or on a calendar; the history shows what was sent, what failed and lets you retry |
| **Welcome** | Greets new group members by name, in the group and in private, with a daily limit so the number never looks like it is spamming |
| **Leads** | Imports contacts from Excel (any column layout, international numbers), shows who to call, then sends one or more "packs" automatically and saves the contact in the phone's address book |
| **Conversations** | A copy of private chats per person across all numbers, with replies, quotes, files, emoji and stickers; WhatsApp and Telegram in separate tabs |
| **Telegram** | A bot for groups and channels, welcome with a "message me in private" button, private chats after /start |
| **Accounts** | Sign-up with invitation codes, strong passwords, Start / Pro / Business plans, emails in 3 languages, an admin page for the whole server |
| **Comfort** | Light and dark theme, color palettes, zoom like in Chrome, undo for every delete, full RO / EN / FR translation |

## 🏗️ How it works

```mermaid
flowchart LR
    D[Desktop app<br/>Electron, Windows / macOS] -- private network<br/>Tailscale --> M[Main instance<br/>accounts, sign-in, admin]
    D -- Tailscale --> C1[Client instance<br/>Node.js + Express]
    C1 --> W[WhatsApp<br/>Baileys]
    C1 --> T[Telegram<br/>Bot API]
    C1 --> F[(JSON data<br/>per number)]
    G[GitHub Actions] --> R[Releases<br/>installers + server package]
    R --> D
    R -- autopost-update --> M
    R -- autopost-update --> C1
```

**Design decisions**

| Decision | Why |
|----------|-----|
| One isolated server instance per client (`systemd` template unit) | A crash or a blocked number never affects other clients; each client's data lives in its own folder |
| The desktop app is a thin client | Posts keep going out at night with the laptop off; the app only shows and edits what is on the server |
| Private network (Tailscale) instead of a public website | The server has no open ports to the internet, so there is nothing to attack from outside |
| Data stored per WhatsApp number | If a number gets blocked, posts and leads can be moved to another number in one click |
| Gradual sending with random pauses and daily limits | Bulk sending looks human and keeps numbers safe |
| Beta channel built on every push to `main` | New code is tried on a real account before any client sees it |
| Simulation mode (`DRY_RUN`) | The whole app runs with fake numbers for demos, screenshots and UI tests with Playwright |

## 🚑 Real incidents, handled

- **WhatsApp changed its protocol version overnight**: every number stayed "reconnecting". Restored with a restart, then fixed for good: the app now re-checks the version after failed reconnects and backs off between attempts.
- **The email provider closed the account**: moved to a new provider (Resend) on an own domain with SPF / DKIM, with the old provider kept as a switchable fallback.
- **An account was deleted by mistake**: restored from the automatic archive. Since then a delete asks for the account name, and restoring is one command.
- **Numbers from other countries were rejected** (for example Moldova, +373): phone parsing now reads international numbers even when Excel drops the "+".

## 🛠️ Tech stack

| Layer | Technology |
|-------|------------|
| Desktop | Electron, electron-builder, auto-update from GitHub Releases, tray icon, zoom |
| Server | Node.js, Express, Baileys (WhatsApp Web), Telegram Bot API, `libphonenumber-js`, `read-excel-file`, `sharp` for images, `node-cron` |
| Interface | One HTML / CSS / JavaScript page, no framework, custom i18n (RO / EN / FR) |
| Infrastructure | Debian VPS, `systemd` instances, Tailscale, SHA-256 checked updates with rollback, backups, ntfy alerts, Bash admin tools |
| Delivery | GitHub Actions: Windows and macOS installers, server package, beta builds |
| Email | Resend / Brevo / Gmail, templates in 3 languages |

## 📥 Download

Get the latest version from **[Releases](https://github.com/Ovidiu1401/autopost-releases/releases/latest)**:

- **Windows**: `Autopost-Setup-x.y.z.exe`
- **macOS with an Apple chip (M1–M4)**: `Autopost-x.y.z-arm64.dmg`
- **macOS with Intel**: `Autopost-x.y.z-x64.dmg`

Requires Windows 10 or newer, or macOS 13 (Ventura) or newer. An account on an Autopost server is needed: accounts are made by invitation.

> The app is not signed with an Apple certificate yet. On first launch on a Mac: System Settings → Privacy & Security → **Open Anyway**.

## 👤 Author

**Anton-Ovidiu Stanescu**, Computer Engineering student, University Politehnica of Bucharest

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ovidiu-stanescu-3516aa248)
[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)](https://github.com/Ovidiu1401)

<sub>Autopost uses an unofficial WhatsApp Web library. It is not affiliated with or endorsed by WhatsApp or Meta.</sub>
