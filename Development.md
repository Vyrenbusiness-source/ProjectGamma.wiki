# Development

How to hack on ProjectGamma itself.

## Repo layout

```
ProjectGamma/
├── sync-server/        ← Node.js backend (Express + WS + sqlite)
│   ├── server.js       ← main entry: HTTP routes + WS handlers + mutation map
│   ├── lib/            ← persistence + helpers
│   │   ├── sqlite_store.js          ← state kv_store
│   │   ├── users_store.js           ← users + user_sessions
│   │   ├── project_membership.js    ← role join table
│   │   ├── op_log_store.js          ← audit trail
│   │   ├── user_settings.js         ← API keys (file-based)
│   │   ├── project_access.js        ← checkMutationAccess
│   │   ├── rule_linter.js           ← pre-cc-run guard
│   │   ├── payload_crypto.js        ← E2E crypto (unused yet)
│   │   ├── tls_loader.js            ← self-signed bootstrap
│   │   ├── mcp_resolver.js          ← strips MCPs with missing env
│   │   └── cloudflare_tunnel.js     ← Quick-Tunnel control (auto-downloads cloudflared)
│   ├── mcp.json        ← MCP server configs
│   ├── bin/            ← cloudflared binary (auto-downloaded, gitignored)
│   └── tests/          ← node:test based unit tests
├── desktop-app/        ← React/JSX in-browser (Babel-standalone, no build step)
│   ├── index.html
│   ├── app.jsx                       ← main: Sidebar · MainHead · ScreenOverview · …
│   ├── project_settings_modal.jsx    ← per-project beschreibung/tech/pfad/ziele/dateien
│   ├── members_modal.jsx · team_panel.jsx · more_menu.jsx · …
│   └── (no build step)
├── mobile-app/         ← Flutter
│   ├── lib/
│   │   ├── main.dart
│   │   ├── sync_client.dart         ← InheritedWidget WS+HTTP wrapper
│   │   └── screens/                 ← pairing, projects, tasks, team, settings, project_details
│   └── pubspec.yaml
└── shared-models/      ← codegen for Task/Idea/RuleDiff/Conflict (WIP)
    ├── schemas.json
    └── generator.js
```

## Running locally

### Server
```bash
cd sync-server
npm install
node server.js   # binds 0.0.0.0:7892
```
Env vars (optional):
- `PG_PORT` — override 7892
- `PG_DATA_DIR` — where to put sqlite + json (default: `./data`)
- `PG_TLS=1` — enable self-signed HTTPS (uses `tls_loader.js`)

### Desktop
The sync-server serves the desktop-app static at `/`, so just opening `http://localhost:7892/` after `node server.js` is enough. If you want a separate dev-server (e.g. for live-reload via a different tool):
```bash
cd desktop-app
python -m http.server 7891
# open http://localhost:7891 — sync-client falls back to localhost:7892 for the API
```

### Mobile
```bash
cd mobile-app
flutter run -d <device>
```
For hot-reload during work on the WS protocol, keep `flutter run` attached; state syncs live.

---

## Tests

```bash
cd sync-server
node --test tests/   # all unit tests (node:test)
```

| Test file | What it covers |
|---|---|
| `tests/users_store.test.js` | scrypt hash + verify, session TTL, rate-limit |
| `tests/project_membership.test.js` | roles, last-owner protect, n:m queries |
| `tests/op_log_store.test.js` | seq monotonicity, since-pagination, lamport |
| `tests/op_broadcast.test.js` | recipient filtering by membership |
| `tests/rule_linter.test.js` | warn vs error on pending diffs |
| `tests/payload_crypto.test.js` | scrypt KDF + AES-GCM round-trip |
| `tests/shared_models.test.js` | codegen output stability |

Mobile tests:
```bash
cd mobile-app
flutter test
```

---

## Adding a new mutation

