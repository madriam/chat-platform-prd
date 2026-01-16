# Phase 4-5: Contacts & Teams (Stages 17-24)

## Overview

Phase 4 adds contact management features. Phase 5 adds team organization and workflow features.

---

## Stage 17: Contact Notes

### Objective
Allow agents to add persistent notes on contact profiles.

### User Stories

**US-17.1**: As an agent, I want to add notes to a contact for future reference.
- Acceptance: Note input on contact panel
- Acceptance: Notes persist across conversations
- Acceptance: Timestamps and author shown

**US-17.2**: As an agent, I want to see notes from other agents.
- Acceptance: All notes visible on contact
- Acceptance: Sorted by date

### Deliverables

1. **Contact Notes Component**
```svelte
<!-- src/lib/components/contacts/ContactNotes.svelte -->
<script>
  import { enhance } from '$app/forms';
  import { formatRelativeTime } from '$lib/utils/date';

  let { contactId, notes } = $props();

  let newNote = $state('');
</script>

<div class="border-t mt-4 pt-4">
  <h3 class="font-semibold mb-3">Notes</h3>

  <form
    method="POST"
    action="/api/v1/contacts/{contactId}/notes"
    use:enhance={() => {
      return async ({ update }) => {
        await update();
        newNote = '';
      };
    }}
    class="mb-4"
  >
    <textarea
      bind:value={newNote}
      name="content"
      placeholder="Add a note..."
      rows="3"
      class="w-full px-3 py-2 border rounded-lg text-sm resize-none"
    ></textarea>
    <button
      type="submit"
      disabled={!newNote.trim()}
      class="mt-2 px-4 py-1.5 bg-blue-600 text-white rounded-lg text-sm disabled:opacity-50"
    >
      Add Note
    </button>
  </form>

  <div class="space-y-3">
    {#each notes as note}
      <div class="bg-gray-50 rounded-lg p-3">
        <p class="text-sm">{note.content}</p>
        <div class="flex items-center justify-between mt-2 text-xs text-gray-500">
          <span>{note.user?.name || 'System'}</span>
          <span>{formatRelativeTime(note.createdAt)}</span>
        </div>
      </div>
    {:else}
      <p class="text-sm text-gray-500">No notes yet</p>
    {/each}
  </div>
</div>
```

### Chatwoot Reference
- `app/javascript/dashboard/components/widgets/ContactNotes.vue`
- `app/models/note.rb`

### Done Criteria
- [ ] Can add notes to contacts
- [ ] Notes display with author
- [ ] Notes persist across sessions

---

## Stage 18: Search & Filters

### Objective
Allow searching contacts by name, email, or phone.

### User Stories

**US-18.1**: As an agent, I want to search for contacts.
- Acceptance: Search bar on contacts page
- Acceptance: Search by name, email, phone
- Acceptance: Results update as you type

**US-18.2**: As an agent, I want to find a contact from a conversation.
- Acceptance: "View contact" link in conversation
- Acceptance: Shows all contact conversations

### Deliverables

1. **Contact Search**
```svelte
<!-- src/routes/app/contacts/+page.svelte -->
<script>
  import { debounce } from '$lib/utils/debounce';

  let { data } = $props();

  let searchQuery = $state('');
  let contacts = $state(data.contacts);
  let isSearching = $state(false);

  const search = debounce(async (query: string) => {
    if (!query.trim()) {
      contacts = data.contacts;
      return;
    }

    isSearching = true;
    const response = await fetch(
      `/api/v1/accounts/${data.accountId}/contacts?query=${encodeURIComponent(query)}`
    );
    const result = await response.json();
    contacts = result.data;
    isSearching = false;
  }, 300);

  $effect(() => {
    search(searchQuery);
  });
</script>

<div class="p-4">
  <div class="flex items-center gap-4 mb-6">
    <h1 class="text-2xl font-semibold">Contacts</h1>

    <div class="flex-1 max-w-md relative">
      <input
        type="search"
        bind:value={searchQuery}
        placeholder="Search contacts..."
        class="w-full px-4 py-2 pl-10 border rounded-lg"
      />
      <svg class="w-5 h-5 absolute left-3 top-2.5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
      </svg>

      {#if isSearching}
        <div class="absolute right-3 top-2.5">
          <div class="w-5 h-5 border-2 border-blue-500 border-t-transparent rounded-full animate-spin"></div>
        </div>
      {/if}
    </div>
  </div>

  <!-- Contact list -->
  <div class="grid gap-4">
    {#each contacts as contact}
      <a
        href="/app/contacts/{contact.id}"
        class="flex items-center gap-4 p-4 bg-white rounded-lg border hover:border-blue-300"
      >
        <div class="w-12 h-12 rounded-full bg-blue-500 text-white flex items-center justify-center text-lg">
          {contact.name.charAt(0)}
        </div>
        <div class="flex-1">
          <p class="font-medium">{contact.name}</p>
          <p class="text-sm text-gray-500">
            {contact.email || contact.phoneNumber || 'No contact info'}
          </p>
        </div>
        <span class="text-sm text-gray-400">
          {contact._count?.conversations || 0} conversations
        </span>
      </a>
    {:else}
      <p class="text-center text-gray-500 py-8">
        {searchQuery ? 'No contacts found' : 'No contacts yet'}
      </p>
    {/each}
  </div>
</div>
```

