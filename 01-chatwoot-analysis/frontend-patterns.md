# Chatwoot Frontend Patterns Analysis

## Overview

Chatwoot's frontend is built with **Vue.js 3** (migrated from Vue 2) using the **Composition API** with `<script setup>`. This document analyzes patterns we can adapt for Svelte 5.

## Project Structure

```
app/javascript/dashboard/
├── api/                      # API client modules
│   ├── conversations.js
│   ├── contacts.js
│   ├── messages.js
│   └── ...
├── assets/                   # Static assets
├── components/               # Shared components (legacy Vue Options API)
├── components-next/          # New components (Composition API)
│   ├── message/
│   │   ├── MessageBubble.vue
│   │   ├── MessageContent.vue
│   │   └── ...
│   └── ...
├── composables/              # Vue composables (hooks)
│   ├── useConversation.js
│   ├── useKeyboardShortcuts.js
│   └── ...
├── constants/                # Constants and enums
├── helper/                   # Utility functions
├── i18n/                     # Internationalization
├── mixins/                   # Legacy mixins
├── modules/                  # Feature modules
│   ├── conversations/
│   ├── contacts/
│   └── ...
├── routes/                   # Vue Router config
├── store/                    # Vuex store (legacy)
│   └── modules/
│       ├── conversations/
│       ├── contacts/
│       └── ...
├── stores/                   # Pinia stores (new)
└── App.vue                   # Root component
```

## State Management Evolution

### Vuex (Legacy)
```javascript
// store/modules/conversations/index.js
export default {
  namespaced: true,
  state: {
    records: {},
    uiFlags: {
      isFetching: false,
    },
  },
  getters: {
    getConversation: state => id => state.records[id],
    getAllConversations: state => Object.values(state.records),
  },
  mutations: {
    SET_CONVERSATIONS(state, conversations) {
      conversations.forEach(conversation => {
        Vue.set(state.records, conversation.id, conversation);
      });
    },
  },
  actions: {
    async fetchConversations({ commit }, params) {
      commit('SET_UI_FLAG', { isFetching: true });
      try {
        const response = await ConversationsAPI.get(params);
        commit('SET_CONVERSATIONS', response.data);
      } finally {
        commit('SET_UI_FLAG', { isFetching: false });
      }
    },
  },
};
```

### Pinia (Modern)
```javascript
// stores/conversations.js
import { defineStore } from 'pinia';
import ConversationsAPI from '../api/conversations';

export const useConversationsStore = defineStore('conversations', {
  state: () => ({
    records: {},
    uiFlags: {
      isFetching: false,
    },
  }),

  getters: {
    getConversation: (state) => (id) => state.records[id],
    allConversations: (state) => Object.values(state.records),
  },

  actions: {
    async fetchConversations(params) {
      this.uiFlags.isFetching = true;
      try {
        const response = await ConversationsAPI.get(params);
        response.data.forEach(conv => {
          this.records[conv.id] = conv;
        });
      } finally {
        this.uiFlags.isFetching = false;
      }
    },
  },
});
```

## Component Patterns

### Vue 3 Composition API Component
```vue
<!-- components-next/message/MessageBubble.vue -->
<script setup>
import { computed, ref } from 'vue';
import MessageContent from './MessageContent.vue';
import MessageActions from './MessageActions.vue';

const props = defineProps({
  message: {
    type: Object,
    required: true,
  },
  isOutgoing: {
    type: Boolean,
    default: false,
  },
});

const emit = defineEmits(['reply', 'delete']);

const showActions = ref(false);

const bubbleClass = computed(() => ({
  'message-bubble': true,
  'message-bubble--outgoing': props.isOutgoing,
  'message-bubble--incoming': !props.isOutgoing,
}));

const handleReply = () => {
  emit('reply', props.message);
};
</script>

<template>
  <div
    :class="bubbleClass"
    @mouseenter="showActions = true"
    @mouseleave="showActions = false"
  >
    <MessageContent :content="message.content" />
    <MessageActions
      v-if="showActions"
      @reply="handleReply"
      @delete="emit('delete', message.id)"
    />
  </div>
</template>

<style scoped>
/* Tailwind classes preferred, but some components still use scoped CSS */
</style>
```

