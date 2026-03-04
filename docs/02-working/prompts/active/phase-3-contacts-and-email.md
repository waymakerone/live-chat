---
sync:
  type: doc
  layer: Live Chat
build:
  status: todo
  phase: 3
  priority: P0
  depends_on: ["phase-2-agent-tools"]
  started_at: null
  completed_at: null
---

# Phase 3: Contacts & Email Follow-up

**Goal:** Auto-create Commander Contacts from chat visitors when they provide an email, offline mode with email notifications to agents, resolution summary emails to visitors, transcript export, and agent notification emails for unresponded conversations.

**PRD Reference:** `docs/01-planning/product-requirements/live-chat-prd.md` — Phase 3

---

## What to Build

### 1. Auto-Create Commander Contact

When a visitor provides their email (via pre-chat form or during conversation), automatically create or link a Commander Contact.

**Contact creation flow:**
1. Visitor submits pre-chat form with email → check if contact exists
2. If contact exists (matching email + organization_id): link via `contact_id` on conversation
3. If contact does not exist: create new contact, then link

**API call to Commander Contacts:**
```typescript
// Check if contact exists
const existingContact = await fetch(`${SUPABASE_URL}/functions/v1/commander-contacts`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`,
  },
  body: JSON.stringify({
    action: 'query',
    data: {
      filters: { email: visitorEmail },
    },
  }),
});

// Create new contact if not found
const newContact = await fetch(`${SUPABASE_URL}/functions/v1/commander-contacts`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`,
  },
  body: JSON.stringify({
    action: 'create',
    data: {
      name: visitorName,
      email: visitorEmail,
      source: 'live-chat',
      notes: `Created from live chat conversation on ${new Date().toISOString()}`,
    },
  }),
});

// Link contact to conversation
await updateConversation(token, conversationId, {
  contact_id: newContact.id,
});
```

**Contact card in sidebar:**
- If contact is linked: show contact name, email, company (if available), "View in Commander" link
- If email provided but not linked: show "Create Contact" button → triggers auto-creation
- If no email: show "No email provided — contact cannot be created" message

**Contact enrichment from conversation:**
- When contact is created from chat, include:
  - Name (from pre-chat form)
  - Email (from pre-chat form)
  - Source: "live-chat"
  - First conversation date
  - Page URL where they first chatted

### 2. Contact History Across Conversations

When a visitor is linked to a Commander Contact, show their full interaction history.

**Contact activity in sidebar:**
- Previous chat conversations (from `lc_conversations` where `contact_id` matches)
- Total conversations count
- First contact date
- Last contact date
- Total messages sent

**Cross-conversation context:**
- When an agent opens a conversation with a known contact, they see the full history
- Clicking a previous conversation navigates to it
- Agent can see patterns: "This customer has chatted 4 times this month about billing"

### 3. Offline Mode

When no agents are online (outside operating hours or all agents unavailable), the widget shows an offline form instead of the live chat.

**Offline detection:**
```typescript
// Check if within operating hours
function isWithinOperatingHours(config: WidgetConfig): boolean {
  if (!config.operating_hours) return true; // No hours set = always online

  const { timezone, schedule } = config.operating_hours;
  const now = new Date();

  // Convert to org timezone
  const formatter = new Intl.DateTimeFormat('en-US', {
    timeZone: timezone,
    weekday: 'short',
    hour: '2-digit',
    minute: '2-digit',
    hour12: false,
  });

  const parts = formatter.formatToParts(now);
  const day = parts.find(p => p.type === 'weekday')?.value?.toLowerCase().slice(0, 3);
  const hour = parts.find(p => p.type === 'hour')?.value;
  const minute = parts.find(p => p.type === 'minute')?.value;
  const currentTime = `${hour}:${minute}`;

  const todaySchedule = schedule[day as string];
  if (!todaySchedule) return false; // Closed today

  return currentTime >= todaySchedule.start && currentTime <= todaySchedule.end;
}
```

**Offline form (in widget):**
- Show the `offline_message` from widget config at the top
- Form fields:
  - Name (text, required)
  - Email (email, required)
  - Message (textarea, required)
- "Send Message" button
- On submit:
  1. Create a conversation with status `open` and channel `chat`
  2. Create the visitor's message
  3. Show confirmation: "Thanks! We'll get back to you at [email] as soon as we're online."
  4. Send email notification to agents (see below)

**Offline indicator in widget:**
- Header text changes from company name to "Leave us a message"
- Subtle banner: "We're currently offline. We'll respond via email."

### 4. Email Follow-up on Resolution

When a conversation is resolved, optionally send a resolution summary email to the visitor.

**Resolution email trigger:**
- When agent clicks "Resolve" on a conversation where visitor has an email
- Show confirmation: "Resolve and send summary email?" with "Resolve Only" and "Resolve & Email" buttons

**Resolution email content:**
```typescript
interface ResolutionEmail {
  to: string;           // visitor email
  subject: string;      // "Chat with [Company Name] — Summary"
  body: {
    greeting: string;   // "Hi [Visitor Name],"
    summary: string;    // "Thanks for chatting with us. Here's a summary of our conversation:"
    transcript: string; // Formatted conversation transcript (visitor + agent messages only, no internal notes)
    closing: string;    // "If you need further help, you can start a new chat anytime."
    company_name: string;
  };
}
```

**API call to Commander Email:**
```typescript
await fetch(`${SUPABASE_URL}/functions/v1/commander-email-send`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`,
  },
  body: JSON.stringify({
    action: 'send',
    data: {
      to: visitorEmail,
      subject: `Chat with ${companyName} — Summary`,
      html: renderResolutionEmailHtml(conversation, messages, companyName),
    },
  }),
});
```

**Email formatting:**
- Clean HTML email with company branding
- Conversation transcript: alternating visitor/agent messages with timestamps
- Internal notes are NEVER included in the email
- "Start a new chat" link at the bottom

### 5. Conversation Transcript Export

Allow agents to export a conversation as a formatted transcript.

**Export options:**
- "Export Transcript" button on conversation header (dropdown):
  - Copy to clipboard (plain text)
  - Download as .txt file
  - Send via email (to a specified address)

**Transcript format (plain text):**
```
=== Chat Transcript ===
Company: [Company Name]
Visitor: [Visitor Name] ([Visitor Email])
Date: [Date Started] — [Date Resolved]
Status: [Status]
Agent: [Assigned Agent Name]

