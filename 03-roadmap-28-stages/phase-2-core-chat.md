# Phase 2: Core Chat (Stages 5-10)

## Overview

Build the core chat functionality: conversations list, message display, sending messages, and real-time updates.

---

## Stage 5: Conversations List

### Objective
Display real conversations from the database with filtering by status.

### User Stories

**US-5.1**: As an agent, I want to see a list of conversations so I can choose which to handle.
- Acceptance: Conversations load from API
- Acceptance: Shows contact name, preview, timestamp
- Acceptance: Indicates unread/new messages

**US-5.2**: As an agent, I want to filter by status so I can focus on open conversations.
- Acceptance: Tabs for Open/Resolved/All
- Acceptance: Count badges on tabs
- Acceptance: Filter persists on navigation

**US-5.3**: As an agent, I want to click a conversation to view it.
- Acceptance: Clicking navigates to detail view
- Acceptance: Selected conversation highlighted

### Deliverables

1. **Conversations Page**
```svelte
<!-- src/routes/app/conversations/+page.svelte -->
<script>
  import { page } from '$app/stores';
  import ConversationList from '$lib/components/conversations/ConversationList.svelte';
  import StatusTabs from '$lib/components/conversations/StatusTabs.svelte';

  let { data } = $props();

  let activeStatus = $state('open');

  const filteredConversations = $derived(
    data.conversations.filter(c =>
      activeStatus === 'all' ? true : c.status.toLowerCase() === activeStatus
    )
  );
</script>

<div class="flex flex-col h-full">
  <header class="p-4 border-b bg-white">
    <h1 class="text-xl font-semibold">Conversations</h1>
    <StatusTabs
      bind:active={activeStatus}
      counts={{
        open: data.conversations.filter(c => c.status === 'OPEN').length,
        resolved: data.conversations.filter(c => c.status === 'RESOLVED').length,
        all: data.conversations.length,
      }}
    />
  </header>

  <ConversationList
    conversations={filteredConversations}
    selectedId={$page.params.id ? parseInt($page.params.id) : null}
  />
</div>
```

2. **Data Loader**
```typescript
// src/routes/app/conversations/+page.server.ts
import type { PageServerLoad } from './$types';
import { db } from '$lib/server/db';

export const load: PageServerLoad = async ({ locals }) => {
  const accountUser = await db.accountUser.findFirst({
    where: { userId: locals.user!.id },
  });

  const conversations = await db.conversation.findMany({
    where: { accountId: accountUser!.accountId },
    include: {
      contact: true,
      assignee: true,
      inbox: true,
      messages: {
        orderBy: { createdAt: 'desc' },
        take: 1,
      },
    },
    orderBy: { lastActivityAt: 'desc' },
  });

  return { conversations, accountId: accountUser!.accountId };
};
```

3. **Conversation List Item**
```svelte
<!-- src/lib/components/conversations/ConversationListItem.svelte -->
<script>
  import { formatRelativeTime } from '$lib/utils/date';

  let { conversation, selected = false, onclick } = $props();

  const lastMessage = $derived(conversation.messages?.[0]);
  const preview = $derived(
    lastMessage?.content?.slice(0, 50) + (lastMessage?.content?.length > 50 ? '...' : '') || 'No messages'
  );
</script>

<button
  class="w-full p-4 text-left hover:bg-gray-50 border-b transition-colors
         {selected ? 'bg-blue-50 border-l-4 border-l-blue-500' : ''}"
  onclick={() => onclick?.(conversation)}
>
  <div class="flex items-start gap-3">
    <div class="w-10 h-10 rounded-full bg-gray-300 flex items-center justify-center">
      {conversation.contact.name.charAt(0).toUpperCase()}
    </div>

    <div class="flex-1 min-w-0">
      <div class="flex justify-between items-start">
        <span class="font-medium truncate">{conversation.contact.name}</span>
        <span class="text-xs text-gray-500">
          {formatRelativeTime(conversation.lastActivityAt)}
        </span>
      </div>

      <p class="text-sm text-gray-600 truncate">{preview}</p>

      <div class="flex items-center gap-2 mt-1">
        <span class="text-xs text-gray-400">#{conversation.displayId}</span>
        {#if conversation.status === 'OPEN'}
          <span class="w-2 h-2 rounded-full bg-green-500"></span>
        {/if}
      </div>
    </div>
  </div>
</button>
```

