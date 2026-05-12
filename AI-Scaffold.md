# AI Scaffold

When you create a new project, Claude can design it for you in two steps.

## The flow

```
[User types name + 1-3 sentence idea]
       │
       ↓
[✨ "claude verbessert die idee"]  ←  optional, cc-call #1
       │                             cleans up + expands description,
       │                             suggests tech stack
       ↓
[User confirms / edits description]
       │
       ↓
[mit claude designen →]            ←  cc-call #2
       │                             generates the full scaffold
       ↓
[Preview with checkboxes per item]
       │
       ↓
[projekt anlegen →]                ←  ADD_PROJECT with selected items
```

## Step 1: Improve description (`mode=improve`)

Input:
```json
{ "mode": "improve", "description": "Website mit login + chat + preise" }
```

Server prompts Claude:
> Du bekommst eine rohe projekt-idee. Verbessere + expandiere sie zu einer detaillierten beschreibung (5-15 sätze)…

Response:
```json
{
  "description": "SaaS landing page with email-auth (bcrypt), real-time WebSocket chat …",
  "techStack": "node",
  "techNotes": "Recommends Next.js + Supabase + Stripe"
}
```

UI overwrites the description input and selects the tech-stack chip. User can edit further.

## Step 2: Scaffold (`mode=scaffold`)

Input:
```json
{ "mode": "scaffold", "description": "<final description>", "name": "wave-fx" }
```

Server prompts Claude:
> Generiere einen vollständigen scaffold-plan: 5-10 PROJEKTZIELE, 10-15 REGELN, 15-25 ERSTE TASKS in phasen (setup → core → polish → launch), DATEISTRUKTUR…

Response:
```json
{
  "goals": ["Email auth working in 1 week", "Stripe checkout in 2 weeks", ...],
  "rules": [
    { "category": "code-stil", "text": "TypeScript strict, no any" },
    { "category": "architektur", "text": "Domain in /lib, infra in /server" },
    ...
  ],
  "tasks": [
    { "title": "npx create-next-app", "priority": 5, "group": "in_progress", "meta": "setup" },
    { "title": "Supabase project setup", "priority": 5, "group": "in_progress", "meta": "setup" },
    { "title": "Stripe checkout", "priority": 4, "group": "next", "meta": "core" },
    ...
  ],
  "files": [
    { "name": "app/", "depth": 0 },
    { "name": "page.tsx", "depth": 1 },
    ...
  ]
}
```

UI shows everything as a checklist — user unchecks items they don't want. Final click on **projekt anlegen →** calls `ADD_PROJECT` mutation with only the selected items.

## Why two steps

- **Better quality**: A vague 1-line idea makes a vague scaffold. Improving the description first gives the second call a sharp brief.
- **User agency**: They see + can edit the improved description before committing to scaffold-generation.
- **Skip-able**: If you already have a clear description, skip step 1 and go straight to scaffold.

## Cost

- ~$0.02 per `improve` (small response)
- ~$0.05 per `scaffold` (long response with 15-25 tasks)

Server-side limit: `--max-budget-usd 0.5` per scaffold call.

## When to skip Scaffold

Click **leer anlegen** (in the modal) instead of **mit claude designen →** — creates an empty project with just name/description/tech/path. Useful when:
- You're importing an existing codebase
- You want manual control over goals/rules/tasks
- You don't have Claude CLI installed yet

## Falling back gracefully

If `claudeCliInfo.installed === false`, the scaffold endpoint returns 503. UI surfaces a hint: "Install Claude CLI via Settings". Users can still use **leer anlegen**.

## Bugs to watch out for

- Claude sometimes hallucinates rules with missing `text` field → server filters them out
- Long descriptions (>10k chars) are rejected with 400
- Task `priority` from Claude may be `double` in JSON (e.g., `5.0`) — server clamps to int 1-5 via `Math.max(1, Math.min(5, Number(p) || 3))`
