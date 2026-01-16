# Chat Platform PRD - Simplified Human Operator Interface

## Overview

This repository contains the **Product Requirements Document (PRD)** and comprehensive analysis for building a simplified chat platform focused on **human operator experience**. The platform will be built with **Svelte 5 + SvelteKit**.

### Key Differentiator
Unlike Chatwoot which tries to be everything (widget, channels, bots, marketing), this platform is:
- **Pure human operator interface** - no embedded widgets or direct channel integrations
- **API-first for external agents** - AI/bots connect via API and handoff to humans
- **Simplified UX** - focused on what human agents need to efficiently handle conversations
- **Multi-tenant ready** - built from the ground up for multi-tenancy

## Architecture Vision

```
┌─────────────────────────────────────────────────────────────────┐
│                     External Systems                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐ │
│  │WhatsApp  │  │ Telegram │  │  Email   │  │   AI Agents      │ │
│  │ Gateway  │  │  Gateway │  │ Gateway  │  │   (Madriam)      │ │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────────┬─────────┘ │
│       │             │             │                  │           │
│       └─────────────┴─────────────┴──────────────────┘           │
│                              │                                    │
│                         [ API Layer ]                             │
│                              │                                    │
├──────────────────────────────┼────────────────────────────────────┤
│                              ▼                                    │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                    Chat Platform                            │  │
│  │  ┌─────────────────────────────────────────────────────┐   │  │
│  │  │              Human Operator Interface                │   │  │
│  │  │  ┌─────────┐ ┌──────────────┐ ┌─────────────────┐   │   │  │
│  │  │  │ Sidebar │ │ Conversation │ │  Contact Panel  │   │   │  │
│  │  │  │  List   │ │    Area      │ │  + Actions      │   │   │  │
│  │  │  └─────────┘ └──────────────┘ └─────────────────┘   │   │  │
│  │  └─────────────────────────────────────────────────────┘   │  │
│  │                                                             │  │
│  │  ┌──────────────────────────────────────────────────────┐  │  │
│  │  │                   Backend Services                    │  │  │
│  │  │  • REST API  • WebSocket  • Auth  • Multi-tenant     │  │  │
│  │  └──────────────────────────────────────────────────────┘  │  │
│  │                              │                              │  │
│  │                       [ PostgreSQL ]                        │  │
│  └────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────┘
```

## Documentation Index

### 1. Chatwoot Analysis
Deep dive into Chatwoot's architecture to understand what to adopt and what to simplify.

| Document | Description |
|----------|-------------|
| [Architecture](./01-chatwoot-analysis/architecture.md) | Rails architecture, service objects, event system |
| [Database Schema](./01-chatwoot-analysis/database-schema.md) | Complete schema analysis, 60+ tables |
| [Frontend Patterns](./01-chatwoot-analysis/frontend-patterns.md) | Vue.js patterns, Vuex stores, components |
| [Complexity Assessment](./01-chatwoot-analysis/complexity-assessment.md) | What to keep, simplify, or remove |

### 2. Simplified Architecture
Our proposed architecture optimized for human operators.

| Document | Description |
|----------|-------------|
| [Core Models](./02-simplified-architecture/core-models.md) | 12 essential database models |
| [API Design](./02-simplified-architecture/api-design.md) | REST + WebSocket API specification |
| [Tech Stack](./02-simplified-architecture/tech-stack.md) | Svelte 5, SvelteKit, Tailwind, Prisma |

### 3. 28-Stage Roadmap
Progressive implementation from basic chat to production-ready multi-tenant platform.

| Document | Stages | Focus |
|----------|--------|-------|
| [Overview](./03-roadmap-28-stages/overview.md) | All | Summary and dependencies |
| [Phase 1: Foundation](./03-roadmap-28-stages/phase-1-foundation.md) | 1-4 | Basic UI, Auth, Database |
| [Phase 2: Core Chat](./03-roadmap-28-stages/phase-2-core-chat.md) | 5-10 | Conversations, Messages, Real-time |
| [Phase 3: Agent Experience](./03-roadmap-28-stages/phase-3-agent-exp.md) | 11-16 | Assignment, Canned Responses, Notes |
| [Phase 4-5: Contacts & Teams](./03-roadmap-28-stages/phase-4-5-contacts-teams.md) | 17-24 | Contact Management, Team Features |
| [Phase 6: Production](./03-roadmap-28-stages/phase-6-production.md) | 25-28 | Multi-tenancy, Roles, Security |

## Quick Reference: 28 Stages

| # | Stage | Description |
|---|-------|-------------|
| **Foundation** | | |
| 1 | Basic Chat Screen | Hardcoded messages, minimal layout |
| 2 | Project Structure | SvelteKit routing, layouts |
| 3 | Authentication | Login, sessions, protected routes |
| 4 | Database & API | PostgreSQL, Prisma, REST endpoints |
| **Core Chat** | | |
| 5 | Conversations List | Sidebar, status filters |
| 6 | Conversation Detail | Message history, bubbles |
| 7 | Send Messages | Composer, send, delivery status |
| 8 | Real-Time Updates | WebSocket for live messages |
| 9 | Status Management | Resolve, reopen, snooze |
| 10 | Contacts Basic | Contact profile, basic fields |
| **Agent Experience** | | |
| 11 | Assignment | Assign conversations to agents |
| 12 | Typing & Presence | Typing indicators, online status |
| 13 | Canned Responses | Quick replies with /commands |
| 14 | Private Notes | Internal notes between agents |
| 15 | Labels | Colored tags for categorization |
| 16 | Notifications | Alerts for new messages/assignments |
| **Contact Management** | | |
| 17 | Contact Notes | Persistent profile notes |
| 18 | Search & Filters | Search by name, email, phone |
| 19 | Custom Attributes | VIP, custom fields |
| 20 | Conversation History | Past conversations per contact |
| **Team Features** | | |
| 21 | Teams | Group agents into teams |
| 22 | Inboxes | Logical channels (API for external) |
| 23 | Priority Levels | Low, medium, high, urgent |
| 24 | Custom Views | Saved filters as reusable views |
| **Production** | | |
| 25 | Multi-Tenancy | Account as tenant root |
| 26 | Roles & Permissions | Admin vs Agent access control |
| 27 | CSAT | Customer satisfaction surveys |
| 28 | Production Readiness | Security, deploy, monitoring |

## Target Tech Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Frontend** | Svelte 5 + SvelteKit | Modern, fast, great DX |
| **Styling** | Tailwind CSS | Utility-first, consistent |
| **Backend** | SvelteKit API Routes | Unified codebase |
| **Database** | PostgreSQL | Robust, JSONB, full-text search |
| **ORM** | Prisma | Type-safe, great migrations |
| **Real-time** | WebSocket (native) | Live updates |
| **Auth** | Lucia or custom JWT | Session management |

## Getting Started

1. **Read the Analysis**: Start with [Chatwoot Analysis](./01-chatwoot-analysis/) to understand the reference implementation
2. **Review Architecture**: Check [Simplified Architecture](./02-simplified-architecture/) for our approach
3. **Follow Roadmap**: Implement stages sequentially from [Phase 1](./03-roadmap-28-stages/phase-1-foundation.md)

## Repository Purpose

This is a **documentation-only** repository. No implementation code lives here. The purpose is to:

1. Document thorough analysis of Chatwoot
2. Provide clear PRD for each feature
3. Guide implementation with user stories
4. Include code references from Chatwoot where helpful

---

**Created for**: Madriam Platform
**Target Repository**: `madriam/chat-platform` (implementation)
