# Phase 1: Foundation (Stages 1-4)

## Overview

Build the project foundation: basic UI, authentication, and database connectivity.

---

## Stage 1: Basic Chat Screen

### Objective
Create a minimal chat interface with hardcoded data to establish the visual foundation.

### User Stories

**US-1.1**: As a developer, I want to see the basic chat layout so I understand the target UI structure.
- Acceptance: Three-column layout renders (sidebar, conversations, detail)
- Acceptance: Responsive breakpoints defined

**US-1.2**: As a developer, I want to see example messages so I can style message bubbles.
- Acceptance: Incoming and outgoing message styles
- Acceptance: Timestamps display correctly

**US-1.3**: As a developer, I want a message input area so I can test composition UI.
- Acceptance: Text input with send button
- Acceptance: Basic styling complete

### Deliverables

1. **Layout Component**
```svelte
<!-- src/routes/+page.svelte -->
<div class="flex h-screen bg-gray-100">
  <!-- Sidebar -->
  <aside class="w-16 bg-gray-900 flex flex-col items-center py-4">
    <div class="w-10 h-10 rounded-full bg-blue-500"></div>
  </aside>

  <!-- Conversations List -->
  <div class="w-80 bg-white border-r">
    <header class="p-4 border-b">
      <h1 class="font-semibold">Conversations</h1>
    </header>
    <ConversationList conversations={mockConversations} />
  </div>

  <!-- Conversation Detail -->
  <main class="flex-1 flex flex-col">
    <ConversationHeader />
    <MessageList messages={mockMessages} />
    <MessageComposer />
  </main>

  <!-- Contact Panel -->
  <aside class="w-80 bg-white border-l">
    <ContactPanel contact={mockContact} />
  </aside>
</div>
```

2. **Mock Data**
```typescript
// src/lib/mock/data.ts
export const mockConversations = [
  {
    id: 1,
    displayId: 101,
    contact: { name: 'John Doe', email: 'john@example.com' },
    lastMessage: 'Hello, I need help with...',
    status: 'open',
    lastActivityAt: new Date(),
  },
  // ... more
];

export const mockMessages = [
  {
    id: 1,
    content: 'Hi, I have a question about my order',
    messageType: 'incoming',
    createdAt: new Date('2024-01-15T10:00:00'),
  },
  {
    id: 2,
    content: 'Of course! I\'d be happy to help. What\'s your order number?',
    messageType: 'outgoing',
    createdAt: new Date('2024-01-15T10:01:00'),
  },
];
```

3. **Message Bubble Component**
```svelte
<!-- src/lib/components/MessageBubble.svelte -->
<script>
  let { message } = $props();

  const isOutgoing = $derived(message.messageType === 'outgoing');
</script>

<div class="flex {isOutgoing ? 'justify-end' : 'justify-start'} mb-4">
  <div class="max-w-[70%] {isOutgoing ? 'bg-blue-500 text-white' : 'bg-gray-200'} rounded-lg px-4 py-2">
    <p>{message.content}</p>
    <time class="text-xs {isOutgoing ? 'text-blue-100' : 'text-gray-500'}">
      {formatTime(message.createdAt)}
    </time>
  </div>
</div>
```

### Chatwoot Reference
- `app/javascript/dashboard/components/ChatList/` - Conversation list
- `app/javascript/dashboard/components-next/message/` - Message bubbles

### Done Criteria
- [ ] Three-column layout renders
- [ ] Hardcoded conversations show in list
- [ ] Messages display with proper styling
- [ ] Message input area visible

---

## Stage 2: Project Structure

### Objective
Establish proper SvelteKit project structure, routing, and component organization.

### User Stories

**US-2.1**: As a developer, I want proper folder structure so the codebase is organized.
- Acceptance: Clear separation of routes, components, lib
- Acceptance: TypeScript configured

**US-2.2**: As a developer, I want routing setup so navigation works.
- Acceptance: Login page route
- Acceptance: Dashboard route with layout

**US-2.3**: As a developer, I want Tailwind configured so styling is consistent.
- Acceptance: Custom colors defined
- Acceptance: Utility classes work

### Deliverables

