# Core Models - Simplified Architecture

## Overview

Our simplified platform uses **12 core database models** compared to Chatwoot's 60+. This document defines each model with Prisma schema.

## Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Core Models Relationship                             │
│                                                                              │
│   ┌──────────┐         ┌──────────────┐         ┌──────────┐                │
│   │ Account  │────────<│ AccountUser  │>────────│   User   │                │
│   └────┬─────┘         └──────────────┘         └────┬─────┘                │
│        │                                              │                      │
│        │ 1:N                                          │                      │
│        ▼                                              │                      │
│   ┌──────────┐         ┌──────────────┐              │                      │
│   │  Inbox   │────────<│ InboxMember  │>─────────────┘                      │
│   └────┬─────┘         └──────────────┘                                     │
│        │                                                                     │
│        │ 1:N           ┌──────────────┐                                     │
│        ├──────────────<│ContactInbox  │>────────┐                           │
│        │               └──────────────┘         │                           │
│        │                                        ▼                           │
│        │               ┌──────────────┐    ┌──────────┐                     │
│        └──────────────<│ Conversation │────│ Contact  │                     │
│                        └──────┬───────┘    └────┬─────┘                     │
│                               │                  │                           │
│                               │ 1:N              │ 1:N                       │
│                               ▼                  ▼                           │
│                        ┌──────────────┐    ┌──────────┐                     │
│                        │   Message    │    │   Note   │                     │
│                        └──────┬───────┘    └──────────┘                     │
│                               │                                              │
│                               │ 1:N                                          │
│                               ▼                                              │
│                        ┌──────────────┐                                     │
│                        │ Attachment   │                                     │
│                        └──────────────┘                                     │
│                                                                              │
│   ┌──────────┐         ┌──────────────┐                                     │
│   │   Team   │────────<│ TeamMember   │>──────── User                       │
│   └──────────┘         └──────────────┘                                     │
│                                                                              │
│   ┌──────────┐         ┌──────────────┐         ┌──────────────┐           │
│   │  Label   │         │CannedResponse│         │ CustomFilter │           │
│   └──────────┘         └──────────────┘         └──────────────┘           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Prisma Schema

### Account (Tenant Root)

```prisma
model Account {
  id                   Int       @id @default(autoincrement())
  name                 String
  locale               String    @default("en")
  domain               String?   @db.VarChar(100)
  supportEmail         String?   @db.VarChar(100) @map("support_email")
  autoResolveDuration  Int?      @map("auto_resolve_duration") // minutes
  settings             Json      @default("{}")
  customAttributes     Json      @default("{}") @map("custom_attributes")
  status               AccountStatus @default(ACTIVE)
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  // Relations
  users                AccountUser[]
  inboxes              Inbox[]
  contacts             Contact[]
  conversations        Conversation[]
  teams                Team[]
  labels               Label[]
  cannedResponses      CannedResponse[]
  customFilters        CustomFilter[]

  @@map("accounts")
}

enum AccountStatus {
  ACTIVE
  SUSPENDED
}
```

### User (Agent)

```prisma
model User {
  id                   Int       @id @default(autoincrement())
  email                String    @unique
  name                 String
  displayName          String?   @map("display_name")
  passwordHash         String    @map("password_hash")
  avatarUrl            String?   @map("avatar_url")
  messageSignature     String?   @map("message_signature")
  customAttributes     Json      @default("{}") @map("custom_attributes")
  confirmedAt          DateTime? @map("confirmed_at")
  lastSignInAt         DateTime? @map("last_sign_in_at")
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  // Relations
  accounts             AccountUser[]
  inboxMemberships     InboxMember[]
  teamMemberships      TeamMember[]
  assignedConversations Conversation[] @relation("ConversationAssignee")
  sentMessages         Message[]
  notes                Note[]
  customFilters        CustomFilter[]

  @@map("users")
}
```

### AccountUser (User-Account Join)

