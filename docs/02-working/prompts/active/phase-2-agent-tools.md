---
sync:
  type: doc
  layer: Live Chat
build:
  status: todo
  phase: 2
  priority: P0
  depends_on: ["phase-1-widget-and-console"]
  started_at: null
  completed_at: null
---

# Phase 2: Agent Tools

**Goal:** Agent productivity features — conversation assignment, canned responses with shortcut insertion, internal notes visible only to agents, conversation transfer, priority management, tagging, and customer info enrichment.

**PRD Reference:** `docs/01-planning/product-requirements/live-chat-prd.md` — Phase 2

---

## What to Build

### 1. Agent Assignment

Allow agents to assign conversations to themselves or other team members.

**Assignment flow:**
- In the customer info sidebar, add an "Assigned Agent" dropdown
- Dropdown shows all team members (fetched from Clerk organization members)
- "Assign to me" quick button
- "Unassigned" option to release a conversation
- On assignment change: create a system message "Conversation assigned to [Agent Name]"
- Assigned conversations appear at the top of the assignee's list

**Assignment filter on conversation list:**
- Add filter: "My conversations" (assigned to current user) / "Unassigned" / "All"
- Default view: "My conversations" + "Unassigned" (so agents see their work + available conversations)

**Fetching team members:**
```typescript
// Use Clerk's organization members API
import { useOrganization } from '@clerk/clerk-react'

const { membershipList } = useOrganization({
  membershipList: { limit: 50 },
});

// Map to agent list
const agents = membershipList?.map((m) => ({
  id: m.publicUserData.userId,
  name: `${m.publicUserData.firstName} ${m.publicUserData.lastName}`,
  imageUrl: m.publicUserData.imageUrl,
  role: m.role,
}));
```

### 2. Canned Responses Management

A full CRUD page for managing saved replies.

**Canned Responses page (`/canned-responses`):**

**Table view:**
- Shortcut (monospace font, e.g., `/greeting`)
- Title
- Content preview (truncated to 100 chars)
- Category (badge, if set)
- Usage count
- Created by (agent name)
- Last updated

**Actions:**
- "New Response" button → opens create modal
- Click row → edit modal
- Delete button (with confirmation)
- Search by shortcut, title, or content
- Filter by category

**Create/Edit Modal:**
- Shortcut (text input, must start with "/", e.g., `/greeting`, `/pricing`)
- Title (text input, required)
- Content (textarea, required — supports multi-line responses)
- Category (dropdown: create new or select existing)
- Preview section showing the formatted response

**Validation:**
- Shortcut must be unique within the organization
- Shortcut must start with "/"
- Shortcut must not contain spaces (use hyphens)
- Content is required

**Default canned responses (seeded on first load):**

| Shortcut | Title | Content | Category |
|----------|-------|---------|----------|
| /greeting | Welcome | Hi there! Thanks for reaching out. How can I help you today? | General |
| /bye | Sign Off | Thanks for chatting with us! Is there anything else I can help with? | General |
| /hold | Please Hold | Let me look into that for you. I'll be right back. | General |
| /hours | Business Hours | Our support hours are Monday-Friday, 9am-5pm. We'll get back to you as soon as we're online! | Info |
| /pricing | Pricing Info | I'd be happy to help with pricing! Could you tell me a bit more about what you're looking for? | Sales |
| /transfer | Transferring | I'm going to connect you with a team member who can help with this. One moment please. | General |

### 3. Canned Response Insertion

When an agent types "/" in the message input, show a dropdown of matching canned responses for quick insertion.

**Trigger:**
- Agent types "/" as the first character or after a space in the message input
- A dropdown overlay appears above the input

**Dropdown behaviour:**
```typescript
// src/components/CannedResponsePicker.tsx

interface CannedResponsePickerProps {
  query: string;          // Text after the "/" (e.g., "gre" for "/gre")
  responses: CannedResponse[];
  onSelect: (response: CannedResponse) => void;
  onClose: () => void;
}
```

- Filter responses by matching `query` against shortcut and title
- Show: shortcut (monospace), title, content preview (1 line)
- Keyboard navigation: arrow up/down to move, Enter to select, Escape to close
- Click to select
- Max 5 results shown at once (scrollable if more)

