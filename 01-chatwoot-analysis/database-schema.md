# Chatwoot Database Schema Analysis

## Overview

Chatwoot has **60+ database tables**. This document analyzes the schema to identify essential models for our simplified platform.

## Core Tables (Essential)

### accounts
The multi-tenancy root table.

```sql
CREATE TABLE accounts (
  id SERIAL PRIMARY KEY,
  name VARCHAR NOT NULL,
  locale INTEGER DEFAULT 0,
  domain VARCHAR(100),
  support_email VARCHAR(100),
  feature_flags BIGINT DEFAULT 0,
  auto_resolve_duration INTEGER,
  limits JSONB DEFAULT '{}',
  custom_attributes JSONB DEFAULT '{}',
  status INTEGER DEFAULT 0,
  settings JSONB DEFAULT '{}',
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);
```

**Key Points:**
- `feature_flags`: Bitwise flags for feature toggles
- `limits`: Account-level limits (agents, inboxes, etc.)
- `settings`: Flexible account configuration
- `auto_resolve_duration`: Minutes before auto-resolving conversations

### users (Agents)
Human operators/agents.

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  provider VARCHAR DEFAULT 'email',
  uid VARCHAR DEFAULT '',
  encrypted_password VARCHAR DEFAULT '',
  reset_password_token VARCHAR,
  reset_password_sent_at TIMESTAMP,
  sign_in_count INTEGER DEFAULT 0,
  current_sign_in_at TIMESTAMP,
  current_sign_in_ip VARCHAR,
  confirmed_at TIMESTAMP,
  name VARCHAR NOT NULL,
  display_name VARCHAR,
  email VARCHAR UNIQUE,
  -- Devise fields omitted for brevity
  type VARCHAR,  -- STI: User, SuperAdmin
  message_signature TEXT,
  custom_attributes JSONB DEFAULT '{}',
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);
```

### account_users (Join Table)
Links users to accounts with role.

```sql
CREATE TABLE account_users (
  id BIGSERIAL PRIMARY KEY,
  account_id BIGINT REFERENCES accounts(id),
  user_id BIGINT REFERENCES users(id),
  role INTEGER DEFAULT 0,  -- 0=agent, 1=administrator
  inviter_id BIGINT,
  active_at TIMESTAMP,
  availability INTEGER DEFAULT 0,  -- 0=online, 1=busy, 2=offline
  auto_offline BOOLEAN DEFAULT TRUE,
  custom_role_id BIGINT,
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL,
  UNIQUE(account_id, user_id)
);
```

**Roles:**
- `0`: Agent (basic access)
- `1`: Administrator (full access)

### contacts
End users/customers.

```sql
CREATE TABLE contacts (
  id SERIAL PRIMARY KEY,
  name VARCHAR DEFAULT '',
  email VARCHAR,
  phone_number VARCHAR,
  account_id INTEGER NOT NULL REFERENCES accounts(id),
  additional_attributes JSONB DEFAULT '{}',
  identifier VARCHAR,  -- External system ID
  custom_attributes JSONB DEFAULT '{}',
  last_activity_at TIMESTAMP,
  contact_type INTEGER DEFAULT 0,  -- 0=visitor, 1=lead, 2=customer
  middle_name VARCHAR DEFAULT '',
  last_name VARCHAR DEFAULT '',
  location VARCHAR DEFAULT '',
  country_code VARCHAR DEFAULT '',
  blocked BOOLEAN DEFAULT FALSE,
  company_id BIGINT,
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL,
  UNIQUE(email, account_id),
  UNIQUE(identifier, account_id)
);

