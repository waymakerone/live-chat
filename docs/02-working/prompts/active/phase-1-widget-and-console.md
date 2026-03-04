---
sync:
  type: doc
  layer: Live Chat
build:
  status: todo
  phase: 1
  priority: P0
  depends_on: []
  started_at: null
  completed_at: null
---

# Phase 1: Chat Widget & Agent Console

**Goal:** App scaffold with auth, data schema (4 tables), embeddable chat widget (CX) with pre-chat form and messaging, agent conversation inbox (EX) with three-pane layout, and real-time message delivery.

**PRD Reference:** `docs/01-planning/product-requirements/live-chat-prd.md` — Phase 1

---

## What to Build

### 1. Project Setup

Create a React + Vite + TypeScript + Tailwind app with two build targets: the agent console (standard SPA) and the chat widget (standalone JS bundle).

**Files:**
- `src/main.tsx` — Clerk provider wrapper for agent console
- `src/App.tsx` — Router with routes: `/`, `/canned-responses`, `/settings`, `/dashboard`
- `src/lib/api.ts` — Authenticated fetch helper for Commander Tables
- `src/lib/realtime.ts` — Supabase Realtime subscription helper (or polling fallback)
- `src/lib/types.ts` — TypeScript interfaces for Conversation, Message, WidgetConfig, CannedResponse
- `src/index.css` — Tailwind base + design tokens
- `src/widget/` — Standalone chat widget source (separate build entry)
- `src/widget/Widget.tsx` — Root widget component
- `src/widget/widget-entry.ts` — Script tag entry point, mounts widget to host page

**TypeScript interfaces:**
```typescript
interface Conversation {
  id: string;
  organization_id: string;
  visitor_name: string | null;
  visitor_email: string | null;
  visitor_id: string;
  contact_id: string | null;
  assigned_agent_id: string | null;
  status: 'open' | 'waiting' | 'resolved' | 'closed';
  priority: 'normal' | 'high' | 'urgent';
  channel: 'chat' | 'email';
  subject: string | null;
  tags: string[] | null;
  last_message_at: string;
  first_response_at: string | null;
  resolved_at: string | null;
  satisfaction_rating: number | null;
  satisfaction_comment: string | null;
  page_url: string | null;
  created_at: string;
  updated_at: string;
}

interface Message {
  id: string;
  organization_id: string;
  conversation_id: string;
  sender_type: 'visitor' | 'agent' | 'system';
  sender_id: string;
  sender_name: string;
  content: string;
  content_type: 'text' | 'image' | 'file' | 'internal_note';
  file_url: string | null;
  is_internal: boolean;
  created_at: string;
}

interface WidgetConfig {
  id: string;
  organization_id: string;
  welcome_message: string;
  offline_message: string;
  position: 'bottom-right' | 'bottom-left';
  primary_color: string;
  company_name: string;
  company_logo_url: string | null;
  operating_hours: OperatingHours | null;
  pre_chat_form: PreChatForm;
  auto_reply_enabled: boolean;
  auto_reply_message: string | null;
  created_at: string;
  updated_at: string;
}

interface OperatingHours {
  timezone: string;
  schedule: Record<string, { start: string; end: string } | null>;
}

interface PreChatForm {
  enabled: boolean;
  fields: PreChatField[];
}

interface PreChatField {
  id: string;
  label: string;
  type: 'text' | 'email' | 'select';
  required: boolean;
  options?: string[];
}

interface CannedResponse {
  id: string;
  organization_id: string;
  shortcut: string;
  title: string;
  content: string;
  category: string | null;
  usage_count: number;
  created_by: string;
  created_at: string;
  updated_at: string;
}
```

