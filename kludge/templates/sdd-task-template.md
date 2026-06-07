---
{
  "name": "SDD - Create Tasks",
  "createdAt": "2026-06-06T21:26:48.883Z",
  "author": "Fernando Has"
}
---
# TEMPLATE
# Tasks: [FEATURE NAME]

## Input

Use as input:

- Feature description
- User stories
- Requirements
- Architecture decisions
- Data model (if applicable)
- API contracts (if applicable)

Do not require, create, update, save, or reference files, folders, repositories, tickets, or artifacts.

All outputs must be returned directly in the API response.

## Purpose

Generate an implementation backlog organized by user story.

Tasks must:

- Be actionable
- Be independently executable
- Be traceable to a user story
- Include dependencies when relevant
- Avoid implementation ambiguity

## Task Format

`[ID] [P?] [Story] Description`

Where:

- **[ID]** = unique task identifier
- **[P]** = can be executed in parallel
- **[Story]** = related user story (US1, US2, US3...)

Example:

- T001 [US1] Define domain model
- T002 [P] [US1] Implement validation rules
- T003 [US1] Implement business service

## Phase 1: Setup

**Purpose:** Initial preparation required before implementation.

Examples:

- Define architecture decisions
- Configure project standards
- Establish coding conventions
- Define testing approach

---

## Phase 2: Foundations

**Purpose:** Core capabilities required by multiple user stories.

Examples:

- Authentication and authorization
- Shared domain models
- Error handling strategy
- Logging and observability
- Configuration management

**Checkpoint:** Foundation complete.

---

## Phase 3+: User Story Implementation

Create one implementation phase per user story.

### User Story [N] - [Title]

**Goal:** [Business outcome]

**Independent Validation:** [How this story can be validated independently]

#### Test Tasks (Optional)

Only include if testing requirements were explicitly requested.

Examples:

- Define contract tests
- Define integration tests
- Define acceptance tests

#### Implementation Tasks

Examples:

- Create domain entities
- Implement business rules
- Implement services
- Implement API endpoints
- Implement UI components
- Implement validations
- Implement observability

**Checkpoint:** Story independently functional.

---

## Final Phase: Cross-Cutting Improvements

Examples:

- Refactoring
- Performance optimization
- Security hardening
- Monitoring improvements
- Technical debt reduction

---

## Dependencies & Execution Order

### Phase Dependencies

- Setup → Foundations
- Foundations → User Stories
- User Stories → Final Improvements

### User Story Dependencies

Document only actual dependencies.

Prefer user stories that:

- Can be implemented independently
- Can be tested independently
- Can be delivered independently

### Within a User Story

Recommended order:

1. Tests (if required)
2. Domain entities
3. Business rules
4. Services
5. Interfaces/APIs/UI
6. Validation and observability

### Parallel Opportunities

Mark tasks with **[P]** when they:

- Have no dependency relationship
- Can be executed concurrently
- Do not require sequential completion

---

## Implementation Strategy

### MVP Strategy

1. Complete Setup
2. Complete Foundations
3. Deliver User Story P1
4. Validate independently
5. Release MVP

### Incremental Delivery

1. Deliver P1
2. Validate P1
3. Deliver P2
4. Validate P2
5. Deliver P3
6. Validate P3

Each increment must provide independent business value.

---

## Output Requirements

The response must return:

- Organized phases
- Prioritized tasks
- Task dependencies
- Parallelization opportunities
- Validation checkpoints