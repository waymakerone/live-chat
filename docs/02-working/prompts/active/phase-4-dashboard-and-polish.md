---
sync:
  type: doc
  layer: Live Chat
build:
  status: todo
  phase: 4
  priority: P0
  depends_on: ["phase-3-contacts-and-email"]
  started_at: null
  completed_at: null
---

# Phase 4: Dashboard & Polish

**Goal:** Analytics dashboard with support metrics, satisfaction survey after resolution, full widget customisation with live preview, embed code generator, mobile responsive layouts, keyboard shortcuts, sound notifications, and deploy-ready configuration.

**PRD Reference:** `docs/01-planning/product-requirements/live-chat-prd.md` — Phase 4

---

## What to Build

### 1. Dashboard (/dashboard)

A summary view showing support performance metrics.

**Layout — grid of cards:**

**Row 1: Key Metrics (4 cards)**

| Card | Metric | Calculation |
|------|--------|-------------|
| Open Conversations | Count of open + waiting | `SELECT COUNT(*) FROM lc_conversations WHERE status IN ('open', 'waiting') AND organization_id = $1` |
| Avg First Response | Average time from conversation created to first agent message | `AVG(first_response_at - created_at)` for conversations resolved this month |
| Resolution Rate | Percentage of conversations resolved (vs total) this month | `resolved_count / total_count * 100` |
| Satisfaction Score | Average satisfaction rating (1-5) this month | `AVG(satisfaction_rating)` where not null |

**Card design:**
- Large number (28px, bold)
- Metric label (14px, muted)
- Trend indicator: up/down arrow with percentage vs last period
- Colour: blue primary for neutral, green for positive trend, red for negative

**Row 2: Charts (2 cards, equal width)**

**Conversations Trend (line chart):**
- X-axis: last 30 days (date labels)
- Y-axis: conversation count
- Two lines: "New" (blue) and "Resolved" (green)
- Hover: show exact count for the day
- Use `recharts` LineChart

**Agent Workload (bar chart):**
- X-axis: agent names
- Y-axis: conversation count
- Stacked bars: open (blue), waiting (yellow), resolved (green)
- Shows how work is distributed across agents
- Use `recharts` BarChart

**Row 3: Heatmap & Activity (2 cards)**

**Busiest Hours Heatmap:**
- 7 rows (Mon-Sun) x 24 columns (hours)
- Cell colour intensity based on conversation count during that hour
- Colour scale: white (0) → light blue → dark blue (max)
- Helps identify peak support times for staffing

**Heatmap implementation:**
```typescript
// src/lib/analytics.ts
interface HeatmapData {
  day: number;    // 0-6 (Mon-Sun)
  hour: number;   // 0-23
  count: number;
}

function generateHeatmapData(conversations: Conversation[]): HeatmapData[] {
  const map = new Map<string, number>();

  conversations.forEach(c => {
    const date = new Date(c.created_at);
    const day = date.getDay(); // 0=Sun, 1=Mon...
    const hour = date.getHours();
    const key = `${day}-${hour}`;
    map.set(key, (map.get(key) || 0) + 1);
  });

  const data: HeatmapData[] = [];
  for (let day = 0; day < 7; day++) {
    for (let hour = 0; hour < 24; hour++) {
      data.push({ day, hour, count: map.get(`${day}-${hour}`) || 0 });
    }
  }
  return data;
}
```

**Recent Conversations:**
- Last 5 conversations with: visitor name, status badge, last message preview, time ago
- Click to navigate to the conversation
- "View All" link to conversation list

**Row 4: Quick Actions**
- "View Open Chats" button (links to inbox filtered by open)
- "Manage Canned Responses" button
- "Widget Settings" button

### 2. Satisfaction Survey

After a conversation is resolved, prompt the visitor to rate their experience.

**Survey trigger:**
- When agent resolves a conversation (status → resolved)
- In the widget: show satisfaction survey in the chat panel
- Survey appears as a system message with interactive elements