2. **Search API**
```typescript
// src/routes/api/v1/accounts/[accountId]/contacts/+server.ts
export const GET: RequestHandler = async ({ params, url, locals }) => {
  const query = url.searchParams.get('query');
  const page = parseInt(url.searchParams.get('page') || '1');

  let where: any = { accountId: parseInt(params.accountId) };

  if (query) {
    where.OR = [
      { name: { contains: query, mode: 'insensitive' } },
      { email: { contains: query, mode: 'insensitive' } },
      { phoneNumber: { contains: query } },
    ];
  }

  const contacts = await db.contact.findMany({
    where,
    include: {
      _count: { select: { conversations: true } },
    },
    orderBy: { lastActivityAt: 'desc' },
    take: 25,
    skip: (page - 1) * 25,
  });

  return json({ data: contacts });
};
```

### Chatwoot Reference
- `app/javascript/dashboard/routes/dashboard/contacts/`
- `app/finders/contact_finder.rb`

### Done Criteria
- [ ] Search input works
- [ ] Results update in real-time
- [ ] Search by name, email, phone
- [ ] Debounced API calls

---

## Stage 19: Custom Attributes

### Objective
Allow defining and using custom fields on contacts.

### User Stories

**US-19.1**: As an admin, I want to define custom attributes.
- Acceptance: Create text, number, link, list types
- Acceptance: Set display name and key

**US-19.2**: As an agent, I want to set custom attribute values.
- Acceptance: Custom fields in contact panel
- Acceptance: Values save correctly

### Deliverables

1. **Custom Attributes Display**
```svelte
<!-- src/lib/components/contacts/CustomAttributes.svelte -->
<script>
  let { contact, definitions } = $props();

  let isEditing = $state(false);
  let values = $state({ ...contact.customAttributes });
</script>

<div class="border-t mt-4 pt-4">
  <div class="flex items-center justify-between mb-3">
    <h3 class="font-semibold">Custom Attributes</h3>
    <button
      onclick={() => isEditing = !isEditing}
      class="text-sm text-blue-600 hover:underline"
    >
      {isEditing ? 'Cancel' : 'Edit'}
    </button>
  </div>

  {#if isEditing}
    <form method="POST" action="?/updateAttributes">
      <div class="space-y-3">
        {#each definitions as def}
          <div>
            <label class="block text-sm text-gray-600 mb-1">
              {def.attributeDisplayName}
            </label>

            {#if def.attributeDisplayType === 'TEXT'}
              <input
                type="text"
                name="attr_{def.attributeKey}"
                value={values[def.attributeKey] || ''}
                class="w-full px-3 py-2 border rounded text-sm"
              />
            {:else if def.attributeDisplayType === 'NUMBER'}
              <input
                type="number"
                name="attr_{def.attributeKey}"
                value={values[def.attributeKey] || ''}
                class="w-full px-3 py-2 border rounded text-sm"
              />
            {:else if def.attributeDisplayType === 'LIST'}
              <select
                name="attr_{def.attributeKey}"
                value={values[def.attributeKey] || ''}
                class="w-full px-3 py-2 border rounded text-sm"
              >
                <option value="">Select...</option>
                {#each def.attributeValues as option}
                  <option value={option}>{option}</option>
                {/each}
              </select>
            {:else if def.attributeDisplayType === 'CHECKBOX'}
              <input
                type="checkbox"
                name="attr_{def.attributeKey}"
                checked={values[def.attributeKey] === true}
                class="rounded"
              />
            {/if}
          </div>
        {/each}
      </div>

      <button
        type="submit"
        class="mt-4 px-4 py-2 bg-blue-600 text-white rounded text-sm"
      >
        Save
      </button>
    </form>
  {:else}
    <div class="space-y-2">
      {#each definitions as def}
        {@const value = contact.customAttributes?.[def.attributeKey]}
        {#if value !== undefined && value !== null && value !== ''}
          <div class="flex justify-between text-sm">
            <span class="text-gray-500">{def.attributeDisplayName}</span>
            <span>{value}</span>
          </div>
        {/if}
      {:else}
        <p class="text-sm text-gray-500">No custom attributes</p>
      {/each}
    </div>
  {/if}
</div>
```

