# AI Asset Guide: making new art that matches the current set

The current images look the way they do because of six things. Every new image has to match all six, or it will stand out on the page.

## 1. The style recipe

| Trait | What it looks like in the current set |
|---|---|
| **Medium** | Raised 3D hand embroidery, photographed close up. Not flat illustration, not watercolour. |
| **Stitches** | Satin-stitch leaves with visible diagonal thread direction · French-knot clusters (wisteria) · rolled/bullion-stitch rosebuds · couched **twisted gold cord** for stems and outlines |
| **Embellishment** | Small round **ivory pearls** and tiny duck-egg glass seed beads. Matte gold, never shiny metal. |
| **Light** | Soft, diffused studio light from the **upper left**, with a gentle soft shadow under raised parts. No hard highlights. |
| **Colour** | Dusty and desaturated. No pure or bright colours anywhere (see palette). |
| **Background** | Objects are **isolated on plain white** and cut out to transparent. Only full panels (hero, story frame) have an ivory linen ground. |
| **People** | Faceless or nearly faceless figures, stitched like everything else |
| **Text** | **Never inside the image.** All words are added by the website. |

> Two images break this recipe: the painted garden and the urn are gouache paintings, not embroidery. Don't use them as style references.

## 2. Palette (keep exactly this)

| Role | Hex | Used for |
|---|---|---|
| Linen ivory (page) | `#F6F1E8` | page background, panel grounds |
| Cream silk | `#EFE6D6` | envelopes, silk fills, building walls |
| Pearl | `#F4EFE6` with shadow `#E2D6C4` | pearls, seed details |
| Sage leaf (light) | `#A9B79C` | most leaves |
| Sage (mid) | `#8A9B80` | leaf shading, door colour |
| Forest green | `#3E4A3C` | shutters, suits, deep accents (sparingly) |
| Dusty rose | `#C4848F` | roses, buds |
| Deep rose | `#9C5C6A` | rose shading, wax seal |
| Wisteria lilac | `#A68BC0` | wisteria, French knots |
| Antique gold thread | `#B8955A` | cord, outlines, stems, rings |
| Duck-egg bead | `#8FAEA8` | seed-bead bands |

**For Indian motifs, translate them into this palette instead of using their usual bright colours:**
- **Marigolds:** muted apricot gold (`#D9A86B`) and dusty rose, not orange
- **Red lehengas:** deep rose `#9C5C6A`, not bright red
- **Haldi yellow:** soft butter `#E8D29A`
- **Zari, gota and kundan:** the same antique-gold cord, plus pearls

## 3. Master prompt (paste this, then add the subject)

```
Hand-embroidered 3D textile art of [SUBJECT], raised satin-stitch with visible thread
direction, French knots, bullion-stitch rosettes, couched twisted gold cord outlines,
tiny ivory pearls and duck-egg glass seed beads, muted dusty palette of sage green,
dusty rose, wisteria lilac, cream and antique gold, soft diffused studio light from the
upper left, subtle soft shadow, macro photograph, centered, isolated on a pure white
background, no text, no letters, elegant, heirloom couture embroidery
```

**Negative prompt / "avoid":** `text, letters, watermark, bright saturated colors, neon, orange, shiny metal, chrome, plastic, cartoon, flat vector, watercolor, painting, harsh shadow, dark background, photorealistic human faces`

## 4. Workflow that keeps the style consistent

1. **Use style references.** Upload 2–3 of the existing embroidered images (the rings, envelope and villa work best) as references:
   - **Midjourney:** `--sref <image urls> --sw 300 --style raw`, plus `--ar 1:1` for icons
   - **ChatGPT / GPT-image or Gemini:** attach the reference images and say *"match the exact embroidery style, lighting and palette of these references"*
   - **Ideogram / Krea / Flux:** use the "style reference" or "image prompt" slot at 60–80% strength
2. **Make one master image first** (for example the mandap icon). When you love it, add it as an extra reference for every image after it. Reuse the same seed where the tool allows.
3. **Generate on white.** Then remove the background with remove.bg, Photoroom, Adobe Express or `rembg`.
4. **Check for halos.** Place the cut-out on `#F6F1E8`. If you see a white fringe, shrink or feather the mask by 1–2 px.
5. **Upscale if needed** (Topaz, Magnific or Real-ESRGAN), then export as **WebP at quality 80–85** with transparency.