```prisma
model AccountUser {
  id                   Int       @id @default(autoincrement())
  accountId            Int       @map("account_id")
  userId               Int       @map("user_id")
  role                 UserRole  @default(AGENT)
  availability         Availability @default(ONLINE)
  autoOffline          Boolean   @default(true) @map("auto_offline")
  activeAt             DateTime? @map("active_at")
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  // Relations
  account              Account   @relation(fields: [accountId], references: [id], onDelete: Cascade)
  user                 User      @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([accountId, userId])
  @@map("account_users")
}

enum UserRole {
  AGENT
  ADMINISTRATOR
}

enum Availability {
  ONLINE
  BUSY
  OFFLINE
}
```

### Contact (End User)

```prisma
model Contact {
  id                   Int       @id @default(autoincrement())
  accountId            Int       @map("account_id")
  name                 String    @default("")
  email                String?
  phoneNumber          String?   @map("phone_number")
  identifier           String?   // External system ID
  avatarUrl            String?   @map("avatar_url")
  additionalAttributes Json      @default("{}") @map("additional_attributes")
  customAttributes     Json      @default("{}") @map("custom_attributes")
  lastActivityAt       DateTime? @map("last_activity_at")
  blocked              Boolean   @default(false)
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  // Relations
  account              Account   @relation(fields: [accountId], references: [id], onDelete: Cascade)
  contactInboxes       ContactInbox[]
  conversations        Conversation[]
  notes                Note[]

  @@unique([email, accountId])
  @@unique([identifier, accountId])
  @@index([accountId])
  @@index([phoneNumber, accountId])
  @@map("contacts")
}
```

### Inbox

```prisma
model Inbox {
  id                   Int       @id @default(autoincrement())
  accountId            Int       @map("account_id")
  name                 String
  channelType          String    @default("api") @map("channel_type")
  enableAutoAssignment Boolean   @default(true) @map("enable_auto_assignment")
  greetingEnabled      Boolean   @default(false) @map("greeting_enabled")
  greetingMessage      String?   @map("greeting_message")
  workingHoursEnabled  Boolean   @default(false) @map("working_hours_enabled")
  outOfOfficeMessage   String?   @map("out_of_office_message")
  timezone             String    @default("UTC")
  csatSurveyEnabled    Boolean   @default(false) @map("csat_survey_enabled")
  allowMessagesAfterResolved Boolean @default(true) @map("allow_messages_after_resolved")
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  // API Channel specific
  apiToken             String?   @unique @map("api_token")
  webhookUrl           String?   @map("webhook_url")

  // Relations
  account              Account   @relation(fields: [accountId], references: [id], onDelete: Cascade)
  members              InboxMember[]
  contactInboxes       ContactInbox[]
  conversations        Conversation[]
  messages             Message[]

  @@index([accountId])
  @@map("inboxes")
}
```

### InboxMember

```prisma
model InboxMember {
  id                   Int       @id @default(autoincrement())
  inboxId              Int       @map("inbox_id")
  userId               Int       @map("user_id")
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  // Relations
  inbox                Inbox     @relation(fields: [inboxId], references: [id], onDelete: Cascade)
  user                 User      @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([inboxId, userId])
  @@map("inbox_members")
}
```

### ContactInbox

```prisma
model ContactInbox {
  id                   Int       @id @default(autoincrement())
  contactId            Int       @map("contact_id")
  inboxId              Int       @map("inbox_id")
  sourceId             String    @map("source_id") // External ID (phone, email, etc.)
  pubsubToken          String?   @unique @map("pubsub_token")
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  // Relations
  contact              Contact   @relation(fields: [contactId], references: [id], onDelete: Cascade)
  inbox                Inbox     @relation(fields: [inboxId], references: [id], onDelete: Cascade)
  conversations        Conversation[]

  @@unique([inboxId, sourceId])
  @@map("contact_inboxes")
}
```

### Conversation