**Auth pattern (agent console):**
```typescript
import { useAuth } from '@clerk/clerk-react'

const { getToken } = useAuth()
const token = await getToken()

const res = await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`,
  },
  body: JSON.stringify({ action: 'query', data: { table: 'lc_conversations', filters: {} } }),
})
```

**Widget API pattern (no Clerk — uses org ID for public access):**
```typescript
// Widget uses a public endpoint scoped by organization_id
const res = await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'x-organization-id': orgId,
  },
  body: JSON.stringify({
    action: 'insert',
    data: {
      table: 'lc_messages',
      record: { conversation_id, sender_type: 'visitor', sender_id: visitorId, content, sender_name: visitorName },
    },
  }),
})
```

### 2. Database Schema

Create these tables in Commander Tables. Use the API or run migrations directly.

**lc_conversations** — One row per chat thread:

| Column | Type | Notes |
|--------|------|-------|
| id | uuid, PK | auto-generated |
| organization_id | text | Clerk org ID |
| visitor_name | text, nullable | from pre-chat form |
| visitor_email | text, nullable | from pre-chat form |
| visitor_id | text | browser fingerprint or cookie ID |
| contact_id | text, nullable | Commander contact if identified (Phase 3) |
| assigned_agent_id | text, nullable | Clerk user ID |
| status | text | open, waiting, resolved, closed |
| priority | text | normal, high, urgent |
| channel | text | chat, email |
| subject | text, nullable | optional subject line |
| tags | text[] | conversation tags (Phase 2) |
| last_message_at | timestamptz | updated on each new message |
| first_response_at | timestamptz, nullable | set when first agent message sent |
| resolved_at | timestamptz, nullable | set when status → resolved |
| satisfaction_rating | integer, nullable | 1-5 (Phase 4) |
| satisfaction_comment | text, nullable | (Phase 4) |
| page_url | text, nullable | URL where visitor started chat |
| created_at | timestamptz | auto-generated |
| updated_at | timestamptz | auto-updated |

**lc_messages** — One row per message:

| Column | Type | Notes |
|--------|------|-------|
| id | uuid, PK | auto-generated |
| organization_id | text | Clerk org ID |
| conversation_id | uuid, FK | → lc_conversations |
| sender_type | text | visitor, agent, system |
| sender_id | text | visitor_id or Clerk user ID |
| sender_name | text | display name |
| content | text | message text |
| content_type | text | text, image, file, internal_note |
| file_url | text, nullable | attachment URL |
| is_internal | boolean | default false — internal notes (Phase 2) |
| created_at | timestamptz | auto-generated |

**lc_widget_config** — One row per organization:

| Column | Type | Notes |
|--------|------|-------|
| id | uuid, PK | auto-generated |
| organization_id | text, unique | one config per org |
| welcome_message | text | default "Hi! How can we help you today?" |
| offline_message | text | default "We're offline right now. Leave us a message!" |
| position | text | bottom-right, bottom-left |
| primary_color | text | default #2563EB |
| company_name | text | shown in widget header |
| company_logo_url | text, nullable | logo in widget header |
| operating_hours | jsonb, nullable | timezone + daily schedule |
| pre_chat_form | jsonb | { enabled, fields[] } |
| auto_reply_enabled | boolean | default false |
| auto_reply_message | text, nullable | auto-reply text |
| created_at | timestamptz | auto-generated |
| updated_at | timestamptz | auto-updated |

**lc_canned_responses** — Saved reply templates:

| Column | Type | Notes |
|--------|------|-------|
| id | uuid, PK | auto-generated |
| organization_id | text | Clerk org ID |
| shortcut | text | e.g. /greeting, /pricing |
| title | text | display name |
| content | text | the response text |
| category | text, nullable | grouping category |
| usage_count | integer | default 0 |
| created_by | text | Clerk user ID |
| created_at | timestamptz | auto-generated |
| updated_at | timestamptz | auto-updated |

### 3. API Layer

Create a service module for each entity:

```
src/services/
├── conversations.ts  — list, get, create, update, updateStatus
├── messages.ts       — list (by conversation), create, markInternal
├── widgetConfig.ts   — get (by org), create, update
└── cannedResponses.ts — list, get, create, update, delete
```

All table operations go through `commander-table-operations` edge function:

```typescript
// src/services/conversations.ts
export async function listConversations(token: string, filters: ConversationFilters) {
  const res = await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${token}`,
    },
    body: JSON.stringify({
      action: 'query',
      data: {
        table: 'lc_conversations',
        filters: {
          status: filters.status,
          order_by: 'last_message_at',
          order_direction: 'desc',
        },
      },
    }),
  });
  return res.json();
}

export async function createConversation(token: string, data: Partial<Conversation>) {
  const res = await fetch(`${SUPABASE_URL}/functions/v1/commander-table-operations`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${token}`,
    },
    body: JSON.stringify({
      action: 'insert',
      data: {
        table: 'lc_conversations',
        record: {
          ...data,
          status: 'open',
          priority: 'normal',
          channel: 'chat',
          last_message_at: new Date().toISOString(),
        },
      },
    }),
  });
  return res.json();
}
```

### 4. Chat Widget (CX)

The chat widget is a standalone JavaScript bundle that can be embedded on any website via a `<script>` tag.

**Embed code:**
```html
<script src="https://your-host.waymakerone.com/widget.js" data-org="ORG_ID"></script>
```

**Widget build configuration (Vite):**
```typescript
// vite.widget.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  build: {
    lib: {
      entry: 'src/widget/widget-entry.ts',
      name: 'WaymakerChat',
      fileName: 'widget',
      formats: ['iife'],
    },
    outDir: 'dist/widget',
    cssCodeSplit: false,  // Inline CSS into JS
  },
});
```

**Widget entry point:**
```typescript
// src/widget/widget-entry.ts
const script = document.currentScript as HTMLScriptElement;
const orgId = script?.getAttribute('data-org');

