# API Specification: Tasks API v1

## Document Information
- **API Name:** Tasks API
- **Version:** 1.0
- **Author(s):** Alex Martinez
- **Date Created:** October 18, 2025
- **Last Updated:** October 18, 2025
- **Status:** In Review
- **Reviewers:** Jordan Kim, Riley Thompson
- **Stakeholders:** Product Team, Mobile Team, Integration Partners

---

## 1. Executive Summary

The Tasks API provides a RESTful interface for creating, managing, and organizing tasks within our productivity application. This API enables clients (web, mobile, third-party integrations) to perform full CRUD operations on tasks, organize them into projects, assign them to users, and track their completion status. The API supports filtering, sorting, pagination, and webhooks for real-time task updates.

**Key Points:**
- **API Type:** REST API
- **Base URL:** `https://api.taskflow.com/v1`
- **Authentication:** OAuth 2.0 with JWT tokens
- **Rate Limits:** 1000 requests per hour per API key (burst: 100 requests per minute)
- **SLA:** 99.9% uptime, < 200ms response time (p95)

---

## 2. Background & Context

### Problem Statement

Our current task management system lacks a public API, forcing third-party integrations to rely on web scraping or manual data entry. Internal mobile and web clients duplicate business logic for task management. Partners have requested API access for 18 months (47 formal requests). Without an API, we cannot support automation tools, integrations with project management platforms, or custom client applications.

### Current State

- Task management handled entirely by monolithic web application
- No external API access available
- Mobile apps use internal, undocumented endpoints
- No webhook support for real-time updates
- Business logic duplicated across clients

### Motivation

- **Partner Demand:** 47 API access requests from integration partners
- **Mobile Development:** Standardize interface for native mobile apps
- **Automation:** Enable workflow automation (Zapier, IFTTT)
- **Business Growth:** API access is paid feature tier ($50-200/month)
- **Competitive Pressure:** 95% of competing products offer APIs

---

## 3. Goals & Non-Goals

### Goals

1. **Provide Complete Task Management via API**
   - Full CRUD operations on tasks
   - Project organization
   - Assignment and collaboration features
   - Status tracking and updates

2. **Enable Third-Party Integrations**
   - Secure OAuth 2.0 authentication
   - Webhook support for real-time updates
   - Rate limiting to prevent abuse
   - Comprehensive documentation with examples

3. **Maintain High Performance and Reliability**
   - 99.9% uptime SLA
   - < 200ms response time (p95)
   - Support 10,000 requests per second at peak
   - Horizontal scalability

### Non-Goals

1. **File Attachments API** - Deferred to v1.1 (separate file management API)
2. **Comments API** - Phase 2 feature
3. **Custom Fields** - Not supporting user-defined fields in v1
4. **Batch Operations** - Single-item operations only in v1
5. **GraphQL Endpoint** - REST only for v1

### Success Metrics

| Metric | Baseline | Target | Timeline |
|--------|----------|--------|----------|
| API Adoption (Partners) | 0 | 25+ active integrations | 6 months |
| API Requests per Day | 0 | 1M+ requests | 3 months |
| Average Response Time (p95) | N/A | < 200ms | Launch |
| Error Rate | N/A | < 0.5% | Launch |
| API Uptime | N/A | 99.9%+ | Ongoing |

---

## 4. API Overview

### API Design Principles

- **RESTful Design:** Resource-oriented URLs, standard HTTP methods
- **JSON Format:** All requests and responses use JSON
- **Consistent Errors:** Standardized error response format
- **Versioning:** URL-based versioning (/v1/, /v2/, etc.)
- **Idempotency:** PUT and DELETE operations are idempotent

### Base URL

```
Production: https://api.taskflow.com/v1
Staging: https://api-staging.taskflow.com/v1
```

### Versioning Strategy

- **Strategy:** URL versioning (/v1/, /v2/)
- **Current Version:** v1
- **Support Policy:** Minimum 12 months support for deprecated versions
- **Breaking Changes:** Require new major version

### Request/Response Format

- **Content-Type:** `application/json`
- **Character Encoding:** UTF-8
- **Date Format:** ISO 8601 (YYYY-MM-DDTHH:mm:ssZ)
- **Pagination:** Cursor-based pagination
- **Timestamps:** UTC timezone for all timestamps

---

## 5. Authentication & Authorization

### Authentication Method

**OAuth 2.0 with JWT Access Tokens**

Clients must obtain an access token via OAuth 2.0 authorization code flow and include it in the Authorization header of all API requests.