```prisma
model Conversation {
  id                   Int       @id @default(autoincrement())
  uuid                 String    @unique @default(uuid())
  accountId            Int       @map("account_id")
  inboxId              Int       @map("inbox_id")
  contactId            Int       @map("contact_id")
  contactInboxId       Int?      @map("contact_inbox_id")
  assigneeId           Int?      @map("assignee_id")
  teamId               Int?      @map("team_id")
  displayId            Int       @map("display_id")
  status               ConversationStatus @default(OPEN)
  priority             Priority?
  additionalAttributes Json      @default("{}") @map("additional_attributes")
  customAttributes     Json      @default("{}") @map("custom_attributes")
  lastActivityAt       DateTime  @default(now()) @map("last_activity_at")
  contactLastSeenAt    DateTime? @map("contact_last_seen_at")
  agentLastSeenAt      DateTime? @map("agent_last_seen_at")
  firstReplyCreatedAt  DateTime? @map("first_reply_created_at")
  snoozedUntil         DateTime? @map("snoozed_until")
  waitingSince         DateTime? @map("waiting_since")
  cachedLabelList      String?   @map("cached_label_list")
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  // Relations
  account              Account   @relation(fields: [accountId], references: [id], onDelete: Cascade)
  inbox                Inbox     @relation(fields: [inboxId], references: [id], onDelete: Cascade)
  contact              Contact   @relation(fields: [contactId], references: [id], onDelete: Cascade)
  contactInbox         ContactInbox? @relation(fields: [contactInboxId], references: [id])
  assignee             User?     @relation("ConversationAssignee", fields: [assigneeId], references: [id])
  team                 Team?     @relation(fields: [teamId], references: [id])
  messages             Message[]
  csatResponse         CsatResponse?

  @@unique([accountId, displayId])
  @@index([accountId, inboxId, status, assigneeId])
  @@index([status, accountId])
  @@index([waitingSince])
  @@map("conversations")
}

enum ConversationStatus {
  OPEN
  RESOLVED
  PENDING
  SNOOZED
}

enum Priority {
  LOW
  MEDIUM
  HIGH
  URGENT
}
```

### Message

```prisma
model Message {
  id                   Int       @id @default(autoincrement())
  accountId            Int       @map("account_id")
  inboxId              Int       @map("inbox_id")
  conversationId       Int       @map("conversation_id")
  messageType          MessageType @map("message_type")
  content              String?   @db.Text
  contentType          ContentType @default(TEXT) @map("content_type")
  contentAttributes    Json      @default("{}") @map("content_attributes")
  private              Boolean   @default(false)
  status               MessageStatus @default(SENT)
  senderId             Int?      @map("sender_id")
  senderType           SenderType? @map("sender_type")
  sourceId             String?   @map("source_id") // External message ID
  externalSourceIds    Json      @default("{}") @map("external_source_ids")
  additionalAttributes Json      @default("{}") @map("additional_attributes")
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  // Relations
  inbox                Inbox     @relation(fields: [inboxId], references: [id], onDelete: Cascade)
  conversation         Conversation @relation(fields: [conversationId], references: [id], onDelete: Cascade)
  sender               User?     @relation(fields: [senderId], references: [id])
  attachments          Attachment[]

  @@index([conversationId])
  @@index([createdAt])
  @@map("messages")
}

enum MessageType {
  INCOMING
  OUTGOING
  ACTIVITY
  TEMPLATE
}

enum ContentType {
  TEXT
  INPUT_TEXT
  INPUT_EMAIL
  INPUT_SELECT
  CARDS
  FORM
  ARTICLE
  INCOMING_EMAIL
  INPUT_CSAT
}

enum MessageStatus {
  SENT
  DELIVERED
  READ
  FAILED
}

enum SenderType {
  USER
  CONTACT
  SYSTEM
}
```

### Attachment

```prisma
model Attachment {
  id                   Int       @id @default(autoincrement())
  messageId            Int       @map("message_id")
  accountId            Int       @map("account_id")
  fileType             FileType  @default(FILE) @map("file_type")
  fileUrl              String    @map("file_url")
  fileName             String?   @map("file_name")
  fileSize             Int?      @map("file_size")
  contentType          String?   @map("content_type")
  externalUrl          String?   @map("external_url")
  meta                 Json      @default("{}")
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  // Relations
  message              Message   @relation(fields: [messageId], references: [id], onDelete: Cascade)

  @@index([messageId])
  @@map("attachments")
}

enum FileType {
  IMAGE
  AUDIO
  VIDEO
  FILE
  LOCATION
}
```

