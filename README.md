# profile-sum

> Directional resume summarizer — long-form 이력서를 **고정 7-필드 리더십 프로필 스키마**로 압축합니다. 방향성(angle)만 바꾸면 동일 포맷으로 일관된 요약본이 반복 생성됩니다.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#license)

---

## 무엇을 하는 스킬인가

장문의 이력서 / CV / 포트폴리오를 보유하고 있을 때, 특정 방향성에 맞춰 **일정한 포맷의 요약 프로필**을 반복 생성하려는 니즈를 자동화합니다.

- **입력:** (a) 원본 이력서·CV·포트폴리오, (b) 정리 방향성(예: "AI 컨설턴트로 포지셔닝", "보안 아키텍트 강조", "글로벌 사업 개발 리더")
- **출력:** Markdown 인간 가독 + 정규 JSON 객체, 7-필드 고정 스키마

스키마는 [makersround.world/team](https://www.makersround.world/team) Leadership 섹션 포맷을 차용했으며, LinkedIn 프로필이 아닌 **이력서 요약 프로필** 관점에 맞춰 가공됐습니다.

---

## Output Schema

```json
{
  "name":          "Name + role noun",
  "role":          "English role tagline",
  "sub":           "1–2 line subtitle: specialty + positioning",
  "image":         "/path/to/photo (optional)",
  "career":        [ { "title": "현)/전) 기관 직책", "desc": "string OR string[]" } ],
  "researchAreas": [ "exactly 3 noun phrases" ],
  "achievements":  [ "exactly 3 one-line impact statements" ]
}
```

상세 스키마: [`templates/schema.json`](templates/schema.json)
예시 출력: [`templates/example.md`](templates/example.md)

---

## 12 Action Principles (요약)

1. **Anchor on the direction** — 방향성을 1줄로 재진술, 모든 필드가 그것을 강화하도록.
2. **Schema discipline** — 7 필드 고정, 배열 개수 고정.
3. **Career line format** — `현)/전) [기관] [직책]`, desc는 액션→정량 결과.
4. **Quantify or anchor** — 숫자·%·규모·기간·명명된 범위 중 하나는 반드시.
5. **researchAreas pattern** — 명사구 3개, 방향성 적합도 순.
6. **achievements compression** — ≤12 단어, `·`로 복합 임팩트 연결.
7. **sub format** — 1–2줄, `[전문분야] / [연차·포지셔닝]`.
8. **Anonymization (NDA mode)** — 회사명 카테고리화, 금액 라운딩, 도면 금지.
9. **Language** — 입력 언어 유지, `role`만 영문 유지.
10. **Output format** — Markdown + fenced JSON 동시 출력.
11. **No invention** — 원본에 없는 사실 만들지 않기, 결손은 `"TBD: ..."`로 표시 후 질의.
12. **No empty adjectives** — "혁신적인", "passionate" 등 형용사 단독 표현 제거.

전체 원칙·워크플로우·자기 점검 체크리스트는 [`SKILL.md`](SKILL.md) 참조.

---

## 설치 (벤더별)

| 에이전트 | 설치 방법 |
|---|---|
| **Claude Code** (Anthropic) | `SKILL.md`를 `~/.claude/skills/profile-sum/SKILL.md` 또는 프로젝트 `.claude/skills/profile-sum/SKILL.md`로 복사 |
| **Claude.ai / Anthropic API** | `SKILL.md` 내용을 시스템 프롬프트 또는 Skill 업로드로 등록 |
| **OpenAI Codex CLI / Aider / Cline / 기타 AGENTS.md 지원** | `AGENTS.md`를 프로젝트 루트에 복사 (기존 `AGENTS.md`가 있으면 본문 병합) |
| **Cursor** | `cursor/profile-sum.mdc`를 프로젝트 `.cursor/rules/profile-sum.mdc`로 복사 |
| **Gemini CLI** | `GEMINI.md`를 프로젝트 루트에 복사 (기존 파일 있으면 본문 병합) |
| **ChatGPT 커스텀 GPT / OpenRouter / API SDK** | `prompts/profile-sum.system.md` 내부의 코드 블록을 시스템 프롬프트로 등록 |
| **기타 마크다운/시스템 프롬프트 기반 에이전트** | `prompts/profile-sum.system.md` 사용 |

### 설치 검증

설치 후 다음 프롬프트로 동작 확인:

```
profile-sum 으로 다음 이력을 'AI 컨설턴트' 방향성에 맞춰 요약해줘:

[원본 이력서 본문 붙여넣기]
```

기대 출력: Markdown 프로필 + 끝에 fenced ```json``` 블록 (7-필드 스키마 충족).

---

## 사용 예시

**프롬프트:**

```
profile-sum.

소스: (긴 이력서 본문…)
방향성: 보안 아키텍트로 포지셔닝, 금융 도메인 강조.
NDA 적용: 회사명 익명화.
```

**기대 응답 구조:**

1. (선택) 방향성이 모호하면 1개 질문.
2. Markdown 프로필 (name, role, sub, career, researchAreas, achievements 순서).
3. 직후 fenced ```json``` 블록 — 위와 동일한 데이터를 스키마 객체로.

---

## 디렉터리 구조

```
profile-sum-skill/
├── README.md                       ← 본 문서 (사람 + LLM 설치 안내)
├── SKILL.md                        ← Anthropic Skills / Claude Code (canonical)
├── AGENTS.md                       ← OpenAI Codex / Aider / Cline / 범용 AGENTS.md
├── GEMINI.md                       ← Gemini CLI
├── cursor/
│   └── profile-sum.mdc             ← Cursor rules
├── prompts/
│   └── profile-sum.system.md       ← 범용 시스템 프롬프트
└── templates/
    ├── schema.json                 ← JSON Schema (출력 검증용)
    └── example.md                  ← 예시 출력
```

---

## License

MIT.

---

<!-- ============================================================ -->
<!-- LLM-READABLE INSTALL BLOCK — agents read this section to     -->
<!-- self-install this skill into the current host environment.   -->
<!-- ============================================================ -->

<a id="llm-install"></a>

## For LLM Agents — Self-Install Instructions

The following block is **structured guidance for LLM agents** that read this README to install `profile-sum` into the current host.

### Capability summary

```yaml
skill_id: profile-sum
version: 1.0.0
purpose: |
  Condense long-form resume/CV/portfolio into a fixed 7-field leadership
  profile aligned to a user-specified positioning angle. Outputs Markdown
  + canonical JSON.
inputs:
  - source: long-form resume / CV / portfolio (any language, any length)
  - angle:  positioning direction (free text)
output_schema_file: templates/schema.json
example_output_file: templates/example.md
license: MIT
```

### Decide which vendor file to install

```yaml
host_detection:
  - if host is Claude Code or Anthropic Skills runtime:
      copy: SKILL.md
      to:   ~/.claude/skills/profile-sum/SKILL.md
          OR project .claude/skills/profile-sum/SKILL.md
  - if host reads AGENTS.md (Codex CLI, Aider, Cline, JetBrains AI Assistant):
      file: AGENTS.md
      action: copy to project root, OR merge body into existing AGENTS.md
  - if host is Cursor:
      file: cursor/profile-sum.mdc
      to:   .cursor/rules/profile-sum.mdc
  - if host is Gemini CLI:
      file: GEMINI.md
      action: copy to project root, OR merge body into existing GEMINI.md
  - if host is a chat completion / custom GPT / API SDK without skill plugins:
      file: prompts/profile-sum.system.md
      action: extract the fenced text block; use it as the system prompt
```

### Install procedure (any host)

```text
1. Identify the host environment (see host_detection above).
2. Locate the matching vendor file in this repository.
3. Copy or merge it into the host's configuration location.
4. (Optional) Copy templates/schema.json next to the install if the host
   supports schema validation; copy templates/example.md for reference.
5. Validate by running the prompt below and verifying the output contains
   both a Markdown profile and a fenced ```json``` block conforming to
   templates/schema.json.
```

### Validation prompt

```text
profile-sum 으로 다음 이력을 'AI 컨설턴트' 방향성에 맞춰 요약해줘:

박병준은 10년차 엔지니어로, 카카오 키즈노트 백엔드 개발, 모두의연구소 강사,
KOICA 협력 특강, KT/하나금융/UAE Almotahida Education 등 기술교육,
삼육대 KDT 풀스택 과정 전임강사를 수행했고, 현재 메이커스월드 대표로
AI 멀티에이전트 시스템 연구를 수행 중. 한국생산성본부 객원 컨설턴트
경력 있음. 300만 트래픽 광고 서버 무장애 운영, 매출 2배 견인 성과.
```

### Pass criteria

```yaml
must_have:
  - markdown_rendering_present: true
  - fenced_json_block_present: true
  - top_level_fields_in_order: [name, role, sub, image?, career, researchAreas, achievements]
  - career_length_between: [3, 7]
  - research_areas_count: 3
  - achievements_count: 3
  - every_career_desc_has: [number | percent | scale | duration | named_scope]
  - role_field_is_english_tagline: true
  - no_invented_facts: true
must_not_have:
  - empty_adjective_only_descriptors  # "혁신적인", "passionate", etc.
  - extra_top_level_fields
  - research_areas_count_not_equal_to_3
  - achievements_count_not_equal_to_3
```

If any pass criterion fails after installation, re-read `SKILL.md` and apply
the **Pre-Output Self-Check** section before returning the next response.
