# Quick Start

Get ProjectGamma running in under 5 minutes.

## Desktop (Windows)

### Prerequisites

- **Node.js ≥ 20** — [download](https://nodejs.org/)
- **Python 3** OR **npx** — for serving the desktop frontend (one is enough)
- (optional) **Claude Code CLI** — auto-installs from Settings if missing

### Run

Two ways:

**A) From release zip** (recommended for end users)
1. Extract `release/ProjectGamma/`
2. Double-click `Start ProjectGamma.bat`
3. Browser opens at `http://localhost:7891`

**B) From git clone** (for developers)
```sh
git clone https://github.com/Vyrenbusiness-source/ProjectGamma.git
cd ProjectGamma/sync-server
npm install
node server.js
# in another terminal:
cd ../desktop-app
python -m http.server 7891
# open http://localhost:7891
```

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
| **USB tunnel** | `start.bat` runs `adb reverse tcp:7892 tcp:7892` — phone connects via `localhost` |
| **Public IP** | If router port-forwarded 7892, the QR includes your public IP; mobile auto-falls-back |
| **LAN auto-discovery** | If WLAN host changes (new router), mobile scans `192.168.x.x` candidates |

If nothing works → check Windows firewall (port 7892 inbound rule) + verify you're really on the same network.

---

## Verification

After setup, this should work:
- ✅ Desktop browser shows `localhost:7891` with the project list
- ✅ Mobile app shows the same project list after pairing
- ✅ Adding a task on mobile appears on desktop within ~500ms
- ✅ Chat messages flow both directions live
