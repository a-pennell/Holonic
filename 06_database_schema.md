# Holon
## Database Schema

**Stack:** PostgreSQL 16+  
**Decisions:** See `00_full_prd.md` §21 and the architectural decisions in the pre-build assessment.

---

## Design Notes

- All primary keys are UUID. Use `gen_random_uuid()` (pgcrypto) or `uuid_generate_v4()`.
- Holons use soft delete (`deleted_at`). Relationships are hard-deleted but holons are tombstoned for 30 days.
- Visibility filtering is enforced **server-side in the application layer**, not via row-level security. RLS can be added later as a defense-in-depth layer once the visibility rules stabilize.
- Full-text search uses PostgreSQL `tsvector` with a generated column — no external search service needed at MVP scale.
- k-hop neighborhood traversal uses recursive CTEs. The application enforces a depth cap before issuing the query.
- Sessions are managed by Auth.js using its database adapter schema.

---

## Schema

### Extensions

```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
```

---

### users

```sql
CREATE TABLE users (
  id           UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
  email        TEXT        NOT NULL UNIQUE,
  password_hash TEXT       NOT NULL,
  name         TEXT        NOT NULL,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

### user_preferences

One row per user, created at registration with defaults.

```sql
CREATE TABLE user_preferences (
  user_id       UUID    PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
  stealth_mode  BOOLEAN NOT NULL DEFAULT FALSE,
  discoverable  BOOLEAN NOT NULL DEFAULT TRUE,
  email_digest  TEXT    NOT NULL DEFAULT 'none'
    CHECK (email_digest IN ('none', 'daily', 'weekly'))
);
```

---

### holons

```sql
CREATE TABLE holons (
  id          UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
  type        TEXT        NOT NULL
    CHECK (type IN (
      'person', 'project', 'idea', 'place',
      'community', 'organization', 'event',
      'document', 'value', 'movement'
    )),
  name        TEXT        NOT NULL CHECK (char_length(name) <= 120),
  description TEXT        CHECK (char_length(description) <= 500),
  avatar_url  TEXT,
  tags        TEXT[]      NOT NULL DEFAULT '{}',
  visibility  TEXT        NOT NULL DEFAULT 'private'
    CHECK (visibility IN ('public', 'friends', 'members', 'restricted', 'private')),
  created_by  UUID        NOT NULL REFERENCES users(id),
  deleted_at  TIMESTAMPTZ,            -- soft delete; NULL = active
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

**Full-text search column** (generated, stored):

```sql
ALTER TABLE holons ADD COLUMN search_vector tsvector
  GENERATED ALWAYS AS (
    setweight(to_tsvector('english', coalesce(name, '')), 'A') ||
    setweight(to_tsvector('english', coalesce(description, '')), 'B') ||
    setweight(to_tsvector('english', coalesce(array_to_string(tags, ' '), '')), 'C')
  ) STORED;
```

---

### holon_metadata

Type-specific fields stored as JSONB. One row per holon, created alongside the holon.

```sql
CREATE TABLE holon_metadata (
  holon_id UUID PRIMARY KEY REFERENCES holons(id) ON DELETE CASCADE,
  data     JSONB NOT NULL DEFAULT '{}'
);
```

Expected shapes per type — validated in the application layer, not the DB:

```
person:       { roles?: string[], location?: string, website?: string }
community:    { location?: string, website?: string, founded_at?: string }
organization: { location?: string, website?: string, founded_at?: string }
event:        { start_at?: string, end_at?: string, location?: string }
place:        { coordinates?: [number, number], address?: string, region?: string }
project:      { status?: 'active' | 'paused' | 'complete' }
```

---

### relationships

The edge table. Both directed and bidirectional edges are stored as a single row; the `direction` column controls interpretation.

```sql
CREATE TABLE relationships (
  id           UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
  source_id    UUID         NOT NULL REFERENCES holons(id) ON DELETE CASCADE,
  target_id    UUID         NOT NULL REFERENCES holons(id) ON DELETE CASCADE,
  type         TEXT         NOT NULL
    CHECK (type IN (
      'contains', 'member_of', 'contributes_to', 'relates_to',
      'inspired_by', 'located_in', 'evolves_into',
      'overlaps_with', 'collaborates_with'
    )),
  weight       NUMERIC(4,3) NOT NULL DEFAULT 0.500
    CHECK (weight >= 0 AND weight <= 1),
  direction    TEXT         NOT NULL DEFAULT 'bi'
    CHECK (direction IN ('uni', 'bi')),
  visibility   TEXT         NOT NULL DEFAULT 'friends'
    CHECK (visibility IN ('public', 'friends', 'members', 'restricted', 'private')),
  status       TEXT         NOT NULL DEFAULT 'confirmed'
    CHECK (status IN ('pending', 'confirmed', 'declined')),
  role         TEXT,        -- e.g. 'elder', 'initiate', 'affiliate'
  context      TEXT,        -- e.g. 'ceremonial', 'seasonal', 'historical'
  created_by   UUID         NOT NULL REFERENCES users(id),
  confirmed_by UUID         REFERENCES users(id),
  created_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
  updated_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW(),

  CONSTRAINT no_self_relationship CHECK (source_id != target_id)
);
```

**Relationship type metadata** (reference — enforced in app layer):

| type | direction | requires_consent |
|---|---|---|
| contains | uni | no |
| member_of | bi | yes |
| contributes_to | uni | no |
| relates_to | bi | no |
| inspired_by | uni | no |
| located_in | uni | no |
| evolves_into | uni | no |
| overlaps_with | bi | no |
| collaborates_with | bi | yes |

---

### snapshots

Snapshots are denormalized blobs — nodes and edges are serialized at creation time and do not update.

```sql
CREATE TABLE snapshots (
  id         UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
  token      TEXT        NOT NULL UNIQUE DEFAULT encode(gen_random_bytes(24), 'base64'),
  created_by UUID        NOT NULL REFERENCES users(id),
  anchor_id  UUID        NOT NULL REFERENCES holons(id),
  active_lens TEXT       NOT NULL,
  camera_x   NUMERIC     NOT NULL DEFAULT 0,
  camera_y   NUMERIC     NOT NULL DEFAULT 0,
  zoom_level NUMERIC     NOT NULL DEFAULT 1,
  nodes      JSONB       NOT NULL, -- array of serialized Holon objects
  edges      JSONB       NOT NULL, -- array of serialized Relationship objects
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

`nodes` and `edges` contain the full holon/relationship objects as they appeared at snapshot time, visibility-filtered. The snapshot renderer uses these blobs directly — no graph query on load.

---

### layout_hints

Persists a user's preferred positions for nodes within a given anchor's field. Best-effort — used as an initial position suggestion to the simulation, not as a fixed layout.

```sql
CREATE TABLE layout_hints (
  user_id    UUID    NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  holon_id   UUID    NOT NULL REFERENCES holons(id) ON DELETE CASCADE,
  anchor_id  UUID    NOT NULL REFERENCES holons(id) ON DELETE CASCADE,
  x          NUMERIC NOT NULL,
  y          NUMERIC NOT NULL,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (user_id, holon_id, anchor_id)
);
```

---

### notifications

```sql
CREATE TABLE notifications (
  id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id         UUID        NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  type            TEXT        NOT NULL
    CHECK (type IN ('relationship_request', 'relationship_confirmed')),
  relationship_id UUID        REFERENCES relationships(id) ON DELETE CASCADE,
  read            BOOLEAN     NOT NULL DEFAULT FALSE,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

### blocks

```sql
CREATE TABLE blocks (
  blocker_id UUID        NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  blocked_id UUID        NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (blocker_id, blocked_id),
  CONSTRAINT no_self_block CHECK (blocker_id != blocked_id)
);
```

---

### Auth.js adapter tables

Auth.js (NextAuth v5) requires these tables when using the database session strategy.

```sql
CREATE TABLE auth_accounts (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id             UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  type                TEXT NOT NULL,
  provider            TEXT NOT NULL,
  provider_account_id TEXT NOT NULL,
  refresh_token       TEXT,
  access_token        TEXT,
  expires_at          INTEGER,
  token_type          TEXT,
  scope               TEXT,
  id_token            TEXT,
  session_state       TEXT,
  UNIQUE (provider, provider_account_id)
);

CREATE TABLE auth_sessions (
  id            UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
  session_token TEXT        NOT NULL UNIQUE,
  user_id       UUID        NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  expires       TIMESTAMPTZ NOT NULL
);

CREATE TABLE auth_verification_tokens (
  identifier TEXT        NOT NULL,
  token      TEXT        NOT NULL UNIQUE,
  expires    TIMESTAMPTZ NOT NULL,
  PRIMARY KEY (identifier, token)
);
```

---

## Indexes

```sql
-- Holon lookups
CREATE INDEX idx_holons_created_by   ON holons(created_by) WHERE deleted_at IS NULL;
CREATE INDEX idx_holons_type         ON holons(type)       WHERE deleted_at IS NULL;
CREATE INDEX idx_holons_visibility   ON holons(visibility) WHERE deleted_at IS NULL;
CREATE INDEX idx_holons_search       ON holons USING GIN(search_vector);
CREATE INDEX idx_holons_tags         ON holons USING GIN(tags);

-- Relationship traversal — the two most-hit query patterns
CREATE INDEX idx_rel_source          ON relationships(source_id) WHERE status = 'confirmed';
CREATE INDEX idx_rel_target          ON relationships(target_id) WHERE status = 'confirmed';
-- Pending requests for a user
CREATE INDEX idx_rel_target_pending  ON relationships(target_id) WHERE status = 'pending';
-- User's own relationships
CREATE INDEX idx_rel_created_by      ON relationships(created_by);

-- Notifications
CREATE INDEX idx_notif_user_unread   ON notifications(user_id) WHERE read = FALSE;

-- Layout hints
CREATE INDEX idx_layout_user_anchor  ON layout_hints(user_id, anchor_id);

-- Snapshots by token (already unique, but a plain index is faster than unique constraint scan)
CREATE INDEX idx_snapshots_token     ON snapshots(token);

-- Auth sessions
CREATE INDEX idx_auth_sessions_user  ON auth_sessions(user_id);
```

---

## k-Hop Neighborhood Query

The core read query. Returns all holons reachable from an anchor within `max_depth` confirmed relationship hops.

Visibility filtering happens **after** the CTE in the application layer — the query returns candidate holons, the server filters by the requesting user's permissions before returning to the client. This keeps the SQL readable and the visibility logic centralized in one place.

```sql
-- Parameters: $anchor_id UUID, $max_depth INT (default 2, cap at 3)
WITH RECURSIVE neighborhood AS (

  -- Base: the anchor holon itself (depth 0)
  SELECT
    h.id,
    h.type,
    h.name,
    h.description,
    h.visibility,
    h.created_by,
    h.tags,
    h.avatar_url,
    0 AS depth,
    ARRAY[h.id] AS path   -- prevents cycles
  FROM holons h
  WHERE h.id = $anchor_id
    AND h.deleted_at IS NULL

  UNION

  -- Recurse: one hop further along confirmed relationships
  SELECT
    h2.id,
    h2.type,
    h2.name,
    h2.description,
    h2.visibility,
    h2.created_by,
    h2.tags,
    h2.avatar_url,
    n.depth + 1,
    n.path || h2.id
  FROM neighborhood n
  JOIN relationships r
    ON  r.status    = 'confirmed'
    AND (r.source_id = n.id OR (r.direction = 'bi' AND r.target_id = n.id))
  JOIN holons h2
    ON  h2.id       = CASE WHEN r.source_id = n.id THEN r.target_id ELSE r.source_id END
    AND h2.deleted_at IS NULL
    AND h2.id != ALL(n.path)  -- no revisits
  WHERE n.depth < $max_depth

)
-- Deduplicate: if a node is reachable at multiple depths, keep the shallowest
SELECT DISTINCT ON (id)
  id, type, name, description, visibility, created_by, tags, avatar_url, depth
FROM neighborhood
ORDER BY id, depth ASC;
```

After fetching, the server applies the visibility filter per node:

```typescript
function isVisible(node: HolonRow, requestingUserId: string | null, context: VisibilityContext): boolean {
  switch (node.visibility) {
    case 'public':
      return true;
    case 'private':
      return node.created_by === requestingUserId;
    case 'friends':
      return requestingUserId !== null && context.confirmedRelationshipsWith.has(node.created_by);
    case 'members':
      return requestingUserId !== null && context.sharedMembershipIds.has(node.id);
    case 'restricted':
      return requestingUserId !== null && context.restrictedAccessIds.has(node.id);
    default:
      return false;
  }
}
```

`VisibilityContext` is populated with a single supplementary query before filtering:

```sql
-- For a given requesting user, fetch:
-- 1. All user IDs they have a confirmed direct relationship with
-- 2. All holon IDs they are a confirmed member of
-- 3. All holon IDs they have been explicitly granted restricted access to
-- (restricted access table is Phase 2; return empty set for MVP)

SELECT
  'friend'   AS kind, target_holon.created_by::text AS value
FROM relationships r
JOIN holons target_holon ON target_holon.id = r.target_id
WHERE r.source_id IN (SELECT id FROM holons WHERE created_by = $user_id)
  AND r.status = 'confirmed'

UNION ALL

SELECT 'member' AS kind, r.target_id::text AS value
FROM relationships r
WHERE r.source_id IN (SELECT id FROM holons WHERE created_by = $user_id)
  AND r.type = 'member_of'
  AND r.status = 'confirmed';
```

---

## Relationship Edge Query

Fetch the edges between a known set of node IDs (used after the neighborhood query to get the edges for rendering):

```sql
SELECT
  r.id, r.source_id, r.target_id, r.type,
  r.weight, r.direction, r.visibility, r.status,
  r.role, r.context
FROM relationships r
WHERE r.status = 'confirmed'
  AND r.source_id = ANY($node_ids)
  AND r.target_id = ANY($node_ids);
```

This returns only edges where both endpoints are in the already-fetched (and already visibility-filtered) node set.

---

## Full-Text Search Query

```sql
SELECT
  id, type, name, description, visibility, created_by, tags,
  ts_rank(search_vector, query) AS rank
FROM holons,
     plainto_tsquery('english', $search_term) AS query
WHERE search_vector @@ query
  AND deleted_at IS NULL
ORDER BY rank DESC
LIMIT 20;
```

Post-query: apply visibility filter using the same `isVisible()` function as the neighborhood query.

---

## Soft Delete Cleanup Job

Holons deleted more than 30 days ago should be permanently removed. Run as a scheduled job (cron or pg_cron):

```sql
DELETE FROM holons
WHERE deleted_at IS NOT NULL
  AND deleted_at < NOW() - INTERVAL '30 days';
```

Cascade deletes on `relationships` and `holon_metadata` handle cleanup automatically.

---

## Migration Strategy

Use a migration tool (Drizzle ORM or node-postgres with a custom migrator) to manage schema versions. Never edit the schema directly in production.

Suggested migration order for initial setup:

1. Extensions
2. `users`
3. `user_preferences`
4. `holons` (without search column)
5. `holon_metadata`
6. `relationships`
7. `snapshots`
8. `layout_hints`
9. `notifications`
10. `blocks`
11. Auth.js tables
12. Add `search_vector` generated column
13. Create all indexes
