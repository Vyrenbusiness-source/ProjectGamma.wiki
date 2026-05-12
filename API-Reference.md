# API Reference

All HTTP endpoints exposed by `sync-server`. Default port: **7892**.

## Authentication

All authenticated endpoints expect:
```
Authorization: Bearer <token>
```

Token comes from either pair-flow (`/api/pair/*`) or user-flow (`/api/auth/*`).

---

## Health / Network

### `GET /health`
No auth. Returns server status.
```json
{ "ok": true, "ts": 1234, "sessions": 3, "pairings": 0, "projects": 1 }
```

### `GET /api/network-info`
No auth. Returns connect routes (LAN IPs sorted by home-network ranking, UPnP, public IP).
```json
{
  "port": 7892,
  "ips": ["192.168.0.197", "192.168.66.183"],
  "routes": [
    { "kind": "upnp", "url": "http://203.0.113.42:7892", "public": true },
    { "kind": "public-ip", "url": "http://203.0.113.42:7892", "needsPortForward": true },
    { "kind": "lan", "url": "http://192.168.0.197:7892", "public": false }
  ]
}
```

---

## Pairing (legacy device tokens)

### `POST /api/pair/init`
No auth. Generates a 6-digit pairing code + QR payload (with embedded LAN IPs + public IP).
```json
{
  "code": "VP793K",
  "expiresAt": 1234,
  "qrPayload": "pgamma://pair?host=…&port=…&code=…&pub=…&hosts=…",
  "publicIp": "203.0.113.42"
}
```

### `POST /api/pair/desktop-init`
**Localhost-only**. Creates a desktop pair-session without code. Idempotent.
```json
{ "deviceName": "desktop" } → { "token": "...", "deviceName": "desktop" }
```

