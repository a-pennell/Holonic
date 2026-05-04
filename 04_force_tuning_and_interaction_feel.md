# Holon
## Force Tuning + Interaction Feel Specification

---

## Overview

This document defines how Holon's field should feel.

The goal is not merely to render a graph. The goal is to create an interface where relationships feel alive, malleable, contextual, and temporarily stabilizable.

The product experience depends on translating user intent into force dynamics.

---

## 1. Core Feel Principle

The field must be:

> Stable locally, fluid globally.

That means:

- The focused area should feel calm, legible, and grounded.
- The surrounding field should feel alive, soft, and reconfigurable.
- The whole system should never feel chaotic, random, or purely decorative.

---

## 2. Force Categories

### 2.1 Edge Attraction

Relationship edges pull related holons toward each other.

```ts
F_attract = k_edge * edgeWeight * (distance - idealDistance)
```

Recommended initial range:

```ts
k_edge = 0.015 to 0.08
idealDistance = 80 to 220
```

Use lower values for ambient state and higher values during focus.

---

### 2.2 Global Repulsion

Nodes repel each other to prevent overlap.

```ts
F_repel = k_repel / max(distance^2, minDistance^2)
```

Recommended initial range:

```ts
k_repel = 500 to 4000
minDistance = 24 to 60
```

Repulsion should be strong enough for readability but not so strong that the field feels explosive.

---

### 2.3 Containment Gravity

Containment edges pull children toward the parent holon's region.

```ts
F_contain = k_contain * containmentWeight * (parentCenter - childPosition)
```

Recommended initial range:

```ts
k_contain = 0.01 to 0.05
containmentWeight = 0.4 to 1.0
```

Containment should feel soft, not like a rigid folder tree.

---

### 2.4 Focus Gravity

When a holon is focused, it is pulled toward the visual center.

```ts
F_focus = k_focus * (viewportCenter - nodePosition)
```

Recommended initial range:

```ts
k_focus = 0.08 to 0.22
```

Focus gravity should be strong enough to create a clear anchor but not so strong that the node snaps abruptly.

---

### 2.5 Damping

Damping reduces velocity and creates calm motion.

```ts
velocity *= damping
```

Recommended initial range:

```ts
damping = 0.82 to 0.94
```

Higher damping creates a calmer, heavier field. Lower damping creates a more lively but potentially chaotic field.

Recommended default:

```ts
damping = 0.88
```

---

## 3. State-Specific Tuning

### 3.1 Ambient State

Ambient should feel gently alive but not distracting.

```ts
const ambientForces = {
  k_edge: 0.02,
  k_repel: 1200,
  k_contain: 0.012,
  k_focus: 0,
  damping: 0.9,
  ambientDrift: 0.002
}
```

Behavior:

- Subtle movement
- No dominant center
- Weak relationship pull
- Low visual intensity

---

### 3.2 Pre-Focus State

Pre-focus begins when a user hovers, rests, or partially gestures toward a holon.

```ts
const preFocusForces = {
  k_edge: 0.035,
  k_repel: 1400,
  k_contain: 0.018,
  k_focus: 0.04,
  damping: 0.89,
  localRadius: 280
}
```

Behavior:

- Candidate node becomes slightly heavier.
- Nearby relationships become more visible.
- Neighboring nodes subtly orient toward the candidate.
- The user should feel the field noticing their attention.

---

### 3.3 Focus State

Focus is the primary stabilization state.

```ts
const focusForces = {
  k_edge: 0.055,
  k_repel: 1800,
  k_contain: 0.025,
  k_focus: 0.14,
  damping: 0.88,
  focusRadius: 420
}
```

Behavior:

- Selected holon moves toward center.
- Strongly related holons move closer.
- Weakly related holons fade and move outward.
- The field becomes locally stable.

---

### 3.4 Deep Focus State

Deep focus reveals what is inside a holon.

```ts
const deepFocusForces = {
  k_edge: 0.06,
  k_repel: 2400,
  k_contain: 0.04,
  k_focus: 0.16,
  damping: 0.9,
  childExpansionRadius: 520
}
```

Behavior:

- Children expand into view.
- The parent becomes a soft boundary or region.
- Related external holons remain peripheral.
- The user feels like they have entered a living interior.

---

### 3.5 Lens Transition State

Lens transitions should reorganize the field without breaking continuity.