### Chatwoot Reference
- `app/javascript/dashboard/components/ChatList/ChatListItem.vue`
- `app/javascript/dashboard/store/modules/conversations/getters.js`

### Done Criteria
- [ ] Conversations load from database
- [ ] Status filtering works
- [ ] Clicking selects conversation
- [ ] Relative timestamps display

---

## Stage 6: Conversation Detail

### Objective
Display full conversation with message history when a conversation is selected.

### User Stories

**US-6.1**: As an agent, I want to see all messages in a conversation so I understand the context.
- Acceptance: Messages display chronologically
- Acceptance: Incoming vs outgoing styled differently
- Acceptance: Timestamps on each message

**US-6.2**: As an agent, I want to see the contact info so I know who I'm talking to.
- Acceptance: Contact name, email, phone visible
- Acceptance: Contact panel on the right

**US-6.3**: As an agent, I want to see conversation metadata.
- Acceptance: Status badge visible
- Acceptance: Assigned agent shown
- Acceptance: Inbox name shown

### Deliverables

1. **Conversation Detail Page**
```svelte
<!-- src/routes/app/conversations/[id]/+page.svelte -->
<script>
  import MessageList from '$lib/components/messages/MessageList.svelte';
  import MessageComposer from '$lib/components/messages/MessageComposer.svelte';
  import ConversationHeader from '$lib/components/conversations/ConversationHeader.svelte';
  import ContactPanel from '$lib/components/contacts/ContactPanel.svelte';

  let { data } = $props();
</script>

<div class="flex h-full">
  <!-- Main chat area -->
  <div class="flex-1 flex flex-col">
    <ConversationHeader conversation={data.conversation} />

    <MessageList messages={data.conversation.messages} />

    <MessageComposer conversationId={data.conversation.id} />
  </div>

  <!-- Contact panel -->
  <aside class="w-80 border-l bg-white overflow-y-auto">
    <ContactPanel contact={data.conversation.contact} />
  </aside>
</div>
```

2. **Data Loader**
```typescript
// src/routes/app/conversations/[id]/+page.server.ts
import type { PageServerLoad } from './$types';
import { error } from '@sveltejs/kit';
import { db } from '$lib/server/db';

export const load: PageServerLoad = async ({ params, locals }) => {
  const conversation = await db.conversation.findUnique({
    where: { id: parseInt(params.id) },
    include: {
      contact: true,
      assignee: true,
      inbox: true,
      messages: {
        include: {
          sender: true,
          attachments: true,
        },
        orderBy: { createdAt: 'asc' },
      },
    },
  });

  if (!conversation) {
    throw error(404, 'Conversation not found');
  }

  // Verify access
  const accountUser = await db.accountUser.findFirst({
    where: {
      userId: locals.user!.id,
      accountId: conversation.accountId,
    },
  });

  if (!accountUser) {
    throw error(403, 'Access denied');
  }

  return { conversation };
};
```

3. **Message List Component**
```svelte
<!-- src/lib/components/messages/MessageList.svelte -->
<script>
  import MessageBubble from './MessageBubble.svelte';
  import ActivityMessage from './ActivityMessage.svelte';

  let { messages } = $props();

  let container = $state<HTMLElement>();

  $effect(() => {
    // Scroll to bottom on new messages
    if (container) {
      container.scrollTop = container.scrollHeight;
    }
  });
</script>

<div bind:this={container} class="flex-1 overflow-y-auto p-4 space-y-4">
  {#each messages as message (message.id)}
    {#if message.messageType === 'ACTIVITY'}
      <ActivityMessage {message} />
    {:else}
      <MessageBubble {message} />
    {/if}
  {/each}
</div>
```

