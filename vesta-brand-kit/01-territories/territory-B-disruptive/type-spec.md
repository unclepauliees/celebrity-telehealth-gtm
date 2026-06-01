# Territory B — Type Specification: "Keeper of the Flame"

## Design Intent
Type is a power stance. Headlines are commands, not invitations.
The grotesque does EVERYTHING. No decorative serif — this brand has nothing to prove to tradition.
The serif appears ONLY in editorial pull-quote contexts, and only one line at a time.

---

## Primary / All Context: DM Sans (or Neue Haas Grotesk / Aktiv Grotesk equivalent)

| Attribute     | Value                                   |
|---------------|-----------------------------------------|
| Family        | DM Sans                                 |
| Web fallback  | Inter, ui-sans-serif, system-ui, -apple-system, 'Helvetica Neue', Arial, sans-serif |
| Weight        | Bold (700) for all display, Medium (500) for body, SemiBold (600) for CTAs |
| Tracking      | Tight (−0.02em) for display, Normal (0em) for body, Wide (+0.10em) for label caps |
| Case          | ALL CAPS for brand marks and CTAs; Title/sentence case for body |
| Line-height   | 1.0–1.05 for display, 1.55 for body |
| Use           | Everything. Display, body, labels, CTAs. |

**Sample settings:**
```
YOUR BODY. YOUR FIRE.
DM Sans Bold, 80px, tracking −0.02em, line-height 1.0

You keep it lit.
DM Sans Medium, 20px, tracking 0em, line-height 1.55
```

---

## Editorial Accent Only: Cormorant Garamond Italic

| Attribute     | Value                                   |
|---------------|-----------------------------------------|
| Family        | Cormorant Garamond                      |
| Web fallback  | Book Antiqua, Palatino, Georgia, serif  |
| Weight        | SemiBold Italic (600i) exclusively      |
| Use           | Single-line pull quotes, hero sub-statements ONLY |
| Never use     | For headings, body, navigation, any UI context |

**Sample setting:**
```
"kept"  or  "the flame is hers."
Cormorant Garamond SemiBold Italic, 28–36px — one phrase, never a paragraph
```

---

## Pairing Principle
The grotesque IS the territory. The serif is a guest. Max one serif moment per page/screen.

---

## Scale (this territory)
| Token   | Size    | Weight | Use                      |
|---------|---------|--------|--------------------------|
| Display | 80–120px | 700   | Hero — command statements |
| H1      | 56px    | 700    | ALL CAPS page titles      |
| H2      | 32px    | 700    | Section markers (caps)    |
| Pull    | 28–36px | 600i serif | Editorial pull quote  |
| Body    | 16px    | 500    | Prose                     |
| Label   | 11px    | 700    | ALL CAPS nav, labels, CTAs |
| Micro   | 10px    | 400    | Legal                     |

---

## What to Avoid
- Serif for functional text of any kind
- Light or thin font weights — this brand does not whisper
- Mixing sentence-case headlines with all-caps in the same section