**Token Format:**
```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### Authorization Scopes

| Scope | Description | Operations |
|-------|-------------|------------|
| `tasks:read` | Read access to tasks | GET operations |
| `tasks:write` | Create and update tasks | POST, PUT operations |
| `tasks:delete` | Delete tasks | DELETE operations |
| `projects:read` | Read access to projects | GET projects |
| `projects:write` | Manage projects | POST, PUT, DELETE projects |

### Obtaining Credentials

1. Register application at https://taskflow.com/developers/apps
2. Receive client_id and client_secret
3. Implement OAuth 2.0 authorization code flow
4. Exchange authorization code for access token
5. Include access token in API requests

**Token Expiration:** Access tokens expire after 1 hour. Use refresh tokens to obtain new access tokens.

---

## 6. API Endpoints

### Resource: Tasks

#### List Tasks

```http
GET /tasks
```

Retrieve a paginated list of tasks for the authenticated user.

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| status | string | No | Filter by status: `todo`, `in_progress`, `done` |
| project_id | string | No | Filter by project ID |
| assigned_to | string | No | Filter by assignee user ID |
| due_before | string | No | Filter tasks due before date (ISO 8601) |
| sort | string | No | Sort field and order: `created_at`, `-due_date` |
| limit | integer | No | Items per page (1-100, default: 20) |
| cursor | string | No | Pagination cursor from previous response |

**Request Example:**
```http
GET /tasks?status=in_progress&limit=20
Authorization: Bearer {access_token}
Accept: application/json
```

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "task_abc123",
      "title": "Complete API specification",
      "description": "Write comprehensive API spec for Tasks API",
      "status": "in_progress",
      "priority": "high",
      "due_date": "2025-10-25T17:00:00Z",
      "project_id": "proj_xyz789",
      "assigned_to": "user_123",
      "created_by": "user_456",
      "created_at": "2025-10-18T10:00:00Z",
      "updated_at": "2025-10-20T14:30:00Z",
      "completed_at": null
    }
  ],
  "pagination": {
    "next_cursor": "eyJpZCI6InRhc2tfYWJjMTIzIn0",
    "has_more": true,
    "total": 47
  }
}
```

**Response: 401 Unauthorized**
```json
{
  "error": {
    "code": "unauthorized",
    "message": "Invalid or expired access token",
    "documentation_url": "https://docs.taskflow.com/errors#unauthorized"
  }
}
```

---

#### Get Task

```http
GET /tasks/{task_id}
```

Retrieve a specific task by ID.

**Path Parameters:**
- `task_id` (string, required): Unique task identifier

**Response: 200 OK**

```json
{
  "id": "task_abc123",
  "title": "Complete API specification",
  "description": "Write comprehensive API spec for Tasks API",
  "status": "in_progress",
  "priority": "high",
  "due_date": "2025-10-25T17:00:00Z",
  "project_id": "proj_xyz789",
  "assigned_to": "user_123",
  "created_by": "user_456",
  "created_at": "2025-10-18T10:00:00Z",
  "updated_at": "2025-10-20T14:30:00Z",
  "completed_at": null,
  "tags": ["api", "documentation", "high-priority"]
}
```

**Response: 404 Not Found**

```json
{
  "error": {
    "code": "not_found",
    "message": "Task not found",
    "task_id": "task_abc123"
  }
}
```

---

#### Create Task

```http
POST /tasks
```

Create a new task.

**Request Body:**

```json
{
  "title": "Implement authentication endpoint",
  "description": "Build OAuth 2.0 token endpoint with JWT support",
  "status": "todo",
  "priority": "high",
  "due_date": "2025-11-01T17:00:00Z",
  "project_id": "proj_xyz789",
  "assigned_to": "user_789",
  "tags": ["api", "security", "authentication"]
}
```

**Field Validation:**

| Field | Type | Required | Validation |
|-------|------|----------|------------|
| title | string | Yes | 1-500 characters |
| description | string | No | Max 10,000 characters |
| status | enum | No | One of: `todo`, `in_progress`, `done` (default: `todo`) |
| priority | enum | No | One of: `low`, `medium`, `high`, `urgent` (default: `medium`) |
| due_date | string | No | ISO 8601 date, must be future date |
| project_id | string | No | Valid project ID |
| assigned_to | string | No | Valid user ID with project access |
| tags | array | No | Max 10 tags, each max 50 characters |

**Response: 201 Created**

```json
{
  "id": "task_def456",
  "title": "Implement authentication endpoint",
  "description": "Build OAuth 2.0 token endpoint with JWT support",
  "status": "todo",
  "priority": "high",
  "due_date": "2025-11-01T17:00:00Z",
  "project_id": "proj_xyz789",
  "assigned_to": "user_789",
  "created_by": "user_456",
  "created_at": "2025-10-23T09:00:00Z",
  "updated_at": "2025-10-23T09:00:00Z",
  "completed_at": null,
  "tags": ["api", "security", "authentication"]
}
```