### Chatwoot Reference
- `app/javascript/dashboard/components/widgets/conversation/ConversationBox.vue`
- `app/javascript/dashboard/components/widgets/conversation/MessagesView.vue`

### Done Criteria
- [ ] Messages display correctly
- [ ] Incoming/outgoing styled differently
- [ ] Contact info visible
- [ ] Scrolls to latest message

---

## Stage 7: Send Messages

### Objective
Allow agents to compose and send messages to conversations.

### User Stories

**US-7.1**: As an agent, I want to type and send messages so I can respond to contacts.
- Acceptance: Text input at bottom of chat
- Acceptance: Send button triggers send
- Acceptance: Enter key sends message
- Acceptance: Shift+Enter for new line

**US-7.2**: As an agent, I want to see my sent message immediately so I know it worked.
- Acceptance: Optimistic update shows message
- Acceptance: Loading state while sending
- Acceptance: Error state if failed

**US-7.3**: As an agent, I want to attach files so I can send images/documents.
- Acceptance: Attachment button opens file picker
- Acceptance: Preview before sending
- Acceptance: Upload progress indicator

### Deliverables

1. **Message Composer**
```svelte
<!-- src/lib/components/messages/MessageComposer.svelte -->
<script>
  import { enhance } from '$app/forms';

  let { conversationId } = $props();

  let content = $state('');
  let isLoading = $state(false);
  let textarea = $state<HTMLTextAreaElement>();

  function handleKeydown(e: KeyboardEvent) {
    if (e.key === 'Enter' && !e.shiftKey) {
      e.preventDefault();
      textarea?.form?.requestSubmit();
    }
  }

  function handleSubmit() {
    isLoading = true;
  }

  function handleResult() {
    isLoading = false;
    content = '';
  }
</script>

<form
  method="POST"
  action="?/sendMessage"
  use:enhance={() => {
    handleSubmit();
    return async ({ update }) => {
      await update();
      handleResult();
    };
  }}
  class="border-t bg-white p-4"
>
  <input type="hidden" name="conversationId" value={conversationId} />

  <div class="flex items-end gap-2">
    <div class="flex-1">
      <textarea
        bind:this={textarea}
        bind:value={content}
        name="content"
        placeholder="Type a message..."
        rows="1"
        class="w-full resize-none border rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-500 focus:border-transparent"
        onkeydown={handleKeydown}
        disabled={isLoading}
      ></textarea>
    </div>

    <button
      type="button"
      class="p-2 text-gray-500 hover:text-gray-700"
      title="Attach file"
    >
      <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.172 7l-6.586 6.586a2 2 0 102.828 2.828l6.414-6.586a4 4 0 00-5.656-5.656l-6.415 6.585a6 6 0 108.486 8.486L20.5 13" />
      </svg>
    </button>

    <button
      type="submit"
      disabled={isLoading || !content.trim()}
      class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 disabled:opacity-50 disabled:cursor-not-allowed"
    >
      {#if isLoading}
        Sending...
      {:else}
        Send
      {/if}
    </button>
  </div>
</form>
```

2. **Send Message Action**
```typescript
// src/routes/app/conversations/[id]/+page.server.ts
import type { Actions } from './$types';
import { fail } from '@sveltejs/kit';
import { db } from '$lib/server/db';

export const actions: Actions = {
  sendMessage: async ({ request, locals, params }) => {
    const formData = await request.formData();
    const content = formData.get('content') as string;

    if (!content?.trim()) {
      return fail(400, { error: 'Message content required' });
    }

    const conversation = await db.conversation.findUnique({
      where: { id: parseInt(params.id) },
    });

    if (!conversation) {
      return fail(404, { error: 'Conversation not found' });
    }

    const message = await db.message.create({
      data: {
        accountId: conversation.accountId,
        inboxId: conversation.inboxId,
        conversationId: conversation.id,
        messageType: 'OUTGOING',
        content: content.trim(),
        senderId: locals.user!.id,
        senderType: 'USER',
        status: 'SENT',
      },
      include: {
        sender: true,
      },
    });

    // Update conversation last activity
    await db.conversation.update({
      where: { id: conversation.id },
      data: { lastActivityAt: new Date() },
    });

    // TODO: Broadcast via WebSocket
    // TODO: Send to external channel via webhook

    return { message };
  },
};
```

