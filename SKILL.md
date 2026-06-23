---
name: nous-style-guide
description: "Use when designing anything for Nous Research — infographics, diagrams, blog art, character cards, or any visual output. Enforces strict monochrome palette (#000000/#FFFFFF), Swiss grid layout, Courier Pro typography, halftone grain texture, and industrial typewriter aesthetic from the official Nous Brand Booklet."
version: 1.0.0
author: SouthpawIN
license: MIT
metadata:
  hermes:
    tags: [brand, design, nous-research, style-guide, monochrome, infographic]
---

# Nous Research Style Guide

Official brand identity for Nous Research — colors, fonts, layout rules, and design principles from the Brand Booklet (First Edition, Feb 5, 2024). Use this for all visual output: infographics, diagrams, blog art, character cards, and social media graphics.

> **Reference PDF:** The full Brand Booklet is available at [NOUS-BRAND-BOOKLET-firstedition_1.pdf](https://github.com/SouthpawIN/nous-style-guide/releases/latest/download/NOUS-BRAND-BOOKLET-firstedition_1.pdf). Download it for detailed page-by-page reference and visual examples.

## When to Use

- Creating infographics or data visualizations for Nous Research
- Generating blog cover art, architecture diagrams, or concept illustrations
- Building character cards for Hermes Agent profiles
- Designing social media graphics or promotional materials
- Any visual output where the Nous identity must be maintained

## Color Palette (Strictly Monochrome)

| Name | Hex | Usage |
|------|-----|-------|
| **Primary Black** | `#000000` | All text, logos, graphics, backgrounds |
| **Primary White** | `#FFFFFF` | Backgrounds, negative space, highlights |

**Rule: No color.** No accent colors, no gradients, no cyan, no neon — pure black and white only.

**Exception:** The *cosmic variant* (deep teal + warm gold nebula background) is reserved for promotional hero art only. Never use it for diagrams, technical illustrations, or information displays.

## Typography

| Font | Weight | Usage |
|------|--------|-------|
| **Courier Pro** | Bold | Display headers, "NOUS RESEARCH" wordmark |
| **Courier Pro** | Regular | Body text, labels, metadata |
| **Helvetica** | Bold | Division names |
| **Mondwest** | Regular/Bold/Bold Italic | Serif accent font for special displays |

- **All labels/metadata**: Monospaced, ALL CAPS
- **Body text**: Justified alignment
- **Case**: Headers ALL CAPS, body mixed case

## Mascot: The Nous Girl

- Bob haircut with bangs
- Large over-ear headphones (mandatory)
- Collared top with serif "N" on collar
- Style: Retro manga (70s/80s shoujo), high-contrast line art
- Technique: Bold black shapes, white negative space, screentone/hatching for texture

## Design Principles

1. **High contrast**: Black on white or white on black. No middle grays.
2. **Grid-based layout**: Swiss/International Typographic Style
3. **Generous whitespace**: Let elements breathe
4. **Monospaced labels**: All metadata/tags/labels in Courier-style mono, ALL CAPS
5. **Halftone/grain texture**: Screentone patterns for shading and depth
6. **Industrial aesthetic**: Distressed, forged, eroded textures for emphasis
7. **Retro-futurist**: Blend analog/typewriter feel with modern tech context

## Tagline

"TOWARDS SELF-IMPROVEMENT" — use as footer on all official materials.

## Image Generation Prompt Templates

### Mode 1: Cosmic variant (hero/promotional art ONLY)

Use for: blog post heroes, model card covers, promotional tweets, README banners.

```
Cosmic nebula background in deep teal and warm gold with stars, [CENTRAL CONCEPT],
surrounded by orbital rings and small icons representing [ELEMENTS].
Labels in typewriter monospace font: "[TERM1]", "[TERM2]", "[TERM3]".
High contrast, retro futurist aesthetic, 70s sci-fi paperback cover style with
halftone grain texture, deep blacks. Cinematic widescreen.
```

### Mode 2: Monochrome manga (diagrams, infographics, illustrations)

Use for: architecture diagrams, concept illustrations, comparison matrices, infographics.

```
High contrast monochrome black and white illustration in retro manga 70s shoujo
style with bold line art, screentone halftone shading, and grain texture.
[CONCEPT WITH SPECIFIC VISUAL DETAILS]. Industrial typewriter aesthetic,
Swiss grid layout, generous whitespace. No color except pure black and white.
```

### Infographic Template (comparison matrix)

Use for: benchmark comparisons, model comparisons, data tables, feature matrices.

```
High contrast monochrome black and white infographic in Swiss/International Typographic
Style with industrial typewriter aesthetic. Grid-based layout with generous whitespace.
Halftone grain texture and screentone shading throughout.

NO COLOR except pure black (#000000) and pure white (#FFFFFF).

Title: large bold display font, ALL CAPS, heavy weight
Subtitle: monospaced, ALL CAPS, medium weight
Data cells: monospaced numerals
Best score cells: inverted (white on black) or bold weight
Footer: "TOWARDS SELF-IMPROVEMENT"
```

## Character Card Generator

For pixel-art profile portraits using the `character_card` and `pixel-art` tools:

- Square aspect ratio, head-and-shoulders only
- Strict B&W, monochrome manga style
- Brand mascot DNA: bob haircut + bangs, large headphones, collared top with "N"
- Single distinguishing prop per character
- Industrial typewriter / Swiss grid framing

## Common Pitfalls

1. **Adding color to monochrome prompts**: FAL will add colors that break brand. Always specify "No color except pure black and white."

2. **Using cosmic variant for diagrams**: Looks like promotional art, not technical docs. Save cosmic for hero/cover only.

3. **Requesting text in FAL prompts**: FAL is bad at rendering text. Focus prompts on visual elements; overlay text in post-processing.

4. **Forgetting the tagline**: "TOWARDS SELF-IMPROVEMENT" should appear as footer on all official materials.

5. **Mixing fonts**: Headers use Courier Pro Bold (ALL CAPS), body uses Courier Pro Regular, labels are monospaced ALL CAPS. Never mix in sans-serif for structural elements.

## Pre-Publish Scan

Before publishing any visual to GitHub, check:
- [ ] No color (or cosmic variant only for hero art)
- [ ] Swiss grid layout respected
- [ ] "TOWARDS SELF-IMPROVEMENT" footer present
- [ ] Monospaced ALL CAPS labels and metadata
- [ ] Halftone/grain texture visible
- [ ] High contrast — true black against true white

## Reference PDF

Download the full Brand Booklet:
```
https://github.com/SouthpawIN/nous-style-guide/releases/latest/download/NOUS-BRAND-BOOKLET-firstedition_1.pdf
```

This PDF contains detailed page-by-page visual references, font specimens, logo variants, and application examples.
