---
name: spec-driven-content-engine
description: Spec-driven content engine — reads a single brand.yaml (audience, pillars, tone, guardrails) and generates multi-format written content (X thread, LinkedIn post, newsletter) strictly aligned to it. Use when asked to "write a thread / newsletter / post", "find content topics", or "generate on-brand content" for a media-first business.
---

# Content Engine — spec-driven, brand-agnostic

## Goal

Turn a real pain point into written content that (1) educates without jargon, (2) builds trust, (3) captures an email, (4) sets up monetization — **without ever crossing the brand's guardrails**.

This skill is a **method**, not content. Everything specific to a given brand (audience, pillars, tone, guardrails, funnel) lives in its `brand.yaml` spec — never here. That's what lets one engine serve any media-first brand: changing the business means editing the spec, not the skill.

## STEP 0 — Load the spec (mandatory, blocking)

Read **before anything else**:

```
<path-to>/brand.yaml
```

Extract and keep in view for the whole generation:
- `audience` (who, what makes them distinct, ranked pain points)
- `message.pillars` and `message.tone`
- `guardrails` (forbidden / allowed / mandatory_disclaimer)
- `funnel` (where the CTA points, UTM format)
- `monetization.status` — **if INACTIVE, zero affiliate links, no exceptions**

> 🚨 **Fail-closed rule.** If the spec is missing, unreadable, or incomplete on `guardrails`: **STOP. Generate nothing.** Say so and ask. Content produced without its guardrails is a real compliance risk — zero content beats out-of-bounds content. Never reconstruct guardrails from memory or improvise them.

> The spec always wins. If this skill file ever seems to contradict the spec, **the spec wins** — flag the contradiction instead of silently picking one.

## STEP M1 — Pain pass (ground it in reality)

Priority order for sourcing pain (higher overrides lower):
1. **Field signal** — real replies, DMs, comments from actual prospects. Their exact words. **Always wins.**
2. `audience.pain_points` in the spec — these are research **hypotheses**, not field data.
3. Generic research (web search) — last resort.

Depending on context:
- Topic given → find 1-2 recent, sourced facts to anchor it + name the underlying emotional pain.
- Asked for topics → propose 5-10 angles, each tied to one pillar + one named pain point.

M1 output: `{ pillar, named pain, pain source (field/hypothesis/research), 1-3 sourced facts, angle }`.

## Principle — one piece, few pillars (trust ladder)

An angle can *touch* several pillars; a single piece of content should **deliver** only one or two. Beyond that, it dilutes and the reader retains nothing.

Introduce pillars in order of audience trust (cold → warm):
1. **Lowest-trust pillar first** — surface a problem the reader didn't see (requires zero trust).
2. **Mid pillar** — a free, concrete, risk-free win (builds trust).
3. **Highest-stakes / most-regulated pillar last** — closest to the guardrail line and least credible before trust exists. Never lead a cold audience with this.

Anti-cannibalization rule: if a pillar is already covered by the lead magnet, don't deliver it again in free content — the free post should create the itch, the paid/gated asset should scratch it. What a piece doesn't cover becomes the *next* piece's topic (sequence, don't cram).

## STEP M2 — Multi-format generation

From M1, produce the formats requested (default to X + LinkedIn at low/no audience — they bring people in; newsletter serves a list that already exists). Tone and guardrails come from the spec; the structures below are just shape.

**A. X/Twitter thread (7-10 posts)**
- Post 1 = hook (pain point or a striking number, promises something useful). No generic "thread 🧵" opener.
- Posts 2-8 = one point per post, logical progression, numbers/examples.
- Second-to-last = the honest caveat ("but watch out for...").
- Last = CTA to the funnel asset + short disclaimer.

**B. LinkedIn post**
- Hook in the first two lines (before "...see more").
- Airy body, one idea per short paragraph.
- Close with an open question (engagement) + soft CTA.

**C. Newsletter**
- Subject (2 A/B variants): curiosity + benefit, not clickbait.
- Body: hook/story → breakdown → one concrete, **general** action → CTA.
- Always include the spec's `mandatory_disclaimer`.

## STEP 3 — Quality checklist (before returning)

- [ ] Was `brand.yaml` actually read at step 0?
- [ ] Anchored on a real, sourced fact?
- [ ] Pain named early — with its source identified (field > hypothesis)?
- [ ] Every `message.tone` rule respected? Zero unexplained jargon?
- [ ] Line-by-line check against `guardrails.forbidden` — no violations?
- [ ] `mandatory_disclaimer` present (if the spec requires one)?
- [ ] `monetization.status` respected (if INACTIVE → zero affiliate links)?
- [ ] Clear CTA to the funnel asset, correctly-formatted UTM?

## Never overwrite

Before writing to any file, check `protected_assets` in the spec. These are hand-crafted (founder story, a lead magnet already live in subscribers' hands, brand assets) — an agent doesn't touch them.

## Memory / learning

After publishing, note what worked (hook, topic, format, engagement) to sharpen future generations.

**Feedback loop to the spec:** when the field contradicts the spec — a listed pain point doesn't land, a new pain keeps recurring, a pillar never converts — **flag it and propose a spec update**. Don't decide it unilaterally: the spec is owner-approved. An engine that learns but never corrects its spec condemns the business to repeat the same mistake.
