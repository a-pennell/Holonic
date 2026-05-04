# Holon
## Canonical Jobs To Be Done + End-to-End User Flows

---

## Overview

Holon should not begin as a generic social network. It should begin by serving a small number of high-value relational jobs better than existing tools.

The initial product wedge should be:

> A visual relational map for people and communities who want to understand belonging, contribution, overlap, and context.

---

## JTBD 1: Help Me Understand a Person Beyond Their Profile

### User Situation

A user finds someone interesting and wants to understand who they are, what they care about, what they are part of, and where there may be overlap.

### Existing Behavior

In traditional social apps, the user would:

- View a profile
- Scroll posts
- Check mutual followers
- Infer identity from fragments

This is shallow and temporally noisy.

### Holon Behavior

The user enters the person's relational field.

---

### Flow

#### Step 1: Select a Person Circle

The selected person stabilizes at the center.

Surrounding holons appear:

- Projects
- Communities
- Values
- Places
- People
- Recent activity
- Writings
- Organizations

#### Step 2: System Enters Focus

```ts
state = "FOCUS"
activeAnchor = personId
activeLens = "identity"
```

The selected person becomes the gravitational anchor.

#### Step 3: Related Holons Move Inward

Strongest relationships appear closest. Weaker or less relevant relationships remain peripheral or softly faded.

Example visual structure:

```text
              Rewilding
                  ○

    Asheville Commons ○       ○ EHR Design

                ◎ Maya

       ○ Mutual Friend      ○ Integral Theory
```

#### Step 4: User Switches to Overlap With Me

The field reorganizes around shared relationships.

Emphasized relationships may include:

- Shared communities
- Shared interests
- Shared projects
- Shared values
- Geographic proximity
- Mutual collaborators

```ts
activeLens = "overlap_with_me"
```

#### Step 5: User Deep-Focuses Into One Overlap

Example: Rewilding.

The field now shows:

- How the other person relates to rewilding
- How the user relates to rewilding
- Adjacent communities
- Active projects
- Shared people

#### Success Moment

The user thinks:

> I understand this person in context, not as a profile.

---

## JTBD 2: Help Me Find Where I Belong

### User Situation

A user feels drawn to ecological, intellectual, creative, spiritual, local, professional, or civic communities but does not know where they fit.

They are not primarily looking for content.

They are looking for resonance.

---

### Flow

#### Step 1: Start From Self

The field opens around the user's self-circle.

Visible holons include:

- Interests
- Values
- Projects
- Places
- People
- Communities
- Organizations
- Open invitations

#### Step 2: Apply Values Lens

The graph reweights toward values rather than social proximity.

```ts
activeLens = "values"
```

Communities move closer based on alignment.

Example:

```text
                ○ Local Food Commons

    ○ Rewilding Circle       ○ Tool Library

              ◎ Me

    ○ Mutual Aid Network     ○ Contemplative Design
```

#### Step 3: User Drags Ecological Living Closer

Dragging is not merely layout customization. It communicates affinity.

```ts
userIntentSignal = {
  type: "affinity_adjustment",
  node: "ecological_living",
  delta: +0.12
}
```

#### Step 4: System Responds

Related holons become more visible:

- Local restoration groups
- Permaculture projects
- People with shared interests
- Events
- Organizations
- Writings
- Skill-sharing circles

#### Step 5: User Enters a Community Circle

The community does not open as a static page. It expands.

Inside are:

- Subgroups
- Active projects
- Members
- Adjacent communities
- Shared values
- Invitations
- Contribution opportunities

#### Success Moment

The user thinks:

> This feels like a living map of possible belonging.

---

## JTBD 3: Help an Organization or Community Understand Itself

### User Situation

A community, cooperative, studio, nonprofit, company, or movement wants to see who is involved, what projects exist, how work connects, where energy is concentrated, and where gaps exist.

---

### Flow

#### Step 1: Enter Organization Circle

The organization becomes the active anchor.

```ts
state = "DEEP_FOCUS"
activeAnchor = organizationId
activeLens = "structure"
```

#### Step 2: Internal Holons Expand

Visible holons include:

- People
- Teams
- Projects
- Working groups
- Values
- Documents
- Initiatives
- Places
- Roles

Example:

```text
              ○ Governance

    ○ Research       ◎ Commons Lab       ○ Events

          ○ Tooling          ○ Land Stewardship
```

#### Step 3: Apply Energy Lens

Instead of formal structure, the graph reorganizes around actual activity.

Signals may include:

- Recent contributions
- Meetings
- Messages
- Project updates
- Declared interest
- Attendance
- Edits
- Commitments

```ts
activeLens = "energy"
```

#### Step 4: System Reveals Imbalance

Examples:

- Governance is structurally central but low-energy.
- Land Stewardship is highly active but poorly connected.
- One person is overloaded across many projects.
- A dormant working group is blocking several active initiatives.

#### Step 5: User Selects Overloaded Person

Their contribution field appears.

```text
          ○ Governance
              |
○ Events — ◎ Alex — ○ Land Stewardship
              |
          ○ Fundraising
```

#### Success Moment

The organization thinks:

> We can see ourselves as a living system, not an org chart.

---

## Summary Table

| Job | User Need | Product Differentiator |
|---|---|---|
| Understand a person | See identity in context | Person as relational field |
| Find belonging | Discover resonance | Communities as living ecosystems |
| Understand an organization | See structure and energy | Organization as dynamic holon field |

---

## Product Implication

The first version should optimize for exploratory understanding, not posting, broadcasting, or content consumption.

Holon should initially feel like:

- A map of belonging
- A relational profile
- A community sensemaking tool
- A living organization map

Not like:

- Instagram
- LinkedIn
- Reddit
- Discord
- A static knowledge graph

