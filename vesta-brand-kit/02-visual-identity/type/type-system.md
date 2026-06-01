# Vesta Type System — Production Specification

## Two-Family System

The institution speaks in Cormorant Garamond.
The care team speaks in DM Sans.
Neither dominates — they share the stage the way warmth and precision should.

---

## DISPLAY: Cormorant Garamond

**Source:** Google Fonts (cormorant-garamond). Free and open-source.
**Why this family:** Cormorant is a contemporary recutting of Garamond that retains all the warmth and classical weight of a centuries-old typeface while performing cleanly at large display sizes and in digital contexts. Its slight ink-trap forms (inherited from letterpress printing) give it warmth at both optical sizes. It is simultaneously premium and approachable — exactly the paradox Vesta must resolve.

### Weights Available
| Weight | Value | Vesta Use |
|--------|-------|-----------|
| Light  | 300   | Hero display headlines on light backgrounds |
| Regular| 400   | Body editorial, section headings |
| Medium | 500   | (avoid — narrow usage gap with SemiBold) |
| SemiBold| 600  | THE WORDMARK, card heads, pull-quote emphasis |
| Bold   | 700   | Use sparingly — display only, not body |

### Italic
Cormorant Regular Italic and SemiBold Italic are available.
- Italic use: single-phrase editorial emphasis only ("kept.", "hers.", "always.")
- Never use italic for body copy
- Never use italic for more than one phrase per screen/spread

### Size + Tracking Guidelines
| Context | Size | Weight | Tracking |
|---------|------|--------|----------|
| Hero display | 64–96px | 300–400 | +0.02em to +0.04em |
| Section head | 36–48px | 400 | +0.02em |
| Subhead | 24–32px | 400 | 0em |
| Body editorial | 18–20px | 400 | 0em |
| Wordmark | 44–52px | 600 | +0.12em to +0.18em |
| Pull quote | 22–28px | 600 italic | +0.01em |

### Line Heights
| Context | Line Height |
|---------|-------------|
| Display (>60px) | 1.0–1.05 |
| Heading (24–60px) | 1.1–1.2 |
| Body editorial | 1.5–1.65 |

---

## BODY + UI: DM Sans

**Source:** Google Fonts (dm-sans). Free and open-source.
**Why this family:** DM Sans was designed by Colophon Foundry for Google Fonts and is explicitly optimized for digital interfaces. Its geometry is clean without being cold; its proportions are humanist without being casual. At small sizes it maintains legibility with exceptional clarity. It pairs well with Cormorant because both share a warmth that their category peers (Helvetica, Inter) lack.

### Weights Available
| Weight | Value | Vesta Use |
|--------|-------|-----------|
| Regular | 400 | Body prose, intake copy |
| Medium | 500 | UI labels, card subtext, nav items |
| SemiBold | 600 | Button text, CTA labels |
| Bold | 700 | Alert states, error messages |

### Size + Tracking Guidelines
| Context | Size | Weight | Tracking |
|---------|------|--------|----------|
| Body | 16px | 400 | 0em |
| Body large | 18px | 400 | 0em |
| UI label (mixed case) | 13–14px | 500 | +0.01em |
| UI label (ALL CAPS) | 10–12px | 500 | +0.10em–+0.14em |
| Button | 13–14px | 600 | +0.08em |
| Caption | 11–12px | 400 | +0.01em |
| Legal / disclaimer | 10–11px | 400 | +0.01em |
| Navigation | 13px | 500 | +0.04em |

### Line Heights
| Context | Line Height |
|---------|-------------|
| Body | 1.6–1.7 |
| Card / compact | 1.35–1.45 |
| Button | 1.0 |
| Label / nav | 1.2 |

---

## Web Font Loading
```html
<!-- Recommended Google Fonts import (HTML <head>) -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,400;1,600&family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
```

**For self-hosted / self-contained contexts:** download font files via Google Fonts Helper and host alongside the CSS. Always include `font-display: swap` to prevent invisible text during load.

---

## System Font Fallback Stack
```css
/* Display / Serif */
font-family: 'Cormorant Garamond', 'Cormorant', 'Book Antiqua', Palatino,
             'Palatino Linotype', 'Times New Roman', Georgia, serif;

/* Body / Sans */
font-family: 'DM Sans', 'Inter', ui-sans-serif, system-ui, -apple-system,
             BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif;
```

---

## Institutional Labels (ALL CAPS small text)
Used for: structural wayfinding ("A VESTA HOUSE BRAND", "KEPT BY VESTA", "PROGRAMS", "HOW IT WORKS")
- Family: DM Sans
- Weight: 500 (Medium)
- Size: 10–12px
- Tracking: +0.12em–+0.18em
- Color: Ash (#6B4A38) on light backgrounds; Stone (#E8DFD3) on coal backgrounds
- Never bold — these are quiet structural labels, not headlines

---

## What Is Never Done

- No condensed variants (type is never squeezed)
- No expanded variants
- No fake bold or fake italic (synthetic font styles from CSS when font variant not loaded)
- Cormorant never at body sizes (below 16px) — use DM Sans for all sub-heading content
- DM Sans at display sizes only for Territory B; for Territory C, the display role belongs to Cormorant
- Mixing more than two typefaces in a single view (no DM Mono for decorative use)
- Ultra-light (100–200) weights — too fragile for a brand with clinical credibility
