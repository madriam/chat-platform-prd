# Tech Stack - Simplified Architecture

## Overview

Modern, unified full-stack with **Svelte 5 + SvelteKit** for both frontend and backend.

## Stack Summary

| Layer | Technology | Alternative |
|-------|------------|-------------|
| **Frontend** | Svelte 5 | - |
| **Meta-framework** | SvelteKit | - |
| **Styling** | Tailwind CSS | - |
| **UI Components** | shadcn-svelte | Skeleton UI |
| **Backend** | SvelteKit API Routes | Separate Node/Bun |
| **Database** | PostgreSQL | - |
| **ORM** | Prisma | Drizzle ORM |
| **Real-time** | Native WebSocket | Socket.io |
| **Authentication** | Lucia | Custom JWT |
| **File Storage** | S3-compatible | Local storage |
| **Deployment** | Docker + K8s | Vercel/Cloudflare |

## Frontend Stack

### Svelte 5

The latest version with runes for reactivity.

```svelte
<!-- Example: Reactive state with runes -->
<script>
  let count = $state(0);
  let doubled = $derived(count * 2);

  function increment() {
    count++;
  }

  $effect(() => {
    console.log(`Count is now ${count}`);
  });
</script>

<button onclick={increment}>
  Count: {count} (doubled: {doubled})
</button>
```

**Why Svelte 5:**
- Simpler than Vue/React (no virtual DOM)
- Fine-grained reactivity with runes
- Smaller bundle sizes
- Great developer experience
- First-class TypeScript support

### SvelteKit

Full-stack framework with:
- File-based routing
- Server-side rendering (SSR)
- API routes
- Form actions
- Load functions

```
src/
├── routes/
│   ├── +layout.svelte          # Root layout
│   ├── +page.svelte            # Home page
│   ├── login/
│   │   └── +page.svelte        # Login page
│   ├── app/
│   │   ├── +layout.svelte      # App layout (with sidebar)
│   │   ├── +layout.server.ts   # Auth check
│   │   ├── conversations/
│   │   │   ├── +page.svelte    # Conversations list
│   │   │   └── [id]/
│   │   │       └── +page.svelte # Conversation detail
│   │   └── contacts/
│   │       └── +page.svelte    # Contacts list
│   └── api/
│       └── v1/
│           └── accounts/
│               └── [accountId]/
│                   ├── conversations/
│                   │   └── +server.ts
│                   └── contacts/
│                       └── +server.ts
├── lib/
│   ├── components/             # Shared components
│   ├── stores/                 # Global stores
│   ├── server/                 # Server-only code
│   │   ├── db.ts              # Prisma client
│   │   └── auth.ts            # Auth helpers
│   └── utils/                  # Shared utilities
└── app.html                    # HTML template
```

### Tailwind CSS

Utility-first CSS framework.

```svelte
<!-- Example: Tailwind styling -->
<div class="flex h-screen bg-gray-100">
  <aside class="w-64 bg-white border-r border-gray-200">
    <!-- Sidebar -->
  </aside>
  <main class="flex-1 overflow-auto">
    <!-- Content -->
  </main>
</div>
```

**Configuration:**
```javascript
// tailwind.config.js
export default {
  content: ['./src/**/*.{html,js,svelte,ts}'],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#f0f9ff',
          500: '#0ea5e9',
          600: '#0284c7',
        },
      },
    },
  },
  plugins: [],
};
```

### shadcn-svelte

Port of shadcn/ui for Svelte. Copy-paste components.

```svelte
<script>
  import { Button } from '$lib/components/ui/button';
  import { Input } from '$lib/components/ui/input';
  import { Dialog, DialogContent, DialogHeader } from '$lib/components/ui/dialog';
</script>

<Dialog>
  <DialogContent>
    <DialogHeader>Assign Conversation</DialogHeader>
    <Input placeholder="Search agents..." />
    <Button>Assign</Button>
  </DialogContent>
</Dialog>
```

## Backend Stack

### SvelteKit API Routes

Server-side API endpoints.

