# Holon
## Convivial Design & Data Sovereignty

---

## Overview

This document addresses two converging questions:

1. Is Holon a convivial tool in Ivan Illich's sense — or does it risk becoming another counterproductive institution?
2. How does Holon's design account for the specific needs, risks, and epistemologies of indigenous, minority, and marginalized communities?

These are not supplementary concerns. They are tests that cut to the center of what kind of platform Holon is.

---

## 1. Illich's Conviviality Applied to Holon

### What conviviality means

In *Tools for Conviviality* (1973), Illich defines a convivial tool as one that:

- Enhances personal freedom and autonomous action rather than creating dependency
- Can be used without expert intermediaries or institutional gatekeepers
- Does not require excessive formal learning to use meaningfully
- Does not prevent its user from using other tools
- Does not create institutional monopolies over its domain
- Is transparent — the user can understand how it works
- Can be adapted and modified by the people who use it

The opposite — the counterproductive tool — is one that disables people's own capacity to act, makes them dependent on the system for things they could previously do without it, and ultimately serves the institution rather than the person.

Social media platforms are, by Illich's measure, deeply anti-convivial. They optimize for engagement (institutional interest), they are opaque (algorithms the user cannot see or modify), they create dependency (your social graph exists only inside the platform), and they require continuous labor — posting, reacting, maintaining presence — to remain legible to your own community.

### Where Holon risks anti-conviviality

Before building, it is worth naming where a relational field platform could fail the convivial test:

**Network lock-in.** Your relational field has limited value if your community isn't on Holon. The more embedded your community becomes, the harder it is to leave. This is not unique to Holon — it is the original sin of social networking — but it must be designed against from the start.

**Simulation opacity.** If the field just "does something" when a user focuses on a node — if the forces feel like magic rather than legible physics — then the user is dependent on Holon's judgment about what is important. The simulation becomes an intermediary between the user and their own relational world.

**Data monopoly.** If the platform holds the canonical version of someone's relational map, leaving means losing it. This is a profound form of dependency.

**Engagement optimization creep.** If, over time, Holon introduces features that optimize for time-on-platform — trending nodes, activity notifications, algorithmic discovery — it would undermine the spatial, user-driven model at its core.

**Expert interface.** If the field interaction requires significant learning to use meaningfully, it effectively gatekeeps participation by those with less time, cognitive bandwidth, or technical comfort.

### Convivial design commitments

These should be treated as non-negotiable design constraints, not aspirations:

**1. Full data portability, always**
Users must be able to export everything — all holons, all relationships, all layout data — in an open, documented format, at any time, without needing to contact support. Leaving Holon must not mean losing your map.

**2. Open simulation**
The force parameters, lens configurations, and field behavior must be legible to users who want to understand them. An optional "simulation inspector" mode should expose the current force values in plain language. The field is not a black box.

**3. No engagement optimization**
Holon should never introduce features that optimize for time-on-platform, retention metrics, or engagement signals as ends in themselves. The product should be good because it helps users understand their relational world — not because it makes them spend more time in it.

**4. Federation roadmap**
Holon should commit to supporting federation (ActivityPub or a comparable open standard) on a defined timeline, enabling communities to self-host their own field instances and interconnect with the wider network. The platform cannot be the only possible host of its users' relational data.

**5. Legible lens system**
Lenses are the closest thing Holon has to an algorithm. Every lens must be fully described to the user: what it prioritizes, what it de-emphasizes, what force changes it applies. No lens should operate as a hidden ranking or recommendation engine.

**6. Low threshold of meaningful entry**
A new user should be able to create a meaningful, navigable field within 10 minutes without reading documentation. The onboarding design must be tested with people who are not early adopters.

---

## 2. Indigenous Data Sovereignty

### Why this requires specific attention

The spatial metaphor in Holon — mapping relationships, representing communities as fields, making the invisible legible — has a charged history. Mapping has been a colonial instrument: surveying indigenous territories, cataloging indigenous peoples, making communities legible to outside power without their consent or benefit.

This does not mean Holon cannot use spatial metaphors. It means Holon must be explicit that the field is:
- Self-generated by and for the community, not imposed on it
- Controlled by those it represents, not by the platform or outside actors
- Something communities can choose not to participate in

