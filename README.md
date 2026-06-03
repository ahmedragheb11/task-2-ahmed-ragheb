# Task 2 — The Creative Visionary

> DecodeLabs Industrial Training | Batch 2026 | Generative AI Track

---

## Overview

This project demonstrates **Advanced Image Generation Prompting** for a real-world branding use case. A tech startup is rebranding and needs a consistent visual identity across their website and social media. The challenge: stock photos are too generic. The goal was to build a unique **"Cyberpunk-Corporate"** aesthetic using AI image generation tools, with consistency maintained across all five assets.

---

## The Brief

**Client:** A tech startup rebranding for 2026  
**Aesthetic:** Cyberpunk-Corporate — think dark environments, neon accents, sleek minimalism, and professional authority  
**Deliverables:** 5 brand-consistent visual assets

---

## Assets Generated

| # | Asset | Description |
|---|---|---|
| 1 | Logo concept | Abstract mark combining circuit patterns with a corporate shield motif |
| 2 | Hero image | Wide cinematic banner for the website homepage |
| 3 | Icon set — Security | Shield/lock icon in the brand style |
| 4 | Icon set — Speed | Lightning/arrow icon in the brand style |
| 5 | Icon set — Intelligence | Neural network / brain icon in the brand style |

---

## Prompting Strategy

### Base style prompt (reused across all assets for consistency)

```
cyberpunk corporate aesthetic, dark navy background (#0a0e1a), 
electric blue and violet neon accents, clean geometric shapes, 
cinematic lighting, ultra high detail, 8K, professional brand design, 
no text, no watermark
```

### Asset-specific prompts

**1. Logo concept**
```
minimalist abstract logo mark, circuit board pattern forming a shield shape, 
electric blue glow, dark background, vector style, brand identity design, 
cyberpunk corporate aesthetic, centered composition, isolated on black
--ar 1:1 --style raw --no text, no watermark, no gradients
```

**2. Hero image**
```
wide cinematic tech startup office, floor-to-ceiling windows overlooking 
a futuristic city at night, holographic displays floating in air, 
one professional figure silhouetted against neon city lights, 
cyberpunk corporate aesthetic, electric blue and violet tones, 
ultra photorealistic, dramatic volumetric lighting
--ar 16:9 --style raw
```

**3. Security icon**
```
single minimalist icon, shield with circuit line pattern inside, 
flat vector style, electric blue on dark navy, 
glow effect, cyberpunk corporate, isolated on black background
--ar 1:1 --style raw --no text
```

**4. Speed icon**
```
single minimalist icon, lightning bolt merged with forward arrow, 
flat vector style, violet neon on dark navy, 
subtle glow, cyberpunk corporate, isolated on black background
--ar 1:1 --style raw --no text
```

**5. Intelligence icon**
```
single minimalist icon, neural network nodes forming a brain shape, 
flat vector style, electric blue gradient on dark navy, 
cyberpunk corporate, isolated on black background
--ar 1:1 --style raw --no text
```

---

## Advanced Techniques Used

**Negative prompts** — used to exclude unwanted elements:
```
--no text, watermark, blurry, low quality, cartoonish, 
bright white background, stock photo style, generic
```

**Aspect ratios:**
- `--ar 1:1` for icons and logo (square, suitable for social media)
- `--ar 16:9` for hero image (widescreen, suitable for website banner)

**Lighting styles specified:**
- Volumetric neon lighting for hero image
- Flat glow for icons (to maintain icon readability at small sizes)

**Image-to-Image consistency:**
- After generating the logo, it was fed back as a reference image when generating icons to maintain the same visual language and color palette across the set

---

## Tools Used

- **Midjourney** — primary tool for hero image and logo concept
- **DALL-E 3** — icon generation and iteration
- **Stable Diffusion** — image-to-image translations for style consistency

---

## Generated Assets

> *(Add your generated images here as a grid — drag and drop into the GitHub repo)*

---

## Consistency Strategy

To keep all 5 assets feeling like one brand:
1. Used the same base style prompt as a prefix on every generation
2. Fixed the color palette: `#0a0e1a` background, `#00b4ff` blue, `#9b5de5` violet
3. Used image-to-image on the logo as a style reference when generating icons
4. Kept all icons at the same level of detail and glow intensity

---

## Key Learnings

- How negative prompts dramatically improve output quality
- Why aspect ratio matters for different use cases (web vs. social)
- How to maintain visual consistency across multiple AI-generated assets
- The difference between text-to-image and image-to-image workflows

---

*Built as part of the DecodeLabs Generative AI Internship — Batch 2026*
