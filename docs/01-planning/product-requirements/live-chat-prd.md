# Live Chat — Product Requirements

**Status:** Approved
**Author:** Waymaker
**Date:** 2026-03-04
**Last Updated:** 2026-03-04

## Problem Statement

Every business with a website needs a way to talk to visitors in real-time. The conversion difference between a website with live chat and one without is significant — visitors who chat are 3x more likely to convert. Yet most SMBs are stuck between two bad options: pay $39-65/seat/month for Intercom, Drift, or Crisp and fight with feature bloat, aggressive upselling, and data locked in another vendor's silo — or use a free widget like tawk.to and accept no integration with their existing tools, limited customisation, and someone else's branding.

The core workflow is simple: a visitor lands on your website, clicks a chat bubble, types a question, and an agent responds. When agents are offline, the visitor leaves a message and gets an email follow-up. The conversation becomes a contact in the CRM. But live chat tools are standalone silos — the conversation data lives separate from your contacts, your tasks, your email, everything else.

This blueprint builds a live chat system as a WaymakerOS app. Conversations and messages live in Commander Tables (the same database that holds tasks, contacts, and deals). Visitor emails become Commander Contacts. Follow-up emails go through Commander Email. The chat widget is an embeddable JavaScript bundle that works on any website. The agent console is an internal app with a split-pane inbox. The result is live chat that's part of the operating system, not a standalone tool with its own silo.

## Goals

1. **Embeddable chat widget** — A standalone JavaScript widget that works on any website via a single `<script>` tag, with pre-chat form, typing indicators, and offline mode
2. **Agent conversation inbox** — A split-pane console for agents to manage multiple conversations simultaneously with real-time message updates
3. **Agent productivity tools** — Canned responses with shortcuts, internal notes, conversation assignment and transfer, priority management
4. **Contact integration** — Auto-create Commander Contacts from chat visitors when they provide an email address
5. **Email follow-up** — Offline message notifications to agents, resolution summary emails to visitors, transcript export

## Non-Goals