### Svelte 5 Equivalent
```svelte
<!-- MessageBubble.svelte -->
<script>
  import MessageContent from './MessageContent.svelte';
  import MessageActions from './MessageActions.svelte';

  let { message, isOutgoing = false, onreply, ondelete } = $props();

  let showActions = $state(false);

  const bubbleClass = $derived(
    `message-bubble ${isOutgoing ? 'message-bubble--outgoing' : 'message-bubble--incoming'}`
  );
</script>

<div
  class={bubbleClass}
  onmouseenter={() => showActions = true}
  onmouseleave={() => showActions = false}
>
  <MessageContent content={message.content} />
  {#if showActions}
    <MessageActions
      onreply={() => onreply?.(message)}
      ondelete={() => ondelete?.(message.id)}
    />
  {/if}
</div>
```

## API Client Pattern

```javascript
// api/conversations.js
import axios from 'axios';

const API_VERSION = 'v1';

class ConversationsAPI {
  constructor() {
    this.url = accountId => `/api/${API_VERSION}/accounts/${accountId}/conversations`;
  }

  get({ accountId, ...params }) {
    return axios.get(this.url(accountId), { params });
  }

  show({ accountId, id }) {
    return axios.get(`${this.url(accountId)}/${id}`);
  }

  create({ accountId, data }) {
    return axios.post(this.url(accountId), data);
  }

  update({ accountId, id, data }) {
    return axios.patch(`${this.url(accountId)}/${id}`, data);
  }

  toggleStatus({ accountId, id }) {
    return axios.post(`${this.url(accountId)}/${id}/toggle_status`);
  }

  assignAgent({ accountId, id, agentId }) {
    return axios.post(`${this.url(accountId)}/${id}/assignments`, {
      assignee_id: agentId,
    });
  }
}

export default new ConversationsAPI();
```

### Svelte/SvelteKit Equivalent
```typescript
// lib/api/conversations.ts
const API_VERSION = 'v1';

export const conversationsApi = {
  baseUrl: (accountId: number) =>
    `/api/${API_VERSION}/accounts/${accountId}/conversations`,

  async list(accountId: number, params?: Record<string, any>) {
    const searchParams = new URLSearchParams(params);
    const response = await fetch(
      `${this.baseUrl(accountId)}?${searchParams}`
    );
    return response.json();
  },

  async get(accountId: number, id: number) {
    const response = await fetch(`${this.baseUrl(accountId)}/${id}`);
    return response.json();
  },

  async create(accountId: number, data: CreateConversationData) {
    const response = await fetch(this.baseUrl(accountId), {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(data),
    });
    return response.json();
  },

  async toggleStatus(accountId: number, id: number) {
    const response = await fetch(
      `${this.baseUrl(accountId)}/${id}/toggle_status`,
      { method: 'POST' }
    );
    return response.json();
  },

  async assign(accountId: number, id: number, agentId: number) {
    const response = await fetch(
      `${this.baseUrl(accountId)}/${id}/assignments`,
      {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ assignee_id: agentId }),
      }
    );
    return response.json();
  },
};
```

## Real-Time Updates (ActionCable)

```javascript
// helper/actionCable.js
import { createConsumer } from '@rails/actioncable';

class ActionCableConnector {
  constructor(pubsubToken) {
    this.consumer = createConsumer();
    this.pubsubToken = pubsubToken;
  }

  subscribe(callbacks) {
    this.subscription = this.consumer.subscriptions.create(
      { channel: 'RoomChannel', pubsub_token: this.pubsubToken },
      {
        received: (data) => {
          const event = data.event;
          if (callbacks[event]) {
            callbacks[event](data);
          }
        },
        disconnected: () => {
          // Handle disconnect
        },
      }
    );
  }

  unsubscribe() {
    this.subscription?.unsubscribe();
  }
}

// Usage in component
const cable = new ActionCableConnector(conversationPubsubToken);
cable.subscribe({
  'message.created': (data) => {
    store.dispatch('addMessage', data.message);
  },
  'conversation.status_changed': (data) => {
    store.dispatch('updateConversation', data.conversation);
  },
});
```