1. Pick a unique name (UPPER_SNAKE), e.g. `ASSIGN_TASK`
2. Add a handler to the `MUT` map in `server.js` (~line 350-700):
   ```js
   ASSIGN_TASK: (s, p) => ({
     ...s,
     projects: s.projects.map(pr =>
       pr.id === p.projectId
         ? { ...pr, tasks: pr.tasks.map(t =>
             t.id === p.taskId ? { ...t, assigneeId: p.userId } : t) }
         : pr
     ),
   }),
   ```
3. If it should be restricted: add to `checkMutationAccess()` in `lib/project_access.js`
4. Add to the **mutation list** in [[API Reference]]
5. Hook up the UI:
   - Desktop: dispatch via `mutate(type, payload)` in `app.js`
   - Mobile: `syncClient.mutate(type, payload)` in `sync_client.dart`
6. Write a test in `tests/` if it has non-trivial logic

---

## Adding a new endpoint

In `server.js`, before the catch-all:
```js
app.get("/api/foo/:id", authMw, async (req, res) => {
  const { session, user } = req;
  // ... your logic
  res.json({ ok: true });
});
```

For member-gated endpoints, use `requireProjectAccess(role)` middleware:
```js
app.post("/api/projects/:id/foo",
  authMw,
  requireProjectAccess("member"),
  (req, res) => { ... }
);
```

Document it in [[API Reference]] before merging.

---

## Adding a new MCP

See [[Cloud Code and MCPs]] § "Adding more MCPs". TL;DR:
1. Edit `sync-server/mcp.json`
2. If the MCP needs env vars, add the key to `KNOWN_KEYS` in `lib/user_settings.js`
3. Restart sync-server

---

## Code style

- **Server**: ES modules, async/await, no TypeScript (yet)
- **Desktop**: JSX in plain JS, single `app.js` file (intentional — easy to read in browser dev-tools)
- **Mobile**: standard Flutter style, no third-party state management (`InheritedWidget` only)
- **Indentation**: 2 spaces everywhere
- **Naming**: `camelCase` for JS, `snake_case` for files, `UPPER_SNAKE` for mutation types

## Conventions

- Mutations are **pure**: `(state, payload) => newState`. Side-effects (broadcast, op-log, push) go in the `applyMutation` wrapper
- All persistence is debounced 200ms, except `CRITICAL` mutations (`ADD_PROJECT`, `REMOVE_PROJECT`, `PATCH_PROJECT`) which persist synchronously
- WS frames are JSON, single-message-per-frame (no fragmentation)
- Tokens are opaque random strings (32 bytes hex), never JWT
- Rate-limits are in-memory (Map<ip, [timestamps]>); rolling 5-minute window

---

## Git workflow

- Push to `main` only when CI is green
- Wiki lives in a **separate** repo: `git@github.com:Vyrenbusiness-source/ProjectGamma.wiki.git` (see [[Home]])
- Commits should be conventional-ish: `feat:`, `fix:`, `refactor:`, `wip:`
- Pre-commit hook runs `node --test tests/` — install with `git config core.hooksPath .githooks`

## Deploy key (optional)

For machines that can't unlock the user's SSH key, generate a deploy-key:
```bash
ssh-keygen -t ed25519 -f ~/.ssh/projectgamma_deploy -N ""
# Add ~/.ssh/projectgamma_deploy.pub as "Deploy Key (write)" on GitHub
# In ~/.ssh/config:
Host github-pg
  HostName github.com
  User git
  IdentityFile ~/.ssh/projectgamma_deploy
  IdentitiesOnly yes
# Then:
git remote set-url origin git@github-pg:Vyrenbusiness-source/ProjectGamma.git
```

---

## Debugging tips

- **State drift between clients**: enable `[broadcast] trace` flag in `server.js` and compare per-client payload sizes
- **CC hangs**: `tail -f` the server log; look for `proc.kill` warnings; check for stale `*.pid` files
- **WS doesn't reconnect**: browser dev-tools → Network → WS → frames; check `REVOKED` or `ERROR` frames
- **Mobile state weird**: `flutter logs` shows all `STATE` payloads — diff them across events
