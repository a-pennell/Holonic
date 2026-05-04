# Holon
## Full Product Requirements Document

**Version:** 1.1  
**Status:** Draft  
**Last Updated:** 2026-05-03

---

## Document Map

This document is the canonical product requirements reference for Holon. It consolidates and extends the earlier working documents:

- `01_holon_prd_and_system_architecture.md` — Superseded by sections 1–9 and 20–23 here; sections 8–12 (system architecture) remain a valid technical reference
- `02_canonical_jtbd_and_user_flows.md` — JTBD 1–3 are preserved here; JTBDs 4–5 are new
- `03_frontend_architecture.md` — Technical reference, not superseded
- `04_force_tuning_and_interaction_feel.md` — Technical reference, not superseded
- `05_convivial_design_and_data_sovereignty.md` — Ethical framework; §26–30 below derive from it
- `06_database_schema.md` — PostgreSQL schema, indexes, k-hop query, migration order
- `07_api_specification.md` — REST endpoint definitions, request/response shapes, rate limits

---

## 1. Executive Summary

Holon is a visual relational social platform where people, communities, organizations, ideas, and projects are represented as dynamic relational entities that exist in living, navigable fields.

The core insight: human systems are not well-represented by static profiles, posts, or org charts. They are dynamic, nested, overlapping systems best understood relationally.

Holon replaces the profile-and-feed model with a force-directed visual field where meaning emerges through relationship, context, and attention.

---

## 2. Problem Statement

### What existing platforms get wrong

Social platforms today:

- Flatten identity into a single profile
- Fragment context across disconnected posts and groups
- Represent relationships as binary — connected or not
- Organize content temporally, not relationally
- Present communities as folders or channels rather than ecosystems
- Provide no way to understand a person in the context of their systems

The result: people cannot easily understand who someone truly is beyond their curated profile, discover communities where they would meaningfully belong, see how organizations actually function vs. how they are structured, or navigate the relationships between ideas, projects, and people.

### What Holon addresses

Holon provides a living relational map where:

- Identity is expressed through relational context, not a profile card
- Communities appear as ecosystems, not directories
- Organizations reveal energy and structure simultaneously
- Exploration is spatial and relational, not temporal and algorithmic

---

## 3. Product Vision

Create a living interface where people can see, navigate, and evolve themselves, their communities, and their organizations as interconnected systems.

Holon should feel less like a social app and more like a relational map of human systems — one that reveals meaning through attention rather than broadcasting content through time.

---

## 4. Core Principles

### 4.1 Fluidity Over Fixity

Nothing is permanently fixed. Structure appears stable only when the user has temporarily stabilized it through attention, zoom, lens, or selection.

### 4.2 Spatial Over Temporal

The primary interface is a field, not a feed. Time is present but does not dominate.

### 4.3 Relational Over Atomic

Entities derive meaning from their relationships. An isolated holon has potential; a contextualized holon has meaning.

### 4.4 Multi-Scale Identity

Users are not profiles. They are dynamic networks of roles, values, projects, communities, relationships, places, and ideas.

### 4.5 User as Stabilizer

The system is always in motion. The user creates temporary stability by focusing, zooming, dragging, or changing lenses.

### 4.6 Consent and Legibility

Users control the visibility of their relational field. Relationships touching a person do not appear publicly without their consent.

### 4.7 Conviviality

Holon is a tool in service of its users, not an institution that uses its users. It must enhance autonomy rather than create dependency. Every design decision should be tested against this question: does this make the user more capable and self-determining, or more reliant on the platform?

*See `05_convivial_design_and_data_sovereignty.md` for the full framework.*

### 4.8 Data Sovereignty

Communities are the appropriate unit of control over their own relational data, not the platform. Indigenous and marginalized communities have specific, historically grounded reasons to require full data sovereignty. The platform must support, not constrain, community self-determination over their data.

---

## 5. Target Users & Personas

### 5.1 Primary Persona: The Relational Explorer

**Who they are:** Individuals embedded in multiple communities — ecological, creative, civic, professional, spiritual — who want to understand belonging, contribution, and context more clearly.

**What they have:** A rich life of overlapping involvement that no single profile captures.

**What they want:** To understand themselves and others in context. To find communities that resonate. To map their own life as a living system.

**What they struggle with:** Existing tools fragment their identity and don't reveal the relational shape of their involvement.

**Representative examples:**
- A regenerative design practitioner involved in land stewardship, cooperative housing, and contemplative practice
- A product designer active in open-source projects, local mutual aid, and speculative fiction
- A community organizer navigating multiple overlapping civic initiatives

**Behaviors to design for:**
- Creates holons to externalize their mental map
- Explores others' fields to understand context before reaching out
- Uses the Values lens to find resonance over proximity

---

### 5.2 Secondary Persona: The Community Steward

**Who they are:** Coordinators, facilitators, and leaders of communities, cooperatives, studios, nonprofits, or movements.

**What they have:** A community with complex, often invisible relational structure.

**What they want:** To see how their community actually functions — where energy is, where gaps are, how people relate to the work.

**What they struggle with:** Org charts don't reveal reality. Spreadsheets don't show emergence. Current tools either over-simplify or overwhelm.

**Representative examples:**
- A cooperative housing collective's coordination team
- A design studio's partner group
- A civic tech community's stewardship council

**Behaviors to design for:**
- Deep-focuses into the organization holon to reveal internal structure
- Applies the Energy lens to see where activity is concentrated
- Uses the field to onboard new members into context

---

### 5.3 Tertiary Persona: The Intentional Builder

**Who they are:** Founders, organizers, and creators starting a project, community, or movement.

**What they have:** A clear set of values, an early community, and an evolving set of projects and ideas.

**What they want:** To build a living map of what they are creating. To see how pieces relate. To attract aligned people.

**What they struggle with:** Notion and Airtable are organizational tools. LinkedIn is a professional directory. Neither represents the relational shape of emergence.

