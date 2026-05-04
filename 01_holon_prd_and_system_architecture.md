# Holon
## Product Requirements Document (PRD) + System Architecture

---

## 1. Product Overview

**Product Name:** Holon  
**Category:** Visual Social Network / Relational Operating System

### Core Idea

Holon is a platform where people, ideas, projects, communities, places, and organizations are represented as dynamic relational entities. Each entity is both a whole and a part: something with its own identity and something embedded within larger contexts.

Users do not navigate static pages. They stabilize, reshape, and move through a living relational field.

---

## 2. Problem Statement

Existing social platforms flatten identity into profiles, feeds, groups, and posts. They make people legible as fragments but not as living relational systems.

Common limitations include:

- Identity is flattened into a single profile.
- Context is fragmented across disconnected posts and groups.
- Communities are siloed and rarely represented as nested or overlapping systems.
- Interfaces are static, page-based, and hierarchy-driven.
- Relationships are usually binary rather than gradient, contextual, or evolving.

Holon addresses this by replacing page-based navigation with a visual, fluid, multi-scale relational field.

---

## 3. Product Vision

Create a living interface where users can see, navigate, and evolve themselves, communities, organizations, ideas, and projects as interconnected systems.

The product should feel less like a traditional social app and more like a relational map of human systems.

---

## 4. Core Principles

### 4.1 Fluidity Over Fixity

Nothing is permanently fixed. A structure appears stable only because the user has temporarily stabilized it through attention, selection, zoom, or lens.

### 4.2 Spatial Over Temporal

The primary interface is not a feed. It is a field.

Time still exists, but it does not dominate the experience.

### 4.3 Relational Over Atomic

Entities are not isolated objects. They derive meaning from their relationships.

### 4.4 Multi-Scale Identity

Users are not profiles. They are dynamic networks of roles, values, projects, communities, relationships, places, and ideas.

### 4.5 User as Stabilizer

The system is always in motion. The user creates temporary stability by focusing, zooming, dragging, or changing lenses.

---

## 5. Core Concepts

### 5.1 Holon

A holon is the core unit of the system.

A holon can be:

- A person
- A project
- An idea
- A place
- A community
- An organization
- An event
- A document
- A value
- A movement

Each holon can contain other holons, be contained by other holons, and relate laterally to other holons.

### 5.2 Relationships

Relationships are typed, weighted edges between holons.

Example relationship types:

- `contains`
- `relates_to`
- `contributes_to`
- `member_of`
- `inspired_by`
- `located_in`
- `evolves_into`
- `overlaps_with`

Relationships are not merely present or absent. They have strength, context, and directionality.

### 5.3 Field

The field is the continuous visual environment where holons and relationships are rendered, moved, stabilized, clustered, expanded, and reweighted.

The field replaces traditional navigation.

### 5.4 Lens

A lens is a perspective function that changes how the field behaves.

A lens can:

- Reweight relationships
- Prioritize certain holon types
- Collapse or expand clusters
- Change visual emphasis
- Alter force constants
- Surface hidden relationships

Examples:

- People Lens
- Project Lens
- Values Lens
- Geography Lens
- Organization Lens
- Energy Lens
- Overlap With Me Lens

---

## 6. Core User Experience

### 6.1 Primary Interaction Model

Users interact through:

- Zooming
- Panning
- Selecting
- Dragging
- Hovering
- Lens switching
- Deep focusing
- Relaxing back into the wider field

The system responds by reconfiguring in real time.

### 6.2 Core States

| State | Description |
|---|---|
| Ambient | The field gently drifts with no dominant anchor. |
| Pre-Focus | A hovered or partially selected holon subtly attracts nearby context. |
| Focus | A selected holon stabilizes as the active anchor. |
| Deep Focus | The selected holon expands internally, revealing children and substructure. |
| Transition | A lens or major perspective change reweights the field. |
| Relax | The field returns toward a looser equilibrium. |

---

## 7. MVP Scope

### 7.1 Must Have

- User authentication
- Holon creation and editing
- Relationship creation and editing
- Basic visual field rendering
- Circle-based node representation
- Focus interaction
- Parent/child visual containment
- Basic relationship edges
- 2–3 initial lenses
- Semantic zoom prototype
- Local layout persistence

### 7.2 Should Have

- Clustering
- Smooth transitions between field states
- Drag-to-reweight affinity signals
- Search-to-focus interaction
- Basic profile/identity import flow
- Shareable field snapshots

### 7.3 Later

- AI-assisted holon creation
- AI-assisted relationship suggestions
- Multi-user shared fields
- Community governance models
- Activity and contribution overlays
- Real-time collaboration
- Import from personal knowledge systems

---

## 8. System Architecture

### 8.1 High-Level Architecture

```text
Client Web App
  ├── React Shell
  ├── WebGL Renderer
  ├── Interaction Engine
  ├── Lens Engine
  └── Field Simulation Worker
↓
Graph API Service
↓
Graph Database + Cache
↓
Event / Sync Layer
```

---

## 9. Frontend Architecture Overview

The frontend should be treated as a simulation application, not as a page-based React app.

React should orchestrate UI chrome and application shell. It should not control the position of every node.

Core frontend layers:

1. React Shell
2. Interaction Engine
3. Lens Engine
4. Field Engine
5. WebGL Renderer
6. Worker Bridge
7. State Store
8. API Client

> See [03_frontend_architecture.md](03_frontend_architecture.md) for the complete specification.

---

## 10. Backend Architecture Overview

### 10.1 Graph Service

The Graph Service exposes APIs for querying and mutating holons and edges.

Core operations:

- Create holon
- Update holon
- Delete holon
- Create edge
- Update edge
- Delete edge
- Query neighborhood
- Query by lens
- Persist layout preference
- Fetch visible subgraph

### 10.2 Graph Database

A graph database is recommended for the core relationship model.

Candidate technologies:

- Neo4j
- ArangoDB
- PostgreSQL with graph extensions
- Custom graph layer over PostgreSQL for early MVP

### 10.3 Cache Layer

The cache stores:

- k-hop neighborhoods
- frequently accessed subgraphs
- lens-transformed subgraphs
- user-specific layout state

Redis or an in-memory cache can work for early versions.

### 10.4 Event System

An event layer supports real-time collaboration and system updates.

Events may include:

- Holon created
- Holon updated
- Edge created
- Edge weight changed
- User entered field
- User focused holon
- Shared field changed

---

## 11. Runtime Field State

```ts
interface FieldState {
  visibleNodes: HolonID[]
  visibleEdges: EdgeID[]
  nodePositions: Map<HolonID, Vector2>
  nodeVelocities: Map<HolonID, Vector2>
  nodeMass: Map<HolonID, number>
  nodeFocus: Map<HolonID, number>
  edgeTension: Map<EdgeID, number>
  activeLens: LensID
  activeAnchor: HolonID | null
  zoomLevel: number
  camera: CameraState
}
```

---

## 12. Core Product Insight

The product is not the graph, the nodes, the circles, or the animation.

The product is the mapping between human intent and dynamic relational structure.