### `POST /api/pair/claim`
No auth. Phone exchanges code for a session token. Device type is **always** `mobile` (security: can't claim desktop rights).
```json
{ "code": "VP793K", "deviceName": "samsung" }
→ { "token": "...", "deviceName": "samsung" }
```
Rate-limited: 5 fails / 60s / IP.

---

## Auth (multi-user)

### `POST /api/auth/register`
```json
{ "email": "u@e.de", "password": "≥8 chars" }
→ { "token": "...", "user": { "id", "email", "createdAt" }, "expiresAt": ... }
```
Rate-limited (5 fails / 5min / IP). Bootstrap rule: first user must come from `localhost`.

### `POST /api/auth/login`
Same shape as register. Returns 401 on wrong credentials.

### `POST /api/auth/logout`
Revokes the user-token server-side.

### `GET /api/auth/me`
Returns current user (404 for pair-tokens).

---

## State / Mutate

### `GET /api/state`
Returns the full state, **filtered per session** (user-sessions see only member projects; pair-sessions see all).

### `POST /api/mutate`
Single entry-point for all state changes:
```json
{ "type": "ADD_TASK", "payload": { "projectId": "...", "task": { ... } } }
```
Server validates permission via `checkMutationAccess(type, payload, session, memberships)`.

Mutation list (see `server.js` MUT map):
- Project: `ADD_PROJECT`, `REMOVE_PROJECT`, `PATCH_PROJECT`, `TOGGLE_STAR`
- Tasks: `ADD_TASK`, `TOGGLE_TASK`, `REMOVE_TASK`, `EDIT_TASK`, `SET_TASK_PRIORITY`, `MOVE_TASK_PRIORITY`, `ADD_SUBTASK`, `TOGGLE_SUBTASK`, `REMOVE_SUBTASK`
- Rules: `ADD_RULE`, `TOGGLE_RULE`, `REMOVE_RULE`, `EDIT_RULE`, `ENQUEUE_RULE_DIFFS`, `APPROVE_RULE_DIFF`, `REJECT_RULE_DIFF`
- Ideas: `ADD_IDEA`, `CONVERT_IDEA`, `DISMISS_IDEA`, `REACTIVATE_IDEA`, `REMOVE_IDEA`, `EDIT_IDEA`
- Team: `ADD_MESSAGE`, `REMOVE_MESSAGE`, `ADD_NOTE`, `EDIT_NOTE`, `REMOVE_NOTE`, `ADD_APPOINTMENT`, `EDIT_APPOINTMENT`, `REMOVE_APPOINTMENT`, `TOGGLE_APPOINTMENT_RSVP`
- Cloud-Code: `ADD_SUGGESTION`, `ADD_BUG`, `TOGGLE_BUG_AUTO_FIX`, `SET_PENDING_QUESTION`, `CLEAR_PENDING_QUESTION`
- System: `ADD_ACTIVITY`, `ADD_SYNC_LOG`, `DO_SYNC`, `TOGGLE_CC`, `SET_GOALS`, `SET_FILES`

---

## Members (multi-user only)

### `GET /api/projects/:id/members`
Lists members + roles. Requires VIEWER role.

### `POST /api/projects/:id/members`
Requires OWNER role.
```json
{ "email": "user@…", "role": "owner|member|viewer" }
→ 201 { "projectId", "userId", "role", "addedAt", "addedBy", "email" }
```
Also emits `project_invited` push.

### `DELETE /api/projects/:id/members/:userId`
Requires OWNER role. Last-owner protected (returns 400 if removing would orphan the project).

### `GET /api/projects/:id/presence`
Returns members + online flag (true if currently connected via WS).

---

## Cloud-Code

### `POST /api/cc/run`
Triggers a Claude CLI run. Member access required.
```json
{ "projectId": "...", "taskId": "...", "prompt": "..." }
```
If `taskId` is omitted, uses next in_progress task. If `prompt` is empty, uses task title.

### `POST /api/cc/stop`
Aborts a running job. Member access required.

### `GET /api/cc/status`
Returns running jobs, **filtered per session**.

### `POST /api/cc/suggest`, `POST /api/cc/bughunt`
Triggers a one-shot analysis (read-only Claude call). Member access required.

### `POST /api/cc/scaffold`
AI-Scaffold for new projects. Two modes:
```json
{ "mode": "improve", "description": "..." }
{ "mode": "scaffold", "description": "...", "name": "..." }
```
Returns structured JSON (see [[AI Scaffold]]).

---

## Setup / Settings

### `GET /api/setup/status`
Returns Claude CLI installation status + masked API-keys.

### `POST /api/setup/settings`
Sets an API-key. Desktop or user session required.
```json
{ "key": "ANTHROPIC_API_KEY", "value": "sk-ant-..." }
```

### `POST /api/setup/install-claude`
Triggers `npm install -g @anthropic-ai/claude-code`.

### `GET /api/setup/deps`
Returns full dependency check (claude, node, flutter, adb).

### `POST /api/setup/auto-fix`
Installs missing npm-installable deps.

---

## Attachments

### `POST /api/projects/:id/attachments`
Member required. Multipart-as-base64 JSON:
```json
{ "name": "screenshot.png", "contentType": "image/png", "base64": "..." }
→ 201 { "fileId", "name", "kind": "image"|"file", "size", "url": "/api/projects/:id/attachments/:file" }
```
Max 8 MB.

### `GET /api/projects/:id/attachments/:file`
Viewer required. Streams the file.

---

## Project Archive

### `POST /api/projects/:id/archive`
Viewer required. Server zips `project.path` (excludes `node_modules`, `.git`, `build/`, etc.).
```json
→ { "fileId", "size", "url": "/api/projects/:id/archive/:file", "createdAt" }
```

### `GET /api/projects/:id/archive/:file`
Viewer required. Streams the zip.

---

## Op-Log (audit trail)

### `GET /api/projects/:id/ops?since=N&limit=500`
Viewer required. Returns mutations since seq `N`.
```json
{
  "projectId": "...",
  "since": 0,
  "ops": [
    { "opId", "seq", "lamport", "deviceId", "type", "payload", "ts" }
  ],
  "head": { "seq": N, "lamport": L }
}
```

---

## Sessions

### `GET /api/sessions`
Returns own pair-session (mobile) or all sessions (desktop). User-sessions only see themselves.

### `DELETE /api/sessions/:token`
Desktop-only. Disconnects another device.

### `POST /api/logout`
Revokes current pair-token.

---

## Mobile-Update

### `GET /api/updates/apk/info`
Authed. Returns latest built APK info (version, sha256, size).

### `GET /api/updates/apk/download`
Authed. Streams the debug APK.

---

## WebSocket

`ws://<host>:<port>/ws?token=<token>`

Server → Client frames:
- `STATE` — full project state (filtered per session)
- `OP_APPEND` — single mutation delta (audit-trail stream)
- `CC_OUTPUT` — cc stdout chunk (project-scoped)
- `CC_STATUS` — cc start/stop (project-scoped)
- `CC_THINKING` — cc is running but no output yet (project-scoped)
- `PUSH_NOTIFICATION` — invite/mention/cc-done/etc.
- `PONG` — heartbeat reply
- `ERROR` — auth/permission failure
- `REVOKED` — your session was revoked, will close

Client → Server frames:
- `PING`
- `MUT` — `{ type, mutation: { type, payload } }`