**Behaviors to design for:**
- Creates a community holon and links founding members, values, and projects
- Shares a field snapshot to communicate what they're building
- Uses the Identity lens to present the project as a living context

---

## 6. Jobs To Be Done

### JTBD 1: Help Me Understand a Person Beyond Their Profile

**User Situation:** A user finds someone interesting and wants to understand who they are, what they care about, what they are part of, and where there may be overlap.

**Existing Behavior:** View a profile, scroll posts, check mutual followers, infer identity from fragments. This is shallow and temporally noisy.

**Holon Behavior:** The user enters the person's relational field.

**Success state:** "I understand this person in context, not as a profile."

*Full flow defined in `02_canonical_jtbd_and_user_flows.md`.*

---

### JTBD 2: Help Me Find Where I Belong

**User Situation:** A user feels drawn to ecological, intellectual, creative, spiritual, local, professional, or civic communities but does not know where they fit. They are not primarily looking for content — they are looking for resonance.

**Existing Behavior:** Search in Facebook Groups, browse Discord servers, scroll Reddit. All are content-first, not resonance-first.

**Holon Behavior:** The user applies the Values lens to their field and sees communities reorient by alignment rather than popularity or proximity.

**Success state:** "This feels like a living map of possible belonging."

*Full flow defined in `02_canonical_jtbd_and_user_flows.md`.*

---

### JTBD 3: Help an Organization or Community Understand Itself

**User Situation:** A community, cooperative, studio, nonprofit, company, or movement wants to see who is involved, what projects exist, how work connects, where energy is concentrated, and where gaps exist.

**Existing Behavior:** Maintain an org chart, run a retrospective, audit a Notion wiki. None of these show the living relational system.

**Holon Behavior:** The organization becomes the active anchor. The Energy lens reveals actual activity vs. formal structure. Overloaded people and dormant groups become visible.

**Success state:** "We can see ourselves as a living system, not an org chart."

*Full flow defined in `02_canonical_jtbd_and_user_flows.md`.*

---

### JTBD 4: Help Me Present Who I Actually Am

**User Situation:** A person wants to show others who they are — not as a resume or a bio, but as a living map of their involvement, values, projects, and relationships.

**Existing Behavior:** Build a LinkedIn profile. Write an About page. List credentials and positions. There is no way to represent context, emergence, or what one is actually embedded in.

**Holon Behavior:** The user's identity field becomes their relational profile. Instead of a page, they share a live, navigable snapshot of their context that others can explore.

**Flow:**

1. User opens their own field. Sets the Identity lens.
2. Adjusts which holons are public-visible by toggling visibility per holon.
3. Generates a shareable snapshot link.
4. Recipient opens the snapshot, sees a read-only navigable field centered on that person.
5. Recipient can focus into communities, projects, or values to understand context.
6. Recipient can request a relationship or send a message from within the field.

**Success state:** "This shows who I actually am, not who I want to seem."

---

### JTBD 5: Help Me Start and Grow a Community or Project

**User Situation:** A person is starting a project, initiative, or community. They want to map their early context — values, people, adjacent organizations — and make it discoverable to aligned others.

**Existing Behavior:** Start a Discord server. Create a Notion page. Post on LinkedIn. None of these reveal the relational shape of what is being built.

**Holon Behavior:** The user creates a community holon, links it to values, founding members, adjacent communities, and early projects. The field reveals the community's relational identity from day one. Others can explore it, request membership, and add themselves to its context.

**Flow:**

1. User creates a Community holon (name, description, initial values).
2. System prompts: "Add founding members. Link adjacent communities. Add the values you're building around."
3. User builds out the community's initial field — 3–5 nodes minimum.
4. User sets community visibility to `public`.
5. Community appears in Values-lens exploration for aligned users.
6. A prospective member finds the community via the Values lens, enters its field, and requests membership.
7. Community steward confirms. Member is added to the field.

**Success state:** "This shows what we're building in a way that attracts the right people."

---

## 7. Core Concepts

### 7.1 Holon

The core unit of the system. A holon is simultaneously a whole (it has its own identity) and a part (it exists within larger contexts).

**Types:**

| Type | Description |
| --- | --- |
| Person | A user or referenced individual |
| Project | A defined body of work |
| Idea | A concept, belief, or area of inquiry |
| Place | A geographic or virtual location |
| Community | A group organized around shared context |
| Organization | A formal entity (company, nonprofit, cooperative) |
| Event | A time-bounded gathering or occurrence |
| Document | A piece of writing, media, or artifact |
| Value | A held principle or commitment |
| Movement | A large-scale social or cultural current |

Each holon can contain other holons, be contained by other holons, and relate laterally to other holons.

### 7.2 Relationship

A typed, weighted edge between holons. Relationships have strength, context, and directionality. They are not merely present or absent.

### 7.3 Field

The continuous visual environment where holons and relationships are rendered, moved, stabilized, clustered, expanded, and reweighted. The field replaces traditional navigation.

### 7.4 Lens

A perspective function that changes how the field behaves — reweighting relationships, prioritizing certain holon types, altering force constants, and surfacing hidden connections.

### 7.5 Field Snapshot

A shareable, point-in-time view of a field. Snapshots are read-only and do not update as the live graph changes.

---

## 8. Data Model

### 8.1 Holon Schema

```ts
interface Holon {
  id:          string        // UUID
  type:        HolonType     // See type enum above
  name:        string        // Required, max 120 chars
  description: string | null // Max 500 chars
  avatar:      string | null // URL
  tags:        string[]      // Free-form labels
  visibility:  Visibility    // See §10
  createdBy:   string        // UserID
  createdAt:   string        // ISO 8601
  updatedAt:   string        // ISO 8601
  metadata:    HolonMeta     // Type-specific fields (below)
}

type HolonType =
  | "person" | "project" | "idea" | "place"
  | "community" | "organization" | "event"
  | "document" | "value" | "movement"

type Visibility = "public" | "friends" | "members" | "private"
```

**Type-specific metadata:**

