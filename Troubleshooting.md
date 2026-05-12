# Troubleshooting

Common issues and how to fix them.

## Connection issues

### Mobile stuck on "verbinde…"
1. Confirm the sync-server is running: open `http://<desktop-ip>:7892/health` in a browser
2. Make sure phone + desktop are on the **same** Wi-Fi (no guest network)
3. Allow port 7892 in the Windows Firewall (`netsh advfirewall firewall add rule name="PG" dir=in action=allow protocol=TCP localport=7892`)
4. If you have VPN/ZeroTier: disconnect it on the desktop — the QR may have picked up a tunnel IP. Server now ranks home subnets first, but a fresh QR after disabling helps
5. **Bypass LAN entirely**: start the Cloudflare-Tunnel in the pairing dialog (`+ handy verbinden → 🌐 internet-tunnel`). QR will encode the tunnel URL and the phone works from any network
6. Fallback: USB tunnel — `adb reverse tcp:7892 tcp:7892`, then use `host=localhost` manually

### Cloudflare-Tunnel fails to start
- First start downloads `cloudflared` (~25 MB) into `sync-server/bin/`. Check your internet
- Corporate firewall blocking outbound to `*.cloudflare.com`? Tunnel needs that
- macOS auto-download is intentionally disabled — install via `brew install cloudflared` and the server picks it up from `$PATH` (TODO)
- Status: `GET /api/tunnel/status` returns `{ status, url, error }` — `error` field has the cloudflared stderr message

### "server nicht erreichbar"
The mobile app cycles through 4 fallback stages (primary host → alt hosts → public-IP → LAN-scan). If all fail:
- Tap **scan LAN again**
- Or **reset session** and re-pair with a fresh QR

### WebSocket disconnects every 30s
Heartbeat is timing out. Check:
- `ws://…/ws?token=…` reachable? (HTTP-upgrade not blocked by proxy)
- Token still valid? (`GET /api/auth/me` returns 200)
- Reverse proxy buffering pings? — disable buffering or extend timeout >30s

---

## Persistence issues

### "Project disappeared after closing the app"
Fixed in current builds. If it recurs:
1. Check `sync-server` exits cleanly: should log `[graceful] persisted + sqlite closed`
2. Look at `store.sqlite-journal` / `-wal` — if they exist after shutdown, persist was not flushed
3. Workaround: trigger a star/unstar before closing → forces immediate persist

### State seems stale on one client
- Client may not have received the latest `STATE` frame
- Force resync: refresh browser tab (desktop) or pull-to-refresh on project list (mobile)
- Server-side check: `GET /api/state` returns the same data?

---

## Auth issues

### "registration failed (403)"
Bootstrap rule: the **first** user must register from `localhost`. If the server is on another machine:
- SSH-tunnel: `ssh -L 7892:localhost:7892 user@server`, then register against `http://localhost:7892`
- Or temporarily run sync-server on your local machine, register, then move the `user_settings.json` + sqlite over

### "wrong credentials" but I know the password
- Rate-limit: 5 fails / 5min / IP — wait or restart the server
- Password hashing changed? Check `users.hashMeta` is `scrypt:N=32768`
- Email is lowercase-compared — `Alice@…` and `alice@…` are the same user

### Pair-token shows "invalid"
- TTL expired (10 min for unclaimed code, 30 days for claimed token)
- Server restarted and `sessions.json` was deleted/corrupted → re-pair

---

## Cloud-Code issues

### "claude: command not found"
Claude CLI not installed. Either:
- **Settings → install claude** in the UI (runs `npm install -g @anthropic-ai/claude-code`)
- Or manually: `npm install -g @anthropic-ai/claude-code`
- Verify: `claude --version`

### CC runs but no output
- Check API key is set: **Settings → API-keys → ANTHROPIC_API_KEY**
- Look at server logs for `[cc] stderr`
- Rate-limit? Auto-pump pauses for 10 min after hitting limits
- `claudeBin` path correct? Check `GET /api/setup/deps`

### "rule-linter blockiert: pending rule_diffs"
Some rule suggestions are awaiting your approval:
- Open the **regeln** tab → approve/reject pending diffs
- Or **autopump**: this is now a warning, not a hard block; cc still runs

### Self-review fails with low confidence
Claude saw issues. Look in the activity feed for the `REVIEW issues:` entries. Common causes:
- Tests broke → run `npm test` / `flutter test`
- Linter errors → run linter manually
- Unfinished sub-task → re-run cc with hint

---

## MCP issues

### MCP "ref-tools" missing in CC
- `REF_API_KEY` not set → **Settings → API-keys**
- `mcp_resolver.js` strips servers with unset env vars at spawn time (intentional)

### Puppeteer can't launch Chrome
- Chrome not installed system-wide → install Chrome or set `PUPPETEER_EXECUTABLE_PATH`
- Headless mode blocked by sandbox → run sync-server with `--no-sandbox` (dev only)

---

## Build / install issues

### `npm install` fails on `better-sqlite3`
We use Node's built-in `node:sqlite` (Node ≥ 22). Make sure your Node version is current:
```bash
node --version  # ≥ 22.5
```

### Flutter "no devices found"
- USB-debugging enabled? Settings → Developer options
- Driver: `adb devices` shows the phone?
- Permissions popup on phone confirmed?

### Desktop app blank page
- Browser blocking inline scripts? Check console for CSP errors
- `sync-server` on a different port? Edit `desktop-app/config.js` → `SYNC_PORT`

---

## Data issues

### "I accidentally removed a project"
- Op-log keeps a full mutation history: `GET /api/projects/:id/ops?since=0` (if you remember the project ID)
- Manual restore: edit `store.sqlite` via DB browser, restore from latest `kv_store` backup, restart server

### Members modal shows "user not found"
- The invitee must have an account first. Send them the registration instructions
- Email case-sensitivity: server lowercases on lookup, but the input field doesn't auto-lowercase — re-type carefully

### Activity feed flooded with rule suggestions
- Increase per-task budget cap to avoid loop: `state.ccBudget.perTaskUsd`
- Or `REMOVE_RULE` for spammy rules so the prompt's "kürzlich entfernt" list dissuades Claude from re-proposing

---

## Performance

### sync-server eats RAM
- `op_log.sqlite` grows unbounded → run `VACUUM` periodically
- Many large attachments → check `<project.path>/.pg-uploads/` for cleanup
- WS broadcasts O(clients × projects) — large teams may need filtering tweaks in `broadcastState()`

### CC runs take forever
- Big repo? `filesystem` MCP scans take time → limit allowed dirs in `mcp.json`
- Lower the per-run word cap in the prompt template (`server.js#prompt builder`)

---

## Last resort

```bash
# Stop server
# Backup
cp store.sqlite store.sqlite.bak
cp op_log.sqlite op_log.sqlite.bak
cp -r user_settings.json sessions.json /backup

# Wipe and restart
rm sessions.json     # forces re-pair
# (keep store.sqlite — that's your data!)
node server.js
```

If all else fails, open an issue at [GitHub](https://github.com/Vyrenbusiness-source/ProjectGamma/issues) with:
- Server log (last 200 lines)
- Browser console / `flutter logs`
- `GET /api/setup/deps` output