**Response: 400 Bad Request**

```json
{
  "error": {
    "code": "validation_error",
    "message": "Request validation failed",
    "details": [
      {
        "field": "title",
        "message": "Title is required and must be 1-500 characters"
      },
      {
        "field": "due_date",
        "message": "Due date must be a future date"
      }
    ]
  }
}
```

---

#### Update Task

```http
PUT /tasks/{task_id}
```

Update an existing task. All fields are optional; only provided fields are updated.

**Request Body:**

```json
{
  "status": "done",
  "completed_at": "2025-10-23T15:30:00Z"
}
```

**Response: 200 OK**

[Returns updated task object]

---

#### Delete Task

```http
DELETE /tasks/{task_id}
```

Delete a task permanently.

**Response: 204 No Content**

[Empty response body]

**Response: 409 Conflict**

```json
{
  "error": {
    "code": "conflict",
    "message": "Cannot delete task with active subtasks. Delete subtasks first.",
    "subtask_count": 3
  }
}
```

---

## 7. Error Handling

### Error Response Format

```json
{
  "error": {
    "code": "error_code",
    "message": "Human-readable error message",
    "details": [],
    "request_id": "req_abc123",
    "documentation_url": "https://docs.taskflow.com/errors#error_code"
  }
}
```

### Error Codes

| HTTP Status | Error Code | Description | Action |
|-------------|------------|-------------|--------|
| 400 | `validation_error` | Request validation failed | Check request body against schema |
| 401 | `unauthorized` | Invalid or missing auth token | Obtain valid access token |
| 403 | `forbidden` | Insufficient permissions | Request appropriate scopes |
| 404 | `not_found` | Resource not found | Verify resource ID |
| 409 | `conflict` | Request conflicts with current state | Resolve conflict |
| 429 | `rate_limit_exceeded` | Too many requests | Wait and retry with backoff |
| 500 | `internal_error` | Internal server error | Contact support with request_id |
| 503 | `service_unavailable` | Service temporarily unavailable | Retry with exponential backoff |

---

## 8. Rate Limiting

### Rate Limit Policy

- **Standard Tier:** 1,000 requests per hour
- **Professional Tier:** 5,000 requests per hour
- **Enterprise Tier:** 20,000 requests per hour (custom limits available)
- **Burst Limit:** 100 requests per minute (all tiers)

### Rate Limit Headers

```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 987
X-RateLimit-Reset: 1635789600
X-RateLimit-Retry-After: 3600
```

### Exceeding Rate Limits

**Response: 429 Too Many Requests**

```json
{
  "error": {
    "code": "rate_limit_exceeded",
    "message": "Rate limit exceeded. Please retry after 3600 seconds.",
    "retry_after": 3600,
    "limit": 1000,
    "window": "1 hour"
  }
}
```

---

## 9. Webhooks

### Webhook Events

Webhooks notify your application when events occur in real-time.

**Supported Events:**

| Event | Description |
|-------|-------------|
| `task.created` | New task created |
| `task.updated` | Task updated |
| `task.deleted` | Task deleted |
| `task.completed` | Task marked as complete |
| `task.assigned` | Task assigned to user |

### Webhook Payload

```json
{
  "event": "task.updated",
  "timestamp": "2025-10-23T15:30:00Z",
  "data": {
    "id": "task_abc123",
    "title": "Complete API specification",
    "status": "done",
    "updated_fields": ["status", "completed_at"]
  }
}
```

### Webhook Security

Each webhook request includes an `X-Webhook-Signature` header with HMAC SHA-256 signature.

**Verification:**
```javascript
const crypto = require('crypto');
const signature = crypto
  .createHmac('sha256', webhookSecret)
  .update(JSON.stringify(payload))
  .digest('hex');
```

---

## 10. Performance Requirements

### Response Time Targets

| Endpoint Type | Target (p95) | Target (p99) |
|---------------|--------------|--------------|
| GET (single resource) | < 100ms | < 200ms |
| GET (list) | < 200ms | < 400ms |
| POST/PUT | < 300ms | < 500ms |
| DELETE | < 200ms | < 400ms |

### Throughput

- **Expected Load:** 5,000 requests per second average
- **Peak Load:** 10,000 requests per second
- **Concurrent Connections:** 50,000+

### Availability

- **SLA:** 99.9% uptime (< 43 minutes downtime per month)
- **Maintenance Windows:** Sundays 2-4 AM UTC (announced 7 days in advance)

---

## 11. Security Considerations

### Authentication Security

- **Token Expiration:** Access tokens expire after 1 hour
- **Refresh Tokens:** Valid for 30 days, automatically rotated
- **Token Storage:** Clients must store tokens securely (encrypted storage)
- **Revocation:** Tokens can be revoked via admin panel

