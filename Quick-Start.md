# Quick Start

Get ProjectGamma running in under 5 minutes.

## Desktop (Windows)

### Prerequisites

- **Node.js ≥ 20** — [download](https://nodejs.org/) — that's it. Nothing else.
- (optional) **Claude Code CLI** — auto-installs from Settings if missing

### Run

```sh
git clone https://github.com/Vyrenbusiness-source/ProjectGamma.git
cd ProjectGamma
# Double-click start.bat — or from cmd:
start.bat
```

On first run `start.bat` auto-installs the server dependencies (~30–60 s), then starts the sync-server and opens your browser at `http://localhost:7892/`. Subsequent runs skip the install.

> No Python, no `npx http-server`, no second terminal — the sync-server hosts the desktop UI itself.

### First steps

1. Click **🔐 account** in the topbar → **register** (the first registered user becomes owner of all existing projects — bootstrap only works from `localhost`)
2. Empty project shows a "los geht's · 3 schritte" card with onboarding hints
3. Add tasks · invite team members · connect your phone

---

## Mobile (Android)

### Install

1. Copy `mobile/projectgamma.apk` to your phone (USB cable, mail, cloud drive)
2. Tap the APK → install (allow "unknown sources" if asked)
3. Open the app

### Pair with Desktop

Two paths:

**A) QR-Code** (fastest)
- On desktop: top bar → **+ handy verbinden** → 6-digit code + QR appear
- On mobile: tap **QR-code scannen** → scan it → auto-pair

**B) Account Login**
- Tap **mit account anmelden**
- Enter your server URL (e.g., `http://192.168.0.197:7892`) and email/password
- Same credentials as the desktop account → you see the same projects

---

## What works without WLAN

| Method | How |
|---|---|
| **🌐 Internet-Tunnel** (recommended) | In `+ handy verbinden` toggle `internet-tunnel` to `▶ start` — auto-downloads cloudflared, generates a `*.trycloudflare.com` URL the QR encodes. Works on 4G, hotel WiFi, anywhere |
| **USB tunnel** | `start.bat` runs `adb reverse tcp:7892 tcp:7892` — phone connects via `localhost` |
| **Public IP** | If router port-forwarded 7892, the QR includes your public IP; mobile auto-falls-back |
| **LAN auto-discovery** | If WLAN host changes (new router), mobile scans `192.168.x.x` candidates |

If nothing works → check Windows firewall (port 7892 inbound rule) + verify you're really on the same network.

---

## Verification

After setup, this should work:
- ✅ Desktop browser shows `localhost:7892/` with the project list
- ✅ Mobile app shows the same project list after pairing
- ✅ Adding a task on mobile appears on desktop within ~500ms
- ✅ Chat messages flow both directions live