### Chatwoot Reference
- `app/javascript/dashboard/routes/dashboard/settings/attributes/`
- `app/models/custom_attribute_definition.rb`

### Done Criteria
- [ ] Attribute definitions CRUD
- [ ] Different field types work
- [ ] Values save to contact

---

## Stage 20: Conversation History

### Objective
Show all past conversations for a contact.

### User Stories

**US-20.1**: As an agent, I want to see a contact's conversation history.
- Acceptance: List of all conversations
- Acceptance: Status and date shown
- Acceptance: Click to view conversation

### Deliverables

1. **Contact Conversations List**
```svelte
<!-- src/lib/components/contacts/ConversationHistory.svelte -->
<script>
  import { formatDate } from '$lib/utils/date';

  let { conversations } = $props();

  const statusColors = {
    OPEN: 'bg-green-100 text-green-800',
    RESOLVED: 'bg-gray-100 text-gray-800',
    PENDING: 'bg-yellow-100 text-yellow-800',
    SNOOZED: 'bg-blue-100 text-blue-800',
  };
</script>

<div class="border-t mt-4 pt-4">
  <h3 class="font-semibold mb-3">Conversations ({conversations.length})</h3>

  <div class="space-y-2">
    {#each conversations as conv}
      <a
        href="/app/conversations/{conv.id}"
        class="block p-3 bg-gray-50 rounded-lg hover:bg-gray-100"
      >
        <div class="flex items-center justify-between">
          <span class="font-medium">#{conv.displayId}</span>
          <span class="text-xs px-2 py-0.5 rounded-full {statusColors[conv.status]}">
            {conv.status.toLowerCase()}
          </span>
        </div>
        <p class="text-sm text-gray-500 truncate mt-1">
          {conv.messages?.[0]?.content || 'No messages'}
        </p>
        <p class="text-xs text-gray-400 mt-1">
          {formatDate(conv.createdAt)}
        </p>
      </a>
    {:else}
      <p class="text-sm text-gray-500">No conversations</p>
    {/each}
  </div>
</div>
```

### Done Criteria
- [ ] All contact conversations listed
- [ ] Status badges shown
- [ ] Navigate to conversation works

---

## Stage 21: Teams

### Objective
Allow grouping agents into teams for organization.

### User Stories

**US-21.1**: As an admin, I want to create teams.
- Acceptance: Team name and description
- Acceptance: Add members to team

**US-21.2**: As an agent, I want to assign conversations to teams.
- Acceptance: Team dropdown in conversation
- Acceptance: Filter by team

### Deliverables

1. **Team Management Page**
```svelte
<!-- src/routes/app/settings/teams/+page.svelte -->
<script>
  import { enhance } from '$app/forms';

  let { data } = $props();

  let showCreate = $state(false);
</script>

<div class="p-6">
  <div class="flex items-center justify-between mb-6">
    <h1 class="text-2xl font-semibold">Teams</h1>
    <button
      onclick={() => showCreate = true}
      class="px-4 py-2 bg-blue-600 text-white rounded-lg"
    >
      Create Team
    </button>
  </div>

  <div class="grid gap-4">
    {#each data.teams as team}
      <div class="bg-white p-4 rounded-lg border">
        <div class="flex items-center justify-between">
          <div>
            <h3 class="font-semibold">{team.name}</h3>
            <p class="text-sm text-gray-500">{team.description || 'No description'}</p>
          </div>
          <span class="text-sm text-gray-400">
            {team.members.length} members
          </span>
        </div>

        <div class="flex gap-2 mt-3">
          {#each team.members.slice(0, 5) as member}
            <div
              class="w-8 h-8 rounded-full bg-blue-500 text-white text-sm flex items-center justify-center"
              title={member.user.name}
            >
              {member.user.name.charAt(0)}
            </div>
          {/each}
          {#if team.members.length > 5}
            <div class="w-8 h-8 rounded-full bg-gray-200 text-gray-600 text-sm flex items-center justify-center">
              +{team.members.length - 5}
            </div>
          {/if}
        </div>
      </div>
    {:else}
      <p class="text-center text-gray-500 py-8">No teams created yet</p>
    {/each}
  </div>
</div>
```

### Chatwoot Reference
- `app/javascript/dashboard/routes/dashboard/settings/teams/`
- `app/models/team.rb`