| Type | Extra fields |
| --- | --- |
| person | `roles: string[]`, `location: string`, `website: string` |
| community / organization | `location: string`, `website: string`, `foundedAt: string` |
| event | `startAt: string`, `endAt: string`, `location: string` |
| place | `coordinates: [number, number]`, `address: string`, `region: string` |
| project | `status: "active" \| "paused" \| "complete"` |

### 8.2 Relationship Schema

```ts
interface Relationship {
  id:          string             // UUID
  sourceId:    string             // HolonID
  targetId:    string             // HolonID
  type:        RelationshipType
  weight:      number             // 0.0–1.0, default 0.5
  direction:   "uni" | "bi"
  visibility:  Visibility
  status:      "pending" | "confirmed" | "declined"
  role:        string | null      // Optional role annotation, e.g. "elder", "initiate", "affiliate"
  context:     string | null      // Optional context annotation, e.g. "ceremonial", "seasonal", "historical"
  createdBy:   string             // UserID
  confirmedBy: string | null      // UserID — for consent-required types
  createdAt:   string
  updatedAt:   string
}

type RelationshipType =
  | "contains"        // uni, no consent
  | "member_of"       // bi, consent required
  | "contributes_to"  // uni, no consent
  | "relates_to"      // bi, no consent
  | "inspired_by"     // uni, no consent
  | "located_in"      // uni, no consent
  | "evolves_into"    // uni, no consent
  | "overlaps_with"   // bi, no consent
  | "collaborates_with" // bi, consent required
```

**Consent rules:**

`member_of` and `collaborates_with` require explicit confirmation from the target before the relationship becomes publicly visible. Until confirmed, the relationship is visible only to its creator and appears as a visual "pending edge" (dashed, low opacity). A declined relationship is removed silently — the creator is not notified of the reason.

**Relationship visibility rule:**

A relationship's effective visibility is the more restrictive of its own `visibility` and the target holon's `visibility`.

### 8.3 Runtime Field State

```ts
interface FieldState {
  visibleNodes:  string[]                // HolonID[]
  visibleEdges:  string[]                // EdgeID[]
  nodePositions: Map<string, Vector2>
  nodeVelocities: Map<string, Vector2>
  nodeMass:      Map<string, number>
  nodeFocus:     Map<string, number>
  edgeTension:   Map<string, number>
  activeLens:    string                  // LensID
  activeAnchor:  string | null           // HolonID
  zoomLevel:     number
  camera:        CameraState
}
```

*See `03_frontend_architecture.md` for simulation state management and `04_force_tuning_and_interaction_feel.md` for force constants.*

---

## 9. Privacy & Visibility Model

### 9.1 Visibility Levels

| Level | Who can see |
| --- | --- |
| `public` | Anyone, including logged-out visitors |
| `friends` | Users with a confirmed direct relationship to the creator |
| `members` | Users with a confirmed `member_of` relationship to a shared holon |
| `restricted` | Only users explicitly designated by a community steward (see §9.5) |
| `private` | Creator only |

`restricted` is designed for contextual and ceremonially sensitive knowledge held by communities. It is not a stricter `private` — it is a different kind of access, controlled by community role rather than individual ownership.

### 9.2 Default Visibility by Type

| Type | Default |
| --- | --- |
| Person | `private` (user explicitly opens to `friends` or `public` during or after onboarding) |
| Community | `public` |
| Organization | `public` |
| Project | `friends` |
| Idea, Value | `friends` |
| Document | `private` |
| Event | `public` |
| Place | `public` |
| Movement | `public` |

Person holons default to `private` rather than `friends`. This protects users who may be in vulnerable situations — undocumented immigrants, activists, LGBTQ+ people in hostile contexts, people fleeing domestic violence — for whom relational visibility is a safety risk. Onboarding explicitly invites users to open their visibility, but does not assume they should.

### 9.3 Field Rendering and Visibility

When viewing another user's field, the renderer applies visibility filtering at query time:

- `private` holons are never returned.
- `friends` holons are returned only if the viewer has a confirmed direct relationship to the anchor user.
- `members` holons are returned only if the viewer shares a confirmed `member_of` relationship with the holon.
- `public` holons are always returned.

Pending (unconfirmed) relationships are never shown in another user's field — only in the creator's own field as a visual indicator.

### 9.4 Profile Discoverability

Users can independently control:

- Whether their identity holon appears in search results
- Whether their field is explorable by others who navigate to it via a link
- Whether their field is accessible without a direct relationship (public vs. friends-only)

### 9.5 Abuse Mitigation

- Relationship requests can be blocked by the target.
- A blocked user cannot send further relationship requests to that target.
- Community holons can restrict relationship requests to `invite_only`.
- Reports on holons and relationships are queued for human review (Phase 2).

---

## 10. Authentication & Onboarding

### 10.1 Authentication (MVP)

- Email + password registration and login
- Password reset via email link
- Session management via secure HTTP-only cookies

**Phase 2:** Magic link / passwordless, OAuth (Google, GitHub).

No anonymous field interaction in MVP. Read-only access to public fields via shared snapshot links is permitted without login.

### 10.2 Onboarding Flow

Onboarding should feel like creating a living self-map, not filling out a form.

**Step 1 — Identity Seed**

User provides:
- Name (becomes their Person holon name)
- One short phrase describing their core work or practice (stored as a tag on their identity holon)

**Step 2 — First Anchors**

System prompt: *"What are you currently part of?"*

User adds 2–3 holons from suggested types:
- A community they're involved in
- A project they're working on
- A value or principle they hold

Each creates a holon and a relationship to the identity holon. Holons created here default to `friends` visibility.

**Step 3 — First Field**

The field renders with the identity holon as anchor and the initial holons as neighboring nodes.

System message: *"This is your field. It grows as you add and connect."*

Two optional paths are surfaced:
- *"Explore someone else's field"* — directs to a search/featured field
- *"Find a community"* — activates the Values lens over a curated starting graph

### 10.3 Empty States