```ts
const transitionForces = {
  k_edge: 0.045,
  k_repel: 2000,
  k_contain: 0.02,
  k_focus: 0.1,
  damping: 0.86,
  transitionDurationMs: 600
}
```

Behavior:

- Nodes do not disappear abruptly.
- Edges fade and strengthen gradually.
- Relationship weights interpolate over time.
- The user should feel reality being reweighted, not replaced.

---

### 3.6 Relax State

Relax releases the current anchor.

```ts
const relaxForces = {
  k_edge: 0.025,
  k_repel: 1300,
  k_contain: 0.014,
  k_focus: 0,
  damping: 0.91,
  relaxationDurationMs: 800
}
```

Behavior:

- Focused node loses dominance.
- Peripheral nodes regain soft visibility.
- The field returns toward ambient equilibrium.

---

## 4. Gesture to Force Mapping

### 4.1 Hover

Intent:

> I may be interested in this.

Force effect:

```ts
node.mass += 0.15
node.focusWeight += 0.2
neighbor.edgeVisibility += 0.15
```

Feel:

- Gentle preview
- No commitment
- Nearby holons become slightly clearer

---

### 4.2 Click / Tap

Intent:

> Stabilize this.

Force effect:

```ts
state = "FOCUS"
activeAnchor = nodeId
node.mass += 0.6
node.focusWeight = 1.0
k_focus = focusForces.k_focus
```

Feel:

- The selected node becomes the local center of gravity.
- Related nodes come forward.
- The world reorganizes around attention.

---

### 4.3 Double Click / Enter

Intent:

> Take me inside this.

Force effect:

```ts
state = "DEEP_FOCUS"
expandChildren(nodeId)
increaseContainmentForces(nodeId)
```

Feel:

- A boundary opens.
- Children differentiate.
- External nodes soften.

---

### 4.4 Drag Node

Intent:

> This belongs closer or farther away.

Force effect:

```ts
node.position = pointerPosition
connectedNodes.receiveDragImpulse()
recordAffinitySignal(nodeId, targetRegion)
```

Feel:

- The node follows the user.
- Connected nodes tug along behind it.
- The system learns from the adjustment.

Important: dragging should not feel like moving an icon on a desktop. It should feel like pulling on a fabric of relationships.

---

### 4.5 Zoom

Intent:

> Change scale.

Force effect:

```ts
if (zoomLevel < clusterThreshold) {
  clusterNodes()
  increaseMetaNodeGravity()
} else {
  expandClusters()
  increaseLocalRepulsion()
}
```

Feel:

- Zooming out reveals larger wholes.
- Zooming in reveals internal differentiation.
- Scale changes meaning, not just size.

---

### 4.6 Pan

Intent:

> Move my attention across the field.

Force effect:

```ts
camera.position += pointerDelta
```

Feel:

- Panning should not change the simulation directly.
- The camera moves, not the world.

---

### 4.7 Lens Switch

Intent:

> Show this world from another angle.

Force effect:

```ts
state = "TRANSITION"
interpolateEdgeWeights(oldLens, newLens)
interpolateNodeVisibility(oldLens, newLens)
updateForceOverrides(newLens)
```

Feel:

- The field reinterprets itself.
- Nothing hard-cuts.
- Nodes and relationships migrate into new significance.

---

## 5. Visual Tuning

### 5.1 Node Size

Node size may encode:

- Focus intensity
- Connectivity
- Recency
- User-defined importance
- Community energy

Recommended radius range:

```ts
radius = 12 to 80
```

Focused anchor:

```ts
radiusMultiplier = 1.2 to 1.6
```

---

### 5.2 Edge Opacity

Edge opacity should reflect relationship strength and current lens relevance.

```ts
edgeOpacity = baseOpacity * edgeWeight * lensWeight * focusRelevance
```

Recommended range:

```ts
edgeOpacity = 0.05 to 0.65
```

Edges should rarely be fully opaque.

---

### 5.3 Boundary Softness

Containment boundaries should use soft radial gradients rather than hard strokes.

Recommended:

```ts
boundaryBlur = 20 to 80
boundaryOpacity = 0.08 to 0.24
```

The boundary should imply region, not enclosure.

---

### 5.4 Label Visibility

Labels should appear based on:

- Focus relevance
- Zoom level
- Node size
- Hover state
- Search state

Rules:

```ts
showLabel = focusRelevance > 0.5 || nodeRadius > 32 || isHovered || isSearchResult
```