- This is NOT a chatbot or AI auto-responder — agents are humans (AI-assisted responses are a future enhancement)
- This is NOT a full helpdesk ticketing system — no SLA timers, escalation matrices, or multi-channel ticketing
- This is NOT a phone/video call platform — text-based chat only
- This is NOT a social media inbox — no Facebook Messenger, Instagram, or WhatsApp integration
- This is NOT a knowledge base — no FAQ articles or help center (that's a separate blueprint)

## Data Model

### Core Objects

**Conversation** — A single chat thread between a visitor and one or more agents.
- Identity: visitor_name, visitor_email, visitor_id (browser fingerprint/cookie)
- Linking: contact_id (Commander Contact if identified), assigned_agent_id (Clerk user ID)
- Status: open → waiting → resolved → closed
- Priority: normal, high, urgent
- Channel: chat, email (future: sms)
- Metadata: subject, tags, page_url (where the visitor started)
- Tracking: first_response_at (for response time metrics), resolved_at, satisfaction_rating (1-5), satisfaction_comment
- Ownership: assigned_agent_id

**Message** — A single message within a conversation.
- Sender: sender_type (visitor, agent, system), sender_id, sender_name
- Content: content (text), content_type (text, image, file, internal_note)
- Files: file_url (nullable)
- Privacy: is_internal (boolean — internal notes visible only to agents)

**Widget Config** — Organization-level widget settings.
- Branding: company_name, company_logo_url, primary_color, position (bottom-right/bottom-left)
- Messages: welcome_message, offline_message, auto_reply_message
- Behaviour: operating_hours (jsonb), pre_chat_form (jsonb), auto_reply_enabled
- One config per organization

**Canned Response** — A saved reply template for agents.
- Identification: shortcut (e.g., /greeting), title
- Content: the response text
- Organization: category, usage_count, created_by

### Tables Schema (Commander Tables)

```
lc_conversations
├── id (uuid, PK)
├── organization_id (text)
├── visitor_name (text, nullable)
├── visitor_email (text, nullable)
├── visitor_id (text — browser fingerprint or cookie ID)
├── contact_id (text, nullable — Commander contact if identified)
├── assigned_agent_id (text, nullable — Clerk user ID)
├── status (text: open, waiting, resolved, closed)
├── priority (text: normal, high, urgent)
├── channel (text: chat, email)
├── subject (text, nullable)
├── tags (text[], nullable)
├── last_message_at (timestamptz)
├── first_response_at (timestamptz, nullable)
├── resolved_at (timestamptz, nullable)
├── satisfaction_rating (integer, nullable — 1-5)
├── satisfaction_comment (text, nullable)
├── page_url (text, nullable)
├── created_at (timestamptz)
└── updated_at (timestamptz)

lc_messages
├── id (uuid, PK)
├── organization_id (text)
├── conversation_id (uuid, FK → lc_conversations)
├── sender_type (text: visitor, agent, system)
├── sender_id (text — visitor_id or Clerk user ID)
├── sender_name (text)
├── content (text, required)
├── content_type (text: text, image, file, internal_note)
├── file_url (text, nullable)
├── is_internal (boolean, default false)
├── created_at (timestamptz)

lc_widget_config
├── id (uuid, PK)
├── organization_id (text, unique)
├── welcome_message (text, default 'Hi! How can we help you today?')
├── offline_message (text, default 'We''re offline right now. Leave us a message!')
├── position (text: bottom-right, bottom-left)
├── primary_color (text, default '#2563EB')
├── company_name (text)
├── company_logo_url (text, nullable)
├── operating_hours (jsonb, nullable)
├── pre_chat_form (jsonb)
├── auto_reply_enabled (boolean, default false)
├── auto_reply_message (text, nullable)
├── created_at (timestamptz)
└── updated_at (timestamptz)

lc_canned_responses
├── id (uuid, PK)
├── organization_id (text)
├── shortcut (text, required — e.g. '/greeting', '/pricing')
├── title (text, required)
├── content (text, required)
├── category (text, nullable)
├── usage_count (integer, default 0)
├── created_by (text, Clerk user ID)
├── created_at (timestamptz)
└── updated_at (timestamptz)
```

### Operating Hours JSON Structure

```json
{
  "timezone": "America/New_York",
  "schedule": {
    "mon": { "start": "09:00", "end": "17:00" },
    "tue": { "start": "09:00", "end": "17:00" },
    "wed": { "start": "09:00", "end": "17:00" },
    "thu": { "start": "09:00", "end": "17:00" },
    "fri": { "start": "09:00", "end": "17:00" },
    "sat": null,
    "sun": null
  }
}
```

### Pre-Chat Form JSON Structure

```json
{
  "enabled": true,
  "fields": [
    { "id": "name", "label": "Your name", "type": "text", "required": true },
    { "id": "email", "label": "Email address", "type": "email", "required": true },
    { "id": "department", "label": "Department", "type": "select", "required": false, "options": ["Sales", "Support", "Billing"] }
  ]
}
```

### Commander Integration Map

| Action | Commander Tool | How |
|--------|---------------|-----|
| All chat data | Tables | `commander-table-operations` → CRUD on lc_conversations, lc_messages, lc_widget_config, lc_canned_responses |
| Visitor → Contact | Contacts | `commander-contacts` → auto-create contact when visitor provides email, link via contact_id |
| Email follow-up | Email | `commander-email-send` → agent notifications (new conversation), resolution summary to visitor |
| Transcript export | Chats | `commander-chat-operations` → export conversation as formatted text/email |
| Workflow triggers | Automations | `commander-automation-operations` → auto-assign conversations, notify on unresponded chats |

## Proposed Solution

### Overview

A dual-app system deployed to Waymaker Host: (1) a CX chat widget — a standalone JavaScript bundle embeddable on any website via a `<script>` tag, and (2) an EX agent console — an internal React app for managing conversations. All data lives in Commander Tables. Visitor emails become Commander Contacts. Follow-up emails go through Commander Email.

The widget is the customer experience. The console is the agent experience. Commander is the data layer connecting them.

### Key Views

1. **Agent Console — Inbox** (`/`) — Home page. Three-pane layout: conversation list (left, 300px) with status filters and search, active chat thread (center) with message input bar, customer info sidebar (right, 280px) with visitor details and conversation history.

2. **Chat Widget** (embedded) — Floating chat bubble on customer websites. Opens to a chat panel with pre-chat form (name, email), message thread, typing indicator, file sharing, and minimize/maximize toggle. Offline mode shows a message form.

3. **Canned Responses** (`/canned-responses`) — Management page for saved replies. Table with shortcut, title, content preview, category, and usage count. Add/edit modal. In the agent console, typing "/" in the message input shows matching responses.

4. **Widget Settings** (`/settings`) — Configuration page for the chat widget. Appearance (colours, logo, position), messages (welcome, offline, auto-reply), operating hours (timezone + daily schedule), and pre-chat form builder. Live preview on the right.

5. **Dashboard** (`/dashboard`) — Support metrics: open conversation count, average first response time, resolution rate, satisfaction score, conversations trend chart, agent workload distribution, busiest hours heatmap.

### User Flow — Visitor

1. Visitor lands on a website with the chat widget embedded
2. Chat bubble appears in the bottom-right corner
3. Visitor clicks bubble → pre-chat form appears (name, email)
4. Visitor fills form and types first message
5. Message appears in the agent console for the assigned agent
6. Agent responds → visitor sees the reply in real-time
7. Conversation continues until resolved
8. After resolution: satisfaction survey (1-5 stars)

### User Flow — Agent

1. Agent opens the agent console from Host
2. Sees conversation list with unread indicators and status badges
3. Clicks a conversation → message thread loads in center pane
4. Types reply in message input → sends with Enter or Cmd+Enter
5. Uses "/" to insert canned responses
6. Toggles internal note mode for private comments (yellow background)
7. Assigns conversation to another agent if needed
8. Sets priority (normal, high, urgent) and adds tags
9. Resolves conversation when issue is handled

## Scope

### Phase 1 (MVP) — Chat Widget & Agent Console

- [ ] App scaffold: React + Vite + Tailwind + Clerk auth
- [ ] Tables schema: lc_conversations, lc_messages, lc_widget_config, lc_canned_responses
- [ ] API layer: CRUD operations for all tables via authenticated edge function
- [ ] Chat widget: standalone JS bundle, embeddable via `<script>` tag
- [ ] Widget features: pre-chat form (name, email), message input, typing indicator, message history, minimize/maximize
- [ ] Widget config: company name, primary colour, welcome message, position
- [ ] Agent console: three-pane layout (conversation list, active chat, customer info sidebar)
- [ ] Conversation list: status filters (open, waiting, resolved, closed), search by visitor name/email
- [ ] Active chat: message thread with agent/visitor/system bubbles, message input with send button
- [ ] Customer info sidebar: visitor details, conversation history
- [ ] Real-time messaging: Supabase Realtime or polling every 3 seconds
- [ ] Conversation status management: open → waiting → resolved → closed
- [ ] System messages: "Agent joined", "Conversation resolved"

### Phase 2 — Agent Tools

- [ ] Agent assignment: assign conversation to self or another agent
- [ ] Canned responses CRUD: /canned-responses management page
- [ ] Canned response insertion: type "/" in message input → dropdown of matching responses
- [ ] Internal notes: toggle "internal note" mode — yellow background, visible only to agents
- [ ] Conversation transfer: assign to different agent, system message "Transferred to [Agent]"
- [ ] Priority setting: normal, high, urgent — with colour indicators
- [ ] Conversation tagging: add/remove tags
- [ ] Customer info enrichment: previous conversations, page URL, browser info

### Phase 3 — Contacts & Email Follow-up

- [ ] Auto-create Commander Contact when visitor provides email
- [ ] Link conversation to Contact via contact_id
- [ ] Offline mode: when no agents online, show offline form → create conversation + email notification
- [ ] Email follow-up on resolved conversations (resolution summary)
- [ ] Conversation transcript export (formatted email)
- [ ] Agent notification emails (new conversation, unresponded after X minutes)

### Phase 4 — Dashboard & Polish

- [ ] Dashboard: open conversations, avg first response time, avg resolution time, satisfaction score
- [ ] Conversations trend chart (last 30 days)
- [ ] Agent workload distribution chart
- [ ] Busiest hours heatmap
- [ ] Satisfaction survey after resolution (1-5 stars + comment)
- [ ] Widget customisation: operating hours with timezone, auto-reply, custom CSS, position
- [ ] Embed code generator (script tag with org ID)
- [ ] Mobile responsive: agent console swipe between list and chat
- [ ] Keyboard shortcuts: Cmd+Enter send, Cmd+K search, Cmd+/ canned responses
- [ ] Sound notifications for new messages
- [ ] waymaker.config.ts manifest for Host Schema
- [ ] Deploy-ready configuration

### Out of Scope

- AI chatbot or auto-responder (future enhancement)
- Video or voice calling
- Social media channel integration (Facebook, Instagram, WhatsApp)
- Full helpdesk ticketing with SLA timers and escalation
- Knowledge base or FAQ articles (separate blueprint)
- Co-browsing or screen sharing
- Chatbot flow builder
- Multi-language widget translations (future enhancement)

## Success Criteria

| Metric | Target |
|--------|--------|
| Widget load time | < 100KB bundle, < 1 second to interactive |
| First message to agent | < 5 seconds (real-time delivery) |
| Agent response workflow | < 10 seconds to read + type + send a canned response |
| Embed setup | < 2 minutes from script tag to working widget |
| Build time (with AI) | < 5 hours for all 4 phases |

## Dependencies

- WaymakerOS organization with Commander access
- Commander Tables for data storage
- Commander Contacts for visitor-to-contact conversion
- (Optional) Commander Email for follow-up notifications
- (Optional) Commander Automations for auto-assignment
- (Optional) Commander Chats for transcript export

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Real-time latency | Medium | High | Polling fallback at 3s intervals; Supabase Realtime as primary |
| Widget conflicts with host page CSS | Medium | Medium | Shadow DOM or strict CSS scoping with unique prefixes |
| High conversation volume | Low | Medium | Pagination on conversation list; archive old conversations |
| Cross-origin widget issues | Medium | Low | CORS headers on API; widget loaded via script tag avoids most issues |
| Agents miss new conversations | Medium | High | Sound notifications, browser notifications, email fallback |

## Open Questions

- [x] Internal (EX) or external (CX)? **Both — CX widget for visitors, EX console for agents**
- [x] AI auto-responder? **Out of scope — future enhancement**
- [x] Video/voice? **Out of scope — text chat only**
- [ ] Shadow DOM for widget isolation? **Recommended but optional — CSS prefix scoping as fallback**
- [ ] Browser notifications for agents? **Phase 4 — nice to have, not blocking**
