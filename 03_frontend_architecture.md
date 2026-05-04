# Holon
## Exact Frontend Architecture

---

## Guiding Constraint

Holon is not a page-based React app.

It is a real-time simulation loop embedded inside a React application.

React should orchestrate the app shell, controls, and state boundaries. The simulation layer owns the actual field behavior.

---

## Recommended Stack

- React
- TypeScript
- PixiJS for 2D WebGL rendering
- Zustand for interaction and UI state
- React Query or SWR for server state
- Web Workers for physics simulation
- Optional D3 modules for math utilities only
- Vite or Next.js depending on routing and deployment requirements

PixiJS is preferred over Three.js for the first version because the product is visually 2D, circle-based, soft, and spatial. Three.js can be considered later if depth, 3D space, or advanced shaders become central.

---

## High-Level Frontend Layers

```text
React Shell
    ↓
Interaction Engine
    ↓
Lens Engine
    ↓
Field Engine / Physics Worker
    ↓
WebGL Renderer
```

---

## 1. React Shell

### Responsibilities

- Mount and size the canvas
- Render UI chrome
- Render lens controls
- Render search and command palette
- Render onboarding and empty states
- Bridge user input to the Interaction Engine

### Non-Responsibilities

React should not:

- Store every node position
- Re-render every frame
- Own simulation state
- Animate field nodes directly

---

## 2. Interaction Engine

The Interaction Engine is the product logic layer.

### Responsibilities

- Interpret gestures
- Manage state machine transitions
- Convert user intent into force adjustments
- Coordinate focus, deep focus, release, and lens transition
- Emit commands to the Field Engine

Example:

```ts
function onNodeClick(nodeId: HolonID) {
  interactionStore.setState({
    mode: "FOCUS",
    activeAnchor: nodeId
  })

  fieldWorker.postMessage({
    type: "SET_FOCUS_ANCHOR",
    payload: { nodeId }
  })
}
```

---

## 3. Field Engine

The Field Engine is the simulation core.

### Responsibilities

- Maintain node positions
- Maintain node velocities
- Apply force equations
- Apply damping
- Handle clustering
- Handle semantic zoom
- Return position buffers to renderer

### Runtime Location

The Field Engine should run in a Web Worker.

This prevents physics calculations from blocking user input and rendering.

> For force constants, state-specific tuning, and gesture-to-force mappings, see [04_force_tuning_and_interaction_feel.md](04_force_tuning_and_interaction_feel.md).

---

## 4. Renderer

The renderer draws the field.

### Responsibilities

- Draw circles
- Draw edges
- Draw labels
- Draw soft containment boundaries
- Apply opacity, blur, gradients, and scale
- Animate visual transitions
- Maintain camera transform

### Recommendation

Use PixiJS with custom rendering abstractions:

- NodeRenderer
- EdgeRenderer
- LabelRenderer
- BoundaryRenderer
- CameraController

---

## 5. Lens Engine

A lens transforms the graph before or during simulation.

```ts
interface Lens {
  id: string
  label: string
  nodeVisibility(node: Holon): number
  edgeWeight(edge: Edge): number
  forceOverrides?: Partial<ForceConfig>
  groupingStrategy?: GroupingStrategy
}
```

Lens changes should feel like a continuous reconfiguration, not a hard filter.

---

## 6. State Management

Holon needs three categories of frontend state.

### 6.1 Simulation State

Owned by the worker.

```ts
interface SimulationState {
  positions: Float32Array
  velocities: Float32Array
  masses: Float32Array
  focusWeights: Float32Array
}
```

This state should not live in React.

### 6.2 Interaction State

Owned by Zustand.

```ts
interface InteractionState {
  mode: "AMBIENT" | "PRE_FOCUS" | "FOCUS" | "DEEP_FOCUS" | "TRANSITION" | "RELAX"
  activeAnchor: HolonID | null
  hoverNode: HolonID | null
  activeLens: LensID
  zoomLevel: number
  selectedNodeIds: HolonID[]
}
```

### 6.3 Server State

Owned by React Query or SWR.

Includes:

- Holons
- Edges
- User metadata
- Community metadata
- Saved layout hints
- Permissions

---

## 7. Worker Communication

### Command Messages

```ts
fieldWorker.postMessage({
  type: "APPLY_LENS",
  payload: { lensId, lensConfig }
})
```

```ts
fieldWorker.postMessage({
  type: "SET_FOCUS_ANCHOR",
  payload: { nodeId }
})
```

```ts
fieldWorker.postMessage({
  type: "SET_ZOOM_LEVEL",
  payload: { zoomLevel }
})
```

### Worker Response

Use transferable buffers where possible.

```ts
postMessage({
  type: "POSITIONS_UPDATED",
  payload: {
    positionsBuffer,
    visualStateBuffer
  }
}, [positionsBuffer, visualStateBuffer])
```

---

## 8. Rendering Pipeline

### Frame Loop

```ts
function animationLoop() {
  renderer.renderLatestFieldState()
  requestAnimationFrame(animationLoop)
}
```

The renderer should render the latest available simulation state. It should not wait synchronously for the worker.

### Node Rendering

Each node should be rendered with:

- x position
- y position
- radius
- opacity
- label visibility
- blur or softness
- focus intensity
- containment membership

### Edge Rendering

Each edge should be rendered with:

- source position
- target position
- opacity
- curvature
- thickness
- relationship type styling

---

## 9. Folder Structure

```text
/src
  /app
    App.tsx
    routes.tsx

  /components
    CanvasHost.tsx
    LensSwitcher.tsx
    SearchCommand.tsx
    NodeInspector.tsx
    OnboardingOverlay.tsx

  /engine
    /interaction
      stateMachine.ts
      gestures.ts
      intentSignals.ts

    /field
      physics.ts
      forces.ts
      integrator.ts
      clustering.ts
      semanticZoom.ts
      fieldTypes.ts

    /lens
      lensEngine.ts
      builtInLenses.ts
      lensTypes.ts

  /renderer
    renderer.ts
    nodeRenderer.ts
    edgeRenderer.ts
    labelRenderer.ts
    boundaryRenderer.ts
    camera.ts

  /workers
    fieldWorker.ts
    workerProtocol.ts

  /store
    useInteractionStore.ts
    usePreferencesStore.ts

  /api
    graphClient.ts
    queryKeys.ts

  /types
    holon.ts
    edge.ts
    graph.ts
```

---

## 10. Minimal Build Plan

### Phase 1: Static Field Prototype

- Render nodes and edges
- Support pan and zoom
- Load sample graph data
- Render circles with labels

### Phase 2: Physics Prototype

- Add force-directed simulation
- Add damping
- Add click-to-focus
- Add hover pre-focus

### Phase 3: Lens Prototype

- Add People Lens
- Add Project Lens
- Add Values Lens
- Smoothly reweight edge strengths

### Phase 4: Semantic Zoom + Clustering

- Collapse distant nodes into meta-circles
- Expand clusters on zoom
- Preserve spatial continuity

### Phase 5: Persistence + Creation

- Create holons
- Create relationships
- Persist layout hints
- Support local and server-backed data

---

## 11. Engineering Rules

1. React does not own node positions.
2. The worker owns simulation state.
3. Rendering reads from buffers, not React props.
4. Lens changes should reweight, not replace, the graph.
5. Motion is cognition, not decoration.
6. The interface should be stable locally and fluid globally.

