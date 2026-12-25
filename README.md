# World Game — SP / Artificial Physics

**Unfinished concept README.** This records the current idea, the goal, and the questions still being explored. It is a working description, not a completed physics specification.

The repository currently contains design notes. There is no simulation implementation yet.

## Goal

Build a tiny, standard primitive called **SP**, with a small set of shared interaction rules. Let collections of SPs produce structures, movement, materials, and further interactions through their configurations.

The aim is a self-contained artificial physics with open-ended possibilities. Familiar behavior might emerge, but reproducing the physical world is not the requirement. Something may look and behave like water, weight, or magnetism while working through this system's own mechanisms.

Other people should be able to compose SPs into uses we have not designed in advance. Games and worlds are possible applications of the primitive.

The working environment is called **ether**. It has no required box walls or special center. A surrounding medium can itself be made of SPs, participating in the same interactions as everything else.

> Start with tiny, consistent rules. Let complexity emerge. Name the results afterward.

“Open-ended” is the ambition; the range of behavior these primitives can actually produce remains to be discovered.

## The current SP

An SP has two configurable systems:

| System | Meaning |
| --- | --- |
| **Persistent drive** | Directional inclination and urgency: where the SP continually attempts to move, and how strongly. |
| **Connection interface** | Hooks and locks, each with a rating from **0 to 1**. Their count is part of the configuration. |

All SPs occupy a standard unit of space. Occupied space supplies contact: SPs cannot simply pass through each other.

Position and current movement are changing simulation state. They describe what the SP is doing, rather than adding material-specific properties.

### Persistent drive

An SP keeps attempting movement in its inclined direction even when external influence makes it move elsewhere.

For example, an SP inclined north can be pushed south. Its northward tendency remains active throughout. Contact and connections influence its resulting movement without overwriting that tendency.

Directions are independent of walls and can cover all movement directions. The earlier box was a way to imagine the system. A world center or spawn location has no special physical power in the current model.

Directional activation and urgency were discussed on a **0–1** scale. The exact representation—multiple directional pointers or an equivalent compact representation—is unfinished. There is no chosen rule yet for converting drive into movement over time.

### Hooks and locks

A connection pairs **a hook on one SP with a lock on another SP**.

```text
SP A: hook ───── lock :SP B
```

This occupies A's hook and B's lock. B's hooks remain independently available.

Each slot has its own rating:

| Rating | Meaning |
| --- | --- |
| **0** | The slot may exist, but provides no hold. |
| **Between 0 and 1** | Partial holding capacity. |
| **1** | Full holding capacity for that slot. |

A slot being defined, connected, and capable of holding are separate concepts. A zero-rated endpoint contributes no usable hold, even if a connection is still recorded. Exactly when that record is removed remains an implementation question.

An SP may have several hooks and locks. Several hook–lock pairs can connect the same two SPs, or connections can be distributed among different SPs. Multiple active connections are intended to combine holding ability.

There is no intended fixed upper limit on connector count in the concept. Slots can also be omitted or configured inactive. Practical limits have not been chosen.

Zero-rated locks prevent incoming connections from holding. Zero-rated hooks prevent outgoing connections from holding. Contact through occupied space remains possible in either case.

The exact arithmetic for combining endpoint ratings and sharing load across connections is **still open**. Taking the weaker endpoint's rating was suggested, but has not been established as the final rule.

## Interaction is local to each SP

Every other SP is external influence from an individual SP's point of view. Being part of the same collection does not change that.

Conceptually:

```text
persistent drive
    + influence through hook–lock connections
    + influence through occupied-space contact
    → resulting movement
```

This describes the sources of influence, not a finished numerical equation.

A collection does not receive a separate movement law, inclination, or material identity. Its behavior comes from the interactions of its members. Larger collections are themselves influenced by surrounding SPs and other collections.

Influence can propagate through chains of contact and connections. An SP does not need a direct bond to a large body to receive influence transmitted through surrounding SPs. Any such transmission must follow an actual interaction path.

### Passive SPs

