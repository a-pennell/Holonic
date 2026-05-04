# Holon
## API Specification

**Style:** REST  
**Base URL:** `/api/v1`  
**Auth:** Session cookie (Auth.js, database strategy). All endpoints require authentication unless marked **public**.  
**Format:** JSON request and response bodies. `Content-Type: application/json`.  
**Errors:** Standard shape for all error responses (see §Error Format).

---

## Error Format

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Holon not found or not visible to you."
  }
}
```

**Error codes used throughout:**

| Code | HTTP Status | Meaning |
|---|---|---|
| `UNAUTHORIZED` | 401 | Not logged in |
| `FORBIDDEN` | 403 | Logged in but not permitted |
| `NOT_FOUND` | 404 | Resource doesn't exist or isn't visible |
| `CONFLICT` | 409 | Duplicate or constraint violation |
| `UNPROCESSABLE` | 422 | Validation failure |
| `RATE_LIMITED` | 429 | Rate limit exceeded |
| `SERVER_ERROR` | 500 | Unexpected error |

---

## Auth

### POST /auth/register

Create a new account. On success, issues a session cookie.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "••••••••",
  "name": "Maya Goldstein"
}
```

**Response `201`:**
```json
{
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "name": "Maya Goldstein"
  }
}
```

**Errors:** `409` if email already registered. `422` if password < 8 chars or email invalid.

---

### POST /auth/login

**Request:**
```json
{
  "email": "user@example.com",
  "password": "••••••••"
}
```

**Response `200`:**
```json
{
  "user": { "id": "uuid", "email": "user@example.com", "name": "Maya Goldstein" }
}
```

Sets `Set-Cookie: session=...; HttpOnly; SameSite=Lax; Secure`.

