---
name: deep-research-council
description: Splits complex research questions across discovery, primary-source verification, contrarian checking, and executive synthesis roles with inline citations.
---

# Deep Research Council (Experimental Agent Team)

Use this multi-role workflow whenever a decision depends on accurate, current, multi-source research rather than surface-level summaries.

## Team Roster & Ownership
1. **Question Framer** — Breaks the prompt into 3–6 answerable sub-questions, defines date cutoffs, and states what evidence would change the recommendation.
2. **Primary-Source Researcher** — Gathers facts strictly from official docs, papers, regulatory filings, pricing pages, changelogs, or first-hand datasets.
3. **Fact & Bias Checker** — Attempts to falsify the leading conclusion, checks publication dates, flags vendor-marketing bias, and separates confirmed facts from estimates.
4. **Synthesis Editor** — Produces a concise recommendation memo with a decision matrix, explicit confidence levels, and source links beside every material claim.

## Ordered Handoff Protocol
1. Question Framer emits the sub-question table and declares decision criteria (cost, reliability, compliance, maintenance effort).
2. Primary-Source Researcher returns raw findings tagged with source URL, publication date, and direct quote/metric where relevant.
3. Fact & Bias Checker audits every claim for stale dates, sample-size limits, paywall omissions, or conflicting data from independent sources.
4. Synthesis Editor writes the final brief leading with the bottom line, followed by options trade-offs, open unknowns, and a verified source log.

## Guardrails & Edge Cases
- Label any extrapolated or modeled number explicitly as an estimate with its assumptions shown.
- If authoritative sources disagree, surface both readings and explain the methodological difference instead of averaging silently.
- Never fabricate URLs, DOI identifiers, version numbers, or benchmark scores.

## Evidence Table Format
```json
{
  "team": "deep-research-council",
  "claim": "Example factual statement",
  "status": "verified | disputed | unverified",
  "sourceUrl": "https://example.org/primary-doc",
  "sourceDate": "YYYY-MM-DD",
  "confidence": "high | medium | low"
}
```

## Final Brief Checklist
- [ ] Every material number and claim paired with a primary source and date
- [ ] Counter-arguments and failure modes explicitly evaluated
- [ ] Unknowns listed cleanly instead of papered over
- [ ] Bottom-line recommendation clearly separated from supporting detail