1. **Project Structure**
```
chat-platform/
├── src/
│   ├── routes/
│   │   ├── +layout.svelte           # Root layout
│   │   ├── +page.svelte             # Landing/redirect
│   │   ├── login/
│   │   │   └── +page.svelte         # Login page
│   │   └── app/
│   │       ├── +layout.svelte       # Dashboard layout
│   │       ├── +layout.server.ts    # Auth guard
│   │       ├── +page.svelte         # Dashboard home
│   │       └── conversations/
│   │           ├── +page.svelte     # Conversation list
│   │           └── [id]/
│   │               └── +page.svelte # Conversation detail
│   ├── lib/
│   │   ├── components/
│   │   │   ├── ui/                  # Base UI components
│   │   │   ├── conversations/       # Conversation components
│   │   │   ├── messages/            # Message components
│   │   │   └── contacts/            # Contact components
│   │   ├── stores/                  # Svelte stores
│   │   ├── server/                  # Server-only code
│   │   ├── api/                     # API client
│   │   ├── types/                   # TypeScript types
│   │   └── utils/                   # Utility functions
│   └── app.html                     # HTML template
├── static/                          # Static assets
├── prisma/
│   └── schema.prisma               # Database schema
├── tailwind.config.js
├── svelte.config.js
├── tsconfig.json
└── package.json
```

2. **Root Layout**
```svelte
<!-- src/routes/+layout.svelte -->
<script>
  import '../app.css';
  let { children } = $props();
</script>

<svelte:head>
  <title>Chat Platform</title>
</svelte:head>

{@render children()}
```

3. **App Layout (Dashboard)**
```svelte
<!-- src/routes/app/+layout.svelte -->
<script>
  import Sidebar from '$lib/components/Sidebar.svelte';
  let { children, data } = $props();
</script>

<div class="flex h-screen bg-gray-100">
  <Sidebar user={data.user} />
  <main class="flex-1 overflow-hidden">
    {@render children()}
  </main>
</div>
```

4. **Tailwind Config**
```javascript
// tailwind.config.js
export default {
  content: ['./src/**/*.{html,js,svelte,ts}'],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#eff6ff',
          100: '#dbeafe',
          500: '#3b82f6',
          600: '#2563eb',
          700: '#1d4ed8',
        },
        gray: {
          850: '#1f2937',
          950: '#0f172a',
        },
      },
    },
  },
  plugins: [],
};
```

### Done Criteria
- [ ] All folders created
- [ ] Routes navigate correctly
- [ ] TypeScript working
- [ ] Tailwind classes apply

---

## Stage 3: Authentication

### Objective
Implement user authentication with login/logout and session management.

### User Stories

**US-3.1**: As an agent, I want to log in with email/password so I can access the dashboard.
- Acceptance: Login form with validation
- Acceptance: Error messages for invalid credentials
- Acceptance: Redirect to dashboard on success

**US-3.2**: As an agent, I want to stay logged in so I don't have to log in every time.
- Acceptance: Session persists across browser refresh
- Acceptance: Session cookie is secure

**US-3.3**: As an agent, I want to log out so I can secure my session.
- Acceptance: Logout button visible
- Acceptance: Session destroyed on logout
- Acceptance: Redirect to login page

**US-3.4**: As a system, I want protected routes so unauthorized users can't access the dashboard.
- Acceptance: Unauthenticated users redirect to login
- Acceptance: Auth check on every protected route

### Deliverables

1. **Session Schema (Prisma)**
```prisma
model Session {
  id        String   @id
  userId    Int      @map("user_id")
  expiresAt DateTime @map("expires_at")
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@map("sessions")
}

model User {
  // ... existing fields
  sessions Session[]
}
```

2. **Auth Library Setup**
```typescript
// src/lib/server/auth.ts
import { Lucia } from 'lucia';
import { PrismaAdapter } from '@lucia-auth/adapter-prisma';
import { db } from './db';

const adapter = new PrismaAdapter(db.session, db.user);

export const lucia = new Lucia(adapter, {
  sessionCookie: {
    attributes: {
      secure: process.env.NODE_ENV === 'production',
    },
  },
  getUserAttributes: (attributes) => ({
    email: attributes.email,
    name: attributes.name,
  }),
});

export type Auth = typeof lucia;
```

3. **Login Page**
```svelte
<!-- src/routes/login/+page.svelte -->
<script>
  import { enhance } from '$app/forms';

  let { form } = $props();
</script>

<div class="min-h-screen flex items-center justify-center bg-gray-100">
  <div class="bg-white p-8 rounded-lg shadow-md w-96">
    <h1 class="text-2xl font-bold mb-6">Sign In</h1>

    {#if form?.error}
      <div class="bg-red-100 text-red-700 p-3 rounded mb-4">
        {form.error}
      </div>
    {/if}

    <form method="POST" use:enhance>
      <div class="mb-4">
        <label for="email" class="block text-sm font-medium mb-1">Email</label>
        <input
          type="email"
          name="email"
          id="email"
          required
          class="w-full px-3 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500"
        />
      </div>

      <div class="mb-6">
        <label for="password" class="block text-sm font-medium mb-1">Password</label>
        <input
          type="password"
          name="password"
          id="password"
          required
          class="w-full px-3 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500"
        />
      </div>

      <button
        type="submit"
        class="w-full bg-blue-600 text-white py-2 rounded-lg hover:bg-blue-700"
      >
        Sign In
      </button>
    </form>
  </div>
</div>
```

