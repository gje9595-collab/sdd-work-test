<!--
Sync Impact Report
- Version change: template -> 1.0.0
- Modified principles:
  - Principle 1 -> I. Learner Progress Traceability
  - Principle 2 -> II. Keyboard-First Accessibility
  - Principle 3 -> III. Documented Grading Criteria
  - Principle 4 -> IV. Branch-Isolated Change Delivery
  - Principle 5 -> V. Verifiable Educational Outcomes
- Added sections:
  - Operational Standards
  - Workflow & Review
- Removed sections:
  - None
- Templates requiring updates:
  - ✅ .specify/templates/plan-template.md
  - ✅ .specify/templates/spec-template.md
  - ✅ .specify/templates/tasks-template.md
  - ✅ .github/prompts/speckit.constitution.prompt.md (reviewed, no changes required)
  - ⚠ pending: .specify/templates/commands/*.md (directory not present; no updates applied)
- Deferred TODOs:
  - None
-->

# SDD Labs Education Web Service Constitution

## Core Principles

### I. Learner Progress Traceability
The platform MUST persist and expose learner progress events for all core learning flows,
including assignment start, submission, grading, and completion milestones. Every progress
record MUST include learner identifier, activity identifier, timestamp, and state transition.
Rationale: Instructors and learners need auditable progress history to support coaching,
remediation, and completion verification.

### II. Keyboard-First Accessibility
All primary user journeys MUST be operable using keyboard-only interaction, including
navigation, form submission, assignment attempt, and result review. Focus order MUST be
logical, visible, and preserved across dynamic UI updates.
Rationale: Keyboard access is a baseline accessibility requirement and improves usability for
all learners in constrained environments.

### III. Documented Grading Criteria
Each assignment MUST have a published grading rubric and a published result-display policy.
Rubric documentation MUST define scoring dimensions, weights, and pass/fail thresholds.
Result-display documentation MUST define what is shown to learners, when it is shown, and
how score explanations are presented.
Rationale: Transparent grading standards ensure fairness, reproducibility, and trust in
educational assessment.

### IV. Branch-Isolated Change Delivery
All implementation changes MUST be developed on dedicated branches and integrated using
merge commits. Fast-forward-only integration for feature branches is prohibited. Each merge
MUST preserve branch history and reference the governing spec/task artifacts.
Rationale: Branch isolation and merge commits maintain explicit integration history that is
critical for training, review, and rollback analysis.

### V. Verifiable Educational Outcomes
Every feature specification and implementation plan MUST define measurable outcomes linked
to learner value, and every release candidate MUST provide objective evidence that those
outcomes are met.
Rationale: Educational software quality is measured by demonstrable learning outcomes,
not by feature count alone.

## Operational Standards

1. Data retention and privacy controls for learner progress MUST be defined in each feature
specification before implementation begins.
2. Accessibility acceptance criteria MUST include keyboard interaction tests for each primary
user story.
3. Assignment and grading documents MUST be versioned with the same branch workflow as
code changes.
4. User-facing grading and result terminology MUST remain consistent across UI, specs,
and learning materials.

## Workflow & Review

1. Constitution checks in planning MUST verify traceability coverage, keyboard-only flow
coverage, grading documentation completeness, and branch/merge strategy compliance.
2. Pull request review MUST block merges that lack linked spec/tasks artifacts or omit
required documentation updates.
3. Feature tasks SHOULD include explicit work items for accessibility verification, grading
rubric updates, and result-display documentation when relevant.
4. Release readiness review MUST include evidence artifacts for progress tracking correctness,
keyboard accessibility, and grading transparency.

## Governance

This constitution supersedes conflicting local practices for this repository.

Amendment Process:
1. Propose amendments via a branch-scoped change set that includes constitution diff,
rationale, and impacted template updates.
2. Obtain approval from maintainers responsible for education content and platform delivery.
3. Merge via merge commit and publish migration notes for affected workflows.

Versioning Policy:
1. MAJOR increments for incompatible governance changes or principle removals/redefinitions.
2. MINOR increments for new principles/sections or materially expanded obligations.
3. PATCH increments for clarifications, wording, and non-semantic refinements.

Compliance Review Expectations:
1. Each plan and task artifact MUST pass a constitution compliance check before implementation.
2. Reviewers MUST reject changes that violate non-negotiable principles.
3. Exceptions MUST be documented with expiration date and remediation owner.

**Version**: 1.0.0 | **Ratified**: 2026-05-02 | **Last Amended**: 2026-05-02
