# Phase 3: Agent Experience (Stages 11-16)

## Overview

Enhance the agent workflow with assignment, typing indicators, canned responses, private notes, labels, and notifications.

---

## Stage 11: Assignment

### Objective
Allow conversations to be assigned to specific agents.

### User Stories

**US-11.1**: As an agent, I want to assign a conversation to myself or another agent.
- Acceptance: Assignment dropdown in conversation header
- Acceptance: Shows available agents
- Acceptance: Assignment updates immediately

**US-11.2**: As an agent, I want to filter conversations assigned to me.
- Acceptance: "Mine" filter shows only my conversations
- Acceptance: "Unassigned" filter shows conversations without assignee

**US-11.3**: As an agent, I want to see who is assigned to a conversation.
- Acceptance: Assignee avatar shown in list
- Acceptance: Assignee name in conversation detail

### Deliverables

1. **Assignment Component**
```svelte
<!-- src/lib/components/conversations/AssignmentDropdown.svelte -->
<script>
  import { enhance } from '$app/forms';

  let { conversation, agents } = $props();

  let isOpen = $state(false);
</script>

<div class="relative">
  <button
    onclick={() => isOpen = !isOpen}
    class="flex items-center gap-2 px-3 py-1.5 border rounded-lg hover:bg-gray-50"
  >
    {#if conversation.assignee}
      <div class="w-6 h-6 rounded-full bg-blue-500 text-white text-xs flex items-center justify-center">
        {conversation.assignee.name.charAt(0)}
      </div>
      <span class="text-sm">{conversation.assignee.name}</span>
    {:else}
      <span class="text-sm text-gray-500">Unassigned</span>
    {/if}
    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
    </svg>
  </button>

  {#if isOpen}
    <div class="absolute top-full left-0 mt-1 w-64 bg-white border rounded-lg shadow-lg z-50">
      <div class="p-2">
        <form method="POST" action="?/assign" use:enhance={() => {
          return async ({ update }) => {
            await update();
            isOpen = false;
          };
        }}>
          <input type="hidden" name="assigneeId" value="" />
          <button
            type="submit"
            class="w-full text-left px-3 py-2 hover:bg-gray-100 rounded"
          >
            Unassigned
          </button>
        </form>

        {#each agents as agent}
          <form method="POST" action="?/assign" use:enhance={() => {
            return async ({ update }) => {
              await update();
              isOpen = false;
            };
          }}>
            <input type="hidden" name="assigneeId" value={agent.id} />
            <button
              type="submit"
              class="w-full text-left px-3 py-2 hover:bg-gray-100 rounded flex items-center gap-2"
            >
              <div class="w-8 h-8 rounded-full bg-blue-500 text-white text-sm flex items-center justify-center">
                {agent.name.charAt(0)}
              </div>
              <div>
                <p class="font-medium">{agent.name}</p>
                <p class="text-xs text-gray-500">{agent.email}</p>
              </div>
            </button>
          </form>
        {/each}
      </div>
    </div>
  {/if}
</div>
```

2. **Assignment Action**
```typescript
// In +page.server.ts
assign: async ({ params, request }) => {
  const formData = await request.formData();
  const assigneeId = formData.get('assigneeId') as string;

  const conversation = await db.conversation.update({
    where: { id: parseInt(params.id) },
    data: {
      assigneeId: assigneeId ? parseInt(assigneeId) : null,
    },
    include: { assignee: true },
  });

  // Create activity message
  await db.message.create({
    data: {
      accountId: conversation.accountId,
      inboxId: conversation.inboxId,
      conversationId: conversation.id,
      messageType: 'ACTIVITY',
      content: assigneeId
        ? `Assigned to ${conversation.assignee?.name}`
        : 'Unassigned',
      senderType: 'SYSTEM',
    },
  });

  // Broadcast update
  broadcast(conversation.accountId, 'conversation.updated', {
    id: conversation.id,
    assigneeId: conversation.assigneeId,
  });

  return { success: true };
},
```

### Chatwoot Reference
- `app/javascript/dashboard/components/widgets/conversation/AssignAgent.vue`
- `app/models/concerns/assignment_handler.rb`