### The OCAP Principles

The First Nations Information Governance Centre's OCAP principles define the conditions for ethical data relationships with indigenous communities:

- **Ownership:** A community or group owns information collectively in the same way that an individual owns their personal information. The community is the appropriate unit of control, not the individual member.
- **Control:** First Nations and their communities must control data collection processes and how data about them is used.
- **Access:** Communities must have access to information about themselves regardless of where it is held.
- **Possession:** Physical control of data is distinct from ownership — communities should have the ability to hold their own data, not just the right to ask for it from a platform.

### The CARE Principles

The Global Indigenous Data Alliance's CARE principles add a positive dimension:

- **Collective Benefit:** Data ecosystems should be designed to enable indigenous peoples to derive benefit from the data.
- **Authority to Control:** Rights and interests in indigenous data must be recognized and their authority to control it must be empowered, not merely acknowledged.
- **Responsibility:** Those working with indigenous data have a responsibility to share how those data are used.
- **Ethics:** Indigenous peoples' rights and wellbeing should be the primary concern at all stages of the data lifecycle.

### Product requirements derived from OCAP and CARE

**Collective data ownership for community holons**

A community holon should be able to declare collective data ownership. This means:
- Individual members cannot export or share the community's member graph without collective consent
- The community designates stewards who control data export and third-party access
- When a member leaves a community, their membership data is handled according to the community's own protocols, not platform defaults

**Restricted / contextual knowledge levels**

The current four-level visibility model (`public`, `friends`, `members`, `private`) is insufficient for communities that hold contextual or ceremonially restricted knowledge. Indigenous communities in particular have protocols around knowledge that is:
- For elders only
- Accessible only in specific ceremonial contexts
- Seasonal or time-bounded
- Shared within a lineage but not across communities

A fifth visibility level, `restricted`, should be supported — where access is controlled not by a visibility rule but by explicit designation by a community role. Restricted holons are invisible to standard navigation; they appear only to users who have been explicitly granted access by a designated steward.

**Self-hosted / federated instances**

For communities with data sovereignty requirements, the platform must support self-hosted instances that are fully under the community's control, with the ability to federate with or disconnect from the broader network at will.

**No research access without community consent**

Academic researchers, journalists, NGOs, and others may want to study communities mapped on Holon. This access must require explicit, collective consent from the community being studied — not just individual user consent. The platform should:
- Prohibit bulk data access via API without explicit consent
- Prohibit aggregate analysis of community graphs without opt-in
- Make third-party data access visible to communities (transparency reports)

---

## 3. Structural Power and Vulnerable Populations

Visibility of a person's relational network is not neutral. For some people, it is dangerous.

**Who is at risk:**

- Undocumented immigrants — mapping their community network could enable targeting by immigration enforcement
- Activists in authoritarian contexts — mapping their relational graph enables political persecution
- LGBTQ+ people in hostile family or community environments — relational association can effectively out someone
- Whistleblowers — mapping their contacts could identify their sources
- People fleeing domestic violence — relational network reveals safe contacts and locations
- Sex workers — relational exposure can cause professional and personal harm
- People with certain medical or legal histories — network proximity can expose private information through inference

**The inference problem**

Even if individual relationships are kept private, patterns in the graph can reveal sensitive information. This is a well-documented attack on social graphs: if A is connected to organizations X, Y, Z (all public), and X, Y, Z are all associated with a particular political movement, then A's affiliation becomes inferable even if A has never stated it. This is called **graph inference** or **re-identification through association**.

Holon's k-hop neighborhood queries, if not carefully bounded, could enable this kind of inference by third parties.

**Design requirements for vulnerable populations**

**Stronger defaults for Person holons**
The current default for Person holons is `friends`. For new users — before they have established a relational context — this is still discoverable if someone is navigating their friends' fields. Default for Person holons on signup should be `private`, with an explicit user choice to move to `friends` or `public` during or after onboarding.

**Explicit "stealth mode"**
Users should be able to opt out of all discoverability entirely — not appearing in search, not appearing in others' fields (even as a named neighbor), and not appearing in any snapshot. This is different from `private` visibility — it is invisibility to the platform's social graph. A "stealth mode" user can still use Holon to map their own world; they just cannot be found or referenced by others.