### Svelte WebSocket Equivalent
```typescript
// lib/realtime/websocket.ts
type EventCallback = (data: any) => void;

export function createWebSocket(url: string) {
  let ws: WebSocket | null = null;
  let reconnectAttempts = 0;
  const maxReconnectAttempts = 5;
  const callbacks: Map<string, EventCallback[]> = new Map();

  function connect() {
    ws = new WebSocket(url);

    ws.onmessage = (event) => {
      const data = JSON.parse(event.data);
      const eventType = data.event;
      const handlers = callbacks.get(eventType) || [];
      handlers.forEach(handler => handler(data));
    };

    ws.onclose = () => {
      if (reconnectAttempts < maxReconnectAttempts) {
        reconnectAttempts++;
        setTimeout(connect, 1000 * reconnectAttempts);
      }
    };

    ws.onopen = () => {
      reconnectAttempts = 0;
    };
  }

  function subscribe(event: string, callback: EventCallback) {
    if (!callbacks.has(event)) {
      callbacks.set(event, []);
    }
    callbacks.get(event)!.push(callback);

    return () => {
      const handlers = callbacks.get(event);
      if (handlers) {
        const index = handlers.indexOf(callback);
        if (index > -1) handlers.splice(index, 1);
      }
    };
  }

  function send(data: any) {
    if (ws?.readyState === WebSocket.OPEN) {
      ws.send(JSON.stringify(data));
    }
  }

  function disconnect() {
    ws?.close();
  }

  connect();

  return { subscribe, send, disconnect };
}
```

## Layout Structure

### Chatwoot Main Layout
```
┌─────────────────────────────────────────────────────────────────┐
│  Sidebar                                                         │
│  ┌─────────┐ ┌─────────────────────────────────────────────────┐│
│  │ Account │ │           Conversation List                      ││
│  │ Switch  │ │  ┌─────────────────────────────────────────┐    ││
│  ├─────────┤ │  │ Filters (Mine/Unassigned/All)           │    ││
│  │ Inbox 1 │ │  ├─────────────────────────────────────────┤    ││
│  │ Inbox 2 │ │  │ Conv 1 - Preview text...                │    ││
│  │ Team A  │ │  │ Conv 2 - Preview text...                │    ││
│  │         │ │  │ Conv 3 - Preview text...                │    ││
│  │ Labels  │ │  │                                         │    ││
│  │ - VIP   │ │  └─────────────────────────────────────────┘    ││
│  │ - Bug   │ └─────────────────────────────────────────────────┘│
│  │         │                                                     │
│  │ Settings│                                                     │
│  └─────────┘                                                     │
└─────────────────────────────────────────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│            Conversation Detail (when selected)                   │
│  ┌────────────────────────────────────────────┐ ┌─────────────┐ │
│  │ Message History                             │ │ Contact     │ │
│  │                                             │ │ Panel       │ │
│  │ ┌─────────────────────────────────────┐    │ │             │ │
│  │ │ Incoming message                     │    │ │ Name: John  │ │
│  │ └─────────────────────────────────────┘    │ │ Email: ...  │ │
│  │                                             │ │ Phone: ...  │ │
│  │           ┌─────────────────────────────┐  │ │             │ │
│  │           │ Outgoing message            │  │ │ Labels      │ │
│  │           └─────────────────────────────┘  │ │ ┌─────────┐ │ │
│  │                                             │ │ │VIP      │ │ │
│  │ ┌─────────────────────────────────────┐    │ │ └─────────┘ │ │
│  │ │ Activity: Assigned to Agent         │    │ │             │ │
│  │ └─────────────────────────────────────┘    │ │ Actions     │ │
│  │                                             │ │ [Resolve]   │ │
│  ├────────────────────────────────────────────┤ │ [Snooze]    │ │
│  │ Message Composer                           │ │ [Assign]    │ │
│  │ ┌────────────────────────────────────────┐ │ │             │ │
│  │ │ Type a message...                      │ │ │ Notes       │ │
│  │ │                                        │ │ │ ...         │ │
│  │ └────────────────────────────────────────┘ │ │             │ │
│  │ [📎] [😀] [📝 Private]           [Send ➤] │ └─────────────┘ │
│  └────────────────────────────────────────────┘                 │
└─────────────────────────────────────────────────────────────────┘
```

