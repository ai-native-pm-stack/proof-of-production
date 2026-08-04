# Cold read: what the product actually does

The goal is a ground-truth picture of the product from the code alone, before any pitch contaminates it. You are separating what it *does* from what the founder *says*.

## The rule

Ignore every `.md`, `.txt`, `README`, doc site, comment-as-marketing, and slide until Phase 5. They carry the founder's current framing, which is the thing you are trying to see past. Read code, schema, routes, tests, and config.

## What to extract

Read the source and answer these for yourself, in a short private note:

1. **The verbs.** What consequential things can this actually do? The endpoints, commands, jobs, or functions that change state or cause an effect. This is the product's real surface. List them.
2. **The nouns.** The core data model. The three-to-six entities everything revolves around, and how they relate. The names the founder chose here are often better product language than anything in their marketing.
3. **The refusals.** What does it pointedly *not* do? Absence is signal. A payments tool that stores no card numbers, an auth tool that holds no passwords, an agent tool that runs no model on the hot path. The refusals are often the positioning.
4. **The one real workflow.** Which end-to-end path is most complete, most tested, most load-bearing? That is your demo candidate and your worked example.
5. **Shipped versus aspirational.** Grep for `TODO`, `FIXME`, `unimplemented`, `stub`, `deferred`, `mock`, `panic`, and read the tests. Note what is proven versus scaffolded. This feeds the honesty gate later, so the copy never claims what the build cannot back.
6. **The constraints.** Languages, dependencies, deploy shape, anything that limits or defines how it is adopted. These shape the Offering and the install story.

## What you are looking for

The moment where the code says something the founder's pitch does not. A capability they undersell, a refusal they treat as a limitation but is actually the whole point, a single workflow that makes the product obvious that they bury under abstractions. Those gaps are the raw material for the spine.

## Output of this phase

A private note titled "what this does, from the code": the verbs, the nouns, the refusals, the one workflow, and the shipped-versus-aspirational line. Do not show it to the founder yet. You will compare it against their words in the next phases, and the tension is where the good positioning comes from.