3. **File Upload API**
```typescript
// src/routes/api/v1/accounts/[accountId]/upload/+server.ts
import { json, error } from '@sveltejs/kit';
import type { RequestHandler } from './$types';
import { uploadFile } from '$lib/server/storage';
import { nanoid } from 'nanoid';

export const POST: RequestHandler = async ({ request, locals, params }) => {
  if (!locals.user) {
    throw error(401, 'Unauthorized');
  }

  const formData = await request.formData();
  const file = formData.get('file') as File;

  if (!file) {
    throw error(400, 'No file provided');
  }

  const buffer = Buffer.from(await file.arrayBuffer());
  const ext = file.name.split('.').pop();
  const key = `attachments/${params.accountId}/${nanoid()}.${ext}`;

  const url = await uploadFile(key, buffer, file.type);

  return json({
    url,
    fileName: file.name,
    fileSize: file.size,
    contentType: file.type,
  });
};
```

### Chatwoot Reference
- `app/javascript/dashboard/components/widgets/conversation/ReplyBox.vue`
- `app/controllers/api/v1/accounts/conversations/messages_controller.rb`

### Done Criteria
- [ ] Can type messages
- [ ] Send button works
- [ ] Enter key sends
- [ ] Message appears immediately
- [ ] File upload works

---

## Stage 8: Real-Time Updates

### Objective
Implement WebSocket for live message updates without page refresh.

### User Stories

**US-8.1**: As an agent, I want to see new messages instantly so I can respond quickly.
- Acceptance: New messages appear without refresh
- Acceptance: Smooth scroll to new messages
- Acceptance: Sound notification option

**US-8.2**: As an agent, I want to see when conversations update so I stay current.
- Acceptance: Status changes reflect immediately
- Acceptance: Assignment changes reflect immediately

**US-8.3**: As a system, I want reliable WebSocket connections.
- Acceptance: Auto-reconnect on disconnect
- Acceptance: Connection status indicator

### Deliverables

1. **WebSocket Server**
```typescript
// src/lib/server/websocket.ts
import { WebSocketServer, WebSocket } from 'ws';
import type { Server } from 'http';

interface Connection {
  ws: WebSocket;
  userId: number;
  accountId: number;
}

const connections: Connection[] = [];

export function setupWebSocket(server: Server) {
  const wss = new WebSocketServer({ server, path: '/ws' });

  wss.on('connection', (ws, req) => {
    // Parse auth from query string
    const url = new URL(req.url!, `http://${req.headers.host}`);
    const token = url.searchParams.get('token');

    // Validate token and get user
    // ... auth logic ...

    const connection: Connection = {
      ws,
      userId: 0, // from auth
      accountId: 0, // from auth
    };

    connections.push(connection);

    ws.on('message', (data) => {
      const message = JSON.parse(data.toString());
      handleMessage(connection, message);
    });

    ws.on('close', () => {
      const index = connections.indexOf(connection);
      if (index > -1) connections.splice(index, 1);
    });
  });

  return wss;
}

function handleMessage(conn: Connection, message: any) {
  switch (message.action) {
    case 'typing_on':
      broadcastToConversation(conn.accountId, message.conversationId, {
        event: 'conversation.typing_on',
        data: { userId: conn.userId, conversationId: message.conversationId },
      });
      break;
    case 'typing_off':
      broadcastToConversation(conn.accountId, message.conversationId, {
        event: 'conversation.typing_off',
        data: { userId: conn.userId, conversationId: message.conversationId },
      });
      break;
  }
}

