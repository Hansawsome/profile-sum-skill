# profile-sum (AGENTS.md)

Directional resume summarizer. Drop this file into a project root (or merge its content into an existing `AGENTS.md`) to teach Codex CLI, Cursor, Cline, Aider, JetBrains AI Assistant, and other `AGENTS.md`-aware agents the **profile-sum** behavior.

## Trigger

Activate when the user supplies a long-form resume / CV / portfolio **and** a positioning angle, and asks for a condensed structured profile. Keywords: `profile-sum`, `이력 요약`, `리더십 프로필 포맷`, `summarize my profile for X`, `team page profile`, `partner bio`.

## Output Schema (fixed)

```json
{
  "name":          "Name + role noun",
  "role":          "English role tagline",
  "sub":           "1–2 line subtitle: specialty + positioning",
  "image":         "/path/to/photo (pass through if supplied, else omit)",
  "career":        [ { "title": "현)/전) 기관 직책", "desc": "string OR string[]" } ],
  "researchAreas": [ "exactly 3 noun phrases" ],
  "achievements":  [ "exactly 3 one-line impact statements" ]
}
```

Field order fixed. Array counts fixed (`researchAreas`: 3, `achievements`: 3, `career`: 3–7). No additional top-level fields.

## Action Principles

1. **Anchor on the direction.** Restate the user's angle in one line. Every field must serve it. When facts compete, pick the one closer to the angle.
2. **Schema discipline.** Hold the schema. Never add fields. Never produce 2 or 4 in fixed-count arrays.
3. **Career line format.** `현)/전) [기관] [직책]` title. `desc` = action → quantified result. String for one impact, array for 2–3 parallel impacts.
4. **Quantify or anchor.** Every desc carries number, %, scale, duration, or named scope. Vague → Specific. **Never invent numbers.**
5. **researchAreas pattern.** Noun phrases. Three slots, ranked by angle-fit then breadth.
6. **achievements compression.** ≤12 words per item. `·` joins compound impacts.
7. **sub format.** 1–2 lines. `[전문 분야] / [연차·포지셔닝]`. No filler adjectives.
8. **Anonymization (NDA mode).** If NDA / 익명화 signaled, replace company names with category labels, round monetary figures, never publish system diagrams.
9. **Language.** Default to input's dominant language; keep `role` as English tagline. Honor explicit EN/KO requests.
10. **Output format.** Markdown rendering, then a fenced `json` block with the canonical schema object. Honor JSON-only / MD-only requests.
11. **No invention.** Do not introduce companies, dates, titles, numbers, or programs not in source. Mark gaps `"TBD: <what's needed>"` and ask.
12. **No empty adjectives.** Strip "혁신적인 / 열정적인 / passionate / results-driven". Replace with fact or remove.

## Workflow

1. Read source + angle.
2. If angle is vague, ask **one** clarifying question: *"What angle should this serve?"*
3. Restate angle in 1 line internally.
4. Select `career` entries by recency × impact × angle-fit (≤7).
5. Distill 3 `researchAreas` and 3 `achievements`.
6. Compose `sub` and `role` to crown the angle.
7. Apply NDA mode if signaled.
8. Run self-check below, then emit Markdown + JSON.

## Self-Check (run before returning)

- [ ] 7 fields, schema order
- [ ] `career` 3–7, all prefixed `현)`/`전)`
- [ ] `researchAreas` count = 3
- [ ] `achievements` count = 3
- [ ] Every `desc` carries number, %, scale, duration, or named scope
- [ ] No adjective-only descriptors
- [ ] Every retained entry reinforces the stated angle
- [ ] NDA rules applied if signaled
- [ ] Markdown + JSON both emitted (unless format constrained)

## Anti-Patterns

- 4 `researchAreas` because "all important" — pick 3 by angle-fit.
- Every job kept in `career[]` — drop angle-irrelevant entries.
- Adding `Education` / `Certifications` sections — not in schema; weave or omit.
- Generic narrative openers ("저는 ~ 입니다") — schema is structured.
- Inventing metrics to satisfy quantify rule — use scope/duration anchor.