| Situation | UI Response |
| --- | --- |
| Field with 0 holons | Ambient placeholder nodes; prompt: "Add something you're part of, building, or believe in." |
| Field with holons but 0 relationships | Isolated nodes with soft glow; prompt: "Drag one toward another to connect them." |
| Lens that produces 0 visible nodes | Field fades to near-empty; message: "Nothing visible with this lens. Try switching back to Identity." |
| Searching and 0 results | Command palette shows: "No holons found. Press Enter to create one named '…'" |
| Viewing another user's fully-private field | Message: "This field is private." No nodes rendered. |

---

## 11. Holon Creation

### 11.1 Quick Create (Primary, MVP)

**Trigger:** Pressing `C` or the `+` button in the UI chrome, or dragging from empty field space.

1. A new node materializes at the cursor/touch position.
2. User types a name directly on the node.
3. A compact radial picker appears — user selects a type.
4. Node enters the simulation with default visibility.
5. A subtle prompt invites connection: *"Drag to another node to create a relationship."*

The node is saved optimistically — persisted to the server immediately on type selection, before the user navigates away.

### 11.2 Detailed Edit Panel (Secondary)

**Trigger:** Clicking the expand affordance on any holon the user owns.

Fields available:
- Name
- Type (changing type preserves all existing relationships)
- Description
- Tags
- Visibility
- Type-specific metadata fields
- "Connected to" list with relationship type and weight per connection

Editing does not break the simulation. The node remains live in the field during editing.

### 11.3 Deletion

- Deleting a holon removes all relationships connected to it.
- A confirmation dialog lists how many relationships will be removed.
- Deletion is soft (tombstoned) for 30 days before permanent removal, allowing recovery.

---

## 12. Relationship Creation

### 12.1 Visual Drag-to-Connect (Primary, MVP)

1. User hovers over a source holon until a soft connection ring appears.
2. User drags from the source toward a target holon.
3. A directional line follows the cursor. If the cursor passes over a valid target, it highlights.
4. On release over a target, a compact type picker appears (4–6 common types shown).
5. User selects a type. The relationship is created and the field responds immediately with new force dynamics.

**Shortcut:** If the user drops on empty space, a quick-create node appears as the target (combined node + relationship creation).

### 12.2 Weight Adjustment

- Default weight: `0.5`
- Weight can be adjusted by dragging the relationship line — pulling it shorter increases weight; pushing it longer decreases weight.
- A relationship inspector panel (accessible from clicking the edge) shows a weight slider and type selector.

### 12.3 Consent Workflow

For `member_of` and `collaborates_with`:

1. Creator establishes the relationship. It appears in their field as a dashed pending edge.
2. Target receives an in-app notification.
3. Target sees the request in a notification panel with the relationship type and the source holon's context.
4. Target confirms or declines.
5. On confirmation: relationship becomes a solid edge, visible per shared visibility rules.
6. On decline: relationship is removed from both sides. Creator sees the pending edge disappear. No reason is communicated.

### 12.4 Relationship Editing and Deletion

- Either party in a bidirectional relationship can remove it.
- Only the creator can remove a unidirectional relationship.
- Changing relationship type in an existing edge updates immediately (no re-confirmation needed unless changing to a consent-required type).

---

## 13. Field Navigation & Interaction Model

### 13.1 Core States

| State | Trigger | Description |
| --- | --- | --- |
| Ambient | Default / after relax | Field gently drifts. No dominant anchor. |
| Pre-Focus | Hover over a node | Candidate node subtly attracts nearby context. |
| Focus | Click / tap a node | Selected holon stabilizes as the active anchor. |
| Deep Focus | Double-click / Enter | Selected holon expands internally. Children visible. |
| Transition | Lens switch | Field reweights continuously over ~600ms. No hard cut. |
| Relax | Click background / Escape | Current anchor releases. Field returns toward ambient. |

### 13.2 Gesture Map

| Gesture | Intent | System Response |
| --- | --- | --- |
| Hover | May be interested | Soft preview; nearby relationships gain visibility |
| Click / Tap | Stabilize this | Node becomes anchor; related nodes reorient |
| Double-click / Enter | Go inside | Children expand; containment boundary opens |
| Drag node | Adjust proximity | Node follows; connected nodes tug behind it; affinity signal recorded |
| Drag node → node | Connect these | Relationship creation flow initiates |
| Pinch / Scroll zoom | Change scale | Semantic zoom; clusters collapse or expand |
| Pan | Move attention | Camera moves; simulation unaffected |
| Lens switch | Different angle | Field reweights; no hard cut |
| Escape / Click background | Release | Field relaxes toward ambient |
| `C` or `+` | Create | Quick-create node at cursor |
| `Cmd/Ctrl+K` | Search | Command palette opens |

*For force constants, state-specific tuning, and full gesture-to-force mappings, see `04_force_tuning_and_interaction_feel.md`.*

---

## 14. Lens System

### 14.1 Built-in Lenses

**MVP (3 lenses):**

| Lens | Prioritizes |
| --- | --- |
| Identity | Full relational self of the anchor holon |
| People | Social relationships and person holons |
| Values | Shared values and principles |

**Phase 2 (5 additional):**

| Lens | Prioritizes |
| --- | --- |
| Project | Contribution, work, and project holons |
| Geography | Spatial proximity and place holons |
| Overlap With Me | Relationships shared between the viewer and the anchor |
| Energy | Recent activity signals and contribution |
| Organization | Formal structure and organizational holons |

### 14.2 Lens Switching UX

- Lens controls are always visible in the UI chrome — never buried in the field.
- Switching triggers a continuous field reweighting (not a hard filter or page change).
- Transition duration: 600ms. Nodes and edges interpolate position and opacity.
- The active lens is always legible in the chrome so the user knows their current perspective.

### 14.3 Custom Lenses (Post-MVP)

Users may define custom lenses by:
- Selecting which holon types to emphasize (0.0–1.0 visibility weight per type)
- Selecting which relationship types to weight up or down
- Naming and saving the lens configuration

Custom lenses are private by default. They may be shared via link.

