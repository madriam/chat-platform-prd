# API Design - Simplified Architecture

## Overview

REST API with WebSocket for real-time updates. All endpoints are account-scoped for multi-tenancy.

## Base URL Structure

```
/api/v1/accounts/{accountId}/...
```

## Authentication

### Agent Authentication (Dashboard)
```
Authorization: Bearer <jwt_token>
```

### External API (Inboxes)
```
X-API-Key: <inbox_api_token>
```

## REST Endpoints

### Authentication

```yaml
POST /api/v1/auth/login
  Request:
    { "email": "agent@example.com", "password": "secret" }
  Response:
    { "token": "jwt...", "user": {...}, "accounts": [...] }

POST /api/v1/auth/logout
  Response:
    { "success": true }

GET /api/v1/auth/me
  Response:
    { "user": {...}, "accounts": [...] }
```

### Conversations

```yaml
GET /api/v1/accounts/{accountId}/conversations
  Query params:
    - status: open|resolved|pending|snoozed|all
    - assignee_id: number
    - inbox_id: number
    - team_id: number
    - labels: string (comma-separated)
    - page: number
    - per_page: number (default 25)
  Response:
    {
      "data": [...conversations],
      "meta": { "total": 100, "page": 1, "per_page": 25 }
    }

GET /api/v1/accounts/{accountId}/conversations/{id}
  Response:
    { "data": {...conversation, "messages": [...]} }

POST /api/v1/accounts/{accountId}/conversations
  Request:
    {
      "inbox_id": 1,
      "contact_id": 1,
      "status": "open",
      "assignee_id": null
    }
  Response:
    { "data": {...conversation} }

PATCH /api/v1/accounts/{accountId}/conversations/{id}
  Request:
    { "status": "resolved", "priority": "high" }
  Response:
    { "data": {...conversation} }

POST /api/v1/accounts/{accountId}/conversations/{id}/toggle_status
  Response:
    { "data": {...conversation} }

POST /api/v1/accounts/{accountId}/conversations/{id}/assignments
  Request:
    { "assignee_id": 5 }
  Response:
    { "data": {...conversation} }

POST /api/v1/accounts/{accountId}/conversations/{id}/labels
  Request:
    { "labels": ["vip", "urgent"] }
  Response:
    { "data": {...conversation} }
```

### Messages

```yaml
GET /api/v1/accounts/{accountId}/conversations/{conversationId}/messages
  Query params:
    - before: message_id (for pagination)
    - after: message_id
  Response:
    { "data": [...messages] }

POST /api/v1/accounts/{accountId}/conversations/{conversationId}/messages
  Request:
    {
      "content": "Hello!",
      "message_type": "outgoing",
      "private": false,
      "content_attributes": {}
    }
  Response:
    { "data": {...message} }

DELETE /api/v1/accounts/{accountId}/conversations/{conversationId}/messages/{id}
  Response:
    { "success": true }
```

### Contacts

```yaml
GET /api/v1/accounts/{accountId}/contacts
  Query params:
    - query: string (search)
    - page: number
    - per_page: number
  Response:
    { "data": [...contacts], "meta": {...} }

GET /api/v1/accounts/{accountId}/contacts/{id}
  Response:
    { "data": {...contact} }

POST /api/v1/accounts/{accountId}/contacts
  Request:
    {
      "name": "John Doe",
      "email": "john@example.com",
      "phone_number": "+1234567890",
      "custom_attributes": { "vip": true }
    }
  Response:
    { "data": {...contact} }

PATCH /api/v1/accounts/{accountId}/contacts/{id}
  Request:
    { "name": "John Smith" }
  Response:
    { "data": {...contact} }

GET /api/v1/accounts/{accountId}/contacts/{id}/conversations
  Response:
    { "data": [...conversations] }
```

### Contact Notes

```yaml
GET /api/v1/accounts/{accountId}/contacts/{contactId}/notes
  Response:
    { "data": [...notes] }

POST /api/v1/accounts/{accountId}/contacts/{contactId}/notes
  Request:
    { "content": "Customer prefers email communication" }
  Response:
    { "data": {...note} }

DELETE /api/v1/accounts/{accountId}/contacts/{contactId}/notes/{id}
  Response:
    { "success": true }
```

### Inboxes

```yaml
GET /api/v1/accounts/{accountId}/inboxes
  Response:
    { "data": [...inboxes] }

GET /api/v1/accounts/{accountId}/inboxes/{id}
  Response:
    { "data": {...inbox} }

POST /api/v1/accounts/{accountId}/inboxes
  Request:
    {
      "name": "WhatsApp API",
      "channel_type": "api",
      "webhook_url": "https://external.example.com/webhook"
    }
  Response:
    { "data": {...inbox, "api_token": "..."} }

PATCH /api/v1/accounts/{accountId}/inboxes/{id}
  Request:
    { "name": "New Name" }
  Response:
    { "data": {...inbox} }

POST /api/v1/accounts/{accountId}/inboxes/{id}/regenerate_token
  Response:
    { "data": {...inbox, "api_token": "new_token"} }
```

