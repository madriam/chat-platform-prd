# Phase 6: Production (Stages 25-28)

## Overview

Production-ready features: full multi-tenancy, role-based access, CSAT, and security hardening.

---

## Stage 25: Multi-Tenancy

### Objective
Full account isolation for multi-tenant SaaS deployment.

### User Stories

**US-25.1**: As a user, I want to switch between accounts I belong to.
- Acceptance: Account switcher in UI
- Acceptance: All data scoped to account
- Acceptance: Cannot access other accounts

**US-25.2**: As a super admin, I want to manage accounts.
- Acceptance: Create new accounts
- Acceptance: View all accounts
- Acceptance: Disable/enable accounts

### Deliverables

1. **Account Switcher**
```svelte
<!-- src/lib/components/AccountSwitcher.svelte -->
<script>
  import { page } from '$app/stores';
  import { goto } from '$app/navigation';

  let { accounts, currentAccountId } = $props();

  let isOpen = $state(false);

  const currentAccount = $derived(
    accounts.find(a => a.accountId === currentAccountId)
  );

  async function switchAccount(accountId: number) {
    await goto(`/app?account=${accountId}`);
    isOpen = false;
  }
</script>

<div class="relative">
  <button
    onclick={() => isOpen = !isOpen}
    class="flex items-center gap-2 p-2 hover:bg-gray-800 rounded-lg w-full"
  >
    <div class="w-8 h-8 rounded bg-blue-500 flex items-center justify-center text-white text-sm font-semibold">
      {currentAccount?.account.name.charAt(0) || '?'}
    </div>
    <span class="text-white text-sm truncate flex-1 text-left">
      {currentAccount?.account.name || 'Select Account'}
    </span>
    <svg class="w-4 h-4 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
    </svg>
  </button>

  {#if isOpen}
    <div class="absolute top-full left-0 mt-1 w-full bg-gray-800 rounded-lg shadow-lg z-50">
      {#each accounts as acc}
        <button
          onclick={() => switchAccount(acc.accountId)}
          class="w-full flex items-center gap-2 px-3 py-2 hover:bg-gray-700 text-left
                 {acc.accountId === currentAccountId ? 'bg-gray-700' : ''}"
        >
          <div class="w-6 h-6 rounded bg-blue-500 flex items-center justify-center text-white text-xs">
            {acc.account.name.charAt(0)}
          </div>
          <span class="text-white text-sm truncate">{acc.account.name}</span>
          {#if acc.role === 'ADMINISTRATOR'}
            <span class="ml-auto text-xs text-blue-400">Admin</span>
          {/if}
        </button>
      {/each}
    </div>
  {/if}
</div>
```

2. **Account Middleware**
```typescript
// src/hooks.server.ts - enhanced with account context
export const handle: Handle = async ({ event, resolve }) => {
  // ... existing auth logic ...

  if (event.locals.user) {
    // Get account from URL or default to first
    const accountIdParam = event.url.searchParams.get('account');

    const accountUsers = await db.accountUser.findMany({
      where: { userId: event.locals.user.id },
      include: { account: true },
    });

    let currentAccountUser = accountUsers.find(
      au => au.accountId === parseInt(accountIdParam || '0')
    ) || accountUsers[0];

    if (currentAccountUser) {
      event.locals.accountId = currentAccountUser.accountId;
      event.locals.accountUser = currentAccountUser;
      event.locals.accounts = accountUsers;
    }
  }

  return resolve(event);
};
```

3. **Database Row-Level Security Helper**
```typescript
// src/lib/server/auth.ts
export function scopedDb(accountId: number) {
  return {
    conversation: {
      findMany: (args: any) => db.conversation.findMany({
        ...args,
        where: { ...args?.where, accountId },
      }),
      // ... other methods with accountId filter
    },
    contact: {
      findMany: (args: any) => db.contact.findMany({
        ...args,
        where: { ...args?.where, accountId },
      }),
    },
    // ... other models
  };
}
```

### Chatwoot Reference
- `app/controllers/concerns/access_key_authentication.rb`
- Account-scoped queries throughout codebase

### Done Criteria
- [ ] Account switcher works
- [ ] All queries scoped to account
- [ ] Cannot access other account data
- [ ] Account management for super admin

---

## Stage 26: Roles & Permissions

### Objective
Implement Admin vs Agent permissions.

### User Stories

**US-26.1**: As an admin, I want full access to all features.
- Acceptance: Can manage agents
- Acceptance: Can manage teams
- Acceptance: Can manage inboxes
- Acceptance: Can access settings

**US-26.2**: As an agent, I want restricted access.
- Acceptance: Cannot access admin settings
- Acceptance: Can only see assigned inboxes
- Acceptance: Can handle conversations

