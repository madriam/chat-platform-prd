# 28-Stage Roadmap Overview

## Philosophy

Build incrementally from a basic working chat to a production-ready multi-tenant platform. Each stage is **deployable and usable**.

## Phases Summary

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          28-Stage Roadmap                                    │
│                                                                              │
│  PHASE 1: FOUNDATION (1-4)                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ [1] Basic Chat  →  [2] Project Structure  →  [3] Auth  →  [4] DB   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                              │                                               │
│                              ▼                                               │
│  PHASE 2: CORE CHAT (5-10)                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ [5] List  →  [6] Detail  →  [7] Send  →  [8] RT  →  [9] Status     │    │
│  │                                                          →  [10] Contact│    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                              │                                               │
│                              ▼                                               │
│  PHASE 3: AGENT EXPERIENCE (11-16)                                          │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ [11] Assign → [12] Typing → [13] Canned → [14] Notes → [15] Labels │    │
│  │                                                        →  [16] Notify│    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                              │                                               │
│                              ▼                                               │
│  PHASE 4: CONTACT MANAGEMENT (17-20)                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ [17] Notes  →  [18] Search  →  [19] Attrs  →  [20] History         │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                              │                                               │
│                              ▼                                               │
│  PHASE 5: TEAM FEATURES (21-24)                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ [21] Teams  →  [22] Inboxes  →  [23] Priority  →  [24] Views       │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                              │                                               │
│                              ▼                                               │
│  PHASE 6: PRODUCTION (25-28)                                                │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ [25] Multi-tenant → [26] Roles → [27] CSAT → [28] Production       │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Stage Dependencies

```
Stage 1 (Basic Chat)
    │
    ├── Stage 2 (Project Structure)
    │       │
    │       ├── Stage 3 (Authentication)
    │       │       │
    │       │       └── Stage 4 (Database & API)
    │       │               │
    │       │               ├── Stage 5 (Conversations List)
    │       │               │       │
    │       │               │       └── Stage 6 (Conversation Detail)
    │       │               │               │
    │       │               │               ├── Stage 7 (Send Messages)
    │       │               │               │       │
    │       │               │               │       └── Stage 8 (Real-Time)
    │       │               │               │               │
    │       │               │               │               └── Stage 9 (Status)
    │       │               │               │
    │       │               │               └── Stage 10 (Contacts Basic)
    │       │               │                       │
    │       │               │                       ├── Stage 17-20 (Contact Mgmt)
    │       │               │                       │
    │       │               │                       └── Stage 11 (Assignment)
    │       │               │                               │
    │       │               │                               ├── Stage 12 (Typing)
    │       │               │                               │
    │       │               │                               ├── Stage 13 (Canned)
    │       │               │                               │
    │       │               │                               ├── Stage 14 (Private Notes)
    │       │               │                               │
    │       │               │                               └── Stage 15 (Labels)
    │       │               │                                       │
    │       │               │                                       └── Stage 16 (Notifications)
    │       │               │
    │       │               └── Stage 21-24 (Teams & Inboxes)
    │       │                       │
    │       │                       └── Stage 25-28 (Production)
```

## Quick Reference

| # | Stage | Phase | Dependencies | Key Models |
|---|-------|-------|--------------|------------|
| 1 | Basic Chat Screen | Foundation | - | - |
| 2 | Project Structure | Foundation | 1 | - |
| 3 | Authentication | Foundation | 2 | User, Session |
| 4 | Database & API | Foundation | 3 | All core models |
| 5 | Conversations List | Core Chat | 4 | Conversation |
| 6 | Conversation Detail | Core Chat | 5 | Message |
| 7 | Send Messages | Core Chat | 6 | Message |
| 8 | Real-Time Updates | Core Chat | 7 | - |
| 9 | Status Management | Core Chat | 8 | Conversation |
| 10 | Contacts Basic | Core Chat | 6 | Contact |
| 11 | Assignment | Agent Exp | 10 | AccountUser |
| 12 | Typing & Presence | Agent Exp | 8 | - |
| 13 | Canned Responses | Agent Exp | 7 | CannedResponse |
| 14 | Private Notes | Agent Exp | 7 | Message (private) |
| 15 | Labels | Agent Exp | 5 | Label |
| 16 | Notifications | Agent Exp | 11,8 | Notification |
| 17 | Contact Notes | Contact Mgmt | 10 | Note |
| 18 | Search & Filters | Contact Mgmt | 10 | - |
| 19 | Custom Attributes | Contact Mgmt | 10 | CustomAttributeDef |
| 20 | Conversation History | Contact Mgmt | 10 | - |
| 21 | Teams | Team Features | 11 | Team, TeamMember |
| 22 | Inboxes | Team Features | 4 | Inbox, InboxMember |
| 23 | Priority Levels | Team Features | 9 | Conversation |
| 24 | Custom Views | Team Features | 15 | CustomFilter |
| 25 | Multi-Tenancy | Production | 4 | Account |
| 26 | Roles & Permissions | Production | 25 | AccountUser |
| 27 | CSAT | Production | 9 | CsatResponse |
| 28 | Production Readiness | Production | All | - |

## Milestones

### MVP (Stages 1-10)
- Basic functional chat platform
- Single account, no teams
- Can handle real conversations

### Beta (Stages 11-20)
- Full agent experience
- Contact management
- Ready for internal testing

### Production (Stages 21-28)
- Multi-tenant ready
- Role-based access
- Production hardened

## Document Links

| Phase | Stages | Document |
|-------|--------|----------|
| Foundation | 1-4 | [Phase 1](./phase-1-foundation.md) |
| Core Chat | 5-10 | [Phase 2](./phase-2-core-chat.md) |
| Agent Experience | 11-16 | [Phase 3](./phase-3-agent-exp.md) |
| Contacts & Teams | 17-24 | [Phase 4-5](./phase-4-5-contacts-teams.md) |
| Production | 25-28 | [Phase 6](./phase-6-production.md) |

## Estimated Effort

| Phase | Stages | Complexity | Features |
|-------|--------|------------|----------|
| Foundation | 4 | Low | Setup, Auth, DB |
| Core Chat | 6 | Medium | Chat functionality |
| Agent Experience | 6 | Medium | Agent tools |
| Contact Management | 4 | Low | Contact features |
| Team Features | 4 | Medium | Organization |
| Production | 4 | High | Scale, Security |
| **Total** | **28** | | |

## Success Criteria by Phase

### After Phase 1 (Stage 4)
- [ ] SvelteKit project with proper structure
- [ ] User can log in/out
- [ ] Database connected with Prisma
- [ ] Basic API routes working

### After Phase 2 (Stage 10)
- [ ] Agent can see conversation list
- [ ] Agent can view and send messages
- [ ] Real-time message updates
- [ ] Basic contact profile visible

### After Phase 3 (Stage 16)
- [ ] Conversations can be assigned
- [ ] Typing indicators work
- [ ] Canned responses with /command
- [ ] Private notes between agents
- [ ] Labels for categorization
- [ ] Notifications for new messages

### After Phase 4-5 (Stage 24)
- [ ] Contact notes and search
- [ ] Custom attributes on contacts
- [ ] Teams can be created
- [ ] Inboxes with API tokens
- [ ] Priority levels work
- [ ] Saved filter views

### After Phase 6 (Stage 28)
- [ ] Full multi-tenant isolation
- [ ] Admin vs Agent permissions
- [ ] CSAT surveys after resolution
- [ ] Production deployment ready
- [ ] Security audit passed

---

**Next**: [Phase 1: Foundation](./phase-1-foundation.md)
