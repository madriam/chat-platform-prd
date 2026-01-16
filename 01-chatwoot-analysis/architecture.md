# Chatwoot Architecture Analysis

## Overview

Chatwoot is a Ruby on Rails application with a Vue.js frontend. This document analyzes its architectural patterns to inform our simplified implementation.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Chatwoot Architecture                          │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │                        Frontend (Vue.js)                            │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │ │
│  │  │   Dashboard  │  │   Widget     │  │      Portal (Help)       │  │ │
│  │  │   (Agents)   │  │   (Embed)    │  │    (Knowledge Base)      │  │ │
│  │  └──────────────┘  └──────────────┘  └──────────────────────────┘  │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                  │                                       │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │                   API Layer (Rails Controllers)                     │ │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌──────────────┐  │ │
│  │  │ REST API   │  │ WebSocket  │  │  Webhooks  │  │ Platform API │  │ │
│  │  │ /api/v1/   │  │ ActionCable│  │  Inbound   │  │   (B2B)      │  │ │
│  │  └────────────┘  └────────────┘  └────────────┘  └──────────────┘  │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                  │                                       │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │                     Business Logic Layer                            │ │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌──────────────┐  │ │
│  │  │  Services  │  │  Builders  │  │   Jobs     │  │   Policies   │  │ │
│  │  └────────────┘  └────────────┘  └────────────┘  └──────────────┘  │ │
│  └────────────────────────────────────────────────────────────────────┘ │
│                                  │                                       │
│  ┌────────────────────────────────────────────────────────────────────┐ │
│  │                        Data Layer                                   │ │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌──────────────┐  │ │
│  │  │  Models    │  │   Redis    │  │ Sidekiq    │  │ PostgreSQL   │  │ │
│  │  │ (60+ AR)   │  │  (Cache)   │  │  (Queue)   │  │   (Data)     │  │ │
│  │  └────────────┘  └────────────┘  └────────────┘  └──────────────┘  │ │
│  └────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
```

## Rails Backend Structure

### Controller Organization

```
app/controllers/
├── api/
│   ├── v1/
│   │   └── accounts/                    # Account-scoped resources
│   │       ├── conversations_controller.rb
│   │       ├── messages_controller.rb
│   │       ├── contacts_controller.rb
│   │       ├── inboxes_controller.rb
│   │       ├── teams_controller.rb
│   │       ├── agents_controller.rb
│   │       ├── labels_controller.rb
│   │       ├── canned_responses_controller.rb
│   │       └── ... (40+ controllers)
│   └── v2/                              # Newer endpoints
├── platform/                            # B2B Platform API
├── public/                              # Public-facing API
└── widgets/                             # Widget-specific endpoints
```

### Key Controller Pattern

```ruby
# Chatwoot Reference: app/controllers/api/v1/accounts/conversations_controller.rb
class Api::V1::Accounts::ConversationsController < Api::V1::Accounts::BaseController
  before_action :conversation, except: [:index, :meta, :search, :filter, :create]
  before_action :contact_inbox, only: [:create]

  def index
    result = conversation_finder.perform
    @conversations = result[:conversations]
    @conversations_count = result[:count]
  end

  def show
    @messages = @conversation.messages.includes(:attachments, :sender, sender: { avatar_attachment: [:blob] })
  end

  def create
    @conversation = ConversationBuilder.new(
      params: conversation_params,
      contact_inbox: @contact_inbox
    ).perform
  end

  def update
    @conversation.update!(permitted_update_params)
  end

  def toggle_status
    @conversation.toggle_status
  end

  private

  def conversation_finder
    @conversation_finder ||= ConversationFinder.new(Current.user, params)
  end
end
```

### Service Objects Pattern

Chatwoot uses service objects for complex business logic:

```ruby
# Service Object Pattern
# Location: app/services/

# Example: ConversationFinder
class ConversationFinder
  attr_reader :current_user, :params

  def initialize(current_user, params)
    @current_user = current_user
    @params = params
  end

  def perform
    @conversations = filter_by_status
    @conversations = filter_by_inbox
    @conversations = filter_by_assignee
    @conversations = filter_by_labels
    @conversations = apply_pagination

    {
      conversations: @conversations,
      count: @conversations.count
    }
  end

  private

  def filter_by_status
    return conversations if params[:status].blank?
    conversations.where(status: params[:status])
  end
end
```

### Builder Pattern

For complex object creation:

```ruby
# Builder Pattern
# Location: app/builders/

class ConversationBuilder
  def initialize(params:, contact_inbox:)
    @params = params
    @contact_inbox = contact_inbox
  end

  def perform
    @conversation = @contact_inbox.conversations.create!(conversation_params)
    @conversation
  end

  private

  def conversation_params
    {
      account_id: @contact_inbox.inbox.account_id,
      inbox_id: @contact_inbox.inbox_id,
      contact_id: @contact_inbox.contact_id,
      status: determine_status
    }
  end
end
```

## Event System (Dispatcher)

Chatwoot uses a custom dispatcher for event-driven architecture:

```ruby
# Event Dispatcher Pattern
# Location: lib/events/dispatcher.rb

