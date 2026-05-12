# Multi-User and Collab

How team collaboration works in ProjectGamma.

## Accounts

Two parallel auth mechanisms — both go through the same `authMw`:

### Pair-Token (legacy device pairing)
- Single device gets full access via 6-digit code
- No email/password required
- Persisted in `sessions.json`
- Best for: solo dev + own phone

### User Account (multi-user)
- Email + password (scrypt-hashed)
- 30-day session tokens
- Roles enforced per project
- Best for: teams

### Bootstrap rule
The **first** user to register becomes **owner of all existing projects** automatically. To prevent strangers from claiming a public server, **the first registration must come from `localhost`** (HTTP 403 otherwise). Once one user exists, registration is open from any IP.

### Team across the internet (Cloudflare-Tunnel)

Team members do **not** need to share a LAN/WLAN. In the **+ handy verbinden** modal there's a toggle `🌐 internet-tunnel`:

1. Owner clicks `▶ start` → server downloads `cloudflared` binary (once, ~25 MB) and starts a quick-tunnel
2. A `https://<random>.trycloudflare.com` URL appears
3. The QR-payload now encodes this URL (port 443, scheme=wss)
4. Mobile + remote users can register / login / chat / sync against the tunnel URL — no port-forwarding, NAT/CGNAT-friendly
5. Toggle off when you're done — URL is gone, only your LAN works again

The tunnel is **persistent** until you stop it (or the sync-server exits). For 24/7 team availability host the sync-server on a small VPS instead.

---

## Roles

| Role | Read | Write | Manage members |
|---|:---:|:---:|:---:|
| `owner` | ✓ | ✓ | ✓ |
| `member` | ✓ | ✓ | ✗ |
| `viewer` | ✓ | ✗ | ✗ |

Mutation access is checked in `lib/project_access.js#checkMutationAccess`. WRITE mutations require ≥ member; sensitive ones (member management) require owner. Last owner cannot be removed.

## Invite flow

1. Owner opens **👥 mitglieder** modal
2. Types invitee's email + selects role
3. Server checks the email exists in `users` table (404 if not)
4. `memberships.addMember()` → `broadcastState()` to all WS clients (invitee sees the project instantly)
5. `emitPush({ type: "project_invited" })` triggers notification

The invitee must already have an account. If they don't, send them this:
```
1. Open the app, tap "🔐 account" → register
2. Tell the owner your email
3. Owner invites you → you see the project
```

---

## Team Chat

In every project, the **team** tab shows three sections:

### Messages
- Chronological, persistent
- Server stamps `author` + `authorEmail` from session (no client-side spoofing possible)
- Image attachments via 📎 button (uploads to `<project.path>/.pg-uploads/`)
- @mentions: typing `@user@email.de` triggers a push notification to that user
- Own messages render dark/right-aligned, others light/left-aligned

### Notes
- Free-form markdown notes
- Title + body (max 200 + 20000 chars)
- Edit/delete by any member

### Appointments
- ISO datetime + duration + notes
- Attendees track RSVP (toggle on/off)
- Each member sees who's coming

All three are **persisted in project state** (`messages`, `notes`, `appointments` arrays) and synced live via WebSocket.

---

## Project Archive Download

Each member can download the entire project folder as a zip:

1. Open **👥 mitglieder**
2. Click **📦 archiv erstellen + download**
3. Server zips `project.path` (excludes `node_modules`, `.git`, `build/`, etc.)
4. Browser downloads the result

Useful when a non-owner needs the actual source code locally.

---

## Online Presence

`GET /api/projects/:id/presence` returns who's currently connected via WS:

```json
{
  "projectId": "projectgamma",
  "presence": [
    { "userId": "abc-123", "email": "alice@…", "role": "owner", "online": true },
    { "userId": "def-456", "email": "bob@…", "role": "member", "online": false }
  ]
}
```

Currently not surfaced in UI (TODO: badge in members modal).

---

## Authentication security

| Defense | Detail |
|---|---|
| **scrypt password hashing** | N=32768, r=8, p=1 — ~100ms per verify |
| **Rate-limit** | 5 fails / 5min / IP on `/auth/login` and `/auth/register` |
| **Bootstrap lock** | First user must come from `localhost` |
| **Token revocation** | `/api/auth/logout` invalidates server-side; WS reconnect blocked |
| **No client-side trust** | `author` field is **always** overwritten from session, not from request body |
| **CC permission check** | `/api/cc/*` endpoints require project membership (no cross-tenant compute) |