## 5. Sizes and framing (to match the existing files)

| Type | Canvas | Framing | Example |
|---|---|---|---|
| Timeline icon | 1920 × 1920, transparent | subject fills ~60–70%, centered | `icon-rings.webp` |
| Wide illustration | 1920 × 1072, transparent | subject ~85% wide | `villa.webp`, `dresscode-guests.webp` |
| Divider strip | 1920 × 270, transparent | edge to edge, horizontal | `rosebud-divider.webp` |
| Full panel / frame | 1080 × 1920 (9:16) | clear centre for text (middle ~40%) | `hero-swans.webp`, `floral-arch.webp` |
| WhatsApp preview | 1200 × 630 JPG | names can be in this one image only | `og-image.jpg` |

**Keep the zoom level consistent.** Leaves and pearls should be about the same size relative to the canvas as in `icon-rings.webp`. If new icons look chunkier or finer than the old ones, they won't sit together on the page.

## 6. Images to make for Rishika & Parth

| File name | Replaces | Subject to put in the prompt |
|---|---|---|
| `icon-mandap.webp` | rings on the Wedding row (optional) | *a small Indian wedding mandap with four slim pillars, draped canopy, marigold garlands and a tiny sacred fire* |
| `dresscode-cocktail.webp` | guests image (cocktail) | *a row of six faceless guests in sequinned sarees, shimmering gowns and velvet bandhgalas, toasting, sparkles and sequins catching light* |
| `dresscode-wedding.webp` | guests image (wedding) | *a row of six faceless guests in regal traditional Indian wear: lehengas with gota-patti, silk sarees, sherwanis with safas* |
| `toran-divider.webp` | rose-bud divider (optional) | *a horizontal toran garland of marigolds, mango leaves and pearl strands* |
| `venue-cocktail.webp` | villa (optional) | *an elegant lounge terrace with string lights and a bar* (or your venue's façade) |
| `venue-wedding.webp` | villa (optional) | *a grand Indian banquet palace façade with arches, chandeliers glowing inside, palms* |
| `og-image.jpg` | (new) | the swans panel cropped to 1200×630 with "Rishika & Parth · 26.01.2027" |

**To use them:** drop the files into `assets/`. Then change `icon:` in the `CONFIG` block at the bottom of `index.html` (e.g. `icon: "icon-mandap"`), or tell Claude which image goes where.

## 7. Final check before adding an image

- [ ] Background is transparent (or matches `#F6F1E8` exactly)
- [ ] There is no text, watermark or signature
- [ ] Light comes from the upper left, with a soft shadow
- [ ] Every colour is from the palette, and nothing is bright
- [ ] Gold looks like thread, not metal
- [ ] Next to `icon-rings.webp`, it looks like part of the same set
- [ ] WebP file is under about 400 KB

## 8. Optional upgrade: a real video for the opening

The live opening is built in code (card flaps → curtains part → names). To match the demo exactly, you can generate a **9:16 video, about 10 seconds long, at 1080×1920** and make it the opening instead:

1. **Start frame:** sage linen gatefold card, closed, with an ivory scalloped label pinned across the centre seam. Leave the label **blank**; the site adds "R&P" on top.
2. **Middle frame:** the same card opened, showing an embroidered stage. Pearl-trimmed ivory pleated curtains are drawn closed across the top 60%, with an Indian haveli or palace and a rose garden below.
3. **End frame:** the same stage with the curtains tied back to each side and an empty ivory space in the middle, where the site will place your names.
4. **Animate it.** Use a tool that animates between frames you give it (Kling, Veo, Runway or Luma), with start → middle, then middle → end. Prompt: *"gatefold card flaps slowly swing open revealing an embroidered stage; then the pearl-trimmed curtains gently part and tie back; locked-off camera, no zoom"*.
5. **Compress and mute it:**
   ```bash
   ffmpeg -i intro.mp4 -an -c:v libx264 -crf 24 -preset slow -movflags +faststart intro-web.mp4
   ```
6. Put it in `assets/` and ask Claude to switch the opening to the video. The end frame also becomes the hero background.
