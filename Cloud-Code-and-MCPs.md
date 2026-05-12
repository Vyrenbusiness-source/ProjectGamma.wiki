# Cloud Code and MCPs

How Claude works autonomously inside ProjectGamma.

## Cloud-Code in 1 sentence

When you toggle CC on, ProjectGamma spawns `claude --print …` with your active tasks/rules/goals as context, MCPs configured, and streams the output back into the project's activity feed.

## Lifecycle

```
[user clicks "an claude"]
       │
       ↓
triggerCc(projectId, taskId?, prompt?)
       │
       ├── lintBeforeRun()           ← pending rule-diffs? → warn
       ├── prepare prompt:
       │     - active rules
       │     - inactive rules (info)
       │     - recently removed rules ("don't suggest these again")
       │     - goals
       │     - task title
       │     - user prompt
       │     - protocol: <<<TASK_PLAN/STATUS/RULE_SUGGESTIONS/QUESTION>>>
       ├── resolveMcpConfig()        ← strip MCPs with missing env vars
       ├── spawn(claudeBin, args)    ← shell:true, validated cwd
       │
       └── stream stdout:
              ├── strip <<<...>>> blocks from CC_OUTPUT broadcast
              ├── parse TASK_PLAN → ADD_SUBTASK
              └── activity-feed events
       on close:
              ├── parse <<<QUESTION>>> → SET_PENDING_QUESTION
              ├── parse <<<TASK_STATUS>>> → SELF_REVIEW + TOGGLE_TASK
              ├── parse <<<RULE_SUGGESTIONS>>> → classifier: rule vs idea
              └── token-count + cost tracking
```

## Prompt template

For each cc-run, the server builds a prompt like:

```
Arbeite am Projekt: <name> (<tech>).

PROJEKTZIELE:
- goal 1
- ...

AKTIVE REGELN (immer einhalten):
- rule 1
- ...

INAKTIVE REGELN (zur info):
- ...

KÜRZLICH ENTFERNTE REGELN (NICHT erneut vorschlagen):
- ...

AUFGABE:
<task title or user prompt>

WICHTIG: Halte deine Antwort kurz (max 250 Wörter)...

[Protocol instructions for TASK_PLAN, TASK_STATUS, RULE_SUGGESTIONS, QUESTION]
```

The server then **strips** `<<<…>>>` blocks from the user-facing output stream — only natural prose reaches the activity feed.

## Question flow

When Claude is uncertain about a project decision:

1. Claude emits `<<<QUESTION>Should we use Stripe or Lemon Squeezy?>>>` in its output
2. Server parses it on `proc.close` → `SET_PENDING_QUESTION` mutation
3. UI shows a yellow card above the prompt: **❓ Should we use Stripe or Lemon Squeezy?**
4. User can:
   - Type an answer + send → triggers new cc-run with context "Question: X / Answer: Y / continue"
   - Click **autonom weiter** → triggers new cc-run with "no answer, decide yourself and continue"
   - Both clear the `pendingQuestion`

Claude is instructed: **only one question per run**, only for significant decisions.

## Self-review

When Claude marks a task `done=true`:
1. Server triggers a second cc-run with the prompt "review your own work"
2. Claude inspects changed files via Read tool
3. Returns `<<<REVIEW {"ok": bool, "issues": [...], "confidence": 0.0-1.0}>>>`
4. If `ok=true`: subtasks + task auto-checkmarked
5. If `ok=false`: stays open, issues added to activity

## Auto-pump

When `ccRunning=true` and no job is running:
- Every 25s: find highest-priority in_progress task → trigger cc
- 90s cooldown per task (prevents loops)
- Pauses for 10 min after detecting Claude API rate-limit
- Skips projects without `project.path`

## MCPs

Configured in `sync-server/mcp.json`. The server's `mcp_resolver.js` filters out servers whose env vars are missing at spawn time.

| MCP | Purpose | Needs |
|---|---|---|
| **filesystem** | Read/write files in project | (none) |
| **sequential-thinking** | Multi-step reasoning | (none) |
| **context7** | Up-to-date library docs (npm, pypi, …) | (none; key optional) |
| **puppeteer** | Browser automation | Chrome present |
| **code-runner** | Execute code snippets | runtime (node/python/…) present |
| **ref-tools** | API documentation lookup | `REF_API_KEY` |
| **fetch** | Generic HTTP requests | (none) |
| **github** | Repo/PR/issue access | `GITHUB_PERSONAL_ACCESS_TOKEN` |

Env vars come from **Settings → API-keys** (stored in `user_settings.json`). The server injects them into each spawn.

## Adding more MCPs

Edit `sync-server/mcp.json` and restart the server. Format:
```json
"my-mcp": {
  "command": "npx",
  "args": ["-y", "<package-name>"],
  "env": { "MY_API_KEY": "${MY_API_KEY}" }
}
```

If env var is referenced (`${...}`), add it to `KNOWN_KEYS` in `lib/user_settings.js` so the Settings UI offers a field.

## Image attachments to Claude

Both the team-chat AND cloud-code prompt support image attachments:
1. User picks image (mobile: camera/gallery, desktop: file picker)
2. Server stores it at `<project.path>/.pg-uploads/<random>.<ext>`
3. Client prepends to prompt:
   ```
   ANHÄNGE (im projekt-root lesen via Read-tool):
     - .pg-uploads/abc.jpg (screenshot.jpg)
   <user prompt>
   ```
4. Claude reads it via filesystem-MCP

## Budget tracking

Per-run cost is estimated from token count (4 chars ≈ 1 token):
- Input: $3 / MTok (Sonnet 4.x pricing)
- Output: $15 / MTok

Hard limit `--max-budget-usd` per task: `state.ccBudget.perTaskUsd` (default 2.0).
After hitting Claude's monthly limit, auto-pump pauses for 10 minutes.

## Streaming "thinking" indicator

While CC is running but no stdout chunks have arrived yet, the server emits `CC_THINKING` WS frames every 1.5s. Clients render a typing-dot animation. Stops once real output starts streaming.