## Key Vue Components to Analyze

### ConversationList
```vue
<!-- Location: modules/conversations/components/ConversationList.vue -->
<script setup>
import { computed } from 'vue';
import { useConversationsStore } from '@/stores/conversations';
import ConversationItem from './ConversationItem.vue';

const store = useConversationsStore();

const conversations = computed(() => {
  return store.allConversations
    .filter(filterByStatus)
    .filter(filterByInbox)
    .sort(sortByLastActivity);
});
</script>
```

### MessageComposer
```vue
<!-- Key features -->
<script setup>
import { ref, watch } from 'vue';
import { useCannedResponses } from '@/composables/useCannedResponses';

const messageContent = ref('');
const isPrivate = ref(false);
const { searchResponses, insertResponse } = useCannedResponses();

// Watch for / trigger
watch(messageContent, (value) => {
  if (value.startsWith('/')) {
    const query = value.slice(1);
    searchResponses(query);
  }
});
</script>
```

## Composables Pattern

```javascript
// composables/useConversation.js
import { computed, ref } from 'vue';
import { useConversationsStore } from '@/stores/conversations';

export function useConversation(conversationId) {
  const store = useConversationsStore();

  const conversation = computed(() =>
    store.getConversation(conversationId)
  );

  const messages = computed(() =>
    conversation.value?.messages || []
  );

  const isLoading = ref(false);

  async function sendMessage(content, isPrivate = false) {
    isLoading.value = true;
    try {
      await store.sendMessage(conversationId, { content, private: isPrivate });
    } finally {
      isLoading.value = false;
    }
  }

  async function toggleStatus() {
    await store.toggleStatus(conversationId);
  }

  return {
    conversation,
    messages,
    isLoading,
    sendMessage,
    toggleStatus,
  };
}
```

### Svelte Equivalent (Stores + Functions)
```typescript
// lib/stores/conversation.svelte.ts
import { conversationsApi } from '$lib/api/conversations';

export function createConversationStore() {
  let conversations = $state<Map<number, Conversation>>(new Map());
  let currentId = $state<number | null>(null);
  let isLoading = $state(false);

  const current = $derived(
    currentId ? conversations.get(currentId) : null
  );

  const messages = $derived(current?.messages ?? []);

  async function sendMessage(content: string, isPrivate = false) {
    if (!currentId) return;
    isLoading = true;
    try {
      const message = await conversationsApi.sendMessage(currentId, {
        content,
        private: isPrivate
      });
      // Add message to conversation
      const conv = conversations.get(currentId);
      if (conv) {
        conv.messages.push(message);
      }
    } finally {
      isLoading = false;
    }
  }

  return {
    get conversations() { return conversations; },
    get current() { return current; },
    get messages() { return messages; },
    get isLoading() { return isLoading; },
    set currentId(id: number | null) { currentId = id; },
    sendMessage,
  };
}
```

## Key Takeaways for Svelte Implementation

| Vue Pattern | Svelte 5 Equivalent |
|-------------|---------------------|
| `ref()` | `$state()` |
| `computed()` | `$derived()` |
| `watch()` | `$effect()` |
| `<script setup>` | Standard `<script>` |
| Props with `defineProps` | `let { prop } = $props()` |
| Events with `defineEmits` | Callback props |
| Vuex/Pinia stores | Svelte stores or `$state` |
| Composables | Functions returning reactive state |
| `v-if` | `{#if}` |
| `v-for` | `{#each}` |
| `v-model` | `bind:value` |

---

**Next**: [Complexity Assessment](./complexity-assessment.md)