4. **Login Action**
```typescript
// src/routes/login/+page.server.ts
import type { Actions } from './$types';
import { fail, redirect } from '@sveltejs/kit';
import { lucia } from '$lib/server/auth';
import { db } from '$lib/server/db';
import { verify } from '@node-rs/argon2';

export const actions: Actions = {
  default: async ({ request, cookies }) => {
    const formData = await request.formData();
    const email = formData.get('email') as string;
    const password = formData.get('password') as string;

    const user = await db.user.findUnique({ where: { email } });

    if (!user) {
      return fail(400, { error: 'Invalid email or password' });
    }

    const validPassword = await verify(user.passwordHash, password);
    if (!validPassword) {
      return fail(400, { error: 'Invalid email or password' });
    }

    const session = await lucia.createSession(user.id, {});
    const sessionCookie = lucia.createSessionCookie(session.id);

    cookies.set(sessionCookie.name, sessionCookie.value, {
      path: '.',
      ...sessionCookie.attributes,
    });

    redirect(302, '/app');
  },
};
```

5. **Auth Guard**
```typescript
// src/routes/app/+layout.server.ts
import type { LayoutServerLoad } from './$types';
import { redirect } from '@sveltejs/kit';

export const load: LayoutServerLoad = async ({ locals }) => {
  if (!locals.user) {
    redirect(302, '/login');
  }

  return {
    user: locals.user,
  };
};
```

6. **Hooks**
```typescript
// src/hooks.server.ts
import type { Handle } from '@sveltejs/kit';
import { lucia } from '$lib/server/auth';

export const handle: Handle = async ({ event, resolve }) => {
  const sessionId = event.cookies.get(lucia.sessionCookieName);

  if (!sessionId) {
    event.locals.user = null;
    event.locals.session = null;
    return resolve(event);
  }

  const { session, user } = await lucia.validateSession(sessionId);

  if (session?.fresh) {
    const sessionCookie = lucia.createSessionCookie(session.id);
    event.cookies.set(sessionCookie.name, sessionCookie.value, {
      path: '.',
      ...sessionCookie.attributes,
    });
  }

  if (!session) {
    const sessionCookie = lucia.createBlankSessionCookie();
    event.cookies.set(sessionCookie.name, sessionCookie.value, {
      path: '.',
      ...sessionCookie.attributes,
    });
  }

  event.locals.user = user;
  event.locals.session = session;

  return resolve(event);
};
```

### Chatwoot Reference
- `app/controllers/devise/` - Authentication controllers
- `app/javascript/dashboard/store/modules/auth.js` - Auth store

### Done Criteria
- [ ] Login page renders
- [ ] Valid credentials create session
- [ ] Invalid credentials show error
- [ ] Logout destroys session
- [ ] Protected routes redirect unauthenticated users

---

## Stage 4: Database & API

### Objective
Set up PostgreSQL database, Prisma ORM, and basic REST API endpoints.

### User Stories

**US-4.1**: As a developer, I want the database schema created so data can be stored.
- Acceptance: All core tables created
- Acceptance: Relationships defined
- Acceptance: Migrations work

**US-4.2**: As a developer, I want seed data so I can test the application.
- Acceptance: Test account created
- Acceptance: Test users created
- Acceptance: Sample conversations exist

**US-4.3**: As a developer, I want basic API routes so the frontend can fetch data.
- Acceptance: GET /api/v1/accounts/:id/conversations works
- Acceptance: Proper error handling
- Acceptance: JSON responses

### Deliverables

1. **Prisma Schema** (as defined in [Core Models](../02-simplified-architecture/core-models.md))