*Technical tuning for each built-in lens is in `04_force_tuning_and_interaction_feel.md` §6.*

---

## 15. Search & Discovery

### 15.1 Search-to-Focus (MVP)

**Trigger:** `Cmd/Ctrl+K` or the search icon in UI chrome.

**Behavior:**
- A command palette appears over the field (not a new page or route change).
- User types a name, tag, or keyword.
- Results show matching holons the user has permission to see.
- Selecting a result moves the camera and focuses on that holon.
- If the holon is not in the current field, it is fetched with its k-1 neighborhood and rendered in-place.
- Pressing `Enter` on a no-results query opens quick-create with the typed text as the name.

### 15.2 Field Exploration as Discovery

Users discover new holons by:
- Focusing on a known holon and exploring its neighbors
- Applying a lens that surfaces previously low-visibility context
- Following a relationship chain outward from the current anchor

There is no algorithmic recommendation feed in MVP.

### 15.3 Community Discovery (Phase 2)

A "Find Communities" mode:
- Applies the Values lens over a curated starting subgraph of public community holons
- Allows filtering by tags or geographic region
- Shows community field previews (read-only snapshot) before the user requests membership

---

## 16. Sharing & Snapshots

### 16.1 Shareable Field Snapshots (MVP)

**Creation:** A "Share" affordance in the UI chrome generates a snapshot of the current field state.

**Snapshot captures:**
- The anchor holon
- The active lens
- Current camera position and zoom level
- The currently visible subset of holons and edges (filtered by visibility rules at snapshot time)

**Snapshot behavior:**
- Snapshots are read-only. They do not update as the live graph changes.
- Private holons and unconfirmed relationships are never included.
- The recipient can navigate (focus, zoom, pan) within the snapshot — they cannot modify it.
- From a snapshot, a logged-in user can click "Open live field" to switch to the live view (subject to visibility rules).

**Sharing options:**
- Shareable link (MVP)
- Iframe embed (Phase 2)

### 16.2 Shared Live Fields (Post-MVP)

Multiple users co-navigate the same field in real time.

Requirements for Phase 3:
- Presence indicators (avatars on the nodes currently being viewed by others)
- Conflict resolution for simultaneous edits
- Field session history

---

## 17. Notifications & Activity

### 17.1 Notification Types (MVP)

| Event | Notification |
| --- | --- |
| Relationship request received | In-app notification with source holon context |
| Relationship confirmed | In-app notification |
| Relationship silently removed (declined) | Pending edge disappears; no notification to creator |

### 17.2 Activity Signals (Phase 2)

Activity signals feed the Energy lens. They are not a social feed. Signals include:

- Holon created or updated
- Relationship created or confirmed
- Field visited (own field only, not tracking visits by others without opt-in)
- Manual contribution record added

### 17.3 Notification Preferences

Configurable per user:
- Which types trigger in-app notifications
- Whether email digests are sent (daily or weekly)
- Whether snapshot views by others are surfaced as signals (opt-in only)

---

## 18. Import & Export

### 18.1 Import (Phase 2)

Users can import holons and relationships from:

| Source | Format | Notes |
| --- | --- | --- |
| CSV | Structured template | MVP+ target; user-controlled field mapping |
| LinkedIn | OAuth-based import | Professional context: roles, organizations |
| Twitter/X | OAuth-based import | Interest and connection graph |
| Obsidian / Notion | Structured export formats | Knowledge graph import |

All imports create a preview field. The user reviews and confirms before holons are saved. Imports never auto-publish — they default to `private` visibility until the user explicitly changes them.

### 18.2 Export

Users can export:
- All owned holons and relationships as JSON (complete data)
- All owned holons and relationships as CSV (flat format)
- A field snapshot as SVG or PNG

---

## 19. Platform & Non-Functional Requirements

### 19.1 Platform Targets

| Platform | Priority | Notes |
| --- | --- | --- |
| Desktop Web (Chrome, Firefox, Safari) | P0 — MVP | Minimum 1280×800 viewport |
| Tablet Web (iPad, Android tablet) | P1 — Phase 2 | Touch-optimized gestures required |
| Mobile Web | P2 — Phase 2 | Read-only field exploration first; creation in Phase 3 |
| Native Mobile | P3 — Future | Not in scope for first 12 months |

### 19.2 Performance Requirements

| Metric | Target |
| --- | --- |
| Field initial render (first visible nodes) | < 1.5s on broadband |
| Focus state transition (click to anchor stabilization) | < 300ms |
| Lens transition (intentional animation) | 500–700ms |
| Field simulation frame rate | 60fps on modern hardware; 30fps minimum |
| Maximum nodes in viewport (MVP) | 150 |
| Maximum nodes in viewport (Phase 2, with clustering) | 500+ |
| API neighborhood query response | < 500ms p95 |
| Snapshot load time | < 2s on broadband |

When the viewport node count exceeds 150, distant nodes are clustered into meta-circles. Semantic zoom expands clusters on approach. The simulation adapts — fewer active force calculations for off-screen clusters.

### 19.3 Accessibility

| Requirement | Notes |
| --- | --- |
| WCAG 2.1 AA | Target for all UI chrome (non-field elements) |
| Keyboard navigation | Full keyboard access: focus nodes (`Tab`), activate (`Enter`), expand (`Enter` again), lens switch, search |
| Screen reader | Holon details are accessible via a panel in the DOM; the WebGL field itself is a visual medium and should have an ARIA live region announcing state changes |
| Reduced motion | When OS/browser preference is set, disable ambient drift and reduce transition animation to simple fade |
| Color contrast | All labels and UI elements meet WCAG AA contrast ratios (4.5:1 for normal text, 3:1 for large) |
| Focus visibility | Keyboard focus is always visible in the chrome; the selected node in the field has a distinct visual treatment |

### 19.4 Security

- All API requests require authentication (except public snapshot reads)
- Visibility filtering is enforced server-side, not just client-side
- No user data is returned in API responses that the requesting user lacks permission to see
- Snapshot tokens are non-guessable (UUID v4 minimum)
- Rate limiting on relationship creation to prevent spam (max 20 relationship requests per user per day by default)