### Done Criteria
- [ ] Assignment dropdown works
- [ ] Agents list fetched
- [ ] Assignment saves correctly
- [ ] Activity message created
- [ ] Real-time update broadcasts

---

## Stage 12: Typing & Presence

### Objective
Show typing indicators and agent online/offline status.

### User Stories

**US-12.1**: As an agent, I want to see when the contact is typing.
- Acceptance: Typing indicator below messages
- Acceptance: Shows "Contact is typing..."
- Acceptance: Disappears when stopped

**US-12.2**: As a contact, I want to see when agent is typing (via external API).
- Acceptance: Typing status broadcast via webhook
- Acceptance: Agent typing shows in external apps

**US-12.3**: As an agent, I want to see which agents are online.
- Acceptance: Online status indicator on agents
- Acceptance: Presence updates in real-time

### Deliverables

1. **Typing Indicator Component**
```svelte
<!-- src/lib/components/messages/TypingIndicator.svelte -->
<script>
  let { isTyping, name } = $props();
</script>

{#if isTyping}
  <div class="flex items-center gap-2 px-4 py-2 text-gray-500 text-sm">
    <div class="flex gap-1">
      <span class="w-2 h-2 bg-gray-400 rounded-full animate-bounce" style="animation-delay: 0ms"></span>
      <span class="w-2 h-2 bg-gray-400 rounded-full animate-bounce" style="animation-delay: 150ms"></span>
      <span class="w-2 h-2 bg-gray-400 rounded-full animate-bounce" style="animation-delay: 300ms"></span>
    </div>
    <span>{name} is typing...</span>
  </div>
{/if}
```

2. **Typing Hook**
```typescript
// src/lib/hooks/useTyping.svelte.ts
export function useTyping(ws: WebSocketStore, conversationId: number) {
  let isTyping = $state(false);
  let typingTimeout: ReturnType<typeof setTimeout>;
  let sendTimeout: ReturnType<typeof setTimeout>;

  // Listen for typing events
  $effect(() => {
    const unsub = ws.subscribe('conversation.typing_on', (data) => {
      if (data.conversationId === conversationId) {
        isTyping = true;
        clearTimeout(typingTimeout);
        typingTimeout = setTimeout(() => {
          isTyping = false;
        }, 3000);
      }
    });

    return unsub;
  });

  function sendTyping() {
    clearTimeout(sendTimeout);
    ws.send('typing_on', { conversationId });

    sendTimeout = setTimeout(() => {
      ws.send('typing_off', { conversationId });
    }, 2000);
  }

  return {
    get isTyping() { return isTyping; },
    sendTyping,
  };
}
```

3. **Presence System**
```typescript
// In websocket.ts - add presence tracking
const presenceMap = new Map<number, 'online' | 'busy' | 'offline'>();

function updatePresence(userId: number, status: 'online' | 'busy' | 'offline') {
  presenceMap.set(userId, status);

  // Broadcast to all connections in same account
  const user = connections.find(c => c.userId === userId);
  if (user) {
    broadcast(user.accountId, 'user.presence', {
      userId,
      status,
    });
  }
}

// Auto-mark offline on disconnect
ws.on('close', () => {
  updatePresence(connection.userId, 'offline');
});
```

### Chatwoot Reference
- `app/javascript/dashboard/components/widgets/conversation/TypingStatus.vue`
- `app/javascript/dashboard/store/modules/conversationTypingStatus.js`

### Done Criteria
- [ ] Typing indicator shows
- [ ] Typing broadcasts correctly
- [ ] Presence status visible
- [ ] Auto-offline on disconnect

---

## Stage 13: Canned Responses

### Objective
Allow agents to use pre-saved responses with /commands.

### User Stories

**US-13.1**: As an agent, I want to type /shortcode to insert a canned response.
- Acceptance: Typing / shows suggestions
- Acceptance: Tab/Enter inserts response
- Acceptance: Can search by shortcode or content

**US-13.2**: As an admin, I want to manage canned responses.
- Acceptance: Create new responses
- Acceptance: Edit existing responses
- Acceptance: Delete responses

### Deliverables