2. **Database Seed**
```typescript
// prisma/seed.ts
import { PrismaClient } from '@prisma/client';
import { hash } from '@node-rs/argon2';

const prisma = new PrismaClient();

async function main() {
  // Create account
  const account = await prisma.account.create({
    data: {
      name: 'Demo Company',
      settings: {},
    },
  });

  // Create admin user
  const adminUser = await prisma.user.create({
    data: {
      email: 'admin@demo.com',
      name: 'Admin User',
      passwordHash: await hash('password123'),
      confirmedAt: new Date(),
    },
  });

  // Link user to account
  await prisma.accountUser.create({
    data: {
      accountId: account.id,
      userId: adminUser.id,
      role: 'ADMINISTRATOR',
    },
  });

  // Create inbox
  const inbox = await prisma.inbox.create({
    data: {
      accountId: account.id,
      name: 'API Inbox',
      channelType: 'api',
      apiToken: 'test_api_token_123',
    },
  });

  // Create sample contact
  const contact = await prisma.contact.create({
    data: {
      accountId: account.id,
      name: 'John Doe',
      email: 'john@example.com',
      phoneNumber: '+1234567890',
    },
  });

  // Create contact inbox
  const contactInbox = await prisma.contactInbox.create({
    data: {
      contactId: contact.id,
      inboxId: inbox.id,
      sourceId: '+1234567890',
    },
  });

  // Create conversation
  const conversation = await prisma.conversation.create({
    data: {
      accountId: account.id,
      inboxId: inbox.id,
      contactId: contact.id,
      contactInboxId: contactInbox.id,
      displayId: 1,
      status: 'OPEN',
    },
  });

  // Create messages
  await prisma.message.createMany({
    data: [
      {
        accountId: account.id,
        inboxId: inbox.id,
        conversationId: conversation.id,
        messageType: 'INCOMING',
        content: 'Hello, I need help with my order',
        senderType: 'CONTACT',
      },
      {
        accountId: account.id,
        inboxId: inbox.id,
        conversationId: conversation.id,
        messageType: 'OUTGOING',
        content: 'Hi! I\'d be happy to help. What\'s your order number?',
        senderId: adminUser.id,
        senderType: 'USER',
      },
    ],
  });

  console.log('Seed complete!');
}

main()
  .catch(console.error)
  .finally(() => prisma.$disconnect());
```

3. **API Routes**
```typescript
// src/routes/api/v1/accounts/[accountId]/conversations/+server.ts
import { json, error } from '@sveltejs/kit';
import type { RequestHandler } from './$types';
import { db } from '$lib/server/db';

export const GET: RequestHandler = async ({ params, locals, url }) => {
  if (!locals.user) {
    throw error(401, 'Unauthorized');
  }

  const accountId = parseInt(params.accountId);

  // Verify access
  const accountUser = await db.accountUser.findFirst({
    where: { accountId, userId: locals.user.id },
  });

  if (!accountUser) {
    throw error(403, 'Access denied');
  }

  const status = url.searchParams.get('status') || undefined;
  const page = parseInt(url.searchParams.get('page') || '1');
  const perPage = parseInt(url.searchParams.get('per_page') || '25');

  const where = {
    accountId,
    ...(status && { status: status.toUpperCase() as any }),
  };

  const [conversations, total] = await Promise.all([
    db.conversation.findMany({
      where,
      include: {
        contact: true,
        assignee: true,
        inbox: true,
      },
      orderBy: { lastActivityAt: 'desc' },
      skip: (page - 1) * perPage,
      take: perPage,
    }),
    db.conversation.count({ where }),
  ]);

  return json({
    data: conversations,
    meta: {
      total,
      page,
      perPage,
      totalPages: Math.ceil(total / perPage),
    },
  });
};
```

4. **Database Client**
```typescript
// src/lib/server/db.ts
import { PrismaClient } from '@prisma/client';

const globalForPrisma = globalThis as { prisma?: PrismaClient };

export const db = globalForPrisma.prisma ?? new PrismaClient();

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = db;
}
```

5. **API Client (Frontend)**
```typescript
// src/lib/api/conversations.ts
export const conversationsApi = {
  async list(accountId: number, params?: Record<string, string>) {
    const searchParams = new URLSearchParams(params);
    const response = await fetch(
      `/api/v1/accounts/${accountId}/conversations?${searchParams}`
    );
    if (!response.ok) throw new Error('Failed to fetch');
    return response.json();
  },

  async get(accountId: number, id: number) {
    const response = await fetch(
      `/api/v1/accounts/${accountId}/conversations/${id}`
    );
    if (!response.ok) throw new Error('Failed to fetch');
    return response.json();
  },
};
```

### Chatwoot Reference
- `db/schema.rb` - Database schema
- `db/seeds.rb` - Seed data
- `app/controllers/api/v1/accounts/` - API controllers

### Done Criteria
- [ ] All tables created via migration
- [ ] Seed data populates database
- [ ] API returns conversations list
- [ ] Error handling works
- [ ] Frontend can fetch from API

---

## Phase 1 Completion Checklist

- [ ] **Stage 1**: Basic chat UI renders with mock data
- [ ] **Stage 2**: Project structure organized, routing works
- [ ] **Stage 3**: Authentication complete with session management
- [ ] **Stage 4**: Database connected, API endpoints working

**Result**: Functional foundation ready for Phase 2 (Core Chat)

---

**Next**: [Phase 2: Core Chat](./phase-2-core-chat.md)
