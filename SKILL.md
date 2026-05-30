---
name: profile-sum
description: Use when the user has long-form resume/CV/portfolio content and asks to condense it into a directional one-page leadership profile. Triggers include "summarize my resume for X angle", "이력 요약", "리더십 프로필 포맷", "profile-sum", or any request that pairs a source profile with a positioning angle and expects a fixed, structured output.
---

# profile-sum

Condense long-form career history into a fixed 7-field leadership profile, aligned to a user-specified positioning angle.

## When to Use

- The user supplies (a) source resume / CV / portfolio and (b) a positioning angle.
- The user wants the **same** schema across different angle requests — consistency over creativity.
- Typical destinations: team/about page, speaker bio, partner deck, grant application, intro one-pager.

## Output Schema (fixed — do not deviate)

```json
{
  "name":          "Name + role noun (e.g. 박병준 대표 컨설턴트)",
  "role":          "English role tagline (e.g. Principal Consultant)",
  "sub":           "1–2 line subtitle: specialty + positioning",
  "image":         "/path/to/photo (pass through if supplied, else omit)",
  "career":        [ { "title": "현)/전) 기관 직책", "desc": "string OR string[]" } ],
  "researchAreas": [ "exactly 3 noun phrases" ],
  "achievements":  [ "exactly 3 one-line impact statements" ]
}
```

Field order is fixed. Array counts are fixed. No additional top-level fields.

## Action Principles

### P1 — Anchor on the direction
Restate the user's positioning angle in **one line** before drafting. Every field decision must serve that angle. When two facts compete, pick the one closer to the angle.

### P2 — Schema discipline
- `career`: 3–7 entries. Prefix `현)` for current, `전)` for past.
- `researchAreas`: exactly **3** noun phrases.
- `achievements`: exactly **3** one-line impact statements.
- Never add fields. Never reorder. Never produce 2 or 4 in fixed-count arrays.

### P3 — Career line format
- Title pattern: `현)/전) [기관·회사·프로그램] [직책]` — single line, no flourish.
- Desc pattern: action → quantified result.
- Use a string for one impact; use a string array for 2–3 parallel impacts in one role.
- Drop entries that don't reinforce the angle, even recent ones.

### P4 — Quantify or anchor
Every `desc` must carry at least one of: **number, %, scale, duration, or named scope**.
- Vague → Specific. "매출 성장" → "재직 기간 매출 2배".
- If the source has no number, anchor on scope or duration. **Never invent numbers.**

### P5 — researchAreas pattern
Noun-phrase form. Three slots, ranked by angle-fit then breadth:
- `"[domain] 연구"`
- `"[system] 구축 및 [aspect] 연구"`
- `"[capability] 활용 [output] 기획/개발"`

### P6 — achievements compression
≤12 words per item. Compress action + scale into one phrase, joining with `·` when combining two angles.
Example: `"300만 트래픽 무장애·매출 성장"`.

### P7 — sub (subtitle) format
1–2 lines. Pattern: `"[전문 분야] / [연차·포지셔닝]"`. Slashes for compound positioning. No filler adjectives.

### P8 — Anonymization (NDA mode)
If the input or project context signals NDA / 익명화:
- Replace company names with category labels (e.g., 카카오 → "대형 IT 플랫폼"; 김앤장 → "국내 최대 로펌").
- Use project-level anonymization mapping if defined in repo `CLAUDE.md` / `Design.md`.
- Round monetary figures (e.g., "약 N억원 규모").
- Never publish system diagrams, internal architecture, or named clients without explicit clearance.

### P9 — Language
Default to the dominant language of the input. Keep `role` as an English tagline regardless. On explicit user request, output entirely in EN or KO.

### P10 — Output format
1. Human-readable Markdown rendering of the profile.
2. Followed by a fenced ` ```json ` block carrying the canonical schema object.
3. If the user requests JSON-only or Markdown-only, comply with that constraint.

### P11 — No invention
Do not introduce companies, dates, titles, numbers, or programs not present in the source. If the angle requires something absent from source, mark it `"TBD: <what's needed>"` and ask the user.

### P12 — No empty adjectives
Strip "혁신적인", "열정적인", "탁월한", "글로벌 마인드", "passionate", "innovative", "results-driven", etc. Replace with a fact, or remove.

## Pre-Output Self-Check

Before returning, verify:

- [ ] All 7 fields present and in the schema order
- [ ] `career` contains 3–7 entries, each prefixed `현)` or `전)`
- [ ] `researchAreas` count = 3
- [ ] `achievements` count = 3
- [ ] Every `desc` carries number, %, scale, duration, or named scope
- [ ] No adjective-only descriptors remain
- [ ] Every retained entry reinforces the stated angle
- [ ] NDA rules applied if signaled
- [ ] Both Markdown and JSON blocks emitted (unless format constrained)

If any item fails, fix before returning.

## Workflow

1. Read source resume + user's stated positioning angle.
2. If the angle is missing or vague (e.g., "summarize my resume"), ask **exactly one** clarifying question: *"What angle should this serve — e.g., AI consultant, security architect, biz-dev leader, educator?"*
3. Restate the angle in 1 line in internal reasoning.
4. Select `career` entries that fit the angle (≤7, prioritized by recency × impact × angle-fit).
5. Distill `researchAreas` (3) and `achievements` (3) — re-derive each from source.
6. Compose `sub` and `role` to crown the angle.
7. Apply NDA mode if signaled.
8. Run the self-check, then emit Markdown + JSON.

## Anti-Patterns

- Producing 4 `researchAreas` because "they're all important" → pick 3 by angle-fit.
- Keeping every job in `career[]` → drop angle-irrelevant entries.
- Translating every Korean term → keep KO tone if input is KO.
- Adding "Education" or "Certifications" sections → not in schema; weave into `career[]` or omit.
- Generic openers ("저는 ~ 입니다") → schema is structured, not narrative.
- Inventing a metric to fill the quantify rule → use scope/duration anchor instead.
