# Holon
## Build Phases

---

## Overview

There are two sequences to hold simultaneously: the **frontend build steps**, which are purely technical and must be done in order, and the **product launch phases**, which are feature and market milestones. The frontend build steps live inside Product Phase 1.

```
Project Scaffold
      ↓
  Step 1: Static Renderer          ─┐
  Step 2: Physics & Interaction     │  Product Phase 1
  Step 3: Backend & Real Data       │  Field Foundation
  Step 4: Lenses & Consent          │
  Step 5: Sharing & Polish          │
                                   ─┘
      ↓
Product Phase 2: Relational Network
      ↓
Product Phase 3: Living Systems
```

---

## Project Scaffold

**When:** Before any feature work.  
**Duration:** Half a day.  
**Dependencies:** None.

- Initialize Next.js + TypeScript project using the folder structure in `03_frontend_architecture.md` §9
- Run the initial migrations from `06_database_schema.md` against a local PostgreSQL instance
- Wire up Auth.js with the database session adapter tables
- Set up Zustand, React Query, and PixiJS as dependencies
- Configure the Web Worker build target in Next.js
- Basic CI: lint and typecheck on every push

The scaffold is done when a developer can clone the repo, run one command, and have the app start without errors.

---

## Product Phase 1 — Field Foundation

**Goal:** Prove the core relational field experience works. Does the field feel alive? Do users understand themselves and others differently through it?

**Exit criteria:** A real cohort of users can sign up, build a field, explore another person's field, and report that they understood something they couldn't have understood from a profile.

### Step 1 — Static Renderer

**No backend required.**

Build the rendering layer in isolation with hardcoded sample graph data.

Deliverables:
- PixiJS canvas mounted inside the React shell
- Circles rendered with labels, radius encoding a placeholder mass value
- Edges rendered with opacity encoding a placeholder weight value
- Pan (pointer drag on empty space) and pinch/scroll zoom working
- Camera transform applied correctly

**Why this comes first:** If PixiJS is the wrong tool, or if the visual language doesn't feel right at all, this is the cheapest moment to discover it — before physics, workers, or any backend work.

**Done when:** The sample field renders at 60fps on a modern laptop and feels spatially coherent when panning and zooming.

---

### Step 2 — Physics & Interaction

**No backend required.** This is the highest-risk step in the entire build.

Wire the Web Worker and implement the full force simulation and interaction state machine using the constants in `04_force_tuning_and_interaction_feel.md`.

Deliverables:
- Field Engine running in a Web Worker
- All 6 interaction states implemented: Ambient → Pre-Focus → Focus → Deep Focus → Transition → Relax
- Gesture handlers: hover, click/tap, double-click, drag node, pinch/scroll zoom, pan, Escape
- Force categories: edge attraction, global repulsion, containment gravity, focus gravity, damping
- Ambient drift in the resting state
- Smooth transitions between states (no snapping)
- Renderer reading from position buffers, not React state

**The critical validation gate:** Before proceeding to Step 3, test this prototype with 3–5 real people using hardcoded data. The physics and interaction feel are the product's core bet. If the field feels like a diagram rather than a living medium, no amount of real data or feature work will fix it. The force constants in `04_force_tuning_and_interaction_feel.md` are starting points — expect tuning iterations here.

**Done when:** Someone unfamiliar with the project can interact with the field for 5 minutes and describe it as feeling "alive" or "responsive," not "like a graph tool."

---

### Step 3 — Backend & Real Data

Connect the frontend to a real database and API. By the end of this step, the first complete user flow works end-to-end.

Deliverables:
- All auth endpoints from `07_api_specification.md` (register, login, logout, password reset)
- `GET /field/:anchorId` powering the renderer with real graph data
- `POST /holons` and `PATCH /holons/:id` from the UI
- `POST /relationships` with the drag-to-connect gesture wired to the API
- `GET /users/me` and `PATCH /users/me`
- 3-step onboarding flow creating the user's identity holon and first connections
- Empty state handling (zero holons, zero relationships)
- Visibility filtering enforced server-side on all field queries

