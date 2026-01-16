# Chatwoot Complexity Assessment

## Overview

This document evaluates Chatwoot's features and complexity to determine what to **adopt**, **simplify**, or **skip** for our human operator-focused platform.

## Complexity Sources

### 1. Channel Abstraction (SKIP)

**Problem**: Chatwoot supports 15+ channel types with polymorphic associations.

```
Channel::Api
Channel::WebWidget
Channel::Email
Channel::TwilioSms (SMS + WhatsApp)
Channel::Whatsapp
Channel::Telegram
Channel::Line
Channel::FacebookPage
Channel::Instagram
Channel::TwitterProfile
Channel::Sms
Channel::Voice
Channel::Tiktok
```

Each channel requires:
- Dedicated model (`channel_*.rb`)
- Dedicated database table
- Message transformation logic
- Webhook handlers
- UI configuration screens

**Our Approach**: Single `Channel::Api` only
- External gateways (WhatsApp, Telegram) handle channel-specific logic
- Platform receives normalized messages via API
- Dramatically simpler codebase

### 2. Widget System (SKIP)

**Problem**: Full embedded chat widget with:
- Pre-chat forms
- HMAC verification
- Contact identification
- Browser SDK
- Customization options

**Files**: ~50+ components and services

**Our Approach**: No widget
- External systems connect via API only
- No browser SDK needed

### 3. Help Center/Portal (SKIP)

**Problem**: Complete knowledge base system:
- Articles
- Categories
- Portals
- Multi-language support
- SEO features

**Tables**: `portals`, `articles`, `categories`, `folders`

**Our Approach**: Out of scope
- Can integrate external knowledge base if needed

### 4. Campaigns & Marketing (SKIP)

**Problem**: Marketing automation features:
- Proactive campaigns
- Scheduled messages
- Audience targeting
- Template management

**Our Approach**: Out of scope
- External marketing tools handle this

### 5. Automation Rules (SIMPLIFY)

**Problem**: Complex trigger-action system:
```ruby
# Example automation rule
{
  event_name: "conversation_created",
  conditions: [
    { attribute: "inbox_id", operator: "equal_to", value: 1 }
  ],
  actions: [
    { action_name: "assign_agent", agent_ids: [5] },
    { action_name: "add_label", label_names: ["vip"] }
  ]
}
```

**Our Approach**: Phase 2 (optional)
- Start without automations
- Add simple rules later if needed

### 6. Enterprise Overlay (SKIP)

**Problem**: Separate `enterprise/` directory that extends core:
- Custom roles
- Audit logs
- SLA policies
- Advanced reporting
- SAML/SSO

**Our Approach**: Build simpler versions directly
- Basic roles (Admin/Agent) built-in
- SLA as future enhancement

### 7. Agent Bots (SIMPLIFY)

**Problem**: Internal bot system with:
- Bot profiles
- Bot configuration
- Dialogflow integration
- Captain AI

**Our Approach**: External bots via API
- Bots connect via same API as other external systems
- Handoff endpoint to transfer to human

## Feature-by-Feature Assessment

### Core Features (ADOPT)

| Feature | Chatwoot | Our Version | Complexity |
|---------|----------|-------------|------------|
| Multi-tenancy | Account-scoped | Same | Low |
| Conversations | Full featured | Same core | Medium |
| Messages | Rich content | Text + attachments | Low |
| Contacts | Full CRM | Basic profile | Low |
| Teams | Full featured | Same | Low |
| Labels | Full featured | Same | Low |
| Canned Responses | Full featured | Same | Low |
| Private Notes | Full featured | Same | Low |
| Assignment | Round-robin + manual | Manual first | Low |

### Agent Experience (ADOPT with simplification)

| Feature | Chatwoot | Our Version | Complexity |
|---------|----------|-------------|------------|
| Conversation list | Advanced filters | Basic filters | Low |
| Message composer | Rich editor | Simple textarea | Low |
| Typing indicator | Full featured | Same | Low |
| Presence (online) | Full featured | Same | Low |
| Notifications | Full featured | Basic | Medium |
| Keyboard shortcuts | Extensive | Essential only | Low |
| Search | Full-text | Basic | Low |
| Custom views | Saved filters | Same | Medium |

### Contact Management (ADOPT with simplification)