**US-26.3**: As an admin, I want to manage agent roles.
- Acceptance: Promote agent to admin
- Acceptance: Demote admin to agent

### Deliverables

1. **Permission Check Helper**
```typescript
// src/lib/server/permissions.ts
export type Permission =
  | 'conversation:read'
  | 'conversation:write'
  | 'contact:read'
  | 'contact:write'
  | 'team:read'
  | 'team:write'
  | 'inbox:read'
  | 'inbox:write'
  | 'agent:read'
  | 'agent:write'
  | 'settings:read'
  | 'settings:write';

const rolePermissions: Record<string, Permission[]> = {
  ADMINISTRATOR: [
    'conversation:read', 'conversation:write',
    'contact:read', 'contact:write',
    'team:read', 'team:write',
    'inbox:read', 'inbox:write',
    'agent:read', 'agent:write',
    'settings:read', 'settings:write',
  ],
  AGENT: [
    'conversation:read', 'conversation:write',
    'contact:read', 'contact:write',
    'team:read',
    'inbox:read',
    'agent:read',
  ],
};

export function hasPermission(
  accountUser: { role: string },
  permission: Permission
): boolean {
  return rolePermissions[accountUser.role]?.includes(permission) ?? false;
}

export function requirePermission(
  accountUser: { role: string } | null,
  permission: Permission
) {
  if (!accountUser || !hasPermission(accountUser, permission)) {
    throw error(403, 'Permission denied');
  }
}
```

2. **Protected Settings Routes**
```typescript
// src/routes/app/settings/+layout.server.ts
import type { LayoutServerLoad } from './$types';
import { error } from '@sveltejs/kit';
import { hasPermission } from '$lib/server/permissions';

export const load: LayoutServerLoad = async ({ locals }) => {
  if (!hasPermission(locals.accountUser, 'settings:read')) {
    throw error(403, 'Access denied');
  }

  return {};
};
```

3. **UI Permission Checks**
```svelte
<!-- src/lib/components/Sidebar.svelte -->
<script>
  import { hasPermission } from '$lib/utils/permissions';

  let { accountUser } = $props();
</script>

<nav>
  <a href="/app/conversations">Conversations</a>
  <a href="/app/contacts">Contacts</a>

  {#if hasPermission(accountUser, 'settings:read')}
    <a href="/app/settings">Settings</a>
  {/if}
</nav>
```

### Chatwoot Reference
- `app/policies/` (Pundit policies)
- `app/models/account_user.rb#role`

### Done Criteria
- [ ] Admin has full access
- [ ] Agent has restricted access
- [ ] Settings hidden from agents
- [ ] Role management works

---

## Stage 27: CSAT

### Objective
Collect customer satisfaction after conversation resolution.

### User Stories

**US-27.1**: As a contact, I want to rate my support experience.
- Acceptance: Survey sent after resolution
- Acceptance: 1-5 rating scale
- Acceptance: Optional feedback text

**US-27.2**: As an admin, I want to view CSAT metrics.
- Acceptance: Average rating visible
- Acceptance: Recent responses list
- Acceptance: Filter by agent/team

### Deliverables

1. **CSAT Survey Page (Public)**
```svelte
<!-- src/routes/survey/[uuid]/+page.svelte -->
<script>
  import { enhance } from '$app/forms';

  let { data } = $props();

  let rating = $state<number | null>(null);
  let feedback = $state('');
  let submitted = $state(false);
</script>

{#if submitted}
  <div class="min-h-screen flex items-center justify-center bg-gray-100">
    <div class="bg-white p-8 rounded-lg shadow-md text-center max-w-md">
      <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
        <svg class="w-8 h-8 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
        </svg>
      </div>
      <h1 class="text-xl font-semibold mb-2">Thank you!</h1>
      <p class="text-gray-600">Your feedback helps us improve.</p>
    </div>
  </div>
{:else}
  <div class="min-h-screen flex items-center justify-center bg-gray-100 p-4">
    <div class="bg-white p-8 rounded-lg shadow-md max-w-md w-full">
      <h1 class="text-xl font-semibold mb-2">How was your experience?</h1>
      <p class="text-gray-600 mb-6">
        Please rate your recent conversation with {data.agentName || 'our team'}
      </p>

      <form
        method="POST"
        use:enhance={() => {
          return async ({ update }) => {
            await update();
            submitted = true;
          };
        }}
      >
        <!-- Rating Stars -->
        <div class="flex justify-center gap-4 mb-6">
          {#each [1, 2, 3, 4, 5] as star}
            <button
              type="button"
              onclick={() => rating = star}
              class="w-12 h-12 rounded-full text-2xl transition-all
                     {rating && rating >= star
                       ? 'bg-yellow-400 text-white'
                       : 'bg-gray-100 hover:bg-gray-200'}"
            >
              {rating && rating >= star ? '★' : '☆'}
            </button>
          {/each}
        </div>

        <input type="hidden" name="rating" value={rating || ''} />

        <div class="mb-6">
          <label class="block text-sm font-medium mb-2">
            Additional feedback (optional)
          </label>
          <textarea
            name="feedback"
            bind:value={feedback}
            placeholder="Tell us more about your experience..."
            rows="3"
            class="w-full px-4 py-2 border rounded-lg"
          ></textarea>
        </div>

        <button
          type="submit"
          disabled={!rating}
          class="w-full py-3 bg-blue-600 text-white rounded-lg font-medium disabled:opacity-50"
        >
          Submit Feedback
        </button>
      </form>
    </div>
  </div>
{/if}
```