Avoid showing all labels at once.

---

## 6. Lens-Specific Tuning

### 6.1 People Lens

Prioritize social relationships.

```ts
peopleLens = {
  personNodeVisibility: 1.0,
  projectNodeVisibility: 0.5,
  placeNodeVisibility: 0.4,
  socialEdgeWeightMultiplier: 1.5,
  containmentEdgeWeightMultiplier: 0.6
}
```

Feel:

- People come forward.
- Projects and communities become context.

---

### 6.2 Project Lens

Prioritize contribution and structure.

```ts
projectLens = {
  projectNodeVisibility: 1.0,
  contributionEdgeWeightMultiplier: 1.6,
  personNodeVisibility: 0.65,
  valueNodeVisibility: 0.45
}
```

Feel:

- Work becomes central.
- People appear as contributors.
- Related concepts and documents become supporting structure.

---

### 6.3 Values Lens

Prioritize resonance and meaning.

```ts
valuesLens = {
  valueNodeVisibility: 1.0,
  communityNodeVisibility: 0.8,
  projectNodeVisibility: 0.7,
  valueAlignmentMultiplier: 1.7,
  socialEdgeWeightMultiplier: 0.7
}
```

Feel:

- Shared values become attractors.
- Communities and people reorganize around meaning rather than proximity.

---

### 6.4 Energy Lens

Prioritize activity, contribution, and momentum.

```ts
energyLens = {
  recentActivityMultiplier: 1.8,
  staleNodeVisibility: 0.25,
  overloadedPersonHighlight: true,
  contributionEdgeWeightMultiplier: 1.5
}
```

Feel:

- Active regions brighten and pull inward.
- Dormant structures recede.
- Overloaded or central actors become visible.

---

## 7. Avoiding Bad Feel

### 7.1 Avoid Chaos

Symptoms:

- Nodes jitter constantly.
- Labels become unreadable.
- User cannot predict what will happen.

Fixes:

- Increase damping.
- Freeze low-relevance nodes.
- Cap maximum velocity.
- Reduce ambient drift.

```ts
maxVelocity = 8 to 20 px/frame
```

---

### 7.2 Avoid Deadness

Symptoms:

- The field feels static.
- Focus feels like opening a page.
- Lens changes feel like filters.

Fixes:

- Add subtle ambient drift.
- Animate edge reweighting.
- Use soft transitions.
- Preserve low-level motion in peripheral regions.

---

### 7.3 Avoid Graph Toy Syndrome

Symptoms:

- It looks cool but does not help the user understand anything.
- Users drag nodes for fun but do not form meaning.
- No clear task completion.

Fixes:

- Design around canonical jobs.
- Use lenses with real semantic value.
- Provide guided prompts.
- Make focus states legible and useful.

---

## 8. Default Force Configuration

Use this as an initial prototype baseline.

```ts
export const defaultForceConfig = {
  ambient: {
    k_edge: 0.02,
    k_repel: 1200,
    k_contain: 0.012,
    k_focus: 0,
    damping: 0.9,
    ambientDrift: 0.002
  },

  preFocus: {
    k_edge: 0.035,
    k_repel: 1400,
    k_contain: 0.018,
    k_focus: 0.04,
    damping: 0.89,
    localRadius: 280
  },

  focus: {
    k_edge: 0.055,
    k_repel: 1800,
    k_contain: 0.025,
    k_focus: 0.14,
    damping: 0.88,
    focusRadius: 420
  },

  deepFocus: {
    k_edge: 0.06,
    k_repel: 2400,
    k_contain: 0.04,
    k_focus: 0.16,
    damping: 0.9,
    childExpansionRadius: 520
  },

  transition: {
    k_edge: 0.045,
    k_repel: 2000,
    k_contain: 0.02,
    k_focus: 0.1,
    damping: 0.86,
    transitionDurationMs: 600
  },

  relax: {
    k_edge: 0.025,
    k_repel: 1300,
    k_contain: 0.014,
    k_focus: 0,
    damping: 0.91,
    relaxationDurationMs: 800
  }
}
```

---

## 9. Design Heuristic

Every interaction should answer this question:

> What did the user just express attention, affinity, curiosity, or belonging toward?

Then the system should convert that into visible relational reconfiguration.

---

## 10. Final Tuning Principle

The field should not feel like a diagram.

It should feel like a living, navigable medium where structure appears through attention.

