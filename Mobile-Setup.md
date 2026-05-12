# Mobile Setup

How to get the Flutter mobile app talking to a ProjectGamma sync-server.

## Prerequisites

- Flutter 3.41+ installed (`flutter --version`)
- Android device with USB-debugging on, or an emulator
- A running `sync-server` on the desktop (port 7892)

## Build + install

```bash
cd mobile-app
flutter pub get
flutter run -d <device-id>
```

The app starts on the **pairing screen** if no session token is stored.

## Pairing (three ways)

### 1. QR code (recommended — works over LAN)

1. On desktop: open the **🔗 verbinden** panel → a QR code appears
2. On mobile: tap **📷 QR scannen** → grant camera permission → point at QR
3. Done — token persisted, app loads project list

The QR encodes: `pgamma://pair?host=<lan-ip>&port=7892&code=<6-digit>&pub=<public-ip>&hosts=<alt-lan-ips>`. Mobile tries hosts in order: primary → alternatives → public-IP → localhost → LAN-scan.

### 2. Manual code entry

1. Desktop shows a 6-digit code (e.g. `VP793K`)
2. Mobile: tap **manuell eingeben**, enter host + port + code
3. App calls `POST /api/pair/claim` with the code

### 3. USB tunnel (no Wi-Fi needed)

For when you have no shared network at all:
```bash
adb reverse tcp:7892 tcp:7892
```
Now `http://localhost:7892` on the phone reaches the desktop. Open the QR with `host=localhost` or enter manually.

### 4. Internet-Tunnel (Cloudflare) — works from anywhere

If your phone is on **mobile data** or you're **not at home**, none of the LAN routes work. Solution: enable the Cloudflare-Tunnel on desktop:

1. Desktop: **+ handy verbinden** → toggle `🌐 internet-tunnel` to `▶ start` (~30 s first time, auto-downloads cloudflared)
2. The QR now encodes a `https://<random>.trycloudflare.com` URL with `scheme=wss&port=443`
3. Mobile: scan QR like before — app talks HTTPS to the tunnel
4. Works on 4G, hotel WiFi, anywhere with internet
5. Toggle off when you're done — URL disappears, mobile drops back to LAN

The tunnel is the **most reliable** path when you don't control the router (no UPnP, no port-forward).

## When pairing fails

The app has a 4-stage fallback:

| Stage | Tries | When it kicks in |
|---|---|---|
| 1 | Primary host from QR | Always first |
| 2 | Alt hosts (other LAN IPs) | After 5s timeout on stage 1 |
| 3 | Public IP / UPnP route | After 5s on stage 2 |
| 4 | LAN scan (192.168.x.1-254) | After 5s on stage 3, if `_isLocalhostUrl` |

If all 4 fail, the app shows:
- A list of all IPs from QR for manual selection
- A button to **scan LAN again**
- A button to **reset session**

### Common causes
- **VPN/ZeroTier-IP first in QR**: server now ranks home-WLAN subnets (192.168.0.x, 192.168.1.x) above tunnels
- **Mobile on guest network**: usually isolated from main LAN — switch phone to main Wi-Fi
- **Firewall blocking 7892**: allow inbound on the desktop's Windows Firewall
- **Public IP without port-forward**: works only if router has UPnP enabled OR you manually forwarded 7892

---

## Multi-user login (alternative to pairing)

If your server has user accounts enabled, you can log in instead of pairing:

1. Tap **🔐 account** on the pairing screen
2. Enter email + password → tap **login**
3. Or **registrieren** → first user must come from localhost (see [[Multi-User and Collab]])

User sessions persist 30 days. The app shows only projects you're a member of.

---

## Project list

After connecting, the app shows all projects with:
- ⭐ Star toggle
- Last sync date
- Tech-stack badge
- Long-press → context menu (rename, remove, archive)

Tap a project → tabs:
- **📋 tasks** — kanban (in_progress / next / done)
- **💡 ideas** — capture, convert, dismiss
- **📖 regeln** — rule book
- **🤖 cc** — cloud-code prompt + activity feed
- **👥 team** — chat / notes / appointments
- **⚙️ settings** — project settings

## Image attachments

In team-chat or the cc-prompt input, tap **📎**:
- **camera** → take photo
- **gallery** → pick file
- App uploads to `<project.path>/.pg-uploads/` and references in the message

## APK updates

The server can serve fresh debug APKs:
```
Settings → 📦 update verfügbar (v1.2.3)
→ tap → download + install
```

Versions are compared by `pubspec.yaml` `version:` field vs `mobile-app/build/app/outputs/apk/debug/output-metadata.json`.

## Troubleshooting

- **App stuck on "verbinde…"** → see [[Troubleshooting]] § connection issues
- **Camera permission denied** → Settings → Apps → ProjectGamma → permissions
- **`flutter run` fails on Android** → `flutter doctor -v`, accept all licenses