2. **CSAT Trigger on Resolution**
```typescript
// In conversation status change handler
if (newStatus === 'RESOLVED' && inbox.csatSurveyEnabled) {
  // Send CSAT survey via webhook to external channel
  const surveyUrl = `${BASE_URL}/survey/${conversation.uuid}`;

  await sendWebhook(inbox.webhookUrl, {
    event: 'conversation.csat_survey',
    data: {
      conversation_id: conversation.uuid,
      contact: conversation.contact,
      survey_url: surveyUrl,
    },
  });
}
```

3. **CSAT Dashboard**
```svelte
<!-- src/routes/app/reports/csat/+page.svelte -->
<script>
  let { data } = $props();

  const averageRating = $derived(
    data.responses.length
      ? (data.responses.reduce((sum, r) => sum + r.rating, 0) / data.responses.length).toFixed(1)
      : 'N/A'
  );
</script>

<div class="p-6">
  <h1 class="text-2xl font-semibold mb-6">Customer Satisfaction</h1>

  <div class="grid grid-cols-3 gap-6 mb-8">
    <div class="bg-white p-6 rounded-lg border">
      <p class="text-sm text-gray-500">Average Rating</p>
      <p class="text-4xl font-bold">{averageRating}</p>
      <p class="text-sm text-gray-400">out of 5</p>
    </div>

    <div class="bg-white p-6 rounded-lg border">
      <p class="text-sm text-gray-500">Total Responses</p>
      <p class="text-4xl font-bold">{data.responses.length}</p>
    </div>

    <div class="bg-white p-6 rounded-lg border">
      <p class="text-sm text-gray-500">Response Rate</p>
      <p class="text-4xl font-bold">{data.responseRate}%</p>
    </div>
  </div>

  <!-- Rating distribution, recent responses, etc. -->
</div>
```

### Chatwoot Reference
- `app/javascript/dashboard/routes/dashboard/contacts/routes.js` (CSAT routes)
- `app/models/csat_survey_response.rb`

### Done Criteria
- [ ] CSAT survey page works
- [ ] Survey sent on resolution
- [ ] Responses stored
- [ ] Dashboard shows metrics

---

## Stage 28: Production Readiness

### Objective
Security hardening, monitoring, and deployment preparation.

### User Stories

**US-28.1**: As a DevOps engineer, I want proper security measures.
- Acceptance: Rate limiting on APIs
- Acceptance: Input validation/sanitization
- Acceptance: CORS configuration
- Acceptance: Secure headers

**US-28.2**: As a DevOps engineer, I want monitoring.
- Acceptance: Health check endpoint
- Acceptance: Error tracking integration
- Acceptance: Performance metrics

**US-28.3**: As a DevOps engineer, I want proper deployment.
- Acceptance: Docker image builds
- Acceptance: Environment configuration
- Acceptance: Database migrations

### Deliverables

1. **Rate Limiting**
```typescript
// src/lib/server/rateLimit.ts
const requestCounts = new Map<string, { count: number; resetAt: number }>();

export function rateLimit(
  identifier: string,
  limit: number = 100,
  windowMs: number = 60000
): boolean {
  const now = Date.now();
  const record = requestCounts.get(identifier);

  if (!record || record.resetAt < now) {
    requestCounts.set(identifier, { count: 1, resetAt: now + windowMs });
    return true;
  }

  if (record.count >= limit) {
    return false;
  }

  record.count++;
  return true;
}

// Usage in hooks.server.ts
if (!rateLimit(event.getClientAddress())) {
  return new Response('Too many requests', { status: 429 });
}
```

2. **Security Headers**
```typescript
// src/hooks.server.ts
export const handle: Handle = async ({ event, resolve }) => {
  const response = await resolve(event);

  // Security headers
  response.headers.set('X-Frame-Options', 'DENY');
  response.headers.set('X-Content-Type-Options', 'nosniff');
  response.headers.set('X-XSS-Protection', '1; mode=block');
  response.headers.set('Referrer-Policy', 'strict-origin-when-cross-origin');
  response.headers.set(
    'Content-Security-Policy',
    "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'"
  );

  return response;
};
```