**Graph inference mitigations**
- Limit k-hop query depth for non-connected users (a logged-out visitor should not be able to traverse more than one hop from a public holon)
- No public API for relationship graph traversal
- Rate limiting on graph queries even for logged-in users
- An explicit anti-surveillance policy with technical enforcement

**Mandatory safety information at signup**
At registration, provide brief, plain-language information about what is and isn't visible to others, with a link to a full privacy guide. Do not bury this in a terms of service.

---

## 4. Collective and Non-Western Identity

### The individualist assumption in Holon's current model

The current model centers on the Person holon as the primary identity unit. The field opens around the user's identity. Relationships radiate out from individual people.

This reflects a Western individualist ontology. In many non-Western and indigenous frameworks, identity is inherently relational and collective:

- In many African philosophical traditions, personhood is constituted by community (*ubuntu*: "I am because we are")
- In many indigenous American frameworks, identity is inseparable from land, lineage, and responsibility
- In East Asian Confucian frameworks, the self is defined through relational roles (parent, child, elder, community member) rather than as a pre-relational individual
- In many diasporic communities, the family or lineage is the primary identity unit, with the individual understood as a delegate of that unit

The current Holon model can *accommodate* collective identity — a Community holon can be a first-class anchor — but it was designed *around* individual identity. This needs to be revisited.

### Design implications

**Community holons as primary anchors**
The field should support opening around a community or place holon as naturally as it opens around a person. The opening experience should not assume the user wants to start from their individual identity.

**Place holons as identity anchors**
For land-based and indigenous communities, place is often identity. A community might organize its field around a river, a territory, a ceremonial site rather than around people. Place holons should be fully capable of serving as field anchors with the same depth of relationship mapping as Person holons.

**Flexible membership semantics**
The current `member_of` relationship type implies binary membership — you are or you are not a member. Many community structures are gradient, contextual, or role-differentiated:
- Elder vs. initiate vs. observer vs. affiliate
- Seasonal participant vs. year-round participant
- Member of a lineage vs. member by marriage vs. member by adoption

The `member_of` relationship type should support an optional `role` field and a `context` annotation, allowing communities to encode their own membership semantics within the holon model.

**Temporal and ceremonial relationships**
Some relationships exist in specific contexts or times — a relationship that is active during ceremony but not in daily life, or a relationship of obligation that exists but is not actively expressed. Supporting a `context` or `occasion` annotation on relationships allows communities to encode these without forcing them into the binary present/absent model.

---

## 5. Language, Naming, and Cultural Accessibility

### The naming of things

"Holon" is a term from Arthur Koestler's *The Ghost in the Machine* (1967) — a Western systems-theory text. The concept of entities that are simultaneously whole and part appears across many traditions under different names (Tao, Ubuntu, Indra's Net, holarchy in Ken Wilber's integral theory). The choice of "holon" is not neutral — it centers a particular intellectual lineage.

This does not mean the term must be abandoned, but the product should:
- Not require users to learn or use the term "holon" to engage meaningfully
- Support communities in naming their own entities in their own terms (custom type names in community instances)
- Avoid documentation language that implies the Western systems-theory lineage is the canonical one

### Multilingual support

The MVP targets English. But many of the communities Holon is best suited for — indigenous communities, diaspora communities, activist networks in the Global South — are not primarily English-speaking.

Multilingual support must be in the roadmap with a concrete Phase 2 target, not deferred indefinitely.

**Minimum requirements for Phase 2:**
- UI fully translated (at minimum: Spanish, French, Portuguese, Mandarin)
- All user-generated content (holon names, descriptions, tags) stored and displayed in its original language
- Relationship type names should be translatable by community administrators (not just the UI language)

### Accessibility beyond WCAG

Standard WCAG compliance addresses visual and motor accessibility. It does not address:
- Digital literacy gaps (many community members may not be comfortable with web applications)
- Low-bandwidth contexts (many indigenous and rural communities have limited internet access)
- Shared-device contexts (a household may share one phone or tablet)
- Oral-first communities (where text-based interfaces are not the primary mode)