### Done Criteria
- [ ] Create/edit/delete teams
- [ ] Add/remove team members
- [ ] Assign conversations to teams

---

## Stage 22: Inboxes

### Objective
Create and manage API inboxes for external integrations.

### User Stories

**US-22.1**: As an admin, I want to create API inboxes.
- Acceptance: Generate API token
- Acceptance: Configure webhook URL
- Acceptance: Assign agents to inbox

**US-22.2**: As an external system, I want to send messages via inbox API.
- Acceptance: Create conversations via API
- Acceptance: Send messages via API
- Acceptance: Receive webhooks for responses

### Deliverables

1. **Inbox Creation**
```svelte
<!-- src/routes/app/settings/inboxes/new/+page.svelte -->
<script>
  import { enhance } from '$app/forms';

  let name = $state('');
  let webhookUrl = $state('');
</script>

<div class="max-w-2xl mx-auto p-6">
  <h1 class="text-2xl font-semibold mb-6">Create API Inbox</h1>

  <form method="POST" use:enhance class="space-y-4">
    <div>
      <label class="block font-medium mb-1">Name</label>
      <input
        type="text"
        name="name"
        bind:value={name}
        placeholder="e.g., WhatsApp Production"
        class="w-full px-4 py-2 border rounded-lg"
        required
      />
    </div>

    <div>
      <label class="block font-medium mb-1">Webhook URL (optional)</label>
      <input
        type="url"
        name="webhookUrl"
        bind:value={webhookUrl}
        placeholder="https://your-service.com/webhook"
        class="w-full px-4 py-2 border rounded-lg"
      />
      <p class="text-sm text-gray-500 mt-1">
        We'll send message events to this URL
      </p>
    </div>

    <div class="bg-blue-50 p-4 rounded-lg">
      <h3 class="font-medium text-blue-900 mb-2">After creation:</h3>
      <p class="text-sm text-blue-800">
        You'll receive an API token to authenticate requests.
        Store it securely - it won't be shown again.
      </p>
    </div>

    <button
      type="submit"
      class="w-full py-3 bg-blue-600 text-white rounded-lg font-medium"
    >
      Create Inbox
    </button>
  </form>
</div>
```

2. **External Inbox API**
```typescript
// src/routes/api/v1/inboxes/[token]/conversations/+server.ts
export const POST: RequestHandler = async ({ params, request }) => {
  const inbox = await db.inbox.findUnique({
    where: { apiToken: params.token },
  });

  if (!inbox) {
    throw error(401, 'Invalid API token');
  }

  const data = await request.json();

  // Find or create contact
  let contact = await db.contact.findFirst({
    where: {
      accountId: inbox.accountId,
      OR: [
        { identifier: data.source_id },
        { phoneNumber: data.contact?.phone_number },
        { email: data.contact?.email },
      ],
    },
  });

  if (!contact) {
    contact = await db.contact.create({
      data: {
        accountId: inbox.accountId,
        name: data.contact?.name || 'Unknown',
        email: data.contact?.email,
        phoneNumber: data.contact?.phone_number,
        identifier: data.source_id,
      },
    });
  }

  // Find or create contact inbox
  let contactInbox = await db.contactInbox.findFirst({
    where: { contactId: contact.id, inboxId: inbox.id },
  });

  if (!contactInbox) {
    contactInbox = await db.contactInbox.create({
      data: {
        contactId: contact.id,
        inboxId: inbox.id,
        sourceId: data.source_id,
      },
    });
  }

  // Find existing open conversation or create new
  let conversation = await db.conversation.findFirst({
    where: {
      contactInboxId: contactInbox.id,
      status: 'OPEN',
    },
  });

  if (!conversation) {
    conversation = await db.conversation.create({
      data: {
        accountId: inbox.accountId,
        inboxId: inbox.id,
        contactId: contact.id,
        contactInboxId: contactInbox.id,
        displayId: await getNextDisplayId(inbox.accountId),
        status: 'OPEN',
      },
    });
  }

  return json({
    data: {
      conversation: { ...conversation, contact },
    },
  });
};
```

### Chatwoot Reference
- `app/javascript/dashboard/routes/dashboard/settings/inbox/`
- `app/controllers/api/v1/inboxes/` (external API)

### Done Criteria
- [ ] Create inbox with API token
- [ ] External API creates conversations
- [ ] Webhooks send outgoing messages
- [ ] Agent assignment to inboxes

---

## Stage 23: Priority Levels

### Objective
Add priority levels to conversations for triage.

### User Stories