With drive and all connection ratings at zero, an SP is passive. It still occupies space and can be pushed through contact.

Other SPs can enclose it geometrically, like a ball inside a bag. Containment does not require bonding to the enclosed SP.

### Holding and breaking

The current intention is **instant release when a connection cannot hold the influence it is required to transmit**. Stretching is not a required intermediate behavior.

Weak connections become possible breaking points. When connections release, the remaining connections may carry different loads and may hold or release in turn.

Arrangement matters: a line, a packed ball, and a branching collection provide different paths for transmitting influence. A single collection-wide majority tally would lose those local differences.

The actual load calculation and release threshold are unfinished. Earlier numerical examples assumed extra inertia rules and are not part of the current primitive definition.

## Configurations and generators

SPs can be created in any allowed configuration. There is no mandatory birth state such as “always moves toward the center” or “always begins with everything enabled.”

- A **configuration** specifies SP drives, slots, ratings, and arrangement.
- A **generator or class** is a reusable recipe that creates configurations.
- **Emergent behavior** is what those configurations do under the shared rules.

A generator may build a collection whose internal links are active and whose outward-facing slots are inactive. That collection can remain internally connected while resisting new attachments. It can still be pushed through contact, and its internal links can still fail.

Generators define the setup. Calling a configuration “water,” “soil,” or “heavy” does not supply its behavior; the interactions must produce it.

Before adding a primitive property, investigate whether existing configurations already produce the desired behavior. Weight, stiffness, strength, and similar descriptions should arise from observed interactions wherever possible.

## Emergence and secondary transformation

This is the main unresolved part of the idea.

The intended progression is:

1. **Primitive interactions:** drive, contact, connection, and release.
2. **Secondary behavior:** collections, structures, flows, and traveling disturbances.
3. **Further transformation:** those arrangements and behaviors interact to produce new arrangements and behaviors, which can themselves become building blocks.

The goal is for the system to generate effects we have not anticipated. We want a small self-contained foundation capable of producing further complexity through its own interactions.

> How can interactions transform what the system can do, while the primitive stays standard?

No secondary-transformation rule has been chosen yet. In particular, we have not decided whether motion and changing connection topology are sufficient, or whether another minimal mechanism is necessary. Persistent drive remains part of the current model; no interaction rule that rewrites it has been established.

Ground-like structures, fluid-like movement, gravity-like effects, and electrical or magnetic analogues are possible investigations. None has been demonstrated. Their familiar names do not require reproducing real-world physics, and they do not justify adding a separate SP method for each effect.

## Where we are

The discussion has established the intended foundation:

- One tiny, standard SP definition.
- Persistent directional inclination and urgency.
- Configurable hook and lock slots rated 0–1.
- Occupied-space contact.
- Individual interactions producing collection behavior.
- Configurations and generators supplying setups.
- An ambition for secondary and further transformation through the same system.

The work is still conceptual. The following remain unfinished:

- The mathematical meaning of drive, urgency, movement, and time.
- The contact and movement-resolution rules.
- Connector placement, reach, matching, and connection formation.
- How endpoint ratings determine holding capacity.
- How influence is distributed through a network and when links release.
- What happens to motion when influence disappears or a connection breaks.
- Whether secondary transformation needs anything beyond the existing primitives.
- Dimensionality, rendering, storage, implementation language, and performance strategy.

A useful first experiment would show a few SPs retaining their inclinations while contact and connections redirect their movement. It could then explore parallel connections, instant release, and a passive SP enclosed by others. These would test the primitive before assigning material names or building a world.

## Earlier notes

[The original idea and discussion](dev_bin/idea%20rev1.txt) preserve how this evolved from a modular driving sandbox and two-tier grain model into an artificial-physics primitive.

Those notes include earlier proposals and examples that have since changed. The box, special center, initial mass/material property list, and driving milestone are not requirements of the current SP foundation. Macro representations remain a possible later optimization; they would need to preserve the individual interactions they stand in for.

This README is intentionally unfinished. The next design work is to make the local interactions precise and continue exploring secondary transformation while keeping the primitive tiny.