**Design requirements:**
- Optimize for low-bandwidth: the field should be usable on a 3G connection
- Minimize required text input: the quick-create flow should work with a name only; descriptions are never required
- Support audio descriptions for holons (Phase 2)
- Design for shared-device use: no persistent logged-in state by default; easy account switching

---

## 6. Business Model and Institutional Sustainability

The business model is not in the current PRD. This omission matters: the business model determines whose interests the platform ultimately serves.

### Business models and conviviality

| Model | Convivial? | Risk |
| --- | --- | --- |
| Individual subscription | Yes | Access barrier for low-income users |
| Community / org subscription | Mostly yes | Incentivizes features for paying orgs over individual users |
| Advertising | No | Users become the product; engagement optimization |
| Data monetization | No | Fundamentally anti-convivial; users' relational data is sold |
| Grant / nonprofit | Yes | Sustainability risk; dependency on funders' priorities |
| Open-core with self-hosting | Yes | Requires significant infrastructure investment |
| Cooperative ownership | Highly convivial | Complex governance; slow decision-making |

### Recommendation

A tiered model with a commitment against data monetization:

- **Individual use:** Free, with full functionality for personal field mapping
- **Community and organization tools:** Paid subscription — advanced governance, multi-steward fields, usage analytics, priority support
- **Self-hosted instances:** Open-source core with a paid support tier for communities that need it

**Non-negotiable commitments:**
- The platform will never sell, license, or otherwise monetize user relational data to third parties
- The platform will never use relational data for advertising targeting
- These commitments must be stated in plain language in the terms of service, not buried in legalese

---

## 7. Platform Governance

Who governs Holon determines whose interests it serves over time.

### Short-term (Phase 1–2)

- Founder-led, with a stated public commitment to the principles in this document
- A public advisory group that includes representatives from indigenous communities, digital rights organizations, and communities that have been harmed by social platforms

### Medium-term (Phase 3)

- A community governance layer: elected or appointed representatives from active community users have formal input into platform policy decisions
- A data ethics board with independent oversight of privacy policies and third-party data requests
- Transparency reports: annual disclosure of government data requests, third-party research access requests, and policy changes

### Long-term (Beyond Phase 3)

- A path to cooperative or multi-stakeholder ownership, where communities that depend on the platform have genuine governance rights
- Exploration of exit-to-community models: if the company is ever sold, a right-of-first-refusal for a community ownership structure

---

## 8. Product Requirements Summary

The following requirements are derived from this document and should be incorporated into the PRD.

### New requirements — MVP critical

| Requirement | Section |
| --- | --- |
| Default visibility for Person holons set to `private` on signup | §3 |
| "Stealth mode" — full opt-out from discoverability | §3 |
| Full data export (JSON) available at any time from account settings | §1 |
| Safety information page linked at signup | §3 |
| No public API for relationship graph traversal | §3 |
| Simulation inspector: expose current force values in plain language | §1 |

### New requirements — Phase 2

| Requirement | Section |
| --- | --- |
| `restricted` visibility level with designated-role access | §2 |
| Collective data ownership declaration for community holons | §2 |
| Community holons and Place holons as primary field anchors | §4 |
| `role` and `context` annotations on `member_of` relationships | §4 |
| Graph inference mitigations: k-hop depth limits for non-connected users | §3 |
| Multilingual UI (Spanish, French, Portuguese, Mandarin minimum) | §5 |
| Audio descriptions for holons | §5 |
| Community data export controls (steward-gated export) | §2 |
| Federation roadmap with committed timeline | §1 |

### New requirements — Phase 3

| Requirement | Section |
| --- | --- |
| Self-hosted instance support | §2 |
| Community governance layer with formal representation | §7 |
| Annual transparency reports (government requests, research access) | §7 |
| Opt-in research consent framework (community-level) | §2 |
| Cooperative/multi-stakeholder governance path | §7 |

---

## 9. A Final Check

Before each major product decision, ask:

> Does this make the user more capable and autonomous, or more dependent on the platform?

> Does this make the system more legible to the user, or more opaque?

> Does this protect the most vulnerable users, or does it assume all users are safe?

> Does this support community self-determination, or does it require communities to conform to the platform's model?

> Would Ivan Illich recognize this as a tool in service of the person — or a counterproductive institution?

These are not questions with clean answers. They are ongoing tensions that require active attention across every phase of development.
