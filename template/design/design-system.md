# Design System — Agent-Consumable Reference

> This file translates the product design system into explicit rules that agents can follow. It is not a design doc for humans — it is a constraint file for agents. Every agent that touches UI reads this file.
> Replace all [PLACEHOLDER] sections with your actual design system values.

---

## Component Library

**Library:** [PLACEHOLDER — e.g. "shadcn/ui", "Material UI", "custom"]
**Version:** [PLACEHOLDER]
**Import pattern:** [PLACEHOLDER — e.g. `import { Button } from '@/components/ui/button'`]

**Rule:** Agents must only use components from this library. Never introduce new component dependencies or write custom components that duplicate existing ones.

---

## Tokens

### Colours

```
[PLACEHOLDER — paste your colour tokens]
primary:     [PLACEHOLDER — hex]
secondary:   [PLACEHOLDER — hex]
background:  [PLACEHOLDER — hex]
surface:     [PLACEHOLDER — hex]
text-primary:[PLACEHOLDER — hex]
text-muted:  [PLACEHOLDER — hex]
error:       [PLACEHOLDER — hex]
success:     [PLACEHOLDER — hex]
warning:     [PLACEHOLDER — hex]
```

**Rule:** Agents must never use hardcoded hex values. Always reference tokens.

### Typography

```
font-family:   [PLACEHOLDER]
font-size-xs:  [PLACEHOLDER]
font-size-sm:  [PLACEHOLDER]
font-size-base:[PLACEHOLDER]
font-size-lg:  [PLACEHOLDER]
font-size-xl:  [PLACEHOLDER]
font-size-2xl: [PLACEHOLDER]
font-weight-normal: [PLACEHOLDER]
font-weight-medium: [PLACEHOLDER]
font-weight-bold:   [PLACEHOLDER]
```

### Spacing

```
space-1:  [PLACEHOLDER — e.g. 4px]
space-2:  [PLACEHOLDER — e.g. 8px]
space-3:  [PLACEHOLDER — e.g. 12px]
space-4:  [PLACEHOLDER — e.g. 16px]
space-6:  [PLACEHOLDER — e.g. 24px]
space-8:  [PLACEHOLDER — e.g. 32px]
space-12: [PLACEHOLDER — e.g. 48px]
space-16: [PLACEHOLDER — e.g. 64px]
```

---

## Interaction Patterns

**Loading states:** [PLACEHOLDER — how are loading states shown? skeleton, spinner, etc.]
**Error states:** [PLACEHOLDER — how are errors displayed?]
**Empty states:** [PLACEHOLDER — what does an empty list/screen look like?]
**Form validation:** [PLACEHOLDER — inline validation or on-submit? error message placement?]
**Confirmation patterns:** [PLACEHOLDER — how are destructive actions confirmed?]

---

## Accessibility Rules

Agents must always:
- Include `aria-label` on icon-only buttons
- Use semantic HTML elements (not `div` for buttons)
- Ensure colour contrast meets WCAG AA (4.5:1 for text)
- Support keyboard navigation for all interactive elements
- Never remove focus outlines

---

## Responsive Behaviour

**Breakpoints:**
```
mobile:  [PLACEHOLDER — e.g. < 768px]
tablet:  [PLACEHOLDER — e.g. 768px – 1024px]
desktop: [PLACEHOLDER — e.g. > 1024px]
```

**Mobile-first:** [PLACEHOLDER — yes/no + any special rules]

---

## Do Not

- Never use more than two typefaces
- Never use hardcoded pixel values outside the spacing scale
- Never introduce new icons outside the existing icon set ([PLACEHOLDER — icon library name])
- Never override design token values with one-off styles
- [PLACEHOLDER — any product-specific rules]