**Survey UI (in widget):**
```
╔══════════════════════════════════════╗
║  How was your experience?           ║
║                                     ║
║  ★ ★ ★ ★ ★                         ║
║  1   2   3   4   5                  ║
║                                     ║
║  [Optional comment...]              ║
║                                     ║
║  [Submit]     [Skip]                ║
╚══════════════════════════════════════╝
```

**Star rating:**
- 5 clickable stars
- 1-2: Red stars, "We're sorry to hear that"
- 3: Yellow stars, "Thanks for the feedback"
- 4-5: Green stars, "Glad we could help!"

**On submit:**
1. Update `lc_conversations.satisfaction_rating` and `satisfaction_comment`
2. Show thank you message: "Thanks for your feedback!"
3. Close the survey

**On skip:**
- Survey disappears, no data saved
- Don't prompt again for this conversation

**Survey data in agent console:**
- Show satisfaction rating (stars) in the customer info sidebar for resolved conversations
- Show comment if provided
- Dashboard aggregates satisfaction scores

### 3. Widget Customisation Settings (/settings)

A comprehensive settings page for configuring the chat widget with a live preview.

**Layout:**
- Left side (60%): Settings form in sections
- Right side (40%): Live widget preview that updates in real-time

**Settings sections:**

**Section 1: Appearance**
- Company name (text input)
- Company logo URL (text input with preview)
- Primary colour (colour picker — defaults to #2563EB)
- Widget position (radio: bottom-right, bottom-left)

**Section 2: Messages**
- Welcome message (textarea, default: "Hi! How can we help you today?")
- Offline message (textarea, default: "We're offline right now. Leave us a message!")
- Auto-reply enabled (toggle)
- Auto-reply message (textarea, shown when toggle is on)

**Section 3: Operating Hours**
- Timezone (dropdown: major timezones)
- Daily schedule: 7 rows (Monday-Sunday), each with:
  - Enabled toggle (if disabled: "Closed")
  - Start time (time picker, e.g., "09:00")
  - End time (time picker, e.g., "17:00")
- "Copy Monday to all weekdays" convenience button

**Section 4: Pre-Chat Form**
- Enable pre-chat form (toggle)
- Form fields (drag-to-reorder list):
  - Each field: label, type (text/email/select), required toggle
  - "Add Field" button
  - Default fields: Name (text, required), Email (email, required)
  - Custom fields: department (select), phone (text), etc.

**Live preview:**
- Mini widget rendering on the right side
- Updates in real-time as settings change
- Shows the widget bubble, open state with welcome message, and pre-chat form (if enabled)

**Save:**
- "Save Settings" button at the bottom
- Saves to `lc_widget_config` via Commander Tables
- Toast: "Widget settings saved"

### 4. Embed Code Generator

Generate the `<script>` tag for embedding the chat widget on external websites.

**Embed code section (on settings page or separate tab):**
```html
<!-- Waymaker Chat Widget -->
<script
  src="https://your-host.waymakerone.com/widget.js"
  data-org="ORG_ID_HERE"
  async
></script>
```

**UI:**
- Code block with syntax highlighting
- "Copy to Clipboard" button
- Instruction text: "Add this code before the closing `</body>` tag on every page where you want the chat widget to appear."
- Organisation ID pre-filled

**Verification:**
- "Test Widget" button that opens a blank page with the widget embedded
- Shows status: "Widget loaded successfully" or "Widget not loading — check your deployment"

### 5. Mobile Responsive

Ensure the agent console works well on tablets and mobile devices.

**Agent console — tablet (768px - 1024px):**
- Two-pane layout: conversation list (250px) + active chat (flexible)
- Customer info sidebar hidden, accessible via "Info" button in header
- Info slides in as an overlay from the right

**Agent console — mobile (< 768px):**
- Single-pane layout with navigation
- Default view: conversation list (full width)
- Tap conversation → full-screen chat view
- Back button to return to list
- Customer info accessible via "Info" button → full-screen overlay
- Bottom navigation bar: Inbox, Canned Responses, Settings, Dashboard

**Mobile navigation pattern:**
```typescript
// src/hooks/useMobileLayout.ts
export function useMobileLayout() {
  const [width, setWidth] = useState(window.innerWidth);
  const isMobile = width < 768;
  const isTablet = width >= 768 && width < 1024;
  const isDesktop = width >= 1024;

  useEffect(() => {
    const handler = () => setWidth(window.innerWidth);
    window.addEventListener('resize', handler);
    return () => window.removeEventListener('resize', handler);
  }, []);

  return { isMobile, isTablet, isDesktop };
}
```

**Chat widget — mobile:**
- Full-width panel (no floating 380px panel)
- Full-height minus status bar
- Chat bubble: 48px on mobile (slightly smaller)
- Pre-chat form: full-width with larger touch targets
- Message input: full-width with larger send button

### 6. Keyboard Shortcuts

Add keyboard shortcuts for agent productivity.

| Shortcut | Action |
|----------|--------|
| `Cmd+Enter` / `Ctrl+Enter` | Send message |
| `Enter` | Send message (when not Shift+Enter for newline) |
| `Cmd+K` / `Ctrl+K` | Focus search in conversation list |
| `Cmd+/` / `Ctrl+/` | Open canned response picker |
| `Cmd+Shift+N` / `Ctrl+Shift+N` | Toggle internal note mode |
| `Escape` | Close canned response picker / Close modals |
| `Up Arrow` / `Down Arrow` | Navigate conversation list (when list is focused) |

**Implementation:**
```typescript
// src/hooks/useKeyboardShortcuts.ts
export function useKeyboardShortcuts(handlers: Record<string, () => void>) {
  useEffect(() => {
    const handleKeyDown = (e: KeyboardEvent) => {
      const mod = e.metaKey || e.ctrlKey;

      if (mod && e.key === 'k') {
        e.preventDefault();
        handlers.search?.();
      }
      if (mod && e.key === '/') {
        e.preventDefault();
        handlers.cannedResponses?.();
      }
      if (mod && e.shiftKey && e.key === 'N') {
        e.preventDefault();
        handlers.toggleNote?.();
      }
      if (e.key === 'Escape') {
        handlers.escape?.();
      }
    };

    window.addEventListener('keydown', handleKeyDown);
    return () => window.removeEventListener('keydown', handleKeyDown);
  }, [handlers]);
}
```

**Shortcut hints:**
- Show keyboard shortcut hints in tooltips on buttons
- Add a "Keyboard Shortcuts" section in settings or a help modal (Cmd+?)

### 7. Sound Notifications

Play a notification sound when a new message arrives or a new conversation starts.

**Sound triggers:**
- New visitor message in an open conversation (when agent console is focused)
- New conversation created (visitor starts a chat)
- New visitor message when agent console is in background (if browser allows)

**Implementation:**
```typescript
// src/lib/notifications.ts
const notificationSound = new Audio('/sounds/notification.mp3');

export function playNotificationSound() {
  notificationSound.currentTime = 0;
  notificationSound.play().catch(() => {
    // Browser may block autoplay — user interaction required first
    console.warn('Notification sound blocked by browser');
  });
}

// Browser notification (optional)
export async function showBrowserNotification(title: string, body: string) {
  if (Notification.permission === 'granted') {
    new Notification(title, { body, icon: '/favicon.ico' });
  } else if (Notification.permission !== 'denied') {
    const permission = await Notification.requestPermission();
    if (permission === 'granted') {
      new Notification(title, { body, icon: '/favicon.ico' });
    }
  }
}
```

**Sound settings:**
- Toggle in settings: "Enable sound notifications" (default: on)
- Store preference in localStorage
- Mute button in the agent console header (speaker icon)

**Browser notifications (bonus):**
- Request permission on first use
- Show browser notification when a new conversation arrives and the tab is not active
- Notification click focuses the agent console tab

### 8. Final Polish

- [ ] Loading skeletons for conversation list, message thread, and dashboard
- [ ] Error boundaries with friendly error messages
- [ ] Toast notifications for all actions (sent, resolved, assigned, transferred, etc.)
- [ ] Connection status indicator in agent console header (green dot = connected, red = disconnected)
- [ ] Reconnection logic for real-time subscriptions (auto-reconnect on disconnect)
- [ ] Message retry on send failure (show "Failed to send" with retry button)
- [ ] Conversation archival: auto-close conversations that have been resolved for 7+ days
- [ ] URL-based routing: `/conversations/:id` deep-links to a specific conversation
- [ ] Widget loading state: show skeleton while config loads
- [ ] Widget error state: show "Chat unavailable" if config fails to load
- [ ] waymaker.config.ts manifest for Host Schema
- [ ] Deploy-ready configuration (both agent console and widget bundle)
- [ ] Verify all CRUD operations work end-to-end
- [ ] Test complete flow: visitor starts chat → agent responds → resolve → satisfaction survey

### 9. waymaker.config.ts Manifest

Create the Host Schema manifest declaring the app's data dependencies.

```typescript
// waymaker.config.ts
import { defineConfig } from '@waymakerone/sdk';

export default defineConfig({
  name: 'Live Chat',
  slug: 'live-chat',
  type: 'cx+ex', // Customer-facing widget + internal agent console
  tables: [
    {
      name: 'lc_conversations',
      purpose: 'Chat conversation threads between visitors and agents',
      access: 'read-write',
    },
    {
      name: 'lc_messages',
      purpose: 'Individual messages within conversations',
      access: 'read-write',
    },
    {
      name: 'lc_widget_config',
      purpose: 'Organisation-level chat widget configuration',
      access: 'read-write',
    },
    {
      name: 'lc_canned_responses',
      purpose: 'Saved reply templates for agents',
      access: 'read-write',
    },
  ],
  integrations: [
    { tool: 'contacts', purpose: 'Auto-create contacts from chat visitors' },
    { tool: 'email', purpose: 'Send resolution summaries and agent notifications' },
    { tool: 'automations', purpose: 'Trigger workflows on conversation events' },
  ],
});
```

---

## Acceptance Criteria

- [ ] Dashboard loads with 4 metric cards (open conversations, avg response time, resolution rate, satisfaction)
- [ ] Metric cards show trend indicators (up/down vs previous period)
- [ ] Conversations trend line chart shows last 30 days with new and resolved lines
- [ ] Agent workload bar chart shows distribution across agents
- [ ] Busiest hours heatmap renders correctly with colour intensity
- [ ] Recent conversations list shows last 5 with correct details
- [ ] Satisfaction survey appears in widget after conversation resolved
- [ ] Star rating (1-5) with colour coding (red/yellow/green) works
- [ ] Optional comment field on satisfaction survey works
- [ ] "Skip" dismisses survey without saving data
- [ ] Satisfaction data saved to conversation record
- [ ] Widget settings page shows all 4 sections with live preview
- [ ] Appearance settings (colour, logo, position) update preview in real-time
- [ ] Operating hours schedule saves correctly with timezone
- [ ] Pre-chat form builder: add, remove, reorder fields
- [ ] Embed code generator shows correct script tag with org ID
- [ ] "Copy to Clipboard" works for embed code
- [ ] Mobile: conversation list shows full-width on phones
- [ ] Mobile: tap conversation opens full-screen chat
- [ ] Mobile: back button returns to list
- [ ] Mobile: customer info accessible via overlay
- [ ] Tablet: two-pane layout with info overlay
- [ ] Keyboard shortcut Cmd+K focuses search
- [ ] Keyboard shortcut Cmd+/ opens canned response picker
- [ ] Keyboard shortcut Cmd+Shift+N toggles internal note mode
- [ ] Sound notification plays on new visitor message
- [ ] Sound mute toggle in header works
- [ ] Browser notifications work when tab is not active (if permission granted)
- [ ] Loading skeletons on all data-fetching views
- [ ] Toast notifications on all actions
- [ ] Connection status indicator in header
- [ ] Message retry on send failure
- [ ] waymaker.config.ts manifest created with correct table declarations
- [ ] Deploy succeeds to Waymaker Host (both agent console and widget)
- [ ] End-to-end flow works: visitor chat → agent reply → resolve → satisfaction survey
