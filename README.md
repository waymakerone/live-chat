# Live Chat

A complete live chat system built on WaymakerOS. Embed a chat widget on your website, manage conversations from an agent console, follow up via email, and track support metrics — all integrated with Commander Tables, Contacts, and Automations.

## What You Get

- **Chat Widget** — Embeddable widget for your website with pre-chat form, typing indicators, file sharing, and offline mode
- **Agent Console** — Split-pane inbox with conversation list, message thread, and customer info sidebar
- **Canned Responses** — Saved replies with shortcuts (type /greeting to insert), categories, and usage tracking
- **Internal Notes** — Private agent-only notes within conversations (yellow background, never visible to visitors)
- **Contact Integration** — Auto-create Commander contacts when visitors provide their email
- **Email Follow-up** — Offline notifications to agents, resolution summary emails to visitors
- **Satisfaction Survey** — Post-resolution 1-5 star rating with optional comment
- **Dashboard** — Open conversations, avg response time, resolution rate, satisfaction score, agent workload, busiest hours

## Commander Tools Used

| Tool | How Live Chat Uses It |
|------|------|
| **Tables** | All chat data (conversations, messages, widget config, canned responses) |
| **Contacts** | Auto-create contacts from chat visitors with email |
| **Email** | Agent notifications, offline follow-up, resolution summaries |
| **Chats** | Transcript export, conversation management |
| **Automations** | Auto-assignment, notification triggers |

## How to Build

1. Clone this blueprint into your project
2. Open `CLAUDE.md` — it's the router file for your AI coding tool
3. Read the PRD in `docs/01-planning/product-requirements/`
4. Work through the 4 phase prompts in `docs/02-working/prompts/active/`
5. Point Claude Code, Cursor, or Codex at each phase and build

**Estimated build time:** 4-5 hours across all 4 phases.

## Build Phases

| Phase | What You Get |
|-------|-------------|
| 1 — Chat Widget & Agent Console | App scaffold, schema (4 tables), embeddable chat widget (CX), agent conversation inbox (EX), real-time messaging |
| 2 — Agent Tools | Assignment, canned responses, internal notes, conversation transfer, priority, tagging |
| 3 — Contacts & Email | Auto-create Commander contacts, offline mode, email follow-up, transcript export, agent notifications |
| 4 — Dashboard & Polish | Analytics dashboard, satisfaction survey, widget customisation, embed code generator, mobile responsive, keyboard shortcuts |

## Prerequisites

- WaymakerOS organization with Commander access
- Commander Tables enabled
- Commander Contacts enabled
- (Optional) Commander Email for follow-up notifications
- (Optional) Commander Automations for auto-assignment