**On select:**
1. Replace the "/" + query text with the canned response content
2. Focus stays in the message input
3. Increment `usage_count` on the canned response (fire and forget, don't block)
4. Agent can edit the inserted text before sending

### 4. Internal Notes

Allow agents to leave private notes on a conversation that are never visible to visitors.

**Internal note toggle:**
- Add a toggle button next to the message input: "Internal Note" (or a lock icon)
- When toggled on: message input background changes to light yellow (#FEF9C3)
- Placeholder text changes to "Add an internal note... (only visible to agents)"
- Send button label changes to "Add Note"

**Internal note display:**
- In the agent console message thread: yellow (#FEF9C3) background, "Internal Note" label, lock icon
- In the widget: internal notes are NEVER shown (filter out `is_internal = true` messages)
- System should clearly differentiate notes from regular messages

**Data model:**
- `is_internal: true` on the message record
- `content_type: 'internal_note'` for explicit typing
- `sender_type: 'agent'` (only agents can create notes)

**API call:**
```typescript
await createMessage(token, {
  conversation_id: conversationId,
  sender_type: 'agent',
  sender_id: currentUserId,
  sender_name: currentUserName,
  content: noteText,
  content_type: 'internal_note',
  is_internal: true,
});
```

### 5. Conversation Transfer

Allow agents to transfer a conversation to a different agent.

**Transfer flow:**
1. Agent clicks "Transfer" button in the conversation header (or sidebar)
2. Modal appears with a list of available agents (from Clerk org members)
3. Optional: add a transfer note (internal note explaining why)
4. Agent selects target agent and clicks "Transfer"

**On transfer:**
1. Update `assigned_agent_id` on the conversation
2. Create system message: "Conversation transferred from [Agent A] to [Agent B]"
3. If transfer note provided: create internal note with the transfer reason
4. Conversation appears in the target agent's list
5. Toast notification: "Conversation transferred to [Agent B]"

### 6. Priority Management

Allow agents to set conversation priority for triage.

**Priority levels:**

| Priority | Colour | Border | Badge |
|----------|--------|--------|-------|
| Normal | Grey | None | No badge |
| High | Yellow #D97706 | Yellow left border | Yellow badge |
| Urgent | Red #DC2626 | Red left border | Red badge |

**Priority in the UI:**
- **Conversation list:** Left border colour on the list item (no border = normal, yellow = high, red = urgent)
- **Conversation header:** Priority badge next to status badge
- **Customer info sidebar:** Priority dropdown

**Sort order:**
- Within each status group, sort by priority (urgent first, then high, then normal)
- Within same priority, sort by `last_message_at` (newest first)

**On priority change:**
- Update `priority` on the conversation
- Create system message: "Priority changed to [Urgent] by [Agent Name]"

### 7. Conversation Tagging

Allow agents to add tags to conversations for organisation and filtering.

**Tag UI:**
- In the customer info sidebar: tag list with "Add Tag" input
- Type tag name → press Enter to add
- Click "x" on a tag to remove
- Auto-complete from previously used tags in the organization
- Tags displayed as coloured pills

**Tag filter on conversation list:**
- Add a tag filter dropdown (multi-select)
- Filter conversations that have ANY of the selected tags

**Common tag seeds (suggestions, not auto-created):**
- bug, feature-request, billing, pricing, onboarding, feedback, urgent, vip

**Data model:**
- `tags` is a `text[]` column on `lc_conversations`
- Query previously used tags: `SELECT DISTINCT unnest(tags) FROM lc_conversations WHERE organization_id = $1`

### 8. Customer Info Enrichment

Enhance the customer info sidebar with more context about the visitor.

**Visitor information:**
- Name and email (from pre-chat form)
- Visitor ID (truncated, with copy button)
- Page URL where chat started (clickable link)
- Browser info (user agent parsed: "Chrome on macOS")
- First seen date (earliest conversation created_at)
- Total conversations count

**Browser info collection (widget side):**
```typescript
// Collected when conversation starts in the widget
const visitorInfo = {
  page_url: window.location.href,
  user_agent: navigator.userAgent,
  screen_resolution: `${screen.width}x${screen.height}`,
  timezone: Intl.DateTimeFormat().resolvedOptions().timeZone,
  language: navigator.language,
};
```

**Previous conversations list:**
- Query conversations matching the same `visitor_id` or `visitor_email`
- Show: date, status badge, message count, preview of first message
- Click to navigate to that conversation

**Contact link (Phase 3 preview):**
- If `contact_id` is set: show "View in Contacts" link
- If not: show "Create Contact" button (implemented in Phase 3)

---

## Acceptance Criteria

- [ ] Agent assignment dropdown shows all organisation members
- [ ] "Assign to me" quick button works
- [ ] Assignment change creates system message
- [ ] Conversation list filters: My conversations, Unassigned, All
- [ ] Canned responses page shows all responses with search and category filter
- [ ] Create canned response with shortcut, title, content, category
- [ ] Edit and delete canned responses work
- [ ] Shortcut validation: unique, starts with "/", no spaces
- [ ] Default canned responses seeded on first load
- [ ] Typing "/" in message input opens canned response picker
- [ ] Picker filters by shortcut and title match
- [ ] Keyboard navigation (arrow keys, Enter, Escape) works in picker
- [ ] Selecting a response inserts content and increments usage_count
- [ ] Internal note toggle changes input background to yellow
- [ ] Internal notes saved with is_internal=true and content_type=internal_note
- [ ] Internal notes display with yellow background and lock icon in agent console
- [ ] Internal notes NEVER appear in the visitor widget
- [ ] Transfer conversation modal shows available agents
- [ ] Transfer updates assigned_agent_id and creates system message
- [ ] Optional transfer note saved as internal note
- [ ] Priority dropdown with normal/high/urgent options
- [ ] Priority change creates system message
- [ ] Conversation list shows priority indicators (border colour)
- [ ] Conversations sorted by priority within status groups
- [ ] Tags can be added and removed in sidebar
- [ ] Tag auto-complete from previously used tags
- [ ] Tag filter on conversation list works
- [ ] Customer info sidebar shows page URL, browser info, first seen date
- [ ] Previous conversations list shows history for the same visitor