1. **Canned Response Popup**
```svelte
<!-- src/lib/components/messages/CannedResponsePopup.svelte -->
<script>
  let { query, responses, onselect } = $props();

  const filtered = $derived(
    responses.filter(r =>
      r.shortCode.toLowerCase().includes(query.toLowerCase()) ||
      r.content.toLowerCase().includes(query.toLowerCase())
    ).slice(0, 5)
  );

  let selectedIndex = $state(0);

  function handleKeydown(e: KeyboardEvent) {
    if (e.key === 'ArrowDown') {
      selectedIndex = Math.min(selectedIndex + 1, filtered.length - 1);
      e.preventDefault();
    } else if (e.key === 'ArrowUp') {
      selectedIndex = Math.max(selectedIndex - 1, 0);
      e.preventDefault();
    } else if (e.key === 'Enter' || e.key === 'Tab') {
      if (filtered[selectedIndex]) {
        onselect(filtered[selectedIndex]);
        e.preventDefault();
      }
    }
  }
</script>

<svelte:window onkeydown={handleKeydown} />

{#if filtered.length > 0}
  <div class="absolute bottom-full left-0 mb-2 w-96 bg-white border rounded-lg shadow-lg">
    {#each filtered as response, i}
      <button
        class="w-full text-left px-4 py-3 hover:bg-gray-50 border-b last:border-b-0
               {i === selectedIndex ? 'bg-blue-50' : ''}"
        onclick={() => onselect(response)}
      >
        <div class="flex items-center justify-between">
          <span class="font-medium text-blue-600">/{response.shortCode}</span>
        </div>
        <p class="text-sm text-gray-600 truncate mt-1">{response.content}</p>
      </button>
    {/each}
  </div>
{/if}
```

2. **Enhanced Message Composer**
```svelte
<!-- Updated MessageComposer with canned response support -->
<script>
  import CannedResponsePopup from './CannedResponsePopup.svelte';

  let { conversationId, cannedResponses } = $props();

  let content = $state('');
  let showCanned = $state(false);
  let cannedQuery = $state('');

  $effect(() => {
    const match = content.match(/\/(\w*)$/);
    if (match) {
      showCanned = true;
      cannedQuery = match[1];
    } else {
      showCanned = false;
    }
  });

  function handleCannedSelect(response) {
    content = content.replace(/\/\w*$/, response.content);
    showCanned = false;
  }
</script>

<div class="relative">
  {#if showCanned}
    <CannedResponsePopup
      query={cannedQuery}
      responses={cannedResponses}
      onselect={handleCannedSelect}
    />
  {/if}

  <!-- ... rest of composer ... -->
</div>
```

### Chatwoot Reference
- `app/javascript/dashboard/components/widgets/conversation/CannedResponse.vue`
- `app/models/canned_response.rb`

### Done Criteria
- [ ] /command triggers popup
- [ ] Search works
- [ ] Selection inserts content
- [ ] CRUD for canned responses

---

## Stage 14: Private Notes

### Objective
Allow agents to add internal notes visible only to other agents.

### User Stories

**US-14.1**: As an agent, I want to add private notes to share info with teammates.
- Acceptance: Toggle for private mode
- Acceptance: Private messages styled differently
- Acceptance: Contact cannot see private messages

**US-14.2**: As an agent, I want to see private notes from other agents.
- Acceptance: Private messages show in thread
- Acceptance: Clear indicator they're private
- Acceptance: Mentions notify agents

### Deliverables

1. **Private Note Toggle**
```svelte
<!-- In MessageComposer -->
<script>
  let isPrivate = $state(false);
</script>

<div class="flex items-center gap-2 mb-2">
  <button
    type="button"
    onclick={() => isPrivate = !isPrivate}
    class="flex items-center gap-2 px-3 py-1 rounded-full text-sm
           {isPrivate ? 'bg-yellow-100 text-yellow-800' : 'bg-gray-100 text-gray-600'}"
  >
    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
        d={isPrivate
          ? "M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"
          : "M8 11V7a4 4 0 118 0m-4 8v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2z"}
      />
    </svg>
    {isPrivate ? 'Private Note' : 'Reply'}
  </button>
</div>

<input type="hidden" name="private" value={isPrivate} />
```