---

## 20. MVP Scope (Revised)

### Must Have

**Authentication**
- Email + password registration and login
- Password reset via email

**Holon Management**
- Create, edit, and delete holons
- Types available in MVP: Person, Community, Project, Value, Idea
- Per-holon visibility settings (public, friends, private)
- Quick-create (in-field) and detailed editor panel

**Relationship Management**
- Visual drag-to-connect creation
- Types: `member_of`, `contributes_to`, `relates_to`, `inspired_by`
- Weight visualization and adjustment
- Consent workflow for `member_of`
- In-app notification for relationship requests

**Field**
- Force-directed simulation (PixiJS renderer, Web Worker physics)
- All 6 interaction states: Ambient, Pre-Focus, Focus, Deep Focus, Transition, Relax
- Pan and zoom
- Basic semantic zoom (cluster distant nodes at low zoom)
- Keyboard shortcuts: focus, expand, relax, search, create

**Lenses**
- Identity
- People
- Values

**Search**
- Command palette (search-to-focus)
- Create-from-search (no-results path)

**Sharing**
- Shareable field snapshot link
- Public snapshot read-only (no login required)

**Privacy**
- Per-holon visibility (`public`, `friends`, `members`, `private`) with enforced server-side filtering
- Person holons default to `private` on signup
- Profile discoverability toggle
- "Stealth mode" — full opt-out from appearing in others' fields or search

**Safety**
- Safety and visibility information page linked at registration (plain language, not legalese)
- No public API for relationship graph traversal
- k-hop query depth limits: logged-out visitors limited to 1-hop from any public holon

**Data portability**
- Full data export (JSON) available from account settings at any time, no support required

**Simulation legibility**
- Simulation inspector: optional mode that exposes current force values in plain language

**Onboarding**
- 3-step guided identity seed
- Empty state prompts for zero holons, zero relationships, empty lens
- Explicit visibility choice before the field is made visible to others

### Should Have

- Relationship weight slider in inspector panel
- Shareable snapshot link from any focused state
- Community discovery via Values lens over public community holons
- Manual CSV holon import
- Basic notification preferences (in-app only vs. email digest)
- Soft-delete / recovery for holons

### Later

- AI-assisted holon and relationship creation
- Custom lenses
- Shared live fields / real-time co-navigation
- Community governance tools
- Mobile web (creation)
- OAuth login
- Advanced import (LinkedIn, Obsidian)
- Iframe embed for snapshots
- Activity signals and Energy lens
- Export (JSON, CSV, SVG)
- Community moderation and reporting

---

## 21. System Architecture Summary

*Full specifications in `01_holon_prd_and_system_architecture.md` §8–12, `03_frontend_architecture.md`, and `04_force_tuning_and_interaction_feel.md`.*

```text
Client Web App
  ├── React Shell
  ├── Interaction Engine
  ├── Lens Engine
  ├── Field Engine (Web Worker)
  └── WebGL Renderer (PixiJS)
↓
Graph API Service
↓
Graph Database + Cache
↓
Event / Sync Layer
```

**Database recommendation:**

For MVP, PostgreSQL with custom k-hop query utilities is sufficient and reduces operational complexity. Migrate to Neo4j or ArangoDB when multi-hop traversal performance becomes a bottleneck — likely at Phase 2 scale.

---

## 22. Success Metrics & KPIs

### Phase 1 — Core Experience Validation

| Metric | Target | Rationale |
| --- | --- | --- |
| Onboarding completion rate | > 70% | Users who complete the 3-step identity seed |
| Holons created per active user per week | > 3 | Indicates ongoing investment in the map |
| Relationships created per active user per week | > 2 | Core relational behavior |
| Field interactions per session (focus, zoom, lens switch, drag) | > 5 | Indicates exploratory use, not passive viewing |
| D7 retention | > 30% | Users returning within 7 days |
| "Graph toy" rate | < 20% | Sessions with no relationship creation or meaningful navigation |
| Onboarding drop-off at Step 2 | < 25% | Validates that the "what are you part of?" prompt resonates |

### Phase 2 — Network and Discovery Validation

| Metric | Target |
| --- | --- |
| Cross-user relationship confirmations per week | > 100 |
| Community holons created in first 3 months | > 50 |
| Field snapshots shared (% of active users) | > 20% |
| Values lens activation rate per session | > 40% of active users |
| Average k-hop depth explored per session | > 2 (exploring friends-of-friends context) |

---

## 23. Risks & Open Questions

### Technical Risks

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| Physics simulation too expensive on low-end hardware | Medium | High | Test on representative hardware early; implement adaptive simulation quality levels |
| Graph queries slow at scale | Medium | High | Design for k-hop depth limits from day one; add caching layer before it becomes critical |
| WebGL canvas accessibility gap | High | Medium | Provide full accessible panel in DOM; test with screen readers in Phase 1 |
| Force parameter tuning takes significant iteration | Medium | Medium | Use defaults from `04_force_tuning_and_interaction_feel.md`; build an internal tuning UI for rapid iteration |

### Product Risks

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| Graph toy syndrome — users explore but form no meaning | High | High | Design every state around canonical JTBDs; add guided prompts at empty states; track "graph toy rate" metric |
| Onboarding too abstract — users don't know what to add | High | High | Show example fields from real users; provide suggested holons by interest tag |
| Relationship creation feels like work | Medium | High | Drag-to-connect must feel like drawing a map, not filing a form; ruthlessly test friction |
| Consent workflow breaks social momentum | Medium | Medium | Make consent lightweight and contextual; show the target holon's context when asking for confirmation |
| Network effects take too long to materialize | High | High | Seed initial network with a focused early community; run cohort-based invites rather than open signup |

### Resolved Decisions

1. **Relationship request visibility** ✓ — **Notification-only.** A pending relationship appears only in the creator's own field as a dashed pending edge. The target sees a notification panel entry only — no ghost node in their field. Rationale: showing an unsolicited node in someone's field before they've consented is a subtle form of intrusion, inconsistent with the consent-first design. The pending edge in the *creator's* field is sufficient feedback that the request is in flight.