| Feature | Chatwoot | Our Version | Complexity |
|---------|----------|-------------|------------|
| Contact profile | Full CRM | Basic info | Low |
| Custom attributes | Full featured | Same | Medium |
| Contact notes | Full featured | Same | Low |
| Conversation history | Full featured | Same | Low |
| Contact merge | Full featured | Skip initially | - |
| Companies | Full featured | Skip initially | - |
| Contact import | CSV import | Skip initially | - |

### Admin Features (SIMPLIFY)

| Feature | Chatwoot | Our Version | Complexity |
|---------|----------|-------------|------------|
| User roles | Admin/Agent + custom | Admin/Agent only | Low |
| Inbox settings | Extensive | Basic | Low |
| Team management | Full featured | Same | Low |
| Agent management | Full featured | Same | Low |
| Audit logs | Enterprise | Skip initially | - |
| Reports | Full dashboard | Basic metrics | Medium |

### Skip Entirely

| Feature | Reason |
|---------|--------|
| Chat widget | API-only approach |
| Channel integrations | External gateways |
| Help center | Out of scope |
| Campaigns | Marketing tool |
| Automation rules | Phase 2 |
| Captain AI | External AI agents |
| Dialogflow | External bots |
| CSAT (complex) | Simple version only |
| SLA policies | Phase 2 |
| Webhooks | API approach |
| Integrations hub | Phase 2 |

## Complexity Reduction Summary

### Chatwoot Stats
- **60+ database tables**
- **50+ API controllers**
- **100+ Vue components**
- **15+ channel types**
- **Enterprise overlay**

### Our Target
- **~15 database tables**
- **~15 API routes**
- **~30 Svelte components**
- **1 inbox type (API)**
- **No enterprise split**

## Code Comparison

### Chatwoot Conversation Model
```ruby
# 344 lines with many concerns
class Conversation < ApplicationRecord
  include Labelable
  include LlmFormattable
  include AssignmentHandler
  include AutoAssignmentHandler
  include ActivityMessageHandler
  include UrlHelper
  include SortHandler
  include PushDataHelper
  include ConversationMuteHelpers

  # Many validations, callbacks, scopes
  # Complex status management
  # Bot handoff logic
  # Campaign integration
  # SLA policy handling
end
```

### Our Simplified Version
```typescript
// ~80 lines
interface Conversation {
  id: number;
  accountId: number;
  inboxId: number;
  contactId: number;
  assigneeId: number | null;
  teamId: number | null;
  status: 'open' | 'resolved' | 'pending' | 'snoozed';
  priority: 'low' | 'medium' | 'high' | 'urgent' | null;
  displayId: number;
  lastActivityAt: Date;
  snoozedUntil: Date | null;
  customAttributes: Record<string, any>;
  createdAt: Date;
  updatedAt: Date;
}

// Simple status transitions
function toggleStatus(conversation: Conversation): Status {
  return conversation.status === 'open' ? 'resolved' : 'open';
}
```

## Incremental Complexity

Our roadmap adds complexity gradually:

| Phase | Complexity Added |
|-------|------------------|
| **1: Foundation** | Basic CRUD, Auth |
| **2: Core Chat** | Messages, Real-time |
| **3: Agent Exp** | Assignment, Canned, Labels |
| **4: Contacts** | Notes, Search, Custom attrs |
| **5: Teams** | Teams, Inboxes, Priority |
| **6: Production** | Multi-tenant, Roles, CSAT |

## Risk Assessment

### Low Risk Simplifications
- Removing widget (external API approach is cleaner)
- Removing channel types (API-only is sufficient)
- Removing help center (separate concern)
- Removing campaigns (marketing tool)

### Medium Risk Simplifications
- Basic roles only (may need custom roles later)
- No automation rules (manual processes first)
- Simple search (may need Elasticsearch later)

### Items to Reconsider
- SLA policies (customers may demand)
- Audit logs (compliance requirements)
- Webhooks (integration requests)

## Recommendations

1. **Start minimal**: Core chat functionality only
2. **Iterate based on feedback**: Add features as needed
3. **Keep API-first**: External integrations via API
4. **Avoid premature optimization**: Add complexity when justified
5. **Document decisions**: Track what was skipped and why

---

**Next**: [Core Models (Simplified Architecture)](../02-simplified-architecture/core-models.md)