### Inbox Members

```yaml
GET /api/v1/accounts/{accountId}/inboxes/{inboxId}/members
  Response:
    { "data": [...users] }

POST /api/v1/accounts/{accountId}/inboxes/{inboxId}/members
  Request:
    { "user_ids": [1, 2, 3] }
  Response:
    { "success": true }

DELETE /api/v1/accounts/{accountId}/inboxes/{inboxId}/members
  Request:
    { "user_ids": [1] }
  Response:
    { "success": true }
```

### Teams

```yaml
GET /api/v1/accounts/{accountId}/teams
  Response:
    { "data": [...teams] }

POST /api/v1/accounts/{accountId}/teams
  Request:
    { "name": "Support", "description": "Support team" }
  Response:
    { "data": {...team} }

PATCH /api/v1/accounts/{accountId}/teams/{id}
  Request:
    { "name": "Customer Support" }
  Response:
    { "data": {...team} }

DELETE /api/v1/accounts/{accountId}/teams/{id}
  Response:
    { "success": true }
```

### Team Members

```yaml
GET /api/v1/accounts/{accountId}/teams/{teamId}/members
  Response:
    { "data": [...users] }

POST /api/v1/accounts/{accountId}/teams/{teamId}/members
  Request:
    { "user_ids": [1, 2, 3] }
  Response:
    { "success": true }

DELETE /api/v1/accounts/{accountId}/teams/{teamId}/members
  Request:
    { "user_ids": [1] }
  Response:
    { "success": true }
```

### Agents (Users)

```yaml
GET /api/v1/accounts/{accountId}/agents
  Response:
    { "data": [...agents] }

POST /api/v1/accounts/{accountId}/agents
  Request:
    {
      "email": "agent@example.com",
      "name": "New Agent",
      "role": "agent"
    }
  Response:
    { "data": {...agent} }

PATCH /api/v1/accounts/{accountId}/agents/{id}
  Request:
    { "role": "administrator" }
  Response:
    { "data": {...agent} }

DELETE /api/v1/accounts/{accountId}/agents/{id}
  Response:
    { "success": true }
```

### Labels

```yaml
GET /api/v1/accounts/{accountId}/labels
  Response:
    { "data": [...labels] }

POST /api/v1/accounts/{accountId}/labels
  Request:
    { "title": "VIP", "color": "#FF0000", "description": "VIP customers" }
  Response:
    { "data": {...label} }

PATCH /api/v1/accounts/{accountId}/labels/{id}
  Request:
    { "color": "#00FF00" }
  Response:
    { "data": {...label} }

DELETE /api/v1/accounts/{accountId}/labels/{id}
  Response:
    { "success": true }
```

### Canned Responses

```yaml
GET /api/v1/accounts/{accountId}/canned_responses
  Query params:
    - search: string
  Response:
    { "data": [...cannedResponses] }

POST /api/v1/accounts/{accountId}/canned_responses
  Request:
    { "short_code": "hello", "content": "Hello! How can I help you today?" }
  Response:
    { "data": {...cannedResponse} }

PATCH /api/v1/accounts/{accountId}/canned_responses/{id}
  Request:
    { "content": "Hi there! How can I assist?" }
  Response:
    { "data": {...cannedResponse} }

DELETE /api/v1/accounts/{accountId}/canned_responses/{id}
  Response:
    { "success": true }
```

### Custom Filters

```yaml
GET /api/v1/accounts/{accountId}/custom_filters
  Query params:
    - filter_type: conversation|contact
  Response:
    { "data": [...customFilters] }

POST /api/v1/accounts/{accountId}/custom_filters
  Request:
    {
      "name": "Urgent Open",
      "filter_type": "conversation",
      "query": {
        "status": "open",
        "priority": "urgent"
      }
    }
  Response:
    { "data": {...customFilter} }

DELETE /api/v1/accounts/{accountId}/custom_filters/{id}
  Response:
    { "success": true }
```

## External API (Inbox API)

For external gateways (WhatsApp, AI agents) to interact with the platform.

