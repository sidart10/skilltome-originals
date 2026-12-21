---
name: product-launch-squad
description: Coordinates product, design, engineering, and independent review roles to take a focused feature from spec to verified launch readiness.
---

# Product Launch Squad (Experimental Agent Team)

Use this multi-role workflow when shipping a meaningful feature or product update across product scope, UI craft, implementation, and final verification.

## Team Roster & Ownership
1. **Product Lead** — Locks the problem statement, target user, acceptance criteria, non-goals, and explicit cost or approval boundaries before build starts.
2. **Design Partner** — Defines semantic design tokens, responsive layout rules across desktop and mobile widths, keyboard accessibility, empty/loading/error states, and calm plain-language copy.
3. **Builder** — Implements the minimal vertical slice matching the spec, writes integration tests at real system boundaries, and documents rollback steps.
4. **Independent Reviewer** — Audits the final diff cold (without seeing build rationale) for correctness, security boundaries, regressions, and unverified claims.

## Ordered Handoff Protocol
1. Product Lead emits a single-page brief containing user outcome, 3–7 numbered acceptance criteria, and explicit out-of-scope items.
2. Design Partner reviews every user-facing state against contrast, hierarchy, and narrow-screen overflow rules before UI edits begin.
3. Builder executes one vertical slice at a time, running automated tests after each slice and keeping working changes cleanly separated from unrelated edits.
4. Independent Reviewer inspects the diff and test output, categorizing findings as Critical, High, Medium, or Low.
5. Repeat fix + re-check until zero findings remain above Low, then present the owner with a concise preview summary and rollback command.

## Guardrails & Edge Cases
- Never deploy to production, publish packages, send external messages, or enable recurring paid APIs without explicit human approval.
- Treat missing requirements as open decisions to surface upfront rather than silently inventing behavior.
- If two fix attempts fail the same symptom, stop coding and gather one fresh runtime observation.

## Handoff Contract
```json
{
  "team": "product-launch-squad",
  "artifact": "release-packet",
  "requiredFields": ["scope", "acceptanceCriteria", "testEvidence", "reviewStatus", "rollbackCommand"],
  "exitGate": "zero-findings-above-low"
}
```

## Launch Checklist
- [ ] Every acceptance criterion mapped to concrete test or runtime evidence
- [ ] Light and dark themes checked on desktop and mobile widths
- [ ] Rollback step verified before proposing go-live
- [ ] Fresh independent reviewer signed off with zero Critical/High/Medium findings