# Events are dispatched throughout the codebase:
Rails.configuration.dispatcher.dispatch(
  CONVERSATION_CREATED,
  Time.zone.now,
  conversation: conversation,
  performed_by: Current.user
)

# Listeners respond to events
# Location: lib/events/types.rb
CONVERSATION_CREATED = 'conversation.created'
CONVERSATION_RESOLVED = 'conversation.resolved'
CONVERSATION_UPDATED = 'conversation.updated'
MESSAGE_CREATED = 'message.created'
MESSAGE_UPDATED = 'message.updated'
CONTACT_CREATED = 'contact.created'
CONTACT_UPDATED = 'contact.updated'
```

## Real-Time with ActionCable

```ruby
# WebSocket Channels
# Location: app/channels/

class RoomChannel < ApplicationCable::Channel
  def subscribed
    ensure_authenticated
    stream_from "room_#{params[:pubsub_token]}"
  end
end

# Broadcasting messages
ActionCable.server.broadcast(
  "room_#{conversation.pubsub_token}",
  message.push_event_data
)
```

## Model Concerns (Mixins)

Chatwoot heavily uses concerns for shared behavior:

```ruby
# Location: app/models/concerns/

# Labelable - shared by Conversation, Contact
module Labelable
  extend ActiveSupport::Concern

  included do
    has_many :taggings, as: :taggable, dependent: :destroy_async
    has_many :labels, through: :taggings
  end

  def update_labels(label_names)
    labels = account.labels.where(title: label_names)
    self.labels = labels
  end
end

# AssignmentHandler - Conversation assignment logic
module AssignmentHandler
  def update_assignee(agent = nil)
    self.assignee = agent
    save!
  end
end
```

## Background Jobs (Sidekiq)

```ruby
# Location: app/jobs/

class SendReplyJob < ApplicationJob
  queue_as :default

  def perform(message_id)
    @message = Message.find_by(id: message_id)
    return if @message.nil?

    channel = @message.conversation.inbox.channel
    channel.send_message(@message)
  end
end
```

## API Authentication

### Agent Authentication (Dashboard)
```ruby
# JWT Token-based
class Api::V1::Accounts::BaseController < Api::BaseController
  before_action :authenticate_user!
  before_action :set_current_account

  private

  def set_current_account
    @current_account = Current.account = current_user.accounts.find(params[:account_id])
  end
end
```

### External API Authentication
```ruby
# Platform API - API Key based
class Platform::Api::V1::BaseController < ApplicationController
  before_action :authenticate_platform_app!

  private

  def authenticate_platform_app!
    platform_app_id = request.headers['api_access_token']
    @platform_app = PlatformApp.find_by!(access_token: platform_app_id)
  end
end
```

## Multi-Tenancy Model

Chatwoot uses Account as the tenant root:

```ruby
# Account is the tenant root
class Account < ApplicationRecord
  has_many :users, through: :account_users
  has_many :conversations
  has_many :contacts
  has_many :inboxes
  has_many :teams
  has_many :labels
  has_many :canned_responses
  # ... all resources scoped to account
end

# Controllers scope everything to account
class Api::V1::Accounts::BaseController
  before_action :set_current_account
  before_action :check_authorization

  def conversations
    Current.account.conversations
  end
end
```

## Key Architectural Decisions in Chatwoot

| Decision | Chatwoot Approach | Notes |
|----------|-------------------|-------|
| **Framework** | Rails + Vue.js | Monolith with SPA frontend |
| **Database** | PostgreSQL | JSONB for flexible attributes |
| **Real-time** | ActionCable (WebSocket) | Redis-backed PubSub |
| **Background Jobs** | Sidekiq | Redis queue |
| **File Storage** | ActiveStorage | S3-compatible |
| **Search** | PostgreSQL + Elasticsearch | Optional advanced search |
| **Multi-tenancy** | Account-scoped | Row-level isolation |
| **Authentication** | Devise + JWT | Session for web, JWT for API |

## Complexity Sources in Chatwoot

1. **Channel Abstraction**: 15+ channel types with polymorphic associations
2. **Enterprise Features**: Separate enterprise/ overlay directory
3. **Widget System**: Full client-side chat widget
4. **Help Center**: Complete knowledge base system
5. **Campaigns**: Marketing automation features
6. **Automation Rules**: Complex trigger-action system
7. **Captain AI**: Built-in AI assistant

## What We Can Learn

### Adopt
- Account-scoped multi-tenancy
- Service/Builder patterns for complex logic
- Event dispatcher for loose coupling
- JSONB for flexible attributes (custom_attributes)
- Label/tagging system

### Simplify
- Replace Vue.js with Svelte 5 (simpler reactivity)
- Replace Rails with SvelteKit (unified full-stack)
- Remove widget system entirely
- Remove channel abstraction (API-only inboxes)
- Remove enterprise overlay complexity

### Skip
- Help Center / Portal
- Campaigns / Marketing
- Complex automation rules
- Built-in AI (external via API)
- Multiple authentication providers

---

**Next**: [Database Schema Analysis](./database-schema.md)
