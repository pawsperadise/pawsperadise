# Paws Peradise — Claude Working Guide

## Brand Identity

**Business**: Paws Peradise — Dog Walking & Care in the Algarve  
**Location**: Pêra, Algarve, Portugal  
**Website**: https://www.pawsperadise.com  
**Services**: Dog walking, day care, overnight stays  
**USPs**: GPS-tracked walks · Fully insured · Canine First Aid certified · Instant online booking

### Colours
| Token | Hex | Use |
|-------|-----|-----|
| Deep Teal | `#0B3A4D` | Primary / backgrounds / headlines |
| Burnt Orange | `#C4612A` | Accent / CTAs / highlights |
| Warm Cream | `#F5F0E8` | Light background |
| Off-White | `#FFFFFF` | Cards |
| Dark text | `#1C2630` | Body copy |
| Muted | `#6B7C8A` | Subtext / captions |

### Typography
- **Headlines**: Playfair Display — Bold 700, italic for warmth/emphasis
- **Body / UI**: Lato — Light 300 for sub-text, Regular 400, Bold 700

### Voice & Tone
Warm, trustworthy, slightly premium. Pet owners are our friends, not customers.  
Copy is concise, confident, never salesy. Bilingual market (EN + PT).

### Logo
Both logos are already uploaded to Canva — use these asset IDs directly, no
re-upload needed:

| Variant | Canva asset_id | Use when |
|---------|---------------|----------|
| Colour (teal + orange) | `MAHK5xzNXfI` | Light / cream backgrounds |
| White transparent | `MAHK546Rv8U` | Dark / teal backgrounds |

Source files: `assets/logo-colour.png` and `assets/logo-white.png`

Always insert the logo into every design via an `insert_fill` or `update_fill`
editing operation after generating the candidate.

---

## Advertising Flow — How to Run It

When the user shares ad copy (pasted text, a `.md` file in `ads/`, or typed
directly) and specifies a format, follow these steps:

### Step 1 — Parse the ad copy
Extract these fields (infer if not explicit):
- **headline** — punchy, max ~8 words
- **body** — supporting copy, 1-3 sentences
- **cta** — call to action phrase (e.g. "Book now at pawsperadise.com")
- **format** — the Canva design type (see mapping below)
- **language** — EN, PT, or both

### Step 2 — Map format to Canva design_type
| User says | Canva design_type |
|-----------|-------------------|
| instagram post / ig post | `instagram_post` |
| story / ig story / reel cover | `your_story` |
| facebook post / fb post | `facebook_post` |
| facebook cover | `facebook_cover` |
| flyer / a5 flyer / a4 flyer | `flyer` |
| poster / a3 | `poster` |
| email / newsletter | `email` |
| pinterest | `pinterest_pin` |

### Step 3 — Build a rich Canva query
Combine brand identity + parsed copy into a single `generate-design` query.
Always include: brand name, colours (#0B3A4D teal + #C4612A orange + #F5F0E8 cream),
Playfair Display headline font, professional pet care aesthetic, Algarve/Portugal
warmth, and the actual ad headline, body and CTA.

Example query skeleton:
> "Paws Peradise dog walking brand ad, deep teal #0B3A4D and burnt orange #C4612A
> on warm cream #F5F0E8 background, Playfair Display serif headline, clean Lato body
> text, professional warm pet-care aesthetic, Algarve Portugal. Headline: [X].
> Body: [Y]. CTA: [Z]."

### Step 4 — Generate & pick candidate
Call `generate-design` with the query and design_type.
Show the user the generated candidates and ask which they prefer.
Call `create-design-from-candidate` with the chosen candidate.

### Step 5 — Apply brand edits (if needed)
Start an editing transaction. Replace any placeholder text with the exact
headline / body / CTA copy. Apply brand colours to text elements.
Insert logo asset if one was uploaded this session.
Commit the transaction.

### Step 6 — Export (optional)
If the user wants a file, call `export-design` in their preferred format
(PNG for digital, PDF for print).

---

## Ad Copy Files

Ad copy lives in `ads/`. Each file follows the template in `ads/_template.md`.
Users can paste raw ChatGPT output — Claude will extract the relevant fields.

Files are named: `ads/YYYY-MM-DD-short-description.md`