-- Indexes for search
CREATE INDEX ON contacts USING gin (name, email, phone_number, identifier);
```

**Key Points:**
- `identifier`: For external system integration
- `custom_attributes`: Flexible custom fields
- `additional_attributes`: System-populated data (city, country, etc.)
- `blocked`: Prevents further conversations

### inboxes
Logical channels for conversations.

```sql
CREATE TABLE inboxes (
  id SERIAL PRIMARY KEY,
  channel_id INTEGER NOT NULL,
  channel_type VARCHAR,  -- Polymorphic: Channel::Api, Channel::WebWidget, etc.
  account_id INTEGER NOT NULL REFERENCES accounts(id),
  name VARCHAR NOT NULL,
  enable_auto_assignment BOOLEAN DEFAULT TRUE,
  greeting_enabled BOOLEAN DEFAULT FALSE,
  greeting_message VARCHAR,
  email_address VARCHAR,
  working_hours_enabled BOOLEAN DEFAULT FALSE,
  out_of_office_message VARCHAR,
  timezone VARCHAR DEFAULT 'UTC',
  csat_survey_enabled BOOLEAN DEFAULT FALSE,
  allow_messages_after_resolved BOOLEAN DEFAULT TRUE,
  auto_assignment_config JSONB DEFAULT '{}',
  lock_to_single_conversation BOOLEAN DEFAULT FALSE,
  portal_id BIGINT,
  sender_name_type INTEGER DEFAULT 0,
  business_name VARCHAR,
  csat_config JSONB DEFAULT '{}',
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);
```

**Channel Types (Polymorphic):**
- `Channel::Api` - API-based inbox (our focus)
- `Channel::WebWidget` - Embeddable widget
- `Channel::Email` - Email inbox
- `Channel::TwilioSms` - SMS/WhatsApp via Twilio
- `Channel::Telegram`, `Channel::Line`, `Channel::FacebookPage`, etc.

### conversations
The core chat session.

```sql
CREATE TABLE conversations (
  id SERIAL PRIMARY KEY,
  account_id INTEGER NOT NULL REFERENCES accounts(id),
  inbox_id INTEGER NOT NULL REFERENCES inboxes(id),
  status INTEGER DEFAULT 0,  -- 0=open, 1=resolved, 2=pending, 3=snoozed
  assignee_id INTEGER REFERENCES users(id),
  display_id INTEGER NOT NULL,  -- Human-readable ID per account
  contact_last_seen_at TIMESTAMP,
  agent_last_seen_at TIMESTAMP,
  additional_attributes JSONB DEFAULT '{}',
  contact_inbox_id BIGINT,
  uuid UUID DEFAULT gen_random_uuid() UNIQUE,
  identifier VARCHAR,
  last_activity_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
  team_id BIGINT REFERENCES teams(id),
  campaign_id BIGINT,
  snoozed_until TIMESTAMP,
  custom_attributes JSONB DEFAULT '{}',
  assignee_last_seen_at TIMESTAMP,
  first_reply_created_at TIMESTAMP,
  priority INTEGER,  -- 0=low, 1=medium, 2=high, 3=urgent
  sla_policy_id BIGINT,
  waiting_since TIMESTAMP,
  cached_label_list TEXT,
  contact_id BIGINT NOT NULL REFERENCES contacts(id),
  assignee_agent_bot_id BIGINT,
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL,
  UNIQUE(account_id, display_id)
);

-- Key indexes
CREATE INDEX ON conversations (account_id, inbox_id, status, assignee_id);
CREATE INDEX ON conversations (status, account_id);
CREATE INDEX ON conversations (waiting_since);
```

**Statuses:**
- `0`: Open - Active conversation
- `1`: Resolved - Completed
- `2`: Pending - Waiting (usually for bot)
- `3`: Snoozed - Temporarily paused

**Priority:**
- `0`: Low
- `1`: Medium
- `2`: High
- `3`: Urgent

### messages
Individual messages in conversations.

```sql
CREATE TABLE messages (
  id SERIAL PRIMARY KEY,
  content TEXT,
  account_id INTEGER NOT NULL REFERENCES accounts(id),
  inbox_id INTEGER NOT NULL REFERENCES inboxes(id),
  conversation_id INTEGER NOT NULL REFERENCES conversations(id),
  message_type INTEGER NOT NULL,  -- 0=incoming, 1=outgoing, 2=activity, 3=template
  private BOOLEAN DEFAULT FALSE,
  status INTEGER DEFAULT 0,  -- 0=sent, 1=delivered, 2=read, 3=failed
  source_id TEXT,  -- External message ID
  content_type INTEGER DEFAULT 0,  -- 0=text, 5=cards, 6=form, etc.
  content_attributes JSON DEFAULT '{}',
  sender_type VARCHAR,  -- Polymorphic: User, Contact, AgentBot
  sender_id BIGINT,
  external_source_ids JSONB DEFAULT '{}',
  additional_attributes JSONB DEFAULT '{}',
  processed_message_content TEXT,
  sentiment JSONB DEFAULT '{}',
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);