2. **Private Message Styling**
```svelte
<!-- In MessageBubble -->
{#if message.private}
  <div class="flex justify-end mb-4">
    <div class="max-w-[70%] bg-yellow-50 border border-yellow-200 rounded-lg px-4 py-2">
      <div class="flex items-center gap-2 text-yellow-800 text-xs mb-1">
        <svg class="w-3 h-3" fill="currentColor" viewBox="0 0 20 20">
          <path fill-rule="evenodd" d="M5 9V7a5 5 0 0110 0v2a2 2 0 012 2v5a2 2 0 01-2 2H5a2 2 0 01-2-2v-5a2 2 0 012-2zm8-2v2H7V7a3 3 0 016 0z" clip-rule="evenodd" />
        </svg>
        Private note
      </div>
      <p class="text-gray-800">{message.content}</p>
    </div>
  </div>
{/if}
```

### Chatwoot Reference
- `app/javascript/dashboard/components/widgets/conversation/ReplyBox.vue`
- Message model `private` field

### Done Criteria
- [ ] Toggle between reply and private
- [ ] Private notes styled differently
- [ ] Private notes only visible to agents
- [ ] Sent via webhook with private flag

---

## Stage 15: Labels

### Objective
Allow conversations to be tagged with colored labels for categorization.

### User Stories

**US-15.1**: As an agent, I want to add labels to conversations for categorization.
- Acceptance: Label button in conversation
- Acceptance: Multi-select from available labels
- Acceptance: Labels show as colored badges

**US-15.2**: As an agent, I want to filter conversations by label.
- Acceptance: Label filter in sidebar
- Acceptance: Shows count per label

**US-15.3**: As an admin, I want to manage labels.
- Acceptance: Create labels with color
- Acceptance: Edit and delete labels

### Deliverables

1. **Label Selector**
```svelte
<!-- src/lib/components/labels/LabelSelector.svelte -->
<script>
  import { enhance } from '$app/forms';

  let { conversationId, currentLabels, availableLabels } = $props();

  let isOpen = $state(false);
  let selectedLabels = $state(new Set(currentLabels.map(l => l.id)));

  function toggleLabel(labelId: number) {
    if (selectedLabels.has(labelId)) {
      selectedLabels.delete(labelId);
    } else {
      selectedLabels.add(labelId);
    }
    selectedLabels = selectedLabels; // trigger reactivity
  }
</script>

<div class="relative">
  <button
    onclick={() => isOpen = !isOpen}
    class="flex items-center gap-1 px-2 py-1 text-sm text-gray-600 hover:bg-gray-100 rounded"
  >
    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 7h.01M7 3h5c.512 0 1.024.195 1.414.586l7 7a2 2 0 010 2.828l-7 7a2 2 0 01-2.828 0l-7-7A1.994 1.994 0 013 12V7a4 4 0 014-4z" />
    </svg>
    Labels
  </button>

  {#if isOpen}
    <div class="absolute top-full right-0 mt-1 w-64 bg-white border rounded-lg shadow-lg z-50">
      <form method="POST" action="?/updateLabels" use:enhance>
        <input type="hidden" name="labels" value={Array.from(selectedLabels).join(',')} />

        <div class="p-2 max-h-64 overflow-y-auto">
          {#each availableLabels as label}
            <button
              type="button"
              onclick={() => toggleLabel(label.id)}
              class="w-full flex items-center gap-2 px-3 py-2 hover:bg-gray-50 rounded"
            >
              <input
                type="checkbox"
                checked={selectedLabels.has(label.id)}
                class="rounded"
              />
              <span
                class="w-3 h-3 rounded-full"
                style="background-color: {label.color}"
              ></span>
              <span>{label.title}</span>
            </button>
          {/each}
        </div>

        <div class="border-t p-2">
          <button
            type="submit"
            class="w-full px-4 py-2 bg-blue-600 text-white rounded-lg text-sm"
          >
            Apply Labels
          </button>
        </div>
      </form>
    </div>
  {/if}
</div>

<!-- Display current labels -->
<div class="flex flex-wrap gap-1 mt-2">
  {#each currentLabels as label}
    <span
      class="px-2 py-0.5 rounded-full text-xs text-white"
      style="background-color: {label.color}"
    >
      {label.title}
    </span>
  {/each}
</div>
```