3. **Holon co-ownership** ✓ — **Single owner at creation; steward transfer is Phase 2.** For MVP, the creator of a Community or Project holon is the sole steward. A steward transfer endpoint (`PATCH /holons/:id/steward`) and multi-steward roles are deferred to Phase 2, when community governance tooling is built. For MVP, if a creator needs to hand off a community, it's handled manually by creating a new holon.

### Open Questions

2. **Mutual attention:** If user A focuses on user B's field, should user B receive a signal? Is there an "attention" or "visit" concept — and is it opt-in?

4. **Field seeding for new users:** Should new users start with a blank field, or should the system suggest initial holons based on interest tags collected at signup?

5. **Custom relationship types:** Should users be able to define relationship types beyond the built-in list? If so, how do custom types interact with lens behavior?

6. **Verification:** Should Community and Organization holons be verifiable to prevent impersonation?

7. **Spam / relationship flooding:** Beyond rate limiting, what prevents a bad actor from mass-sending relationship requests? Should there be a reputation or trust layer?

8. **Holon discovery without social graph:** In the early network (few connections), how does a new user find interesting people or communities without the social graph to guide them?

---

## 24. Roadmap

### Phase 1 — Field Foundation

*Goal: Prove that the core relational field experience works. Validate that users understand themselves and others better through the field than through profiles.*

- Authentication and basic account
- Holon creation (Person, Community, Project, Value, Idea)
- Relationship creation (drag-to-connect, `member_of` consent workflow)
- Field simulation (force-directed, worker-based, PixiJS)
- All 6 interaction states and gesture map
- Identity, People, Values lenses
- Search-to-focus command palette
- Per-holon visibility with server-side enforcement
- 3-step onboarding with empty state handling
- Shareable snapshot links (read-only, public)

---

### Phase 2 — Relational Network

*Goal: Enable cross-user discovery and community formation. Validate that the field helps people find belonging and understand organizations.*

- Community discovery via Values lens over public community graph
- Activity signals and Energy lens
- Relationship weight adjustment UI
- Snapshot iframe embed
- OAuth login (Google, GitHub)
- Mobile web (read-first)
- Tablet touch optimization
- CSV import
- Project and Geography lenses
- Notification preferences (email digest)

---

### Phase 3 — Living Systems

*Goal: Enable communities and organizations to use Holon as a coordination and sensemaking layer.*

- Shared live fields (real-time co-navigation)
- Community governance tools (roles, invite-only, moderation)
- AI-assisted holon and relationship creation
- Custom lenses
- Organization field health tools (energy analysis, gap detection)
- Advanced import (LinkedIn, Obsidian)
- Export (JSON, CSV, SVG)
- API for external integrations
- Native mobile

---

## 25. Business Model

The business model is not a peripheral concern — it determines whose interests the platform serves over time and whether Holon remains a convivial tool.

### Commitments

The following are non-negotiable and must be stated in plain language in the terms of service:

- Holon will never sell, license, or monetize user relational data to third parties
- Holon will never use relational data for advertising targeting
- Holon will never optimize the field, lenses, or notification systems for engagement metrics as ends in themselves

### Revenue Model

| Tier | Description | Price |
| --- | --- | --- |
| Individual | Full personal field mapping, all built-in lenses, snapshot sharing | Free |
| Community | Multi-steward fields, governance tools, community analytics, priority support | Subscription per community |
| Organization | Team fields, energy analysis, org health tooling, custom lenses, advanced import | Subscription per org |
| Self-Hosted | Open-source core; paid support and hosted backup tier | Support contract |

This model charges communities and organizations that derive institutional value from the platform, while keeping individual use free. It avoids the dynamic where individuals become the product.

---

## 26. Convivial Design Requirements

*Derived from `05_convivial_design_and_data_sovereignty.md` §1.*

Holon is required to meet these anti-dependency standards. They are product requirements, not aspirations.

### 26.1 Full Data Portability

Users must be able to export all owned holons, relationships, and layout preferences in open JSON format at any time from account settings — no support ticket required, no delay, no degraded export.

Community stewards must be able to export their community's data (member graph, sub-holons, relationships) subject to the community's own consent protocols.

### 26.2 Open Simulation

The field simulation must not operate as a black box.

An optional **Simulation Inspector** mode (accessible from the lens panel) exposes:
- Current active state (Ambient, Focus, etc.)
- Current force values in plain-language labels ("Relationship pull: medium", "Repulsion: strong")
- The active lens name and a one-line description of what it prioritizes

This is not a debugging tool for developers — it is a legibility tool for users who want to understand why their field looks the way it does.

### 26.3 No Engagement Optimization

Holon must not introduce features that optimize for time-on-platform, notification frequency, or engagement signals as goals in themselves. Specifically prohibited:

- Algorithmic "trending" or "popular" node rankings
- Notification systems designed to pull users back to the platform rather than inform them of genuine events
- Activity streaks, engagement badges, or gamification of field use
- Any A/B testing of UI features whose primary success metric is session length or open rate

### 26.4 Lens Transparency

Every lens must have a user-visible description explaining what it prioritizes and what it de-emphasizes. No lens may operate as a hidden ranking or recommendation engine. Custom lenses (Phase 2) must expose their configuration to the user who created them and, optionally, to users who apply them.

### 26.5 Federation Roadmap

Holon commits to supporting a federation standard (ActivityPub or equivalent) by Phase 3, enabling:
- Community-controlled self-hosted instances
- Interconnection between self-hosted instances and the main network
- Full portability of a community's field to a self-hosted instance without data loss

---

## 27. Indigenous Data Sovereignty & Community Data Rights

*Derived from `05_convivial_design_and_data_sovereignty.md` §2.*

### 27.1 Collective Data Ownership

A community holon may declare collective data ownership. When declared:

- Individual members cannot export or share the community's member graph without the community steward's authorization
- When a member leaves a community, their membership data handling follows the community's configured protocol, not the platform's default
- The community designates one or more data stewards who control third-party data access requests for that community

### 27.2 The `restricted` Visibility Level

The `restricted` visibility level (defined in §9.1) is specifically designed for contextual and ceremonially sensitive knowledge. Access is controlled not by a membership rule but by explicit designation from a community steward. Requirements:

- A `restricted` holon is invisible in standard field navigation and search
- It appears only to users in the steward's designated access list
- The steward can grant and revoke access at any time
- Restricted holons are never included in snapshots or exports unless the requesting user is on the access list

### 27.3 Anti-Extraction Protections

The platform must prevent bulk data collection that could be used to map communities without their consent:

- No public API for relationship graph traversal
- Logged-out visitors: maximum 1-hop exploration from any public holon
- Logged-in users with no connection to a community: maximum 2-hop exploration
- Rate limits on graph queries: maximum 200 graph queries per user per hour
- Explicit prohibition in terms of service against bulk data collection, scraping, and use of platform data for research without the community's consent
- Annual transparency reports disclosing the number and nature of third-party data access requests

### 27.4 Research and Third-Party Access

Academic researchers, journalists, and NGOs may wish to study communities on Holon. This access requires:

- For individual-level data: individual consent per user
- For community-level data: collective consent from the community steward, documented and logged
- No bulk data access via API under any circumstances
- Opt-in only — no community is enrolled in a research program without explicit steward approval

---

## 28. Structural Safety & Vulnerable Population Protections

*Derived from `05_convivial_design_and_data_sovereignty.md` §3.*

### 28.1 Stealth Mode

Users who need to be fully invisible to the platform's social graph can enable **Stealth Mode**. In Stealth Mode:

- The user does not appear in any other user's field, even as a named neighbor
- The user does not appear in search results
- The user cannot be referenced in a snapshot
- The user can still use Holon to map their own relational world

Stealth Mode is different from `private` visibility. `private` controls what others see when they navigate to your field. Stealth Mode removes you from others' views entirely, including cases where you would otherwise appear as a neighbor in someone else's field.

Stealth Mode is toggled from account settings. Its existence and operation must be documented clearly and not buried.

### 28.2 Signup Safety Information

At registration, before field access is granted, users receive a brief plain-language summary:

- What is visible to other logged-in users by default
- What is visible to logged-out visitors by default
- How to change visibility settings
- What "stealth mode" is and how to enable it
- A link to the full privacy guide

This summary must be presented as readable content — not as a terms of service agreement that users are conditioned to skip.

### 28.3 Graph Inference Mitigations

Even private relationships can be inferred from public graph patterns (re-identification through association). To mitigate:

- k-hop depth limits (see §26.3 above) limit how far non-connected users can traverse from a public holon
- The platform does not expose aggregate statistics about users' relationship counts, connection density, or community memberships to third parties
- The platform does not allow bulk export of the public graph in any form

---

## 29. Collective Identity & Non-Western Relational Models

*Derived from `05_convivial_design_and_data_sovereignty.md` §4.*

### 29.1 Community and Place Holons as Primary Anchors

The field opening experience must treat Community, Organization, and Place holons as fully first-class anchors — not as secondary contexts around a Person. Concretely:

- When a user first opens Holon and has no Person holon seeded yet, the system should offer "start from a place or community you're part of" as an equivalent path to "start from yourself"
- Community field views (with the community as anchor) must be as rich, navigable, and meaningful as Person field views
- Place holons must support full relationship depth — a river, a territory, or a ceremonial site can be the organizing center of a community's field

### 29.2 Gradient and Contextual Membership

The `member_of` relationship type supports `role` and `context` annotations (see §8.2). This allows communities to encode:

- Differentiated membership roles (elder, initiate, affiliate, seasonal participant) without requiring separate holon types
- Contextual relationships that exist in specific circumstances (ceremonial, historical, obligatory) without flattening them into binary present/absent

Communities are not required to use these fields — they are available for communities whose membership structures require them.

### 29.3 Cultural and Linguistic Accessibility

**Multilingual support (Phase 2 commitment):**
- Full UI translation: Spanish, French, Portuguese, Mandarin at minimum
- All user-generated content stored and displayed in its original language
- Relationship type names translatable by community administrators

**Low-bandwidth optimization:**
- The field must be usable on a 3G connection
- Initial field load should not require fetching more than the immediate neighborhood (k=1) of the anchor holon
- Images and audio attachments are lazy-loaded

**Minimal required text:**
- A holon requires only a name to be created; descriptions, tags, and metadata are never required
- The quick-create flow must be completable in two taps/clicks

---

## 30. Platform Governance

*Derived from `05_convivial_design_and_data_sovereignty.md` §7.*

### Phase 1–2 (Founding period)

- Founder-led product and policy decisions
- A public advisory group including representatives from: indigenous communities engaged with digital sovereignty, digital rights and civil liberties organizations, communities that have been materially harmed by social platforms
- Public commitment to the principles in this document and in `05_convivial_design_and_data_sovereignty.md`
- Explicit policy: no sale of user or community relational data under any circumstances

### Phase 2–3 (Community governance layer)

- Elected or appointed community representatives with formal input into platform policy decisions
- An independent data ethics board with oversight of privacy policies and third-party data requests
- Annual transparency reports: government data requests, third-party research access requests, policy changes, terms of service modifications

### Phase 3 and beyond (Path to community ownership)

- Formal exploration of cooperative or multi-stakeholder governance structures
- Right-of-first-refusal for a community ownership transition if the company is ever acquired
- Commitment to open-sourcing the field simulation layer on a defined timeline regardless of commercial outcome

---

## 31. Core Product Insight

The product is not the graph, the nodes, the circles, or the animation.

The product is the mapping between human intent and dynamic relational structure.

Every interaction must answer this question:

> What did the user just express attention, affinity, curiosity, or belonging toward?

Then the system should convert that into visible relational reconfiguration.