export function broadcast(accountId: number, event: string, data: any) {
  const message = JSON.stringify({ event, data, timestamp: Date.now() });

  connections
    .filter((c) => c.accountId === accountId)
    .forEach((c) => {
      if (c.ws.readyState === WebSocket.OPEN) {
        c.ws.send(message);
      }
    });
}

export function broadcastToConversation(
  accountId: number,
  conversationId: number,
  payload: any
) {
  // Broadcast to all users viewing this conversation
  const message = JSON.stringify(payload);

  connections
    .filter((c) => c.accountId === accountId)
    .forEach((c) => {
      if (c.ws.readyState === WebSocket.OPEN) {
        c.ws.send(message);
      }
    });
}
```

2. **Client WebSocket Store**
```typescript
// src/lib/stores/websocket.svelte.ts
import { browser } from '$app/environment';

export function createWebSocketStore(token: string) {
  let ws = $state<WebSocket | null>(null);
  let isConnected = $state(false);
  let reconnectAttempts = $state(0);

  const callbacks = new Map<string, Set<(data: any) => void>>();

  function connect() {
    if (!browser) return;

    const protocol = window.location.protocol === 'https:' ? 'wss:' : 'ws:';
    ws = new WebSocket(`${protocol}//${window.location.host}/ws?token=${token}`);

    ws.onopen = () => {
      isConnected = true;
      reconnectAttempts = 0;
    };

    ws.onmessage = (event) => {
      const { event: eventType, data } = JSON.parse(event.data);
      const handlers = callbacks.get(eventType);
      handlers?.forEach((handler) => handler(data));
    };

    ws.onclose = () => {
      isConnected = false;
      if (reconnectAttempts < 5) {
        reconnectAttempts++;
        setTimeout(connect, 1000 * reconnectAttempts);
      }
    };
  }

  function subscribe(event: string, callback: (data: any) => void) {
    if (!callbacks.has(event)) {
      callbacks.set(event, new Set());
    }
    callbacks.get(event)!.add(callback);

    return () => {
      callbacks.get(event)?.delete(callback);
    };
  }

  function send(action: string, data: any) {
    if (ws?.readyState === WebSocket.OPEN) {
      ws.send(JSON.stringify({ action, ...data }));
    }
  }

  function disconnect() {
    ws?.close();
  }

  return {
    get isConnected() { return isConnected; },
    connect,
    subscribe,
    send,
    disconnect,
  };
}
```

3. **Integration in Messages**
```svelte
<!-- src/routes/app/conversations/[id]/+page.svelte -->
<script>
  import { onMount, onDestroy } from 'svelte';
  import { createWebSocketStore } from '$lib/stores/websocket.svelte';

  let { data } = $props();

  let messages = $state(data.conversation.messages);
  const ws = createWebSocketStore(data.wsToken);

  onMount(() => {
    ws.connect();

    const unsubMessage = ws.subscribe('message.created', (newMessage) => {
      if (newMessage.conversationId === data.conversation.id) {
        messages = [...messages, newMessage];
      }
    });

    const unsubConversation = ws.subscribe('conversation.updated', (conv) => {
      if (conv.id === data.conversation.id) {
        // Update conversation state
      }
    });

    return () => {
      unsubMessage();
      unsubConversation();
    };
  });

  onDestroy(() => {
    ws.disconnect();
  });
</script>
```

### Chatwoot Reference
- `app/javascript/dashboard/helper/actionCable.js`
- `app/channels/room_channel.rb`

### Done Criteria
- [ ] WebSocket connects on page load
- [ ] New messages appear live
- [ ] Reconnects on disconnect
- [ ] Connection status shown

---

## Stage 9: Status Management

### Objective
Allow agents to resolve, reopen, and snooze conversations.

### User Stories

**US-9.1**: As an agent, I want to resolve a conversation when the issue is fixed.
- Acceptance: Resolve button in header
- Acceptance: Conversation moves to resolved
- Acceptance: Status change visible immediately

**US-9.2**: As an agent, I want to reopen a conversation if customer replies.
- Acceptance: Reopen button on resolved conversations
- Acceptance: New incoming message auto-reopens

**US-9.3**: As an agent, I want to snooze a conversation to handle later.
- Acceptance: Snooze button with duration options
- Acceptance: Auto-reopens after snooze period

### Deliverables

1. **Status Actions**
```svelte
<!-- src/lib/components/conversations/ConversationActions.svelte -->
<script>
  import { enhance } from '$app/forms';

  let { conversation } = $props();

  const canResolve = $derived(conversation.status === 'OPEN');
  const canReopen = $derived(['RESOLVED', 'SNOOZED'].includes(conversation.status));