---

[2026-03-04 10:15] Visitor (John):
  Hi, I have a question about pricing.

[2026-03-04 10:16] Agent (Sarah):
  Hi John! I'd be happy to help with pricing.

[2026-03-04 10:16] [INTERNAL NOTE] Agent (Sarah):
  Customer seems interested in the Pro plan.

[2026-03-04 10:17] Visitor (John):
  What's included in the Pro plan?

---

End of transcript. [X] messages, [Y] minutes.
```

**Notes on transcript:**
- Internal notes are included in agent-facing exports (with [INTERNAL NOTE] label)
- Internal notes are excluded from visitor-facing emails
- System messages included (e.g., "Agent joined", "Transferred to...")

**Implementation:**
```typescript
// src/lib/transcript.ts
export function formatTranscript(
  conversation: Conversation,
  messages: Message[],
  companyName: string,
  includeInternalNotes: boolean = true,
): string {
  const filteredMessages = includeInternalNotes
    ? messages
    : messages.filter(m => !m.is_internal);

  // Build formatted string...
}

export function copyTranscriptToClipboard(text: string): void {
  navigator.clipboard.writeText(text);
}

export function downloadTranscript(text: string, filename: string): void {
  const blob = new Blob([text], { type: 'text/plain' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = filename;
  a.click();
  URL.revokeObjectURL(url);
}
```

### 6. Agent Notification Emails

Send email notifications to agents for important events.

**Notification triggers:**

| Event | Who Gets Notified | Email Content |
|-------|-------------------|---------------|
| New conversation | All agents (or assigned agent if auto-assigned) | "New chat from [Visitor Name]: [First message preview]" |
| Unresponded for 5 minutes | Assigned agent (or all if unassigned) | "Waiting chat from [Visitor Name] — no response for 5 minutes" |
| Offline message received | All agents | "Offline message from [Visitor Name] ([Email]): [Message preview]" |

**Notification email API call:**
```typescript
await fetch(`${SUPABASE_URL}/functions/v1/commander-email-send`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${serviceRoleToken}`, // Server-side, use service role
  },
  body: JSON.stringify({
    action: 'send',
    data: {
      to: agentEmail,
      subject: `New chat from ${visitorName}`,
      html: renderNotificationEmailHtml({
        visitorName,
        messagePreview: firstMessage.content.slice(0, 200),
        conversationUrl: `${APP_URL}/conversations/${conversationId}`,
        companyName,
      }),
    },
  }),
});
```

**Unresponded conversation check:**
- Implement as a periodic check (e.g., edge function triggered by cron or checked on dashboard load)
- Query: `SELECT * FROM lc_conversations WHERE status = 'open' AND first_response_at IS NULL AND created_at < NOW() - INTERVAL '5 minutes'`
- Send notification email for each unresponded conversation
- Track that notification was sent (to avoid duplicate emails) — add `notification_sent_at` or use a simple flag

### 7. Auto-Reply

When auto-reply is enabled in widget config, automatically send a response after a visitor's first message.

**Auto-reply flow:**
1. Visitor sends first message in a conversation
2. If `auto_reply_enabled` is true and `auto_reply_message` is not empty:
3. Create a system message with content = `auto_reply_message`
4. Sender type: "system", sender name: company name

**Auto-reply message example:**
- "Thanks for reaching out! An agent will be with you shortly. Average response time: 2 minutes."

**Rules:**
- Auto-reply fires only once per conversation (on first visitor message)
- Auto-reply does NOT set `first_response_at` (that's for real agent responses)
- Auto-reply message has `sender_type: 'system'`

---

## Acceptance Criteria

- [ ] Visitor email triggers auto-creation of Commander Contact
- [ ] Existing contact (matching email) is linked without creating duplicate
- [ ] Contact card in sidebar shows contact details with "View in Commander" link
- [ ] "Create Contact" button works for visitors with email but no linked contact
- [ ] Contact source is set to "live-chat" on auto-created contacts
- [ ] Previous conversations shown for known contacts in sidebar
- [ ] Offline detection works based on operating hours and timezone
- [ ] Widget shows offline form (name, email, message) when outside operating hours
- [ ] Offline form submission creates conversation and shows confirmation
- [ ] Offline message triggers email notification to agents
- [ ] Resolution email sent to visitor with conversation summary (optional on resolve)
- [ ] Resolution email excludes internal notes
- [ ] Transcript export: copy to clipboard works
- [ ] Transcript export: download as .txt works
- [ ] Transcript export: internal notes included in agent exports
- [ ] Transcript export: internal notes excluded from visitor-facing emails
- [ ] New conversation email notification sent to agents
- [ ] Unresponded conversation notification sent after 5 minutes
- [ ] Auto-reply sent after visitor's first message (when enabled)
- [ ] Auto-reply fires only once per conversation
- [ ] Auto-reply does not set first_response_at