**US-23.1**: As an agent, I want to set conversation priority.
- Acceptance: Priority dropdown (Low/Medium/High/Urgent)
- Acceptance: Visual indicator in list
- Acceptance: Sort by priority

### Deliverables

1. **Priority Selector**
```svelte
<!-- src/lib/components/conversations/PrioritySelector.svelte -->
<script>
  let { priority, onchange } = $props();

  const priorities = [
    { value: null, label: 'None', color: 'bg-gray-100 text-gray-600' },
    { value: 'LOW', label: 'Low', color: 'bg-green-100 text-green-700' },
    { value: 'MEDIUM', label: 'Medium', color: 'bg-yellow-100 text-yellow-700' },
    { value: 'HIGH', label: 'High', color: 'bg-orange-100 text-orange-700' },
    { value: 'URGENT', label: 'Urgent', color: 'bg-red-100 text-red-700' },
  ];

  const current = $derived(priorities.find(p => p.value === priority) || priorities[0]);
</script>

<select
  value={priority}
  onchange={(e) => onchange(e.target.value || null)}
  class="px-3 py-1.5 border rounded-lg text-sm {current.color}"
>
  {#each priorities as p}
    <option value={p.value}>{p.label}</option>
  {/each}
</select>
```

### Done Criteria
- [ ] Priority dropdown works
- [ ] Visual indicators show
- [ ] Sort by priority works

---

## Stage 24: Custom Views

### Objective
Allow agents to save filter configurations as reusable views.

### User Stories

**US-24.1**: As an agent, I want to save my current filters as a view.
- Acceptance: "Save as view" button
- Acceptance: Name the view
- Acceptance: View appears in sidebar

**US-24.2**: As an agent, I want to load saved views quickly.
- Acceptance: Click view to apply filters
- Acceptance: Delete unwanted views

### Deliverables

1. **Save View Dialog**
```svelte
<!-- src/lib/components/conversations/SaveViewDialog.svelte -->
<script>
  import { enhance } from '$app/forms';

  let { filters, onclose } = $props();

  let name = $state('');
</script>

<div class="fixed inset-0 bg-black/50 flex items-center justify-center z-50">
  <div class="bg-white rounded-lg p-6 w-96">
    <h2 class="text-lg font-semibold mb-4">Save View</h2>

    <form method="POST" action="?/saveView" use:enhance>
      <input type="hidden" name="query" value={JSON.stringify(filters)} />

      <div class="mb-4">
        <label class="block font-medium mb-1">View Name</label>
        <input
          type="text"
          name="name"
          bind:value={name}
          placeholder="e.g., Urgent VIP"
          class="w-full px-4 py-2 border rounded-lg"
          required
        />
      </div>

      <div class="flex gap-3">
        <button
          type="button"
          onclick={onclose}
          class="flex-1 px-4 py-2 border rounded-lg"
        >
          Cancel
        </button>
        <button
          type="submit"
          class="flex-1 px-4 py-2 bg-blue-600 text-white rounded-lg"
        >
          Save
        </button>
      </div>
    </form>
  </div>
</div>
```

2. **Views in Sidebar**
```svelte
<!-- In Sidebar component -->
<div class="border-t mt-4 pt-4">
  <h3 class="text-xs font-semibold text-gray-500 uppercase px-4 mb-2">
    Saved Views
  </h3>

  {#each customViews as view}
    <a
      href="/app/conversations?view={view.id}"
      class="flex items-center justify-between px-4 py-2 hover:bg-gray-100"
    >
      <span class="text-sm">{view.name}</span>
      <button
        onclick|stopPropagation={() => deleteView(view.id)}
        class="text-gray-400 hover:text-red-500"
      >
        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </a>
  {/each}
</div>
```

### Chatwoot Reference
- `app/javascript/dashboard/routes/dashboard/settings/customViews/`
- `app/models/custom_filter.rb`

### Done Criteria
- [ ] Save current filters as view
- [ ] Views appear in sidebar
- [ ] Click view applies filters
- [ ] Delete views works

---

## Phase 4-5 Completion Checklist

### Phase 4: Contact Management
- [ ] **Stage 17**: Contact notes
- [ ] **Stage 18**: Contact search
- [ ] **Stage 19**: Custom attributes
- [ ] **Stage 20**: Conversation history per contact

### Phase 5: Team Features
- [ ] **Stage 21**: Team management
- [ ] **Stage 22**: API inboxes
- [ ] **Stage 23**: Priority levels
- [ ] **Stage 24**: Custom views

**Result**: Full-featured platform ready for Phase 6 (Production)

---

**Next**: [Phase 6: Production](./phase-6-production.md)