### API Security

- **HTTPS Only:** All API requests must use HTTPS (TLS 1.2+)
- **Input Validation:** All input sanitized and validated server-side
- **SQL Injection Prevention:** Parameterized queries, no dynamic SQL
- **CORS:** Configurable allowed origins per application
- **Rate Limiting:** Prevents abuse and DDoS attacks

### Data Security

- **Encryption in Transit:** TLS 1.2+ for all connections
- **Encryption at Rest:** AES-256 encryption for stored data
- **PII Protection:** User data encrypted and access logged
- **Compliance:** GDPR and SOC2 Type II compliant

---

## 12. Testing Strategy

### API Testing

- **Contract Tests:** Validate all endpoints against OpenAPI spec
- **Integration Tests:** Full request/response cycle testing
- **Load Tests:** Simulate 10,000 requests per second
- **Security Tests:** OWASP API Security Top 10 checks

### Test Coverage

- All endpoints have automated tests
- All error scenarios tested
- All validation rules verified
- All authentication/authorization paths tested

---

## 13. Deployment & Versioning

### Deployment Strategy

- **Blue-Green Deployment:** Zero-downtime deployments
- **API Gateway:** AWS API Gateway for routing and rate limiting
- **Auto-Scaling:** Horizontal scaling based on request volume

### API Versioning

- **Current Version:** v1
- **Deprecation Policy:** 12-month notice before version retirement
- **Version in URL:** `/v1/`, `/v2/` for major versions
- **Breaking Changes:** Require new major version
- **Non-Breaking Changes:** Released in current version

---

## 14. Documentation

### Documentation Resources

- **API Reference:** https://docs.taskflow.com/api/v1
- **Getting Started Guide:** https://docs.taskflow.com/quickstart
- **Authentication Guide:** https://docs.taskflow.com/auth
- **Interactive API Explorer:** https://docs.taskflow.com/explorer

### Code Examples

**Python Example:**

```python
import requests

url = "https://api.taskflow.com/v1/tasks"
headers = {
    "Authorization": "Bearer YOUR_ACCESS_TOKEN",
    "Content-Type": "application/json"
}
data = {
    "title": "New task",
    "status": "todo",
    "priority": "high"
}

response = requests.post(url, json=data, headers=headers)
task = response.json()
print(f"Created task: {task['id']}")
```

**JavaScript Example:**

```javascript
const response = await fetch('https://api.taskflow.com/v1/tasks', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer YOUR_ACCESS_TOKEN',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    title: 'New task',
    status: 'todo',
    priority: 'high'
  })
});

const task = await response.json();
console.log(`Created task: ${task.id}`);
```

---

## 15. Timeline & Milestones

| Milestone | Description | Owner | Target Date | Status |
|-----------|-------------|-------|-------------|--------|
| API Design Complete | OpenAPI spec finalized | API Team | Oct 25, 2025 | In Progress |
| Authentication | OAuth 2.0 implementation | Backend | Nov 1, 2025 | Pending |
| Core Endpoints | Tasks CRUD operations | Backend | Nov 8, 2025 | Pending |
| Webhooks | Event notification system | Backend | Nov 15, 2025 | Pending |
| Documentation | API docs and examples | DevRel | Nov 20, 2025 | Pending |
| Testing | Load and security testing | QA | Nov 25, 2025 | Pending |
| Beta Release | Limited partner access | API Team | Dec 1, 2025 | Pending |
| GA Release | Public API launch | API Team | Dec 15, 2025 | Pending |

---

## 16. Risks & Mitigation

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| **Rate Limiting Too Restrictive** | Medium | Medium | Start conservative, monitor usage, adjust based on data |
| **Breaking Changes in v1** | High | Low | Thorough API design review, beta testing period |
| **Performance Issues at Scale** | High | Medium | Load testing, auto-scaling, caching strategy |
| **Security Vulnerabilities** | High | Low | Security audit, penetration testing, bug bounty program |

---

## 17. Appendix

### Glossary

- **Task:** A unit of work with title, description, status, and assignee
- **Project:** A collection of related tasks
- **OAuth 2.0:** Industry-standard protocol for authorization
- **JWT:** JSON Web Token used for secure token-based authentication
- **Rate Limiting:** Restriction on number of API requests per time period

### References

- [REST API Design Best Practices](https://restfulapi.net/)
- [OAuth 2.0 Specification](https://oauth.net/2/)
- [OpenAPI Specification](https://swagger.io/specification/)

---

## Change Log

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Oct 18, 2025 | Alex Martinez | Initial API specification for Tasks API v1 |

---

**Generated By:** Claude OpenSpec Skill v1.0
