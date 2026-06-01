# Territory A — Type Specification: "The Tended Flame"

## Design Intent
Typography does the warmth. The mark is a whisper; the type is where sanctuary lives.
Serif display signals expertise and timelessness. Clean grotesque body is readable and grounded.

---

## Display / Heading: Cormorant Garamond

| Attribute     | Value                                   |
|---------------|-----------------------------------------|
| Family        | Cormorant Garamond                      |
| Web fallback  | Book Antiqua, Palatino, Times New Roman, Georgia, serif |
| Weight        | Light (300) for headlines, SemiBold (600) for wordmark  |
| Tracking      | Wide to extra-wide (0.06em – 0.14em for headlines)      |
| Case          | Title Case for headlines, ALL CAPS for brand marks       |
| Use           | Hero headlines, section titles, display pull quotes      |

**Sample setting:**
```
The care that tends your flame.
Cormorant Garamond Light, 72px, tracking 0.04em, line-height 1.1
```

---

## Body / UI: DM Sans

| Attribute     | Value                                   |
|---------------|-----------------------------------------|
| Family        | DM Sans                                 |
| Web fallback  | Inter, ui-sans-serif, system-ui, -apple-system, Helvetica, Arial, sans-serif |
| Weight        | Regular (400) for body, Medium (500) for UI labels, SemiBold (600) for buttons |
| Tracking      | Normal (0em) for body, +0.04em for labels, +0.10em for small caps |
| Line-height   | 1.6 for body prose, 1.3 for UI components |
| Use           | All body copy, navigation, labels, forms, disclaimers |

---

## Pairing Principle
The serif carries warmth and credibility. The grotesque carries clarity and approachability.
Never use two serifs together. Never use the grotesque for primary headlines.

---

## Scale (this territory)
| Token   | Size   | Weight | Use                     |
|---------|--------|--------|-------------------------|
| Display | 72–96px | 300 | Hero headline            |
| H1      | 48px   | 300    | Page titles              |
| H2      | 36px   | 400    | Section heads (serif)    |
| H3      | 22px   | 500    | Card heads (sans)        |
| Body    | 16px   | 400    | Prose                    |
| Label   | 12px   | 500    | UI / form labels         |
| Micro   | 10px   | 400    | Legal, footnotes         |

---

## What to Avoid
- Italic serif for body text — save italics for single-phrase emphasis only
- Condensed grotesque — it reads aggressive, not warm
- Mixing weight extremes in one line (ultra-light + ultra-bold)
