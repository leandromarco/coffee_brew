# Specification Quality Checklist: Accessible coffee brewing app, first version

**Purpose**: Validate specification completeness and quality before proceeding to planning
**Created**: 2026-12-20 (rewritten in English the same day)
**Feature**: [spec.md](../spec.md)

## Content Quality

- [x] No implementation details (languages, frameworks, APIs)
- [x] Focused on user value and business needs
- [x] Written for non-technical stakeholders
- [x] All mandatory sections completed

## Requirement Completeness

- [x] No [NEEDS CLARIFICATION] markers remain
- [x] Requirements are testable and unambiguous
- [x] Success criteria are measurable
- [x] Success criteria are technology-agnostic (no implementation details)
- [x] All acceptance scenarios are defined
- [x] Edge cases are identified
- [x] Scope is clearly bounded
- [x] Dependencies and assumptions identified

## Feature Readiness

- [x] All functional requirements have clear acceptance criteria
- [x] User scenarios cover primary flows
- [x] Feature meets measurable outcomes defined in Success Criteria
- [x] No implementation details leak into specification

## Notes

- The spec was rewritten in English after the constitution's amendment to 1.1.0. Changes from the
  Portuguese draft:
  - Several scale brands, and the rule that a brand is supported only after a real-scale test.
  - Two languages: FR-029 to FR-031.
  - Vessels: User Story 6, FR-048 to FR-052, SC-016.
  - Brews keep dose, water, target and drink weight, for the later extraction yield.
  - The camera and extraction yield are out of scope.
- The examples' arithmetic was re-checked:
  - The alert moves from 152.8 g to 156.4 g, and the espresso alert is at 31.2 g.
  - The V60 targets are 50 to 300 g, and 3 equal pours give 133.3 g, 216.7 g and 300 g.
  - The drink weighs 572.5 − 312.0 = 260.5 g.
- Words the spec allows itself:
  - "Bluetooth" names how the scale sends the weight, which the person sees when connecting.
  - "Android" and "iPhone" name target devices, not an implementation choice.
- `/speckit-clarify` on 2026-12-20 settled five points: the suggested goals, experimental brands,
  espresso time, sensor-mode sounds and light-theme brightness. Changes it made:
  - FR-046 is new and the requirements after it were renumbered.
  - SC-018 and SC-019 are new.
- Still open, as assumptions, not blockers:
  - The English spoken words, which need a native speaker.
  - The 25% / 2 s pace threshold and the 10% end-of-step threshold, which are starting points to tune
    with real water.
