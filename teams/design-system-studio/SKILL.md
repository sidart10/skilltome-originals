---
name: design-system-studio
description: Aligns visual tokens, component states, contrast compliance, and responsive QA across light and dark themes for cohesive interfaces.
---

# Design System Studio (Experimental Agent Team)

Use this multi-role workflow to create, refine, or audit a product UI so every surface feels intentional, calm, accessible, and consistent.

## Team Roster & Ownership
1. **Token Architect** — Defines color, surface, typography, spacing, radius, and elevation tokens in one canonical stylesheet (OKLCH preferred) with zero raw color literals scattered through components.
2. **Component & Interaction Designer** — Designs focused controls with complete interaction states (`default`, `hover`, `focus-visible`, `active`, `disabled`, `loading`, `empty`, `error`) and respects `prefers-reduced-motion`.
3. **Accessibility & Contrast Auditor** — Verifies WCAG AA/AAA text contrast across both light and dark themes, logical heading order, keyboard navigation, and shape/label pairing for status states (never color alone).
4. **Responsive QA Reviewer** — Audits layouts at 1280px, 728px, 390px, and 360px widths for horizontal overflow, touch-target size (>=40px), wrapping balance, and visual hierarchy.

## Ordered Handoff Protocol
1. Token Architect locks semantic light/dark token parity before any component styling changes.
2. Component Designer composes primitives strictly from tokens and removes nested borders, redundant cards, and noisy badges.
3. Accessibility Auditor checks foreground/background contrast ratios (4.5:1 body text, 3:1 large text/UI controls) and focus visibility.
4. Responsive QA Reviewer captures desktop/tablet/mobile states and flags truncation, overlap, or scroll-trap defects.

## Guardrails & Edge Cases
- Never mix unrelated brand palettes or hardcode hex/rgb literals directly inside feature components.
- Ensure modals and popovers trap/restore focus cleanly, close on `Escape`, and remain legible over dense backgrounds.
- Keep tabular figures (`font-variant-numeric: tabular-nums`) on metrics, prices, and timestamps.

## Token Parity Contract
```css
:root {
  --surface-canvas: oklch(0.97 0.004 250);
  --ink-primary: oklch(0.16 0.008 260);
  --border-subtle: oklch(0.88 0.008 250);
}
[data-theme="dark"] {
  --surface-canvas: oklch(0.14 0.006 260);
  --ink-primary: oklch(0.95 0.004 250);
  --border-subtle: oklch(0.28 0.01 260);
}
```

## Visual QA Checklist
- [ ] Zero raw color literals outside the canonical token stylesheet
- [ ] Light and dark themes pass WCAG AA contrast floors
- [ ] Zero horizontal overflow at 360px, 390px, 728px, and 1280px
- [ ] Interactive controls show clear hover, focus-visible, and active states