```typescript
// src/routes/api/v1/accounts/[accountId]/conversations/+server.ts
import { json, error } from '@sveltejs/kit';
import type { RequestHandler } from './$types';
import { db } from '$lib/server/db';
import { requireAuth } from '$lib/server/auth';

export const GET: RequestHandler = async ({ params, locals, url }) => {
  const user = requireAuth(locals);
  const accountId = parseInt(params.accountId);

  // Verify user has access to account
  const accountUser = await db.accountUser.findFirst({
    where: { accountId, userId: user.id }
  });

  if (!accountUser) {
    throw error(403, 'Access denied');
  }

  const status = url.searchParams.get('status') || 'open';
  const page = parseInt(url.searchParams.get('page') || '1');
  const perPage = parseInt(url.searchParams.get('per_page') || '25');

  const conversations = await db.conversation.findMany({
    where: {
      accountId,
      status: status as any,
    },
    include: {
      contact: true,
      assignee: true,
      inbox: true,
    },
    orderBy: { lastActivityAt: 'desc' },
    skip: (page - 1) * perPage,
    take: perPage,
  });

  const total = await db.conversation.count({
    where: { accountId, status: status as any }
  });

  return json({
    data: conversations,
    meta: { total, page, perPage, totalPages: Math.ceil(total / perPage) }
  });
};

export const POST: RequestHandler = async ({ params, locals, request }) => {
  const user = requireAuth(locals);
  const accountId = parseInt(params.accountId);
  const data = await request.json();

  const conversation = await db.conversation.create({
    data: {
      accountId,
      inboxId: data.inbox_id,
      contactId: data.contact_id,
      status: 'OPEN',
      displayId: await getNextDisplayId(accountId),
    },
    include: {
      contact: true,
      inbox: true,
    }
  });

  // Broadcast via WebSocket
  broadcast(accountId, 'conversation.created', { conversation });

  return json({ data: conversation }, { status: 201 });
};
```

### Prisma ORM

Type-safe database access.

```typescript
// src/lib/server/db.ts
import { PrismaClient } from '@prisma/client';

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const db = globalForPrisma.prisma ?? new PrismaClient({
  log: ['query', 'error', 'warn'],
});

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = db;
}
```

**Prisma Commands:**
```bash
# Generate client
npx prisma generate

# Create migration
npx prisma migrate dev --name init

# Apply migrations
npx prisma migrate deploy

# Open Prisma Studio
npx prisma studio
```

### PostgreSQL

Robust relational database with JSONB support.

```sql
-- Enable extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pg_trgm";  -- For text search

-- Example index for search
CREATE INDEX idx_contacts_search ON contacts
USING gin (name gin_trgm_ops, email gin_trgm_ops, phone_number gin_trgm_ops);
```

### Authentication with Lucia

Session-based auth library.

```typescript
// src/lib/server/auth.ts
import { Lucia } from 'lucia';
import { PrismaAdapter } from '@lucia-auth/adapter-prisma';
import { db } from './db';

const adapter = new PrismaAdapter(db.session, db.user);

export const lucia = new Lucia(adapter, {
  sessionCookie: {
    expires: false,
    attributes: {
      secure: process.env.NODE_ENV === 'production',
    },
  },
  getUserAttributes: (attributes) => {
    return {
      email: attributes.email,
      name: attributes.name,
    };
  },
});

// Middleware hook
export async function handleAuth(event) {
  const sessionId = event.cookies.get(lucia.sessionCookieName);

  if (!sessionId) {
    event.locals.user = null;
    event.locals.session = null;
    return;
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
}
```

### WebSocket for Real-time

Native WebSocket implementation.

```typescript
// src/lib/server/websocket.ts
import type { WebSocket } from 'ws';

const connections = new Map<string, Set<WebSocket>>();

export function addConnection(accountId: string, ws: WebSocket) {
  if (!connections.has(accountId)) {
    connections.set(accountId, new Set());
  }
  connections.get(accountId)!.add(ws);

  ws.on('close', () => {
    connections.get(accountId)?.delete(ws);
  });
}

export function broadcast(accountId: number, event: string, data: any) {
  const clients = connections.get(String(accountId));
  if (!clients) return;

  const message = JSON.stringify({ event, data, timestamp: new Date().toISOString() });

  for (const client of clients) {
    if (client.readyState === WebSocket.OPEN) {
      client.send(message);
    }
  }
}
```

### File Storage

S3-compatible storage (MinIO, Cloudflare R2, AWS S3).

