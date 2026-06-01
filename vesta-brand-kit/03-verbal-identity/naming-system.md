# Vesta Naming System — Celebrity Sub-Brand Rules

## The Hierarchy

```
[ARTIST NAME]          ← leads always, in all contexts
A Vesta House Brand    ← endorsement line, secondary
[FLAME SEAL]           ← the certification mark, always present
```

This is the SYSTEM. The artist's name and persona lead. Vesta endorses and confers legitimacy. The flame seal vouches for both.

---

## Rule 1: Artist Name Always Leads

In all consumer-facing materials, the artist's name (or their chosen sub-brand name) appears at primary visual weight. Vesta's name never appears at equal or larger size than the artist's name in co-branded contexts.

**Format options:**

| Variant | Use case | Example structure |
|---------|----------|-------------------|
| Long form | Landing pages, formal materials | [ARTIST] / A Vesta House Brand |
| Short form | App UI, social, packaging | [ARTIST] · Kept by Vesta |
| Seal form | Trust mark on programs/products | [Flame seal] Kept by Vesta |
| Navigation | App headers, browser tabs | [ARTIST] — Vesta |

---

## Rule 2: The Endorsement Line Options

Choose one per application — never mix in the same lockup:

**Option A (institutional):**
`A Vesta House Brand`
- Used in: formal materials, landing pages, legal documentation
- Spacing: below the artist name, separated by a hairline rule
- Typeset: DM Sans Medium, ALL CAPS, letter-spacing +0.14em, size 10–12px

**Option B (direct):**
`Kept by Vesta`
- Used in: UI, social, packaging, inline references
- Can appear with or without the flame mark
- Typeset: DM Sans Medium, Title Case, size 11–13px

**Option C (social/compact):**
`· Kept by Vesta ▲` (where ▲ represents the inline flame mark)
- Used in: Instagram bios, social captions, short-form UI
- The flame mark renders as the SVG icon inline

---

## Rule 3: The Flame Seal Is Always Ember

The Vesta flame seal (`trust-seal.svg`) appears in:
- Every sub-brand lockup
- Every program card
- Every intake confirmation
- Every prescription/protocol document header

The seal is ALWAYS:
- Fill: `#B84A1C` (Vesta Ember — never altered)
- Never in the artist's accent color
- Never grayscale (except in monochrome/legal print contexts — see monochrome spec)
- Never stretched, cropped, or redrawn

---

## Rule 4: Artist Accent Color

Each celebrity sub-brand may define ONE accent color that is used:
- As an underline/decorative element in their materials
- For button fills on their sub-brand page
- As a background tint (at reduced opacity) for their hero

The artist accent color:
- Must pass WCAG AA with white text (≥4.5:1 contrast) for any CTA use
- Must NOT be the same as Vesta Ember (#B84A1C)
- Must NOT be used on the Vesta flame seal
- Is subordinate to the Vesta system: the overall typography, layout, and structural elements remain Vesta's

---

## Rule 5: Sub-Brand Program Naming

Sub-brand programs are named according to this template:

`[ARTIST] [Program Type]`

Examples (illustrative — [ARTIST] is a placeholder):
- `[ARTIST] Weight Care`
- `[ARTIST] Hormone Health`
- `[ARTIST] Sexual Wellness`
- `[ARTIST] Longevity`

What is never in the program name:
- Guarantee language ("Rapid," "Fast-Acting," "Proven")
- Medical claim language ("Hormone Cure," "Weight Loss Program")
- The word "miracle," "magic," "transformation"
- A number ("7-Day Detox," "30-Day Reset") — implies a beginning and end, contradicts continuity

---

## Rule 6: Endorsement vs. Co-Ownership Language

In press, media, and PR contexts, the correct language is:

**Correct:** "[ARTIST] is a co-owner of [ARTIST] × Vesta / [sub-brand name], a Vesta House Brand."

**Incorrect:** "[ARTIST] is the face of Vesta's new program."
**Incorrect:** "[ARTIST] has partnered with Vesta."
**Incorrect:** "Vesta, backed by [ARTIST]."

The artist is a co-owner with skin in the game. The framing must reflect ownership, not endorsement. This protects the brand from FTC influencer disclosure requirements in certain contexts and reflects the actual business relationship.

---

## Rule 7: What Happens When a Member Leaves the House

If an artist's co-ownership relationship ends:
- The sub-brand is formally retired (not re-skinned for a new artist)
- The Vesta flame seal is withdrawn from all materials within 30 days
- Existing patients are transitioned to Vesta's direct care (the flame continues for them; the sub-brand does not)
- No new sub-brand can reuse the retired artist's program name

This rule communicates: the flame is not for rent. It is granted based on active co-ownership and withdrawn completely when that relationship ends.

---

## Worked Example Lockup

```
┌──────────────────────────────────────────────────────┐
│                                                      │
│   [ARTIST]                                [● seal]   │
│   ────────────────────────────────────               │
│   A VESTA HOUSE BRAND                                │
│                                                      │
│   Health · Longevity · Wellness                      │
│                                                      │
└──────────────────────────────────────────────────────┘
```

- `[ARTIST]`: Cormorant Garamond SemiBold, 56px, letter-spacing +0.02em, in artist accent OR coal
- `────`: hairline rule, 1px, color #C8B8A6
- `A VESTA HOUSE BRAND`: DM Sans Medium, 10px, ALL CAPS, letter-spacing +0.14em, color #6B4A38 (ash)
- `Health · Longevity · Wellness`: DM Sans Regular, 11px, color #6B4A38, letter-spacing +0.06em
- `[● seal]`: trust-seal.svg, 60px tall, right-aligned, ember fill

See `cobrand-lockup.svg` for the production SVG template.
