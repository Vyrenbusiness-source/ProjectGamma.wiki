# ProjectGamma Wiki

> Self-hosted project manager with autonomous Claude Code integration. Mobile (Android) + Desktop (Browser), in real-time sync.

**Repo**: [Vyrenbusiness-source/ProjectGamma](https://github.com/Vyrenbusiness-source/ProjectGamma)

> **Quick start**: clone the repo, double-click `start.bat`, browser opens at `http://localhost:7892/`. Only requirement is Node.js — everything else is auto-installed on first run.

---

## What is ProjectGamma?

A project manager that embeds **Claude Code** (Anthropic CLI) as an autonomous agent in your projects. Multiple users can work on the same project — through desktop browser or Android app, synchronously, live, with chat + notes + appointments.

## Core Features

| Feature | Details |
|---|---|
| 📋 **Project management** | Tasks (with priorities), rules (which Claude must follow), ideas (quick capture) |
| 🤖 **Cloud-Code integration** | Claude CLI runs autonomously through your task list, respects project rules |
| 👥 **Multi-user** | Email/password accounts, roles (owner/member/viewer), invite by email |
| 💬 **Team chat** | Real-time messages + image attachments + notes + appointments |
| ✨ **AI-Scaffold** | When creating a new project, Claude expands your idea + generates goals/tasks/rules/files |
| 📱 **Mobile + Desktop** | Identical functionality, live sync via WebSocket |
| 🔌 **8 MCPs** | filesystem, sequential-thinking, context7, puppeteer, code-runner, ref-tools, fetch, github |
| 🌐 **Cloudflare-Tunnel** | One-click internet-tunnel — team can join from outside your LAN/WLAN, no port-forwarding required |
| 🧹 **Clean Overview** | 4-block layout: onboarding · mini-chat · stat-chips · suggestions + notes/appointments. Project-details (goals, file-tree, path) in dedicated modal |

## Stack

| Component | Tech |
|---|---|
| sync-server | Node.js + Express + sqlite (`node:sqlite`) + ws |
| desktop-app | React (JSX, Babel in-browser) + sketchy B&W style |
| mobile-app | Flutter 3.41 |
| shared-models | JSON schemas → generated dart/js |

## Navigation

- [[Quick Start]] — from zip to first project in 5 minutes
- [[Architecture]] — how everything fits together
- [[Multi User and Collab]] — accounts, roles, chat, notes
- [[Cloud Code and MCPs]] — how Claude works autonomously
- [[AI Scaffold]] — design new projects with Claude
- [[API Reference]] — all endpoints
- [[Mobile Setup]] — pairing, QR, WLAN, USB
- [[Troubleshooting]] — common errors
- [[Development]] — build, test, contribute

## Status

- **Server tests**: 185/185 passing
- **Mobile**: flutter analyze 0 errors on `lib/`
- **APK size**: 67 MB (release)
- **Total repo**: 15 MB (without `node_modules`, `Flutter/`, `release/`)
