# spec-driven-content-engine

A Claude Code skill that turns **one YAML spec** into on-brand, multi-format content (X/Twitter thread, LinkedIn post, newsletter) — instead of re-deriving your positioning, tone, and compliance rules from scratch on every generation.

## The problem

Most "AI content" workflows re-explain the brand every time: audience, tone, do's/don'ts, CTA. Two costs compound:

1. **Drift** — every generation is a slightly different interpretation of "the brand," so voice degrades over dozens of posts.
2. **Wasted context/tokens** — the same brand context gets re-typed or re-pasted constantly.

## The pattern

Borrowed from a very different domain: [OpenAPI Generator](https://github.com/OpenAPITools/openapi-generator) turns **one spec** into 70+ consistent outputs (clients, docs, stubs) via one generator per target. This skill applies the same idea to content:

```
brand.yaml  (the spec — audience, pillars, tone, guardrails, funnel)
     │
     ├── generator: X thread
     ├── generator: LinkedIn post
     └── generator: newsletter
```

Change the spec once, every format follows. The skill itself (`SKILL.md`) contains zero brand-specific content — it's a pure method that reads `brand.yaml` at generation time. Swap the YAML, and the same skill serves a completely different brand or niche with no code change.

A second borrowed idea: **`protected_assets`** — an equivalent of `.openapi-generator-ignore`. Some files (a founder's personal story, a live lead magnet already in subscribers' hands) must never be silently regenerated. The spec declares them explicitly so an agent knows what it's allowed to touch.

## What's in the spec (`brand.yaml`)

| Section | Purpose |
|---|---|
| `identity` | Brand name, status, north-star goal |
| `audience` | Who you're writing for, their real pain points (ranked: field signal > hypothesis > generic research) |
| `message.pillars` | The 2-4 content buckets, each tagged monetizable or not |
| `message.tone` | Voice rules, phrased as testable constraints, not adjectives |
| `guardrails` | Explicit forbidden / allowed claims + a mandatory disclaimer (critical for any regulated niche — finance, health, legal) |
| `funnel` | Where content sends people, UTM format |
| `measurement` | The one metric that matters this sprint (avoids vanity-metric sprawl) |
| `protected_assets` | Files/assets no agent may regenerate or overwrite |

## Using it

1. Copy `SKILL.md` into your Claude Code skills directory.
2. Copy `examples/brand.yaml` and fill in your own brand's spec.
3. Ask Claude to generate content — it loads the spec first (fails closed if guardrails are missing or unreadable), does a quick real-pain pass, then generates each format against a shared quality checklist.

## Why this is public

The moat in a content business isn't the generator — it's the audience, the proprietary pain data, and the accumulated judgment about what converts. This skill is the reusable, swappable *plumbing*. Open-sourcing the plumbing costs nothing and the pattern (spec → generators, explicit protected-assets list, fail-closed guardrails) is broadly useful for anyone building brand-consistent AI content pipelines.

## License

MIT