### Chatwoot Reference
- `app/javascript/dashboard/components/widgets/conversation/conversationLabels.vue`
- `app/models/label.rb`

### Done Criteria
- [ ] Labels display on conversations
- [ ] Can add/remove labels
- [ ] Label colors show
- [ ] Filter by label works

---

## Stage 16: Notifications

### Objective
Alert agents to new messages, assignments, and other events.

### User Stories

**US-16.1**: As an agent, I want to be notified of new messages.
- Acceptance: Browser notification for new messages
- Acceptance: Sound option
- Acceptance: Unread badge on conversation

**US-16.2**: As an agent, I want to be notified when assigned.
- Acceptance: Notification when assigned conversation
- Acceptance: Shows who assigned

**US-16.3**: As an agent, I want a notification center.
- Acceptance: Bell icon with count
- Acceptance: List of recent notifications
- Acceptance: Mark as read

### Deliverables

1. **Notification Component**
```svelte
<!-- src/lib/components/notifications/NotificationBell.svelte -->
<script>
  let { notifications, unreadCount } = $props();

  let isOpen = $state(false);
</script>

<div class="relative">
  <button
    onclick={() => isOpen = !isOpen}
    class="relative p-2 text-gray-600 hover:bg-gray-100 rounded-full"
  >
    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9" />
    </svg>

    {#if unreadCount > 0}
      <span class="absolute top-0 right-0 w-5 h-5 bg-red-500 text-white text-xs rounded-full flex items-center justify-center">
        {unreadCount > 9 ? '9+' : unreadCount}
      </span>
    {/if}
  </button>

  {#if isOpen}
    <div class="absolute top-full right-0 mt-2 w-80 bg-white border rounded-lg shadow-lg z-50">
      <div class="p-4 border-b">
        <h3 class="font-semibold">Notifications</h3>
      </div>

      <div class="max-h-96 overflow-y-auto">
        {#each notifications as notification}
          <a
            href={notification.link}
            class="block px-4 py-3 hover:bg-gray-50 border-b
                   {notification.readAt ? 'opacity-60' : ''}"
          >
            <p class="text-sm">{notification.message}</p>
            <p class="text-xs text-gray-500 mt-1">
              {formatRelativeTime(notification.createdAt)}
            </p>
          </a>
        {:else}
          <p class="px-4 py-8 text-center text-gray-500">No notifications</p>
        {/each}
      </div>
    </div>
  {/if}
</div>
```

2. **Browser Notifications**
```typescript
// src/lib/utils/notifications.ts
export async function requestNotificationPermission() {
  if ('Notification' in window) {
    const permission = await Notification.requestPermission();
    return permission === 'granted';
  }
  return false;
}

export function showNotification(title: string, options?: NotificationOptions) {
  if ('Notification' in window && Notification.permission === 'granted') {
    new Notification(title, options);
  }
}

// In WebSocket handler
ws.subscribe('message.created', (data) => {
  if (data.message.messageType === 'INCOMING') {
    showNotification(`New message from ${data.contact.name}`, {
      body: data.message.content?.slice(0, 100),
      icon: '/logo.png',
    });
  }
});
```

### Chatwoot Reference
- `app/javascript/dashboard/components/layout/Notification.vue`
- `app/models/notification.rb`

### Done Criteria
- [ ] Browser notifications work
- [ ] Notification bell shows count
- [ ] Notification list displays
- [ ] Mark as read works

---

## Phase 3 Completion Checklist

- [ ] **Stage 11**: Assignment to agents works
- [ ] **Stage 12**: Typing indicators and presence
- [ ] **Stage 13**: Canned responses with /commands
- [ ] **Stage 14**: Private notes between agents
- [ ] **Stage 15**: Labels for categorization
- [ ] **Stage 16**: Notification system

**Result**: Full agent experience ready for Phase 4-5 (Contacts & Teams)

---

**Next**: [Phase 4-5: Contacts & Teams](./phase-4-5-contacts-teams.md)