**Done when:** A new user can sign up, complete onboarding, see their own field with real data, and create additional holons and relationships that persist across sessions.

---

### Step 4 — Lenses & Consent

Deliverables:
- Identity, People, and Values lenses implemented server-side (lens weight computation in `GET /field`)
- Lens switcher in the UI chrome
- 600ms continuous field reweighting transition on lens switch (no hard cut)
- Drag-to-connect relationship creation with the type picker
- `member_of` consent workflow: pending edge in creator's field → notification → confirm/decline endpoints
- `GET /relationships/pending` and notification panel
- `POST /relationships/:id/confirm` and `POST /relationships/:id/decline`

**Done when:** A user can switch lenses and watch the field reorganize fluidly, and a consent-required relationship request moves correctly through the pending → confirmed flow.

---

### Step 5 — Sharing & Polish

Deliverables:
- `POST /snapshots` and `GET /snapshots/:token` (public, no auth)
- Shareable link generation in the UI chrome
- Snapshot renderer (read-only field with the frozen node/edge blob)
- Search-to-focus command palette (`GET /search`)
- Stealth mode toggle in account settings
- Full JSON data export from account settings
- Simulation inspector (optional mode exposing current force values in plain language)
- Keyboard shortcuts: Tab to cycle focus, Enter to expand, Escape to relax, Cmd+K for search, C to create
- Performance pass: target <1.5s initial render, 60fps simulation, <300ms focus transition
- Accessibility: keyboard navigation through the full interaction model, ARIA live region for state changes, reduced motion support

**Done when:** The MVP must-have list in `00_full_prd.md` §20 is fully satisfied and the performance targets in §19.2 are met on a mid-range laptop.

---

## Product Phase 2 — Relational Network

**Goal:** Cross-user discovery and community formation are working. The network starts to have value beyond individual field mapping.

**When to start:** After Phase 1 has been validated with a real user cohort. What gets built here should be shaped by what the first cohort actually does — the current spec is a starting point, not a fixed contract.

Notable additions:
- Community discovery via Values lens over public community holons (requires seeding an initial community set before launch)
- Activity signals and Energy lens
- Mobile web (read-first)
- Tablet touch optimization
- Relationship weight adjustment UI
- Project and Geography lenses
- Snapshot iframe embeds
- OAuth login (Google, GitHub)
- CSV import

**The network seeding problem:** At Phase 2 launch, there are no public community holons for the Values lens to explore. Before opening Phase 2 to new users, seed 20–30 real community holons manually or via a private cohort. The Values lens community discovery experience depends on this existing graph.

---

## Product Phase 3 — Living Systems

**Goal:** Communities and organizations use Holon as a coordination and sensemaking layer, not just personal mapping.

**When to start:** After Phase 2 has demonstrated that cross-user discovery and community formation actually work at small scale.

Notable additions:
- Shared live fields (real-time co-navigation)
- Community governance tooling (roles, steward transfer, invite-only)
- AI-assisted holon and relationship creation
- Custom lenses
- Multi-steward holons
- Federation / self-hosted instances (see `05_convivial_design_and_data_sovereignty.md` §1)
- Native mobile

The spec for Phase 3 is intentionally high-level. Requirements will evolve significantly based on how Phase 2 communities actually use the platform.

---

## Key Sequencing Principle

**Do not build Step 3 until Step 2 is validated.**

The temptation will be to work on the backend in parallel with the physics prototype to save time. Resist it. The interaction feel is the product's hardest problem and its most important differentiator. Building a full backend on top of an unvalidated simulation is a common failure mode for graph-based products — the feature work accumulates, the physics never quite feel right, and the result is exactly the "graph toy syndrome" identified in `04_force_tuning_and_interaction_feel.md` §7.3.

The static renderer (Step 1) and physics prototype (Step 2) together represent maybe 2–3 weeks of focused frontend work. That investment in validation is cheap compared to the cost of rebuilding interaction feel after a full backend is in place.