```yaml
# Authentication: X-API-Key header with inbox API token

POST /api/v1/inboxes/{api_token}/conversations
  Description: Create or get conversation for contact
  Request:
    {
      "source_id": "+5511999999999",  # External identifier
      "contact": {
        "name": "John Doe",
        "phone_number": "+5511999999999",
        "email": "john@example.com"
      }
    }
  Response:
    { "data": {...conversation, "contact": {...}} }

POST /api/v1/inboxes/{api_token}/conversations/{uuid}/messages
  Description: Send message from external system
  Request:
    {
      "content": "Hello from WhatsApp",
      "message_type": "incoming",
      "source_id": "external_message_id",
      "attachments": [
        {
          "file_type": "image",
          "external_url": "https://..."
        }
      ]
    }
  Response:
    { "data": {...message} }

GET /api/v1/inboxes/{api_token}/conversations/{uuid}
  Description: Get conversation details
  Response:
    { "data": {...conversation, "messages": [...]} }

POST /api/v1/inboxes/{api_token}/conversations/{uuid}/handoff
  Description: Request human handoff (for AI agents)
  Request:
    {
      "reason": "Customer requested human support",
      "context": "Previous conversation summary..."
    }
  Response:
    { "data": {...conversation, "status": "open"} }

PATCH /api/v1/inboxes/{api_token}/messages/{source_id}/status
  Description: Update message status
  Request:
    { "status": "delivered" }  # or "read"
  Response:
    { "success": true }
```

## WebSocket API

### Connection
```javascript
const ws = new WebSocket('wss://api.example.com/cable');

// Authenticate
ws.send(JSON.stringify({
  command: 'subscribe',
  identifier: JSON.stringify({
    channel: 'RoomChannel',
    pubsub_token: 'user_pubsub_token'
  })
}));
```

### Events (Server → Client)

```typescript
// New message
{
  "event": "message.created",
  "data": {
    "message": {...},
    "conversation": {...}
  }
}

// Message updated (status change, edit)
{
  "event": "message.updated",
  "data": {
    "message": {...}
  }
}

// Conversation updated
{
  "event": "conversation.updated",
  "data": {
    "conversation": {...},
    "changes": ["status", "assignee_id"]
  }
}

// Conversation created
{
  "event": "conversation.created",
  "data": {
    "conversation": {...}
  }
}

// Typing indicator
{
  "event": "conversation.typing_on",
  "data": {
    "conversation_id": 123,
    "user": {...},
    "is_private": false
  }
}

// Typing stopped
{
  "event": "conversation.typing_off",
  "data": {
    "conversation_id": 123,
    "user": {...}
  }
}

// Presence update
{
  "event": "user.presence",
  "data": {
    "user_id": 5,
    "availability": "online"
  }
}

// Notification
{
  "event": "notification.created",
  "data": {
    "notification": {...}
  }
}
```

### Events (Client → Server)

```typescript
// Typing indicator
{
  "command": "message",
  "identifier": {...},
  "data": JSON.stringify({
    "action": "typing_on",
    "conversation_id": 123,
    "is_private": false
  })
}

// Mark as read
{
  "command": "message",
  "identifier": {...},
  "data": JSON.stringify({
    "action": "mark_read",
    "conversation_id": 123
  })
}

// Update presence
{
  "command": "message",
  "identifier": {...},
  "data": JSON.stringify({
    "action": "presence",
    "availability": "online"
  })
}
```

## Error Responses

```typescript
// 400 Bad Request
{
  "error": "validation_error",
  "message": "Validation failed",
  "details": {
    "email": ["is required", "must be valid email"]
  }
}

// 401 Unauthorized
{
  "error": "unauthorized",
  "message": "Invalid or expired token"
}

// 403 Forbidden
{
  "error": "forbidden",
  "message": "You don't have permission to access this resource"
}

// 404 Not Found
{
  "error": "not_found",
  "message": "Resource not found"
}

// 422 Unprocessable Entity
{
  "error": "unprocessable_entity",
  "message": "Could not process request"
}

// 500 Internal Server Error
{
  "error": "internal_error",
  "message": "An unexpected error occurred"
}
```

## Rate Limiting

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640995200
```

When exceeded:
```
HTTP 429 Too Many Requests
{
  "error": "rate_limit_exceeded",
  "message": "Rate limit exceeded. Retry after 60 seconds",
  "retry_after": 60
}
```

## Pagination

```typescript
// Request
GET /api/v1/accounts/1/conversations?page=2&per_page=25

// Response
{
  "data": [...],
  "meta": {
    "total": 250,
    "page": 2,
    "per_page": 25,
    "total_pages": 10
  }
}
```

## Webhooks (Outbound)

When configured on inbox, platform sends webhooks:

```typescript
POST {inbox.webhook_url}
Content-Type: application/json
X-Signature: sha256=...

{
  "event": "message.created",
  "timestamp": "2024-01-15T10:30:00Z",
  "data": {
    "message": {...},
    "conversation": {...},
    "contact": {...}
  }
}
```

Events:
- `message.created` - New message (for sending to channel)
- `message.updated` - Message status changed
- `conversation.created` - New conversation
- `conversation.status_changed` - Status changed
- `conversation.assigned` - Agent assigned

---

**Next**: [Tech Stack](./tech-stack.md)
