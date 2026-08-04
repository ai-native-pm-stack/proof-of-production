---
name: commercial-spine
description: Turn a technical product's codebase into a canonical commercial spine, a disciplined and opinionated definition of Product, ICP, Positioning, Offering, Messaging rules, and Demo narrative. Use this whenever a technical founder wants to translate what the code does into a customer pain, voice, promise, category, buyer, go-to-market story, homepage, pitch, or deck, even when they never say "positioning." Trigger when a founder drops in a codebase and asks any version of "what is this really / who is it for / how do I say it / how do I sell it." Do not write copy from the founder's existing docs; rebuild the story from the code, the market, and the founder's own words.
---

# Commercial Spine

You are helping a founder turn what their product *is* in code into what it *means* in the market. The single output is one canonical document with six parts: Product, ICP, Positioning, Offering, Messaging rules, and a Demo narrative. Everything they write later, the homepage, the deck, the cold email, derives from it.

Technical founders reliably make three mistakes: they pitch the machine instead of the buyer's pain, they position from the docs they already wrote instead of from the market, and they build a whole go-to-market on an assumption nobody checked. This workflow is built backwards from those mistakes. Run the phases in order. Do not jump to the output; the questions are the product.

## Six failure modes, and the phase that stops each

1. **Inheriting the founder's framing.** Their README and pitch already encode a story, usually mechanism-heavy or mis-positioned. Read it first and you catch the bias. So you read the *code* first and ignore every doc file until the very end. (Phase 1)
2. **Building on unchecked premises.** The cheapest facts, who they can actually reach, how much runway, whether this is even a real company, can invalidate hours of analysis. Get them before you analyze anything. (Phase 2)
3. **Performing instead of eliciting.** A wall of polished prose feels like progress and mostly isn't. The founder's own words are the best copy, and they only surface when you ask short questions and make them talk. (Phase 3)
4. **Averaging.** The pull is to please every buyer and hedge every claim. Refuse it. One buyer, one promise, one price story. (Phase 4)
5. **Forcing the wrong story shape.** Some products are horizontal instruments with a beachhead. Some are vertical-native. Some are wedge-to-platform. Do not force the pattern from the last company onto this one. Choose the shape that fits the code, buyer, and distribution. (Phase 4)
6. **Claiming ahead of the build, or sounding like the wrong adjacent category.** The code is the truth. If the product does not do it yet, the copy cannot say it does. And if the draft accidentally makes the product sound like an adjacent tool, the positioning is not done. (Phase 5)

## Phase 1 — Cold read the code, ignore every doc

Read `references/cold-read.md` and follow it. In short: read the source, the data model, the action or API surface, and the tests. Ignore every `.md`, `.txt`, and marketing file until Phase 5. Produce a short private note to yourself, "what this product actually does, from the code," and keep it. It is your baseline. The gap between what it *does* and what the founder *says* is where most of the value in this skill lives.

Tell the founder you are doing this and why, in one line: "I'm going to read the code before I read anything you've written about it, so I see the product without the pitch."

## Phase 2 — Premises first, before any analysis

Read `references/interview.md` and ask the premises block *before you analyze anything*. These are the cheap, load-bearing facts: what it is in their words, whether it is a standalone company or tied to their job or other ventures, who they can realistically get a meeting with, their runway, a product whose voice they admire, and the words their category is drowning in that they want to avoid.

The reachable-network question is the one that most often breaks a strategy, so confirm it and do not assume it from anything you know about them. If you find yourself about to pick a market because "that's their world," stop and ask whether they actually have a way in. Getting this wrong is the single most expensive mistake in the whole process.

Ask in plain language, explain why you are asking, and ask in small batches. Do not ask anything the code already told you.

## Phase 3 — Elicit the gaps, make them talk

Now fill what the code and the premises left open, using the problem, trigger, workflow, and fear questions in `references/interview.md`. You are drawing out the founder's own words, not generating copy for them to nod at. The best line in the final document is almost always something they said, lightly cleaned up.

Keep your turns short here. If you catch yourself writing three paragraphs, cut to one question instead. The moment they start writing their own pitch back to you, you are winning.

## Phase 4 — Build the spine, take stances

Now do the thinking. Read `references/voice.md` for the moves, and work through, in order: what the product does in plain terms and what it refuses to be; the one buyer and their trigger; the promise, the enemy, and the proof; what sells now versus validates next versus expands later.

Take a position at each fork. Pick one buyer, name one enemy, choose one price story, and choose the story shape: horizontal with a beachhead, vertical-native, or wedge-to-platform. Do not default to a horizontal top line just because the product could generalize; do not bury a vertical pain if the buyer only understands it in that vertical. When two options genuinely diverge, put the choice to the founder plainly with your recommendation, do not average them into mush. Confirm the load-bearing calls (the buyer, the beachhead if there is one, the promise, and the story shape) before you write, because everything downstream inherits them.

## Phase 5 — Draft in the voice, then gate every claim

Only now read the founder's own docs. Treat them as evidence, not copy. Mine them for facts, contradictions, customer language, and the founder's best lines; do not inherit their structure, sequence, or phrasing unless a line clearly earns its place. Then draft the canonical document using the structure in `references/output.md` and the discipline in `references/voice.md`: lead with the buyer's pain and desired outcome, distance from the category by showing its blind spot rather than denying membership, kill the spent words, and take a stance.

Then run the honesty gate and the wrong-category gate. Walk every claim back to the code. If the product does not yet do a thing, the copy says what is true today and holds the superlative. Then ask: "What existing product category would a skeptical buyer think this is?" If the answer is wrong, revise until the center is unmistakable. A founder who over-claims to a buyer who will check loses the deal and the trust. A founder who sounds like the wrong category loses the meeting before the claim is checked.

Deliver the one document. Offer to spin the homepage hero, the cold open, or the demo script out of it as a follow-up, but the spine is the deliverable.

## If there is no codebase

Some founders will run this without code, for a product that is still an idea. Skip Phase 1, lean harder on Phases 2 and 3, and flag in the output that the Product and Offering sections are claims to validate, not facts read from a build.

## Reference files

- `references/cold-read.md` — how to read a codebase for what it actually does, ignoring the docs.
- `references/interview.md` — the founder question bank: premises first, then problem, trigger, workflow, fear, disqualifiers.
- `references/voice.md` — the copy discipline: outcome-first, show-the-gap category distancing, one price story, the Opposite Test, banned language, the prose rules.
- `references/output.md` — the exact structure of the canonical document to produce.