3. **Health Check**
```typescript
// src/routes/health/+server.ts
import { json } from '@sveltejs/kit';
import { db } from '$lib/server/db';

export const GET = async () => {
  try {
    // Check database connection
    await db.$queryRaw`SELECT 1`;

    return json({
      status: 'healthy',
      timestamp: new Date().toISOString(),
      services: {
        database: 'connected',
      },
    });
  } catch (error) {
    return json(
      {
        status: 'unhealthy',
        error: error.message,
      },
      { status: 503 }
    );
  }
};
```

4. **Docker Compose (Production)**
```yaml
# docker-compose.prod.yml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://postgres:${DB_PASSWORD}@db:5432/chatplatform
      - S3_ENDPOINT=${S3_ENDPOINT}
      - S3_BUCKET=${S3_BUCKET}
      - S3_ACCESS_KEY=${S3_ACCESS_KEY}
      - S3_SECRET_KEY=${S3_SECRET_KEY}
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  db:
    image: postgres:16-alpine
    environment:
      - POSTGRES_DB=chatplatform
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

5. **Error Tracking (Sentry)**
```typescript
// src/hooks.server.ts
import * as Sentry from '@sentry/sveltekit';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  tracesSampleRate: 0.1,
});

export const handleError = Sentry.handleErrorWithSentry();
```

6. **Environment Configuration**
```bash
# .env.example

# App
NODE_ENV=production
PUBLIC_APP_URL=https://app.example.com

# Database
DATABASE_URL=postgresql://user:password@host:5432/chatplatform

# Storage
S3_ENDPOINT=https://s3.example.com
S3_BUCKET=chatplatform-files
S3_ACCESS_KEY=
S3_SECRET_KEY=

# Auth
AUTH_SECRET=your-random-secret-32-chars-min

# Monitoring
SENTRY_DSN=https://xxx@sentry.io/xxx
```

### Security Checklist

- [ ] **Input Validation**: All user inputs validated
- [ ] **SQL Injection**: Using Prisma parameterized queries
- [ ] **XSS Prevention**: Output encoding, CSP headers
- [ ] **CSRF Protection**: SvelteKit form actions use tokens
- [ ] **Authentication**: Secure session management
- [ ] **Authorization**: Role-based access control
- [ ] **Rate Limiting**: API rate limits in place
- [ ] **Secrets Management**: No secrets in code
- [ ] **HTTPS**: Enforce TLS in production
- [ ] **Headers**: Security headers configured

### Chatwoot Reference
- `config/initializers/` (various security configs)
- `app/controllers/concerns/request_exception_handler.rb`

### Done Criteria
- [ ] Rate limiting works
- [ ] Security headers set
- [ ] Health check endpoint
- [ ] Error tracking integrated
- [ ] Docker builds successfully
- [ ] Migrations run on deploy

---

## Phase 6 Completion Checklist

- [ ] **Stage 25**: Full multi-tenancy with account switching
- [ ] **Stage 26**: Role-based access control
- [ ] **Stage 27**: CSAT surveys and metrics
- [ ] **Stage 28**: Production security and deployment

**Result**: Production-ready multi-tenant chat platform!

---

## Final Platform Summary

### Features Implemented

| Phase | Features |
|-------|----------|
| Foundation | SvelteKit, Auth, Database |
| Core Chat | Conversations, Messages, Real-time |
| Agent Experience | Assignment, Canned, Notes, Labels, Notifications |
| Contact Management | Notes, Search, Custom Attributes, History |
| Team Features | Teams, Inboxes, Priority, Custom Views |
| Production | Multi-tenancy, Roles, CSAT, Security |

### Tech Stack

- **Frontend**: Svelte 5 + SvelteKit
- **Styling**: Tailwind CSS
- **Database**: PostgreSQL + Prisma
- **Real-time**: WebSocket
- **Auth**: Lucia
- **Deployment**: Docker + Kubernetes

### What's NOT Included (Intentionally)

- Chat widget (external API approach)
- Channel integrations (handled by gateways)
- Help center (separate system)
- Marketing campaigns (separate tool)
- Complex automation rules (Phase 2)
- Built-in AI (external agents via API)

---

## Congratulations!

You now have a comprehensive PRD for building a simplified, human-operator-focused chat platform. The 28 stages provide a clear path from basic functionality to production deployment.

**Repository**: `madriam/chat-platform` (implementation)
**Documentation**: `madriam/chat-platform-prd` (this repo)