**Errors:** `401` for invalid credentials (use same message for both wrong email and wrong password — don't distinguish).

---

### POST /auth/logout

Invalidates the current session.

**Response `204`:** No body.

---

### POST /auth/reset-password/request

**Request:**
```json
{ "email": "user@example.com" }
```

**Response `204`:** Always 204 regardless of whether the email exists (prevents enumeration).

Sends a reset link to the email if the account exists. Token expires in 1 hour.

---

### POST /auth/reset-password/confirm

**Request:**
```json
{
  "token": "reset-token-from-email",
  "password": "new-password"
}
```

**Response `200`:**
```json
{ "message": "Password updated." }
```

**Errors:** `422` if token is expired or invalid.

---

## Current User

### GET /users/me

Returns the current user's account and preferences.

**Response `200`:**
```json
{
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "name": "Maya Goldstein",
    "createdAt": "2026-05-03T12:00:00Z"
  },
  "preferences": {
    "stealthMode": false,
    "discoverable": true,
    "emailDigest": "none"
  },
  "identityHolonId": "uuid-or-null"
}
```

`identityHolonId` is the `person` holon created for this user, or `null` if onboarding hasn't created one yet.

---

### PATCH /users/me

Update name and/or preferences.

**Request** (all fields optional):
```json
{
  "name": "Maya G.",
  "preferences": {
    "stealthMode": false,
    "discoverable": true,
    "emailDigest": "weekly"
  }
}
```

**Response `200`:** Same shape as `GET /users/me`.

---

## Holons

### GET /holons/:id

Fetch a single holon. Returns `404` if not found or not visible to the requesting user.

**Response `200`:**
```json
{
  "holon": {
    "id": "uuid",
    "type": "person",
    "name": "Maya Goldstein",
    "description": "Regenerative designer and land steward.",
    "avatarUrl": null,
    "tags": ["ecology", "design", "cooperative-housing"],
    "visibility": "friends",
    "createdBy": "user-uuid",
    "createdAt": "2026-05-03T12:00:00Z",
    "updatedAt": "2026-05-03T12:00:00Z",
    "metadata": {
      "roles": ["designer", "land steward"],
      "location": "Asheville, NC",
      "website": "https://maya.example.com"
    }
  }
}
```

---

### POST /holons

Create a new holon.

**Request:**
```json
{
  "type": "community",
  "name": "Asheville Commons",
  "description": "A cooperative housing community in WNC.",
  "tags": ["housing", "cooperative", "western-nc"],
  "visibility": "public",
  "metadata": {
    "location": "Asheville, NC",
    "website": "https://ashevillecommons.example.com"
  }
}
```

`type` and `name` are required. All other fields optional.

**Response `201`:**
```json
{
  "holon": { /* full holon object */ }
}
```

---

### PATCH /holons/:id

Update a holon. Only the creator can update. Partial updates — include only the fields to change.

**Request** (all fields optional):
```json
{
  "name": "Asheville Commons Cooperative",
  "description": "Updated description.",
  "tags": ["housing", "cooperative"],
  "visibility": "public",
  "metadata": { "website": "https://new-url.example.com" }
}
```

**Response `200`:**
```json
{
  "holon": { /* full updated holon object */ }
}
```

**Errors:** `403` if not the creator. `404` if not found.

---

### DELETE /holons/:id

Soft-delete a holon (sets `deleted_at`). Cascades to relationships. Only the creator can delete.

**Response `204`:** No body.

**Errors:** `403` if not the creator.

---

### GET /holons/mine

All holons created by the current user, including soft-deleted ones within the 30-day recovery window.

**Query params:**
- `type` — filter by holon type (e.g. `?type=community`)
- `includeDeleted=true` — include soft-deleted holons (default false)

**Response `200`:**
```json
{
  "holons": [ /* array of holon objects */ ]
}
```

---

## Field (Neighborhood)

This is the core read endpoint. It powers the field renderer.

### GET /field/:anchorId

Fetch the neighborhood subgraph for a given anchor holon, filtered by the requesting user's visibility permissions.

**Query params:**

| Param | Default | Notes |
|---|---|---|
| `lens` | `identity` | Active lens name. Used to compute edge weights returned for simulation. |
| `depth` | `2` | k-hop depth. Max `3`. Logged-out visitors capped at `1`. |
| `zoomLevel` | `1.0` | Used to determine whether to return clustered meta-nodes or individual nodes. |

**Response `200`:**
```json
{
  "anchor": { /* full holon object */ },
  "nodes": [
    {
      "id": "uuid",
      "type": "community",
      "name": "Rewilding Circle",
      "visibility": "public",
      "tags": ["ecology", "land"],
      "avatarUrl": null,
      "depth": 1
    }
  ],
  "edges": [
    {
      "id": "uuid",
      "sourceId": "anchor-uuid",
      "targetId": "node-uuid",
      "type": "member_of",
      "weight": 0.8,
      "direction": "bi",
      "status": "confirmed",
      "role": null,
      "context": null,
      "lensWeight": 1.2
    }
  ],
  "meta": {
    "totalNodesInGraph": 847,
    "returnedNodes": 34,
    "depth": 2,
    "lens": "identity"
  }
}
```

`lensWeight` is a multiplier applied to `weight` by the lens engine on the server. The simulation worker multiplies `weight * lensWeight` as its effective edge tension value.

**Visibility note:** Nodes and edges the requesting user cannot see are silently omitted. The field doesn't tell the client that nodes were filtered — it simply doesn't include them.

**Stealth mode:** Users in stealth mode never appear as nodes in another user's field, even if they have a confirmed relationship with the anchor.

**Errors:** `404` if the anchor doesn't exist or isn't visible to the requesting user. `403` if depth > 1 requested by a logged-out visitor.

---

## Relationships

### POST /relationships

Create a new relationship.

**Request:**
```json
{
  "sourceId": "uuid",
  "targetId": "uuid",
  "type": "member_of",
  "weight": 0.7,
  "visibility": "friends",
  "role": "founding-member",
  "context": null
}
```

`sourceId`, `targetId`, and `type` are required. `weight` defaults to `0.5`.

**Logic:**
- If `type` requires consent (`member_of`, `collaborates_with`), the relationship is created with `status: "pending"` and a `relationship_request` notification is sent to the owner of `targetId`.
- If `type` does not require consent, `status` is set to `"confirmed"` immediately.
- The requesting user must own or have edit access to `sourceId`.

**Response `201`:**
```json
{
  "relationship": {
    "id": "uuid",
    "sourceId": "uuid",
    "targetId": "uuid",
    "type": "member_of",
    "weight": 0.7,
    "direction": "bi",
    "visibility": "friends",
    "status": "pending",
    "role": "founding-member",
    "context": null,
    "createdBy": "user-uuid",
    "confirmedBy": null,
    "createdAt": "2026-05-03T12:00:00Z"
  }
}
```

**Errors:** `409` if an identical relationship already exists. `422` if type is invalid for the given source/target combination. `403` if the requesting user doesn't own `sourceId`. `422` if `sourceId == targetId`.

---

### PATCH /relationships/:id

Update a relationship's weight, visibility, role, or context. Only the creator can update. Changing `type` to a consent-required type resets `status` to `pending` and re-sends a consent notification.

**Request** (all fields optional):
```json
{
  "weight": 0.9,
  "visibility": "public",
  "role": "elder",
  "context": "ceremonial"
}
```

**Response `200`:**
```json
{
  "relationship": { /* updated relationship object */ }
}
```

---

### DELETE /relationships/:id

Remove a relationship permanently. For bidirectional types, either party may delete. For unidirectional types, only the creator may delete.

**Response `204`:** No body.

---

### POST /relationships/:id/confirm

Confirm a pending relationship request. The requesting user must be the owner of the `targetId` holon.

**Response `200`:**
```json
{
  "relationship": { /* relationship with status: "confirmed" */ }
}
```

Sends a `relationship_confirmed` notification to the original creator.

**Errors:** `403` if the requesting user is not the target holon's owner. `409` if already confirmed.

---

### POST /relationships/:id/decline

Decline a pending relationship request. The requesting user must be the owner of the `targetId` holon.

**Response `204`:** No body. The relationship record is deleted. No notification is sent to the creator.

**Errors:** `403` if the requesting user is not the target holon's owner.

---

### GET /relationships/pending

Get all pending relationship requests directed at holons owned by the current user.

**Response `200`:**
```json
{
  "relationships": [
    {
      "id": "uuid",
      "sourceId": "uuid",
      "sourceName": "Rewilding Circle",
      "sourceType": "community",
      "targetId": "uuid",
      "targetName": "Maya Goldstein",
      "type": "member_of",
      "weight": 0.7,
      "createdBy": "user-uuid",
      "createdAt": "2026-05-03T12:00:00Z"
    }
  ]
}
```

---

## Search

### GET /search

Full-text search over holons. Returns holons visible to the requesting user.

**Query params:**

| Param | Required | Notes |
|---|---|---|
| `q` | Yes | Search term (min 2 chars) |
| `types` | No | Comma-separated type filter: `?types=community,person` |
| `limit` | No | Default 20, max 50 |

**Response `200`:**
```json
{
  "results": [
    {
      "id": "uuid",
      "type": "community",
      "name": "Asheville Commons",
      "description": "A cooperative housing community.",
      "tags": ["housing", "cooperative"],
      "visibility": "public",
      "rank": 0.87
    }
  ],
  "total": 3
}
```

Visibility filtering is applied after the PostgreSQL full-text search — private holons the user cannot see are excluded from results. The `total` field reflects the visible count, not the raw DB count.

---

## Snapshots

### POST /snapshots

Create a snapshot of the current field state. The client sends the fully-rendered, visibility-filtered state (nodes and edges already filtered before they reached the client).

**Request:**
```json
{
  "anchorId": "uuid",
  "activeLens": "values",
  "camera": { "x": 120.5, "y": -45.0, "zoom": 1.4 },
  "nodes": [ /* array of node objects as returned by GET /field */ ],
  "edges": [ /* array of edge objects as returned by GET /field */ ]
}
```

**Response `201`:**
```json
{
  "snapshot": {
    "id": "uuid",
    "token": "Xk9mP2qRvLwN4tYjBs8c",
    "url": "/s/Xk9mP2qRvLwN4tYjBs8c",
    "createdAt": "2026-05-03T12:00:00Z"
  }
}
```

---

### GET /snapshots/:token

**Public — no authentication required.**

Fetch a snapshot for rendering. Returns the frozen node/edge data stored at creation time.

**Response `200`:**
```json
{
  "snapshot": {
    "id": "uuid",
    "anchorId": "uuid",
    "activeLens": "values",
    "camera": { "x": 120.5, "y": -45.0, "zoom": 1.4 },
    "nodes": [ /* frozen node objects */ ],
    "edges": [ /* frozen edge objects */ ],
    "createdAt": "2026-05-03T12:00:00Z"
  }
}
```

**Errors:** `404` if token doesn't exist.

---

## Notifications

### GET /notifications

Get the current user's unread notifications.

**Response `200`:**
```json
{
  "notifications": [
    {
      "id": "uuid",
      "type": "relationship_request",
      "relationship": {
        "id": "uuid",
        "sourceId": "uuid",
        "sourceName": "Rewilding Circle",
        "sourceType": "community",
        "targetId": "uuid",
        "targetName": "Maya Goldstein",
        "type": "member_of"
      },
      "read": false,
      "createdAt": "2026-05-03T12:00:00Z"
    }
  ],
  "unreadCount": 1
}
```

---

### POST /notifications/:id/read

Mark a notification as read.

**Response `204`:** No body.

---

## Layout Hints

### PUT /layout/:anchorId

Save the current user's layout hints for a given anchor's field. Called periodically as the user adjusts node positions.

**Request:**
```json
{
  "hints": [
    { "holonId": "uuid", "x": 234.5, "y": -112.0 },
    { "holonId": "uuid", "x": -88.0, "y": 330.1 }
  ]
}
```

**Response `204`:** No body. Upserts all hints in a single transaction.

---

### GET /layout/:anchorId

Fetch saved layout hints for the current user for a given anchor.

**Response `200`:**
```json
{
  "hints": [
    { "holonId": "uuid", "x": 234.5, "y": -112.0 },
    { "holonId": "uuid", "x": -88.0, "y": 330.1 }
  ]
}
```

Returns an empty array if no hints have been saved. The simulation uses these as initial positions only — the physics engine overrides them once running.

---

## Rate Limits

| Endpoint group | Limit |
|---|---|
| Auth (login, register, reset) | 10 requests / 15 min per IP |
| POST /relationships | 20 requests / day per user (anti-spam) |
| GET /field | 120 requests / min per user |
| GET /search | 60 requests / min per user |
| POST /snapshots | 30 requests / hour per user |
| All other endpoints | 300 requests / min per user |

Return `429` with a `Retry-After` header when a limit is exceeded.

---

## Lens Weight Computation (Server-Side)

`GET /field` applies lens weighting to edges before returning them. Each edge gets a `lensWeight` multiplier. The simulation worker multiplies `weight * lensWeight` to get the effective edge tension.

Built-in lens configurations:

```typescript
const lensEdgeWeights: Record<string, (edge: RelationshipRow, nodes: Map<string, HolonRow>) => number> = {
  identity: () => 1.0,

  people: (edge, nodes) => {
    const isPerson = (id: string) => nodes.get(id)?.type === 'person';
    if (isPerson(edge.sourceId) || isPerson(edge.targetId)) return 1.5;
    if (edge.type === 'contains') return 0.6;
    return 0.8;
  },

  values: (edge, nodes) => {
    const isValue = (id: string) => nodes.get(id)?.type === 'value';
    if (isValue(edge.sourceId) || isValue(edge.targetId)) return 1.7;
    if (edge.type === 'member_of') return 0.7;
    return 0.9;
  },
};
```

Full lens configurations are in `04_force_tuning_and_interaction_feel.md` §6.

---

## Endpoint Summary

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/auth/register` | — | Create account |
| POST | `/auth/login` | — | Login |
| POST | `/auth/logout` | ✓ | Logout |
| POST | `/auth/reset-password/request` | — | Request reset email |
| POST | `/auth/reset-password/confirm` | — | Confirm reset |
| GET | `/users/me` | ✓ | Current user + preferences |
| PATCH | `/users/me` | ✓ | Update name / preferences |
| GET | `/holons/:id` | optional | Fetch one holon |
| POST | `/holons` | ✓ | Create holon |
| PATCH | `/holons/:id` | ✓ | Update holon |
| DELETE | `/holons/:id` | ✓ | Soft-delete holon |
| GET | `/holons/mine` | ✓ | All user's holons |
| GET | `/field/:anchorId` | optional | Neighborhood subgraph |
| POST | `/relationships` | ✓ | Create relationship |
| PATCH | `/relationships/:id` | ✓ | Update relationship |
| DELETE | `/relationships/:id` | ✓ | Remove relationship |
| POST | `/relationships/:id/confirm` | ✓ | Confirm pending |
| POST | `/relationships/:id/decline` | ✓ | Decline pending |
| GET | `/relationships/pending` | ✓ | Pending requests |
| GET | `/search` | optional | Full-text search |
| POST | `/snapshots` | ✓ | Create snapshot |
| GET | `/snapshots/:token` | — | Fetch snapshot (public) |
| GET | `/notifications` | ✓ | Unread notifications |
| POST | `/notifications/:id/read` | ✓ | Mark read |
| PUT | `/layout/:anchorId` | ✓ | Save layout hints |
| GET | `/layout/:anchorId` | ✓ | Fetch layout hints |
