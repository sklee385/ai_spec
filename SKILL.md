---
name: spec
description: Use when the user wants to create a feature specification (spec) — typically phrased as "spec 만들어줘", "create a spec for X", "X 기능 명세 작성", or when they want to generate requirements.md / design.md / tasks.md under .claude/specs/. Supports optional source files (PRD, code, API specs, design files) as input context.
---

# Feature Spec Generator

Generate a three-document feature specification under `.claude/specs/{feature-name}/`:
- `requirements.md`
- `design.md`
- `tasks.md`

## Inputs to Extract from User Message

Extract from the user's request:
- **feature name** — the feature identifier (kebab-case, e.g., `payment-flow`)
- **source files** (optional) — any files the user references as context (PRD, code, API spec, design files). Common phrasings: "from docs/prd.md", "based on src/api/payment.ts", "참고: prd.md"

If the feature name is unclear, ask the user before proceeding.

## Step 0: Read Source Files (if provided)

If the user referenced source files:

1. Read each file and identify its type:
   - `.md` / `.txt` → PRD, design spec, or free-form notes
   - `.ts` / `.js` / `.py` / etc. → existing source code
   - `.yaml` / `.json` → API spec or config
   - `.fig` / design file → design spec (extract annotations if possible)

2. Extract relevant context:
   - From PRD/text: goals, user stories, requirements, constraints
   - From code: existing interfaces, types, function signatures, patterns
   - From API docs: endpoints, request/response schemas
   - From design specs: component structure, user flows, edge cases

3. Summarize what was extracted and confirm with user before proceeding.

## Step 1: requirements.md

Using extracted context from Step 0 (if any), create `.claude/specs/{feature-name}/requirements.md`.

The file must include:
- Overview (inferred from source files or feature name)
- Goals & Non-goals
- User Stories (in "As a ... I want ... so that ..." format)
- Functional Requirements (numbered, using MUST/SHOULD/MAY)
- Non-functional Requirements
- Constraints & Assumptions
- Open Questions

Ask user to review before proceeding.

## Step 2: design.md

After approval, create `.claude/specs/{feature-name}/design.md`.

The file must include:
- Architecture Overview
- Component / Module Design
- Data Models
- API Design (if applicable)
- Error Handling Strategy
- Dependencies

Ask user to review before proceeding.

## Step 3: tasks.md

After approval, create `.claude/specs/{feature-name}/tasks.md` with a checkbox task list.

The file must include:
- [ ] Tasks grouped by phase (Setup, Core Implementation, Testing, Deployment)
- Each task should reference relevant requirements from requirements.md
- Estimate complexity: S / M / L per task
- Check the checkbox whenever the task is completed