```typescript
// src/lib/server/storage.ts
import { S3Client, PutObjectCommand, GetObjectCommand } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';

const s3 = new S3Client({
  endpoint: process.env.S3_ENDPOINT,
  region: process.env.S3_REGION || 'auto',
  credentials: {
    accessKeyId: process.env.S3_ACCESS_KEY!,
    secretAccessKey: process.env.S3_SECRET_KEY!,
  },
});

export async function uploadFile(key: string, body: Buffer, contentType: string) {
  await s3.send(new PutObjectCommand({
    Bucket: process.env.S3_BUCKET!,
    Key: key,
    Body: body,
    ContentType: contentType,
  }));

  return `${process.env.S3_PUBLIC_URL}/${key}`;
}

export async function getSignedDownloadUrl(key: string) {
  const command = new GetObjectCommand({
    Bucket: process.env.S3_BUCKET!,
    Key: key,
  });

  return getSignedUrl(s3, command, { expiresIn: 3600 });
}
```

## Development Tools

### TypeScript

Full type safety across the stack.

```typescript
// src/lib/types.ts
export interface Conversation {
  id: number;
  uuid: string;
  accountId: number;
  inboxId: number;
  contactId: number;
  assigneeId: number | null;
  status: 'OPEN' | 'RESOLVED' | 'PENDING' | 'SNOOZED';
  priority: 'LOW' | 'MEDIUM' | 'HIGH' | 'URGENT' | null;
  displayId: number;
  lastActivityAt: Date;
  createdAt: Date;
  updatedAt: Date;
  contact?: Contact;
  assignee?: User;
  inbox?: Inbox;
  messages?: Message[];
}
```

### ESLint + Prettier

Code quality and formatting.

```javascript
// .eslintrc.cjs
module.exports = {
  root: true,
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/recommended',
    'plugin:svelte/recommended',
    'prettier',
  ],
  parser: '@typescript-eslint/parser',
  plugins: ['@typescript-eslint'],
  parserOptions: {
    sourceType: 'module',
    ecmaVersion: 2020,
    extraFileExtensions: ['.svelte'],
  },
  env: {
    browser: true,
    es2017: true,
    node: true,
  },
  overrides: [
    {
      files: ['*.svelte'],
      parser: 'svelte-eslint-parser',
      parserOptions: {
        parser: '@typescript-eslint/parser',
      },
    },
  ],
};
```

### Vitest

Testing framework.

```typescript
// src/lib/utils.test.ts
import { describe, it, expect } from 'vitest';
import { formatDate, truncateText } from './utils';

describe('formatDate', () => {
  it('formats date correctly', () => {
    const date = new Date('2024-01-15T10:30:00Z');
    expect(formatDate(date)).toBe('Jan 15, 2024');
  });
});
```

## Deployment

### Docker

```dockerfile
# Dockerfile
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY . .
RUN npx prisma generate
RUN npm run build

FROM node:20-alpine

WORKDIR /app
COPY --from=builder /app/build build/
COPY --from=builder /app/node_modules node_modules/
COPY package.json .
COPY prisma prisma/

EXPOSE 3000
ENV NODE_ENV=production

CMD ["node", "build"]
```

### Docker Compose (Development)

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://postgres:postgres@db:5432/chatplatform
      S3_ENDPOINT: http://minio:9000
    depends_on:
      - db
      - minio

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: chatplatform
      POSTGRES_PASSWORD: postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minio
      MINIO_ROOT_PASSWORD: minio123
    volumes:
      - minio_data:/data

volumes:
  postgres_data:
  minio_data:
```

### Kubernetes

```yaml
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chat-platform
spec:
  replicas: 2
  selector:
    matchLabels:
      app: chat-platform
  template:
    metadata:
      labels:
        app: chat-platform
    spec:
      containers:
        - name: app
          image: ghcr.io/madriam/chat-platform:latest
          ports:
            - containerPort: 3000
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: chat-platform-secrets
                  key: database-url
          resources:
            requests:
              memory: "256Mi"
              cpu: "100m"
            limits:
              memory: "512Mi"
              cpu: "500m"
```

## Package Versions

```json
{
  "dependencies": {
    "@prisma/client": "^5.8.0",
    "@lucia-auth/adapter-prisma": "^4.0.0",
    "lucia": "^3.0.0",
    "@aws-sdk/client-s3": "^3.500.0"
  },
  "devDependencies": {
    "@sveltejs/kit": "^2.0.0",
    "svelte": "^5.0.0",
    "typescript": "^5.3.0",
    "tailwindcss": "^3.4.0",
    "prisma": "^5.8.0",
    "vitest": "^1.2.0",
    "eslint": "^8.56.0",
    "prettier": "^3.2.0"
  }
}
```

---

**Next**: [Roadmap Overview](../03-roadmap-28-stages/overview.md)
