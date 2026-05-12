# Architecture

How ProjectGamma fits together.

## Component overview

```
┌─────────────────┐                     ┌──────────────────┐
│  Desktop        │ ── WebSocket ─────> │                  │
│  (Browser JSX)  │ <── STATE ──        │                  │
└─────────────────┘                     │   sync-server    │ ── spawn ──> Claude CLI
                                        │   Node.js        │              + 8 MCPs
┌─────────────────┐                     │   Express + WS   │
│  Mobile         │ ── WebSocket ─────> │                  │
│  (Flutter)      │ <── STATE ──        │                  │
└─────────────────┘                     └──────────────────┘
                                                │
                                                ↓
                                        ┌──────────────────┐
                                        │  store.sqlite    │ ← state (projects, tasks, rules, ...)
                                        │  op_log.sqlite   │ ← audit trail (per-project mutations)
                                        │  sessions.json   │ ← pair-tokens
                                        │  user_settings   │ ← API keys (NOT in git)
                                        └──────────────────┘
```

## Ports

| Port | What | Bound to |
|---|---|---|
| 7892 | sync-server (HTTP + WS + static desktop-app) | 0.0.0.0 (all interfaces) |

Since v1.1 the sync-server also serves the desktop-app static (`express.static(../desktop-app/)`). The old split `:7891` + `:7892` setup is no longer needed — a normal user only opens `http://localhost:7892/`. The optional Cloudflare-Tunnel lifts the server onto a `*.trycloudflare.com` URL without any port-forward, so collaborators outside your LAN can join too.

## Desktop overview layout

The project overview tab is intentionally compact — four blocks aligned with the mobile mockup:

```
┌──────────────────┐  ┌──────────────────┐
│ ONBOARDING       │  │ MINI-CHAT         │
│ 3 steps          │  │ last 3 msgs + input│
└──────────────────┘  └──────────────────┘

┌─────┬─────┬─────┬─────┐
│tasks│rules│ideas│ ⚡  │   ← stat-chips (click = tab switch)
└─────┴─────┴─────┴─────┘

┌──────────────────┐  ┌──────────────────┐
│ SUGGESTIONS      │  │ NOTES             │
│                  │  ├──────────────────┤
│                  │  │ APPOINTMENTS      │
└──────────────────┘  └──────────────────┘

┌────────── BUGS (collapsed when empty) ───────────┐
└──────────────────────────────────────────────────┘
```

Goals + file-tree + tech + path live in a dedicated **Project-Details modal**, reachable via `⋯ → ✎ projekt-details` or by clicking the small `ziele:` preview line under the project description.

**Header bar** (above the tabs) has dedicated buttons:
- `+ handy verbinden` — pair modal with QR + cloudflare-tunnel toggle
- `👥 mitglieder` — member invite + role management
- `🔐 login` — account login / register / logout
- `⚙ settings` — global settings (API keys, Claude CLI)
- `⋯` — more menu (sync, export, IDE-launch, delete)
- `⌃ / ⌄` — header-collapse toggle (hides description + goals-preview + path; persisted in localStorage)

The description text in the header is **clamped to one line with ellipsis** (max-width via flex). Clicking it opens the project-details modal. The flex layout uses `title-block { flex: 1; min-width: 0; }` to prevent long descriptions from pushing the buttons out of the viewport — important for projects with multi-paragraph descriptions.

**Welcome state**: when there are no projects (fresh install, defaultState returns `projects: []`), the main area shows a centered card with "+ erstes projekt anlegen" CTA plus shortcuts to login + settings — no broken project-header for non-existent data.

**Cloud-Code pulse**: when a project has `pendingQuestion` set (Claude emitted `<<<QUESTION>>>` and is waiting for an answer), the cloud-code tab pulses orange with a `❓` prefix until the user opens the tab. Mobile has the analogous `?`-dot on the bottom-nav cloud-icon.

## State model

`state` is a single JSON blob persisted in `store.sqlite` (`kv_store` table, key=`state`).

```js
state = {
  projects: [{
    id, name, description, tech, path, starred, lastSync,
    goals: [string],
    files: [{ id, name, depth }],
    tasks: [{ id, title, done, group: 'in_progress'|'next'|'done', priority, meta, subtasks }],
    rules: [{ id, category, text, active, suggestedBy }],
    ideas: [{ id, text, status, source, createdAt }],
    activity: [{ id, ts, type, text }],
    messages: [{ id, ts, author, authorEmail, text, attachment, mentions }],
    notes: [{ id, ts, updatedAt, author, title, body }],
    appointments: [{ id, ts, when, durationMin, title, notes, attendees }],
    suggestions, bugs, ruleDiffs, removedRules, pendingQuestion
  }],
  syncLog: [],
  ccRunning: bool,
  ccBudget: { totalCostUsd, jobs, ... },
};
```

## Mutations

All state changes go through `applyMutation(type, payload, ctx)`:

1. Lookup handler in `MUT` map (`server.js:~350-700`)
2. Apply (creates a new state copy via `s.projects.map(...)`)
3. Persist (debounced 200ms; or sync for `ADD_PROJECT`/`REMOVE_PROJECT`)
4. `recordAndBroadcastOp` → append to `op_log.sqlite` + broadcast `OP_APPEND` frame
5. Server-side mention parsing → `emitPush(type:"chat_mention", ...)`
6. `broadcastState()` → per-client filtered STATE frame to all WS clients

## Authentication layers

**Pair-token** (legacy, in-memory):
- Created via `/api/pair/init` (6-digit code, 10 min TTL) + `/api/pair/claim`
- OR `/api/pair/desktop-init` (localhost-only, no code)
- Stored in `sessions.json`
- Full access (legacy compatibility)

**User-token** (multi-user):
- `/api/auth/register` (rate-limited, scrypt-hashed) + `/api/auth/login`
- 30-day TTL, stored in `user_sessions` sqlite table
- Permissions enforced via `project_membership` table (roles: owner > member > viewer)
- First user registered (from `localhost`) gets owner of all existing projects

## Persistence layers

| Module | Owns |
|---|---|
| `lib/sqlite_store.js` | `kv_store` (state blob) |
| `lib/users_store.js` | `users` + `user_sessions` tables |
| `lib/project_membership.js` | `project_members` join table (n:m) |
| `lib/op_log_store.js` | `op_log` table (own DB file) |
| `lib/user_settings.js` | `user_settings.json` (API keys) |

## Broadcasting strategy

- **STATE** broadcasts go through `broadcastState()` → filters projects per-client based on session
- **CC_OUTPUT/STATUS/THINKING** go through `broadcastForProject(msg, projectId)` → only members of that project
- **PUSH_NOTIFICATION** goes through `emitPush()` → fan-out (clients filter by `userId`)
- **OP_APPEND** is project-scoped via `selectRecipients`

## WS heartbeat

Server pings every 30s. Clients that don't pong within next interval get `terminate()`. Prevents leaked dead connections.

## Graceful shutdown

On `SIGINT`/`SIGTERM`/`SIGHUP`/`beforeExit`:
1. `persist()` debounce timer is flushed synchronously
2. `sqliteStore.close()` finalizes WAL
3. `process.exit(0)`

This prevents the "I added a project then closed the window and it disappeared" bug.