-- Key indexes
CREATE INDEX ON messages (conversation_id);
CREATE INDEX ON messages (created_at);
CREATE INDEX ON messages USING gin (content);  -- Full-text search
```

**Message Types:**
- `0`: Incoming (from contact)
- `1`: Outgoing (from agent/bot)
- `2`: Activity (system events)
- `3`: Template (structured messages)

**Content Types:**
- `0`: Text
- `5`: Cards (rich content)
- `6`: Form
- `8`: Incoming email
- `9`: CSAT survey

### attachments
File attachments for messages.

```sql
CREATE TABLE attachments (
  id SERIAL PRIMARY KEY,
  file_type INTEGER DEFAULT 0,  -- 0=image, 1=audio, 2=video, 3=file, 4=location
  external_url VARCHAR,
  coordinates_lat FLOAT DEFAULT 0.0,
  coordinates_long FLOAT DEFAULT 0.0,
  message_id INTEGER NOT NULL REFERENCES messages(id),
  account_id INTEGER NOT NULL REFERENCES accounts(id),
  fallback_title VARCHAR,
  extension VARCHAR,
  meta JSONB DEFAULT '{}',
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);
```

### teams
Group agents into teams.

```sql
CREATE TABLE teams (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR NOT NULL,
  description TEXT,
  allow_auto_assign BOOLEAN DEFAULT TRUE,
  account_id BIGINT NOT NULL REFERENCES accounts(id),
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL,
  UNIQUE(name, account_id)
);
```

### team_members
Join table for teams and users.

```sql
CREATE TABLE team_members (
  id BIGSERIAL PRIMARY KEY,
  team_id BIGINT NOT NULL REFERENCES teams(id),
  user_id BIGINT NOT NULL REFERENCES users(id),
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL,
  UNIQUE(team_id, user_id)
);
```

### labels
Colored tags for categorization.

```sql
CREATE TABLE labels (
  id BIGSERIAL PRIMARY KEY,
  title VARCHAR,
  description TEXT,
  color VARCHAR DEFAULT '#1f93ff' NOT NULL,
  show_on_sidebar BOOLEAN,
  account_id BIGINT REFERENCES accounts(id),
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL,
  UNIQUE(title, account_id)
);
```

### canned_responses
Quick reply templates.

```sql
CREATE TABLE canned_responses (
  id SERIAL PRIMARY KEY,
  account_id INTEGER NOT NULL REFERENCES accounts(id),
  short_code VARCHAR,
  content TEXT,
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);
```

### notes
Contact notes.

```sql
CREATE TABLE notes (
  id BIGSERIAL PRIMARY KEY,
  content TEXT NOT NULL,
  account_id BIGINT NOT NULL REFERENCES accounts(id),
  contact_id BIGINT NOT NULL REFERENCES contacts(id),
  user_id BIGINT REFERENCES users(id),  -- Author
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);
```

## Support Tables

### contact_inboxes
Links contacts to inboxes with source ID.

```sql
CREATE TABLE contact_inboxes (
  id BIGSERIAL PRIMARY KEY,
  contact_id BIGINT REFERENCES contacts(id),
  inbox_id BIGINT REFERENCES inboxes(id),
  source_id TEXT NOT NULL,  -- External ID (phone, email, etc.)
  hmac_verified BOOLEAN DEFAULT FALSE,
  pubsub_token VARCHAR UNIQUE,
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL,
  UNIQUE(inbox_id, source_id)
);
```

### inbox_members
Links agents to inboxes.

```sql
CREATE TABLE inbox_members (
  id SERIAL PRIMARY KEY,
  user_id INTEGER NOT NULL REFERENCES users(id),
  inbox_id INTEGER NOT NULL REFERENCES inboxes(id),
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL,
  UNIQUE(inbox_id, user_id)
);
```

### notifications
Agent notifications.

```sql
CREATE TABLE notifications (
  id BIGSERIAL PRIMARY KEY,
  account_id BIGINT NOT NULL REFERENCES accounts(id),
  user_id BIGINT NOT NULL REFERENCES users(id),
  notification_type INTEGER NOT NULL,
  primary_actor_type VARCHAR NOT NULL,
  primary_actor_id BIGINT NOT NULL,
  secondary_actor_type VARCHAR,
  secondary_actor_id BIGINT,
  read_at TIMESTAMP,
  snoozed_until TIMESTAMP,
  last_activity_at TIMESTAMP,
  meta JSONB DEFAULT '{}',
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);
```

### custom_filters
Saved filter views.

```sql
CREATE TABLE custom_filters (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR NOT NULL,
  filter_type INTEGER DEFAULT 0,  -- 0=conversation, 1=contact
  query JSONB DEFAULT '{}' NOT NULL,
  account_id BIGINT NOT NULL REFERENCES accounts(id),
  user_id BIGINT NOT NULL REFERENCES users(id),
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);
```

### custom_attribute_definitions
Define custom fields.

```sql
CREATE TABLE custom_attribute_definitions (
  id BIGSERIAL PRIMARY KEY,
  attribute_display_name VARCHAR,
  attribute_key VARCHAR,
  attribute_display_type INTEGER DEFAULT 0,  -- 0=text, 1=number, 2=link, etc.
  default_value INTEGER,
  attribute_model INTEGER DEFAULT 0,  -- 0=contact, 1=conversation
  account_id BIGINT REFERENCES accounts(id),
  attribute_description TEXT,
  attribute_values JSONB DEFAULT '[]',
  regex_pattern VARCHAR,
  regex_cue VARCHAR,
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL,
  UNIQUE(attribute_key, attribute_model, account_id)
);
```

### csat_survey_responses
Customer satisfaction responses.

```sql
CREATE TABLE csat_survey_responses (
  id BIGSERIAL PRIMARY KEY,
  account_id BIGINT NOT NULL REFERENCES accounts(id),
  conversation_id BIGINT NOT NULL REFERENCES conversations(id),
  message_id BIGINT NOT NULL REFERENCES messages(id),
  rating INTEGER NOT NULL,  -- 1-5
  feedback_message TEXT,
  contact_id BIGINT NOT NULL REFERENCES contacts(id),
  assigned_agent_id BIGINT REFERENCES users(id),
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);
```

## Tables We Can Skip

These exist in Chatwoot but are not needed for our simplified platform:

| Table | Reason |
|-------|--------|
| `channel_*` (15 tables) | We only use API inbox |
| `agent_bots`, `agent_bot_inboxes` | External bots via API |
| `portals`, `articles`, `categories` | No help center |
| `campaigns` | No marketing features |
| `automation_rules` | No complex automations |
| `captain_*` (6 tables) | No built-in AI |
| `macros` | Optional - can add later |
| `webhooks` | API-based integration instead |
| `integrations_hooks` | No third-party integrations |
| `sla_policies`, `applied_slas` | Optional - can add later |
| `working_hours` | Optional - can add later |
| `companies` | Optional - can add later |

## Entity Relationship Diagram

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│    accounts     │────<│  account_users  │>────│     users       │
└────────┬────────┘     └─────────────────┘     └────────┬────────┘
         │                                               │
         │              ┌─────────────────┐              │
         ├─────────────<│     inboxes     │>─────────────┤
         │              └────────┬────────┘    (inbox_members)
         │                       │
         │              ┌────────┴────────┐
         │              │                 │
    ┌────┴────┐    ┌────┴────┐    ┌───────┴───────┐
    │contacts │───<│contact_ │>───│conversations  │
    └────┬────┘    │ inboxes │    └───────┬───────┘
         │         └─────────┘            │
         │                           ┌────┴────┐
    ┌────┴────┐                      │messages │
    │  notes  │                      └────┬────┘
    └─────────┘                           │
                                    ┌─────┴──────┐
                                    │attachments │
                                    └────────────┘

┌─────────────────┐     ┌─────────────────┐
│     teams       │────<│  team_members   │>──── users
└─────────────────┘     └─────────────────┘

┌─────────────────┐     ┌─────────────────┐
│     labels      │     │canned_responses │
└─────────────────┘     └─────────────────┘
```

## Key JSONB Columns

Chatwoot makes extensive use of JSONB for flexibility:

### `additional_attributes`
System-populated metadata:
```json
{
  "browser": {"name": "Chrome", "version": "120"},
  "referer": "https://example.com",
  "initiated_at": {"timestamp": 1234567890}
}
```

### `custom_attributes`
User-defined fields:
```json
{
  "vip": true,
  "subscription_tier": "premium",
  "company_size": "50-100"
}
```

### `content_attributes` (messages)
Message-specific metadata:
```json
{
  "in_reply_to": 123,
  "deleted": false,
  "translations": {"es": "Hola"}
}
```

---

**Next**: [Frontend Patterns Analysis](./frontend-patterns.md)
