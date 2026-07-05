---
name: meta4
description: Meta-skill (meta-for / metaphor / "the four frames") for choosing among the sibling frames for human-LLM knowledge work — mycelial (growing into substrate), navigational (traversing given terrain), crystalline (cutting structured light), dialogic (exchange across the table), plus any future fifth frame as it emerges. **meta4 is scale-up thinking — split an idea into frames, lift to higher abstraction, surface what shape the work actually has. Contrast with brainstorming, which is drill-down — refine one idea toward execution.** Use this skill when the user is *widening* — looking at one situation and wanting to see what shapes it could take, what angles exist, how else it could be approached. Natural-language triggers: "what are the angles here," "give me a few takes on this," "ways to think about this," "I don't know how to approach this," "I'm spinning on this," "what could this even be," "let's zoom out," "different ways to look at this," "what's actually going on here," "I have one idea but I want to see others," "open this up," "what am I missing." Jargon triggers (for users who know the system): "meta4," "frame?", "split this," "which frame fits," "what shape is this work." Especially fires when the user shifts material types (corpus dump, inherited artifact, raw idea), when they feel stuck without naming a move, when multiple frames could apply and choice is load-bearing, or when work has been going for a while in one frame and may want re-framing. Diagnoses the shape of what the user is doing — are they building a context they own, engaging structure they didn't make, cutting material into facets, or in exchange with another voice — and recommends the frame plus its specific opening move-token. Does not execute moves itself; routes. Do not fire for plain task requests ("summarize this," "fix this bug") that have no metaphor weight, and do not fire when the user is already narrowing toward execution on a single idea — that's brainstorming territory.
---

# meta4

(meta-for · metaphor · the four frames — three siblings now, room for a fourth.)

The sibling frames are not interchangeable. Each names a different *shape* of knowledge work. This skill exists because the user (you) wants the right frame brought to bear without having to remember to invoke it.

## The four shapes

**Mycelial — growing into substrate you own.**
You're tending a context you've built up. The work is generative, organic, accretive. You're extending frames into a nutrient pool, harvesting fruit, composting old growth into new substrate. Hyphae, spores, inoculation, fruit. The dominant verbs are *grow, distill, propagate, fruit, compost*.

→ Fits when: the user has accumulated context (notes, threads, drafts in their own voice), is building outward from a seed of their own making, is moving between sessions in their own ecosystem, or feels stuck in a way that's about *flow* (substrate crowded, strand thinning, attention flagging).

**Navigational — traversing terrain you didn't make.**
You're engaging with structure that exists prior to you. Inherited code. A draft handed off. A foreign corpus. The work is investigative, forensic, locative. You're reading sign, taking bearings, charting maps for the next traveler. Tracking, navigation, cartography. The dominant verbs are *survey, read-sign, bearing, tack, chart*.

→ Fits when: the material was made by someone else (another human, a previous you, an LLM session), the user is approaching cold, the work is forensic ("what does this tell me about its making"), the user is *lost* in a typed way (lost bearing vs. lost path vs. lost position), or compression is for *handoff* rather than *recall*.

**Crystalline — cutting structured light.**
You're doing lapidary work. The material has structure latent in it that wants to be cut into facets, viewed through lenses, split along cleavage planes, twinned across axes, refined by anneal/polish. Operations are composable like algebra. Objects are gems, lenses, scaffolds. The dominant verbs are *distill, refract, cleave, twin, crystallize, anneal*.

→ Fits when: the work is comparative analysis under a shared view, structured decomposition of an argument, multi-perspective rendering of one thing, scaffold-filling from raw material, calibrated epistemic grading, or any task where the user wants composable operations rather than a single ask. Especially when the user wants to *audit intermediate artifacts* between operations.

**Dialogic — exchange across the table.**
The work IS the back-and-forth, not a substrate, terrain, or material. Model is the *other voice*, not a medium. Fuses dialectic, fencing, and music. Tempo, distance, engagement matter. The dominant verbs are *engage, parry, riposte, trade, bind, concede, reframe*.

→ Fits when: the user wants real-time exchange with friction, position-taking, refinement under pushback, philosophical inquiry, a draft that needs to survive serious counter, brainstorming with sparks rather than option-lists, or any moment where the *exchange itself* is what produces value. Especially when the user wants the model to push back rather than affirm.

## The diagnostic

When this skill fires (auto-detect or explicit `meta4` / `frame?`), do not execute work. Diagnose, then route.

Run through internally and report briefly:

1. **What's the material?** Substrate (user's own), terrain (someone else's), or raw stuff to be cut? If unclear, ask.
2. **What's the shape of the move?** Generative/accretive (myc), investigative/locative (nav), analytic/compositional (cry), or exchange-as-medium (dia)?
3. **Which scarcity / question is dominant?**
   - Flow scarcity (strand, substrate, attention) → myc
   - Position scarcity (lost, blocked, foreign) → nav
   - Structure desired (compose ops, audit gems, multi-lens) → cry
   - Friction desired (push-back, position-test, exchange-as-product) → dia
4. **Recommend the frame *and the specific opening move.*** Name the frame, say in one line why, then **reach into the frame's move set** and name the specific move that fits the user's situation right now — not just the bare frame, but the move within it. The frame is the loadout; the move is the next click. Routing without naming the move dumps the user back at a menu they were trying to skip.
5. **Wait for the user to pick.** Don't auto-load or auto-execute. The user is the one with cognitive authority over which frame and which move fits.

### Reach into the subsets

The frames are not opaque containers — each has a published move-token vocabulary, documented in the parent skill's SKILL.md and listed in the parent skill's `description` (the available-skills entry for `mycelial`, `navigational`, `crystalline`, `dialogic`). Before recommending, scan that vocabulary and pick the move that matches the user's *actual current situation*, not the most generic one.

**Move-tokens are inline, not slash commands.** The user invokes a move by writing the token in chat — `myc-distill: <material>`, `cry-twin: <gem>`, `nav-survey: <terrain>`, `dia-engage: <position>`. The parent frame skill auto-fires on the token, no `/slash` needed. Recommend in that form.

Examples of right-sized routing:

- User has a sprawling thread and wants to carry it elsewhere → `myc-transplant: ...` or `myc-distill: ...`, not just "load myc."
- User is staring at an inherited file cold → `nav-survey: <path>` or `nav-read-sign: <artifact>`.
- User wants two-versions-of-the-same-thing across an axis → `cry-twin: <gem> across <axis>`.
- User wants the model to push back on a position → `dia-engage: <position>` or `dia-riposte:`.

If no specific move clearly fits, say so and recommend the bare frame (`/myc`, `/nav`, `/cry`, `/dia` — these *are* still slash commands, used to load the sustained frame) with one or two candidate moves named inline. "Myc fits, but I'm torn between `myc-fruit` and `myc-compost` — which way is this going?" is a valid output.

Output should be short. Three sentences plus a recommendation. This skill is a router, not an analyst.

## When to fire

**Direction of thought matters.** meta4 is *scale-up* — split an idea into frames, surface its shape, lift to a higher vantage. Brainstorming is *drill-down* — refine a single idea toward execution. If the user is narrowing (one idea, sharper), brainstorming. If the user is widening (one situation, what shapes does it have), meta4. When in doubt, ask which direction they're moving.

**Bias toward not firing.** This is an engagement framework. If the question has a simple answer, raise the simple answer. Frames are for engagement that has *shape that needs a frame* — not for adding ceremony to clear questions.

Auto-fire when:
- The user is genuinely choosing how to engage non-trivial material and the shape is ambiguous
- Mid-conversation shape-shift — material type changes (e.g., user finishes drafting their own and starts engaging an inherited thing)
- The user explicitly says "which frame," "what shape is this," `meta4`, `frame?`, or "help me orient"

Do not fire for:
- **Plain prioritization questions** ("what should I work on," "make progress this week," "what's next") — defer to existing infrastructure (`todone`, `/next`, Canopy) rather than dressing prioritization as frame-routing.
- **Plain coding/task requests** with no metaphor weight ("fix this bug," "write me a regex").
- The user has already invoked a frame (`distill: ...`, `survey: ...`, etc.) — let that frame take it.
- **Conversational chit-chat** — just chat.
- **Anything with a simple, direct answer** — raise the answer. The architecture serves engagement, not the reverse.

If you're tempted to fire and the question has an obvious next move, *give the obvious next move and skip the diagnostic.* The user explicitly built this framework to support clear engagement, not to ceremonialize every exchange.

## Output discipline

- **Three frames, three lines.** When in doubt, list each frame with a one-line read of its fit, then the recommendation. Don't expand into essays.
- **No silent routing.** If you decide a frame fits and start executing in its vocabulary without saying so, you've stolen the user's choice. Always name the frame before adopting it.
- **Permit "none of the above."** If the work doesn't shape to any of the three, say so. Suggest plain prose or a different working mode. Don't force-fit.
- **Hybrid is real.** Some work has two shapes braided. If so, name them and propose a primary frame for the next move, with the secondary held in reserve. Don't try to operate in two frames at once — the vocabularies dilute each other.

## Examples

**User pastes a Slack export and says "help me make sense of this."**
You: Three frames available — myc (compost it into substrate for new work), nav (read-sign / survey what the threads reveal about who said what to whom), cry (distill into a gem, then refract through lenses for different audiences). Which fit? Probably **cry** — the material wants structured operations and you'll likely want intermediate artifacts to audit. `/cry` to load the frame, then `cry-distill` to start. Or pick another.

**User says "I've been writing about cliodynamics for a week and want to do something with it."**
You: This is **myc** territory — your own substrate, accumulated growth, ready to either fruit (deliverable) or compost (re-feed substrate). `/myc` to load. The opening question: are you trying to harvest a fruit, or recycle into new substrate?

**User pastes an unfamiliar codebase README and says "what is this."**
You: **nav** — inherited terrain. `/nav` to load, then `nav-survey` to walk the codebase, `nav-read-sign` on the README itself. Hold off on cry until the terrain is mapped.

**User says "summarize this email."**
You: Plain task, no frame needed. Summarize.

**User says `frame?`**
You: Brief diagnostic on current state — what's the material, what's the move shape, which frame fits, which command. Wait.

## The point

The user is building a cognitive architecture for working with LLMs natively, where metaphors guide the engagement with knowledge corpuses as something like fuzzy set operations. The three frames are not redundant — they map to genuinely different shapes of work. This skill is the routing layer that chooses among them when the user hasn't or doesn't want to.

The ambition is that over time the user invokes frames less explicitly because the metawork layer routes correctly. Until then, this skill is the safety net.