### Team

```prisma
model Team {
  id                   Int       @id @default(autoincrement())
  accountId            Int       @map("account_id")
  name                 String
  description          String?
  allowAutoAssign      Boolean   @default(true) @map("allow_auto_assign")
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  // Relations
  account              Account   @relation(fields: [accountId], references: [id], onDelete: Cascade)
  members              TeamMember[]
  conversations        Conversation[]

  @@unique([name, accountId])
  @@map("teams")
}
```

### TeamMember

```prisma
model TeamMember {
  id                   Int       @id @default(autoincrement())
  teamId               Int       @map("team_id")
  userId               Int       @map("user_id")
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  // Relations
  team                 Team      @relation(fields: [teamId], references: [id], onDelete: Cascade)
  user                 User      @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([teamId, userId])
  @@map("team_members")
}
```

### Label

```prisma
model Label {
  id                   Int       @id @default(autoincrement())
  accountId            Int       @map("account_id")
  title                String
  description          String?
  color                String    @default("#1f93ff")
  showOnSidebar        Boolean   @default(true) @map("show_on_sidebar")
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  // Relations
  account              Account   @relation(fields: [accountId], references: [id], onDelete: Cascade)

  @@unique([title, accountId])
  @@map("labels")
}
```

### CannedResponse

```prisma
model CannedResponse {
  id                   Int       @id @default(autoincrement())
  accountId            Int       @map("account_id")
  shortCode            String    @map("short_code")
  content              String    @db.Text
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  // Relations
  account              Account   @relation(fields: [accountId], references: [id], onDelete: Cascade)

  @@unique([shortCode, accountId])
  @@map("canned_responses")
}
```

### Note (Contact Notes)

```prisma
model Note {
  id                   Int       @id @default(autoincrement())
  accountId            Int       @map("account_id")
  contactId            Int       @map("contact_id")
  userId               Int?      @map("user_id")
  content              String    @db.Text
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  // Relations
  contact              Contact   @relation(fields: [contactId], references: [id], onDelete: Cascade)
  user                 User?     @relation(fields: [userId], references: [id])

  @@index([contactId])
  @@map("notes")
}
```

### CustomFilter (Saved Views)

```prisma
model CustomFilter {
  id                   Int       @id @default(autoincrement())
  accountId            Int       @map("account_id")
  userId               Int       @map("user_id")
  name                 String
  filterType           FilterType @default(CONVERSATION) @map("filter_type")
  query                Json      @default("{}")
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  // Relations
  account              Account   @relation(fields: [accountId], references: [id], onDelete: Cascade)
  user                 User      @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@map("custom_filters")
}

enum FilterType {
  CONVERSATION
  CONTACT
}
```

### CsatResponse (Phase 6)

```prisma
model CsatResponse {
  id                   Int       @id @default(autoincrement())
  accountId            Int       @map("account_id")
  conversationId       Int       @unique @map("conversation_id")
  contactId            Int       @map("contact_id")
  assignedAgentId      Int?      @map("assigned_agent_id")
  rating               Int       // 1-5
  feedbackMessage      String?   @map("feedback_message")
  createdAt            DateTime  @default(now()) @map("created_at")
  updatedAt            DateTime  @updatedAt @map("updated_at")

  // Relations
  conversation         Conversation @relation(fields: [conversationId], references: [id], onDelete: Cascade)

  @@index([accountId])
  @@map("csat_responses")
}
```

## Model Count Comparison

| Category | Chatwoot | Our Platform |
|----------|----------|--------------|
| Core | 12 | 12 |
| Channels | 15 | 0 (API only) |
| Help Center | 5 | 0 |
| Marketing | 3 | 0 |
| Automation | 2 | 0 |
| AI/Bots | 8 | 0 |
| Enterprise | 10 | 0 |
| Support | 15 | 2 |
| **Total** | **~70** | **14** |

---

**Next**: [API Design](./api-design.md)
