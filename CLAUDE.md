# Live Chat

Embed a chat widget on your website, manage conversations from an agent console, and follow up via email — powered by Commander Tables, Contacts, and Automations. Replaces Intercom, Drift, and Crisp.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + TypeScript + Vite + Tailwind CSS |
| Auth | Clerk (via WaymakerOS) |
| Data | Commander Tables (Supabase PostgreSQL) |
| Real-time | Supabase Realtime (or polling every 3s) |
| Widget | Standalone JS bundle (embeddable via script tag) |
| Charts | recharts |
| Hosting | Waymaker Host (CX widget + EX agent console) |

## Documentation

| Folder | Contents |
|--------|----------|
| `docs/01-planning/product-requirements/` | PRD — data model, views, integration map |
| `docs/02-working/prompts/active/` | Build prompts — 4 phases with YAML front matter |
| `docs/02-working/sessions/` | Session briefs as you build |
| `docs/03-knowledge/` | Patterns discovered during the build |

## Build Phases

| Phase | Prompt | Status |
|-------|--------|--------|
| 1 — Chat Widget & Agent Console | `docs/02-working/prompts/active/phase-1-widget-and-console.md` | todo |
| 2 — Agent Tools | `docs/02-working/prompts/active/phase-2-agent-tools.md` | todo |
| 3 — Contacts & Email | `docs/02-working/prompts/active/phase-3-contacts-and-email.md` | todo |
| 4 — Dashboard & Polish | `docs/02-working/prompts/active/phase-4-dashboard-and-polish.md` | todo |

## Data Model (Quick Reference)

```
lc_widget_config (org settings)
lc_canned_responses (agent shortcuts)

lc_conversations ──< lc_messages
       │
  visitor info + contact_id
  (Commander Contacts)
```

- **Conversation** is the core record — one thread between a visitor and agents, with status tracking (open, waiting, resolved, closed)
- **Message** belongs to a conversation — text from visitor, agent, or system, supports internal notes visible only to agents
- **Widget Config** is org-level settings — welcome message, colours, operating hours, pre-chat form
- **Canned Response** is a saved reply with a shortcut (e.g., /greeting) for fast agent replies

## Commander Integration

| Action | Commander Tool | API |
|--------|---------------|-----|
| All chat data | Tables | `commander-table-operations` → CRUD on lc_conversations, lc_messages, lc_widget_config, lc_canned_responses |
| Visitor → Contact | Contacts | `commander-contacts` → auto-create contact when visitor provides email |
| Email follow-up | Email | `commander-email-send` → offline notifications, resolution summaries |
| Chat operations | Chats | `commander-chat-operations` → transcript export, conversation management |
| Workflow triggers | Automations | `commander-automation-operations` → agent notifications, auto-assignment |

## Critical Rules

- All data lives in Commander Tables — the app is the view + logic layer
- Auth via Clerk: `useAuth().getToken()` → Bearer token on all API calls
- API calls POST to `${SUPABASE_URL}/functions/v1/{function-name}` with `{ action, data }` body
- Chat widget is a standalone JS bundle — embeddable on any website via `<script>` tag
- Agent console is the internal (EX) app — requires Clerk auth
- Real-time messaging via Supabase Realtime subscriptions or polling every 3 seconds
- Design tokens: Blue `#2563EB` primary, Agent bubble `#EFF6FF`, Customer bubble `#F3F4F6`, Green `#059669` resolved, Yellow `#D97706` waiting, Red `#DC2626` urgent
- Use Geist font family
- All tables scoped by `organization_id` with RLS policies
- Internal notes (is_internal = true) are never visible to visitors

## How to Build

1. Read the PRD: `docs/01-planning/product-requirements/live-chat-prd.md`
2. Work through each phase prompt in order
3. Update the YAML `status` field as you go: `todo` → `in-progress` → `review` → `done`
4. Write session briefs in `docs/02-working/sessions/completed/` between sessions

## Quick Reference

| What | How |
|------|-----|
| Dev server | `npm run dev` |
| Build | `npm run build` |
| Tables API | `commander-table-operations` → `query`, `insert`, `update`, `delete` |
| Contacts API | `commander-contacts` → create, link |
| Email API | `commander-email-send` → notifications, summaries |
| Widget embed | `<script src="https://your-host.waymakerone.com/widget.js" data-org="ORG_ID"></script>` |