</script>

<div class="flex items-center gap-2">
  {#if canResolve}
    <form method="POST" action="?/toggleStatus" use:enhance>
      <button
        type="submit"
        class="flex items-center gap-2 px-3 py-1.5 bg-green-100 text-green-700 rounded-lg hover:bg-green-200"
      >
        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
        </svg>
        Resolve
      </button>
    </form>

    <!-- Snooze dropdown -->
    <div class="relative">
      <button class="px-3 py-1.5 border rounded-lg hover:bg-gray-50">
        Snooze
      </button>
      <!-- Dropdown menu with snooze options -->
    </div>
  {/if}

  {#if canReopen}
    <form method="POST" action="?/toggleStatus" use:enhance>
      <button
        type="submit"
        class="flex items-center gap-2 px-3 py-1.5 bg-blue-100 text-blue-700 rounded-lg hover:bg-blue-200"
      >
        Reopen
      </button>
    </form>
  {/if}
</div>
```

2. **Status Toggle Action**
```typescript
// src/routes/app/conversations/[id]/+page.server.ts
export const actions: Actions = {
  // ... sendMessage action ...

  toggleStatus: async ({ params }) => {
    const conversation = await db.conversation.findUnique({
      where: { id: parseInt(params.id) },
    });

    if (!conversation) {
      return fail(404, { error: 'Not found' });
    }

    const newStatus = conversation.status === 'OPEN' ? 'RESOLVED' : 'OPEN';

    await db.conversation.update({
      where: { id: conversation.id },
      data: {
        status: newStatus,
        snoozedUntil: null,
      },
    });

    // Create activity message
    await db.message.create({
      data: {
        accountId: conversation.accountId,
        inboxId: conversation.inboxId,
        conversationId: conversation.id,
        messageType: 'ACTIVITY',
        content: `Conversation ${newStatus.toLowerCase()}`,
        senderType: 'SYSTEM',
      },
    });

    // Broadcast update
    broadcast(conversation.accountId, 'conversation.updated', {
      id: conversation.id,
      status: newStatus,
    });

    return { success: true };
  },

  snooze: async ({ params, request }) => {
    const formData = await request.formData();
    const duration = parseInt(formData.get('duration') as string);

    const snoozedUntil = new Date(Date.now() + duration * 60 * 1000);

    await db.conversation.update({
      where: { id: parseInt(params.id) },
      data: {
        status: 'SNOOZED',
        snoozedUntil,
      },
    });

    return { success: true };
  },
};
```

### Chatwoot Reference
- `app/javascript/dashboard/components/widgets/conversation/ConversationHeader.vue`
- `app/models/conversation.rb#toggle_status`

### Done Criteria
- [ ] Resolve button works
- [ ] Reopen button works
- [ ] Snooze with duration works
- [ ] Activity messages created
- [ ] Status updates broadcast

---

## Stage 10: Contacts Basic

### Objective
Display contact information panel with basic profile data.

### User Stories

**US-10.1**: As an agent, I want to see contact details so I know who I'm helping.
- Acceptance: Name, email, phone visible
- Acceptance: Avatar or initials shown
- Acceptance: Panel on right side

**US-10.2**: As an agent, I want to edit basic contact info.
- Acceptance: Edit button opens form
- Acceptance: Can update name, email, phone
- Acceptance: Changes save immediately

### Deliverables

1. **Contact Panel**
```svelte
<!-- src/lib/components/contacts/ContactPanel.svelte -->
<script>
  import { enhance } from '$app/forms';

  let { contact } = $props();

  let isEditing = $state(false);
</script>

<div class="p-4">
  <div class="flex items-center gap-4 mb-6">
    <div class="w-16 h-16 rounded-full bg-blue-500 flex items-center justify-center text-white text-2xl font-semibold">
      {contact.name.charAt(0).toUpperCase()}
    </div>
    <div>
      <h2 class="text-lg font-semibold">{contact.name}</h2>
      <span class="text-sm text-gray-500">#{contact.id}</span>
    </div>
  </div>

  {#if isEditing}
    <form method="POST" action="?/updateContact" use:enhance={() => {
      return async ({ update }) => {
        await update();
        isEditing = false;
      };
    }}>
      <input type="hidden" name="contactId" value={contact.id} />

      <div class="space-y-4">
        <div>
          <label class="block text-sm font-medium mb-1">Name</label>
          <input
            type="text"
            name="name"
            value={contact.name}
            class="w-full px-3 py-2 border rounded-lg"
          />
        </div>

        <div>
          <label class="block text-sm font-medium mb-1">Email</label>
          <input
            type="email"
            name="email"
            value={contact.email || ''}
            class="w-full px-3 py-2 border rounded-lg"
          />
        </div>

        <div>
          <label class="block text-sm font-medium mb-1">Phone</label>
          <input
            type="tel"
            name="phoneNumber"
            value={contact.phoneNumber || ''}
            class="w-full px-3 py-2 border rounded-lg"
          />
        </div>

        <div class="flex gap-2">
          <button type="submit" class="px-4 py-2 bg-blue-600 text-white rounded-lg">
            Save
          </button>
          <button type="button" onclick={() => isEditing = false} class="px-4 py-2 border rounded-lg">
            Cancel
          </button>
        </div>
      </div>
    </form>
  {:else}
    <div class="space-y-4">
      <div>
        <label class="block text-sm text-gray-500">Email</label>
        <p>{contact.email || '-'}</p>
      </div>

      <div>
        <label class="block text-sm text-gray-500">Phone</label>
        <p>{contact.phoneNumber || '-'}</p>
      </div>

      <div>
        <label class="block text-sm text-gray-500">Identifier</label>
        <p class="font-mono text-sm">{contact.identifier || '-'}</p>
      </div>

      <button
        onclick={() => isEditing = true}
        class="text-blue-600 hover:underline text-sm"
      >
        Edit contact
      </button>
    </div>
  {/if}
</div>
```

2. **Update Contact Action**
```typescript
// In +page.server.ts
export const actions: Actions = {
  // ... other actions ...

  updateContact: async ({ request }) => {
    const formData = await request.formData();
    const contactId = parseInt(formData.get('contactId') as string);
    const name = formData.get('name') as string;
    const email = formData.get('email') as string;
    const phoneNumber = formData.get('phoneNumber') as string;

    await db.contact.update({
      where: { id: contactId },
      data: {
        name,
        email: email || null,
        phoneNumber: phoneNumber || null,
      },
    });

    return { success: true };
  },
};
```

### Chatwoot Reference
- `app/javascript/dashboard/components/widgets/conversation/ContactPanel.vue`

### Done Criteria
- [ ] Contact info displays
- [ ] Edit mode toggles
- [ ] Updates save correctly
- [ ] Validation works

---

## Phase 2 Completion Checklist

- [ ] **Stage 5**: Conversations list with status filtering
- [ ] **Stage 6**: Conversation detail with messages
- [ ] **Stage 7**: Message sending works
- [ ] **Stage 8**: Real-time updates via WebSocket
- [ ] **Stage 9**: Status management (resolve/reopen/snooze)
- [ ] **Stage 10**: Basic contact panel

**Result**: Functional chat application ready for Phase 3 (Agent Experience)

---

**Next**: [Phase 3: Agent Experience](./phase-3-agent-exp.md)