if (!orgId) {
  console.error('[Waymaker Chat] Missing data-org attribute on script tag');
} else {
  const container = document.createElement('div');
  container.id = 'waymaker-chat-widget';
  document.body.appendChild(container);

  // Mount React widget into container
  import('./Widget').then(({ mountWidget }) => {
    mountWidget(container, orgId);
  });
}
```

**Widget features:**
- **Chat bubble** — 56px circle in bottom-right (or bottom-left per config), primary colour, chat icon
- **Chat panel** — 380px wide, 520px tall, slides up from the bubble
- **Header** — Company name, logo (if set), minimize button
- **Pre-chat form** — Name and email fields (if enabled in widget config), "Start Chat" button
- **Message thread** — Scrollable list, visitor bubbles (light grey #F3F4F6, right-aligned), agent bubbles (light blue #EFF6FF, left-aligned), system messages (centered, muted text)
- **Typing indicator** — Three bouncing dots when agent is typing
- **Message input** — Text input with send button, file attachment button (future)
- **Minimize/maximize** — Click bubble to toggle chat panel
- **Welcome message** — Shown as first system message when chat opens
- **Visitor ID** — Generate a unique visitor ID on first visit, store in localStorage

**Widget state management:**
```typescript
type WidgetState =
  | 'minimized'          // Just the bubble
  | 'pre-chat'           // Pre-chat form showing
  | 'chatting'           // Active conversation
  | 'offline'            // Offline form (Phase 3)

// Store in localStorage
interface WidgetStorage {
  visitorId: string;
  visitorName: string | null;
  visitorEmail: string | null;
  conversationId: string | null;
}
```

### 5. Agent Console — Conversation List (Left Pane, 300px)

The left pane shows all conversations, filterable by status.

**Status filter tabs at top:**
- All (count)
- Open (count) — green dot
- Waiting (count) — yellow dot
- Resolved (count) — grey dot

**Search bar:**
- Search by visitor name, email, or message content
- Debounced input (300ms)

**Conversation list items:**
- Avatar (first letter of visitor name, coloured background)
- Visitor name (or "Anonymous Visitor" if no name)
- Last message preview (truncated to 1 line)
- Timestamp (relative: "2m ago", "1h ago", "Yesterday")
- Status dot (green=open, yellow=waiting, grey=resolved)
- Unread indicator (bold text + blue dot if agent hasn't seen latest message)
- Priority indicator (red border for urgent, yellow for high)

**Click a conversation:** loads it in the center pane.

**Active conversation:** highlighted background in the list.

### 6. Agent Console — Active Chat (Center Pane)

The center pane shows the selected conversation's message thread.

**Conversation header bar:**
- Visitor name + email
- Status badge (open/waiting/resolved/closed)
- Priority badge (normal/high/urgent) — Phase 2
- Action buttons: Resolve, Close — Phase 2 adds more

**Message thread:**
- Scrollable container, newest messages at bottom
- Auto-scroll to bottom on new messages
- **Agent messages:** light blue (#EFF6FF) bubble, left-aligned, agent name + timestamp
- **Visitor messages:** light grey (#F3F4F6) bubble, right-aligned, visitor name + timestamp
- **System messages:** centered, muted text, no bubble (e.g., "Agent joined the conversation")
- **Internal notes:** yellow (#FEF9C3) background, "Note" label, visible only in agent console (Phase 2)
- Timestamp shown on each message (HH:MM format, full date on hover)

**Message input bar:**
- Text input (multiline, auto-growing, max 4 lines)
- Send button (blue, right side)
- Enter to send (Shift+Enter for newline)
- File attachment button (future — Phase 2)
- Internal note toggle (future — Phase 2)

**On send:**
1. Create message in `lc_messages` with sender_type = 'agent'
2. Update `lc_conversations.last_message_at`
3. If first agent response: set `first_response_at`
4. Optimistic UI: show message immediately, confirm via API

**Empty state:** "Select a conversation from the list to start chatting."

### 7. Agent Console — Customer Info Sidebar (Right Pane, 280px)

The right pane shows details about the current conversation's visitor.

**Visitor card:**
- Avatar (large, first letter)
- Name (or "Anonymous Visitor")
- Email (if provided)
- Visitor ID (truncated)

**Conversation details:**
- Status (with dropdown to change)
- Priority (with dropdown to change — Phase 2)
- Channel (chat/email)
- Started: relative timestamp
- Page URL: link to where the visitor started the chat
- Tags: list of tags (Phase 2)

**Previous conversations:**
- List of previous conversations from this visitor (matched by visitor_id or email)
- Each shows: date, status, message count

**Actions:**
- Assign to agent (dropdown — Phase 2)
- Resolve conversation
- Close conversation

### 8. Real-Time Messaging

Implement real-time message delivery between the widget and the agent console.

**Option A — Supabase Realtime (preferred):**
```typescript
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(SUPABASE_URL, SUPABASE_ANON_KEY)

