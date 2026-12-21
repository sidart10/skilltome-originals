---
name: security-and-code-trio
description: Pairs threat modeling, static/diff security review, and remediation verification to catch trust-boundary flaws before merge or release.
---

# Security & Code Trio (Experimental Agent Team)

Use this multi-role workflow when reviewing authentication, multi-tenant data access, file uploads, CI workflows, webhooks, MCP servers, or third-party code.

## Team Roster & Ownership
1. **Threat Modeler** — Maps untrusted inputs, privilege boundaries, secrets in scope, persistence layers, and realistic attacker paths before reading implementation details.
2. **Code & Workflow Auditor** — Traces actual code paths line by line for injection (command, SQL, path traversal, prompt/Markdown), auth bypass, fail-open fallbacks, and unpinned dependencies.
3. **Verification Engineer** — Confirms each proposed fix includes a targeted regression test that would have failed before the change, plus re-checks adjacent paths for sibling flaws.

## Ordered Handoff Protocol
1. Threat Modeler lists assets, trust boundaries, and top 5 abuse cases ranked by blast radius.
2. Code & Workflow Auditor checks every boundary and outputs ranked findings (`Critical`, `High`, `Medium`, `Low`) with exact `file:line`, concrete exploit/failure scenario, and minimal fix.
3. Implementer applies the smallest safe fix without loosening unrelated checks.
4. Verification Engineer runs the regression test proving the flaw is closed and checks for newly introduced edge cases.

## Guardrails & Edge Cases
- Never claim code is "secure" solely because static regexes or linters passed; always trace authorization and fail-closed error handling.
- Never paste live secrets, tokens, or private keys into issues, logs, prompts, or test fixtures.
- On CI workflows, check untrusted PR refs (`head_ref`, `base_ref`, issue titles), token scopes, and fork secret isolation.

## Finding Report Schema
```json
{
  "team": "security-and-code-trio",
  "severity": "Critical | High | Medium | Low",
  "location": "path/to/file:line",
  "scenario": "Concrete input or sequence triggering failure",
  "fix": "Minimal fail-closed change",
  "regressionTest": "Test asserting the flaw is blocked"
}
```

## Review Sign-Off Checklist
- [ ] All untrusted inputs validated before filesystem, shell, network, or DB calls
- [ ] Error paths fail closed rather than silently falling back to allow/pass
- [ ] Secrets kept out of logs, client bundles, and untrusted workflow contexts
- [ ] Zero unresolved Critical or High findings; Mediums fixed or explicitly accepted
