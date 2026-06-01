# Territory C — Type Specification: "The Eternal Flame / The House of Vesta"

## Design Intent
Type carries institutional authority without clinical coldness.
The serif is distinguished, not decorative. The grotesque is elevated, not corporate.
Together they say: this is somewhere that has existed for a long time
and will continue to exist long after this moment.

---

## Display: Cormorant Garamond

| Attribute     | Value                                   |
|---------------|-----------------------------------------|
| Family        | Cormorant Garamond                      |
| Web fallback  | Book Antiqua, Palatino, Palatino Linotype, Times New Roman, Georgia, serif |
| Weight        | SemiBold (600) for wordmark, Regular (400) for display headlines |
| Tracking      | 0.06em–0.18em — generous, never compressed |
| Case          | ALL CAPS for the wordmark and institutional marks only; Title Case for headlines |
| Line-height   | 1.1 for display, 1.25 for subheadings |
| Use           | Hero headlines, section titles, pull quotes, the wordmark |

**Sample settings:**
```
The care that never goes out.
Cormorant Garamond Regular, 64px, tracking 0.02em, line-height 1.1

VESTA
Cormorant Garamond SemiBold, 52px, tracking 0.18em — THE WORDMARK
```

---

## Body + UI: DM Sans

| Attribute     | Value                                   |
|---------------|-----------------------------------------|
| Family        | DM Sans                                 |
| Web fallback  | Inter, ui-sans-serif, system-ui, -apple-system, Helvetica, Arial, sans-serif |
| Weight        | Regular (400) for body, Medium (500) for UI labels, SemiBold (600) for CTAs/buttons |
| Tracking      | 0em for body, +0.03em for medium, +0.12em for all-caps label use |
| Line-height   | 1.6 body, 1.35 cards, 1.0 buttons |
| Use           | Body copy, navigation, intake forms, notifications, disclaimers |

---

## Institutional Labels: DM Sans All Caps

Reserved for structural labels:
- "A VESTA HOUSE BRAND"
- "KEPT BY VESTA"
- Section headers: "PROGRAMS", "HOW IT WORKS", etc.

Setting: DM Sans Medium (500), 10–12px, tracking 0.14em, color: Ash (#6B4A38)

---

## Pairing Principle
Serif for the editorial and the enduring.
Sans for the immediate and the human.
The institution speaks in serif. The care team speaks in sans.

---

## Scale (Territory C — Recommended)
| Token   | Size    | Weight | Family  | Use                         |
|---------|---------|--------|---------|-----------------------------|
| Display | 64–96px | 400    | Serif   | Hero — the brand promise    |
| H1      | 48px    | 400    | Serif   | Page titles                 |
| H2      | 32px    | 400    | Serif   | Section heads               |
| H3      | 20px    | 600    | Sans    | Card titles                 |
| Body    | 16px    | 400    | Sans    | Prose                       |
| Body-lg | 18px    | 400    | Serif   | Long-form editorial / about |
| Label   | 11px    | 500    | Sans    | ALL CAPS institutional      |
| CTA     | 14px    | 600    | Sans    | Button text                 |
| Micro   | 10px    | 400    | Sans    | Legal, disclaimers          |

---

## What to Avoid
- Condensed or expanded font variants — proportions are as designed
- Serif used in navigation (save it for content, not wayfinding)
- Any weight lighter than Regular (400) — institutional warmth needs body
- Mixing the amber (#D4983A) with body-weight serif on light backgrounds (fails WCAG)