// Subscribe to new messages for a conversation
const channel = supabase
  .channel(`messages:${conversationId}`)
  .on('postgres_changes', {
    event: 'INSERT',
    schema: 'public',
    table: 'lc_messages',
    filter: `conversation_id=eq.${conversationId}`,
  }, (payload) => {
    addMessage(payload.new as Message);
  })
  .subscribe();
```

**Option B — Polling fallback:**
```typescript
// Poll every 3 seconds for new messages
useEffect(() => {
  const interval = setInterval(async () => {
    const messages = await fetchMessages(conversationId, lastMessageTimestamp);
    if (messages.length > 0) {
      appendMessages(messages);
    }
  }, 3000);
  return () => clearInterval(interval);
}, [conversationId]);
```

**Both widget and agent console** should use the same real-time mechanism.

### 9. Design Tokens

Use a clean, communication-focused design:
- Font: `Geist` (load from Google Fonts)
- Primary: `#2563EB` (blue) — primary buttons, links, active states, chat bubble
- Background: `#FFFFFF` (white) — page background
- Surface: `#F9FAFB` (off-white) — sidebar background, card backgrounds
- Agent Bubble: `#EFF6FF` (light blue) — agent message background
- Customer Bubble: `#F3F4F6` (light grey) — visitor message background
- Text: `#111827` (near-black)
- Text Muted: `#6B7280` (grey)
- Success/Resolved: `#059669` (green) — resolved status
- Warning/Waiting: `#D97706` (yellow) — waiting status, high priority
- Danger/Urgent: `#DC2626` (red) — urgent priority
- Internal Note: `#FEF9C3` (light yellow) — internal note background
- Border: `#E5E7EB`
- Cards: white, `border-radius: 12px`, subtle shadow
- Spacing: 8px base grid
- Chat bubbles: `border-radius: 16px`, 12px padding

---

## Acceptance Criteria

- [ ] App loads with Clerk auth for agent console (sign-in required)
- [ ] Chat widget loads on an external page via `<script>` tag with data-org attribute
- [ ] Widget shows chat bubble in configured position (bottom-right default)
- [ ] Clicking bubble opens chat panel with pre-chat form
- [ ] Pre-chat form collects name and email, creates conversation on submit
- [ ] Welcome message displayed as first system message in chat panel
- [ ] Visitor can type and send messages in the widget
- [ ] Messages appear in the agent console in real-time (< 5 seconds)
- [ ] Agent console shows conversation list with status filters and search
- [ ] Clicking a conversation loads the message thread in the center pane
- [ ] Agent can type and send replies from the console
- [ ] Agent replies appear in the visitor's widget in real-time (< 5 seconds)
- [ ] Customer info sidebar shows visitor details and conversation info
- [ ] Status can be changed (open → waiting → resolved → closed)
- [ ] System messages appear for status changes ("Conversation resolved")
- [ ] Message timestamps shown correctly (relative in list, HH:MM in thread)
- [ ] Unread indicator on conversation list for new visitor messages
- [ ] Visitor ID persisted in localStorage across page reloads
- [ ] Conversation persists across widget minimize/maximize
- [ ] Widget CSS does not conflict with host page styles
- [ ] Empty states for conversation list and no-selected-conversation
- [ ] Responsive: widget adapts to mobile viewport (full-width panel)
- [ ] All 4 database tables created with correct schema
