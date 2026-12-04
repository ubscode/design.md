---
version: "1.0.0"
name: "United Barcode Systems (UBS)"
description: "Corporate design system for United Barcode Systems (labeling, coding and marking). Use it for every web page, app, document, slide, email or graphic generated for UBS."
source: "Manual de Identidad Corporativa 2026 (UBS Marketing). Brand questions: marketing@ubscode.com"
updated: "2026-12-04"

colors:
  # Brand colours (from the brand book)
  primary: "#00205B"          # UBS Navy, Pantone 281 C. Main colour; needs the most presence.
  on-primary: "#FFFFFF"
  accent: "#FE6B00"           # UBS Orange, Pantone 1505 C. Secondary accent.
  on-accent: "#FFFFFF"        # Brand default (see Accessibility for the AA variant).
  silver: "#828789"           # Logo grey; on-screen stand-in for Pantone 877 C metallic silver.
  grey-50: "#9D9D9C"          # Black 50%
  grey-35: "#BDBCBD"          # Black 35%
  grey-20: "#DADADA"          # Black 20%
  grey-10: "#ECECEC"          # Black 10%
  white: "#FFFFFF"
  ink: "#231F20"              # Body text colour used across the brand materials.
  # UI roles (derived for digital products; not in the brand book)
  background: "#FFFFFF"
  surface: "#FFFFFF"
  surface-muted: "#ECECEC"
  border: "#DADADA"
  text: "#231F20"
  text-heading: "#00205B"
  text-muted: "#5F6466"       # Darker silver that passes WCAG AA on white
  link: "#00205B"
  focus-ring: "#FE6B00"
  primary-hover: "#001640"
  accent-hover: "#E05E00"
  success: "#3BB54B"          # Used for graphic elements only, not small text on white
  error: "#CD171A"
  info: "#00205B"
  gradient-primary: "linear-gradient(135deg, #00205B 0%, #073275 100%)"

typography:
  fonts:
    sans: '"Univers Pro", "Univers LT Pro", Univers, Arial, Helvetica, sans-serif'
    condensed: '"Univers Pro Condensed", "Univers LT Pro Condensed", "Univers Condensed", Arial, Helvetica, sans-serif'
    email: "Arial, Helvetica, sans-serif"
    turkish: "Arial, Helvetica, sans-serif"
  weights:
    light: 300                # Univers Pro 45 Light
    roman: 400                # Univers Pro 55 Roman
    condensed: 400            # Univers Pro 57 Condensed (use with the condensed family)
    condensed-bold: 700       # Univers Pro 67 Condensed Bold (use with the condensed family)
  scale:
    display:  { family: condensed, weight: 700, size: "64px", line-height: 1.0,  transform: uppercase }
    h1:       { family: condensed, weight: 700, size: "44px", line-height: 1.05, transform: uppercase }
    h2:       { family: condensed, weight: 700, size: "32px", line-height: 1.1 }
    h3:       { family: condensed, weight: 400, size: "24px", line-height: 1.2 }
    section-title: { family: sans, weight: 300, size: "28px", line-height: 1.2 }
    lead:     { family: sans, weight: 300, size: "20px", line-height: 1.5 }
    body:     { family: sans, weight: 300, size: "16px", line-height: 1.6 }
    body-strong: { family: sans, weight: 400, size: "16px", line-height: 1.6 }
    small:    { family: sans, weight: 300, size: "14px", line-height: 1.5 }
    label:    { family: condensed, weight: 700, size: "13px", line-height: 1.3, transform: uppercase, letter-spacing: "0.04em" }

rounded:
  none: "0px"
  sm: "4px"
  md: "6px"
  lg: "8px"
  full: "9999px"

spacing:
  base: "4px"
  scale: ["4px", "8px", "12px", "16px", "24px", "32px", "48px", "64px", "96px"]
  container-max: "1200px"
  gutter: "24px"

components:
  button-primary:   { background: accent,  color: on-accent, radius: md, font: label, padding: "12px 24px" }
  button-secondary: { background: primary, color: on-primary, radius: md, font: label, padding: "12px 24px" }
  button-outline:   { background: transparent, color: primary, border: "2px solid primary", radius: md, font: label }
  title-band:       { background: primary, color: white, radius: none, width: "100%" }
  card:             { background: surface, border: "1px solid border", radius: lg }
  input:            { background: white, border: "1px solid grey-35", radius: sm, focus: "2px focus-ring" }
---

# United Barcode Systems: Design System

> **Read this first if you are an AI agent.** This file defines how anything made for
> **United Barcode Systems (UBS)** must look: web pages, apps, dashboards, documents, slides,
> emails, social posts and print pieces. Follow the tokens in the front matter exactly, and follow the
> rules below. If something is not covered here, choose the most sober option consistent with the
> brand (navy first, orange as accent, lots of white, 45° geometry) and do not invent new brand colours
> or typefaces.

## 0. Quick rules (TL;DR)

1. **UBS = United Barcode Systems**, an industrial company that makes labeling, coding and marking equipment (inkjet printers, print & apply, UV‑LED curing, software). It is **not** the Swiss bank UBS. Never use the bank's red/black palette, its keys logo or its tone.
2. **Navy `#00205B` is the main colour** and must dominate. **Orange `#FE6B00`** and the **greys** support it. Use orange for accents and calls to action, never as the main background of a whole page.
3. **Typeface: Univers Pro** (45 Light, 55 Roman, 57 Condensed, 67 Condensed Bold). Where Univers is not available (digital only), use **Arial**. Do not use any other font: no Inter, Roboto, Helvetica Neue, Montserrat, etc.
4. **Never redraw or retype the logo.** Use the files in [`assets/logos/`](assets/logos/). On white, use the full logo. On navy or dark backgrounds, use only the **wordmark** (no "UBS" badge).
5. The claim is **"The right choice"**. It is always the handwritten lettering asset, never set in a font.
6. **Signature graphic: 45° diagonals and triangles** that combine navy, orange, grey and white.
7. Titles sit on **full-width navy bands**. **CTA buttons are orange rounded rectangles.**
8. Emails and newsletters use **Arial only**. All Turkish-language branding uses **Arial** (Univers lacks some Turkish characters).

---

## 1. Brand overview

| | |
|---|---|
| **Company** | United Barcode Systems (UBS), *Labeling, Coding & Marking* |
| **Claim** | *The right choice* (three words that express the company's essence and value) |
| **Sector** | Industrial B2B: coding and marking printers (APLINK, HRX, MRX, LRX, LCX, RCX, TJX series), UV‑LED curing, print & apply (APL), labeling software (UBS Designer, Label Library, LabMan) |
| **HQ** | Vilassar de Mar (Barcelona), Spain |
| **Subsidiaries** | Spain, Mexico, USA, Brazil, Italy, Turkey |
| **Web** | www.ubscode.com |

**Personality:** reliable, precise, technical and approachable. The visual language is **clean, structured and industrial**, with confident navy blocks, sharp 45° geometry, white space and real photographs of equipment and applications. Never playful, pastel or "startup-trendy".

**Voice (derived from existing materials):** direct and benefit-led, with concrete technical data (resolution in dpi, speed in m/min, print height in mm). Short headlines that sometimes end with an exclamation (*"¡Márcalo todo!"*, *"Take coding to the next level"*). Use uppercase condensed labels for feature names (*ALTA RESOLUCIÓN*, *PLUG AND PRINT*). Address the customer directly (*"Conecte…", "Obtenga…"*).

---

## 2. Colour

### 2.1 Corporate palette

| Token | Name | HEX | RGB | CMYK | Pantone | Role |
|---|---|---|---|---|---|---|
| `primary` | **UBS Navy** | `#00205B` | 0 32 91 | 100 85 5 36 | 281 C | Main brand colour. Headers, bands, headings, large surfaces. |
| `accent` | **UBS Orange** | `#FE6B00` | 254 107 0 | 0 68 94 0 | 1505 C | Accents, CTAs, highlights, rules, diagonal shapes. |
| `silver` | **Silver / logo grey** | `#828789` | 130 135 137 | n/a | 877 C (metallic) | The "United" and "UBS" letters of the logo, grey shapes. *The metallic silver is for print production only. On screen use this flat grey.* |
| `grey-50` | Grey 50% | `#9D9D9C` | 157 157 157 | 0 0 0 50 | n/a | Graphic shapes, secondary labels (large sizes) |
| `grey-35` | Grey 35% | `#BDBCBD` | 189 189 189 | 0 0 0 35 | n/a | Borders, dividers, shapes |
| `grey-20` | Grey 20% | `#DADADA` | 218 218 218 | 0 0 0 20 | n/a | Borders, subtle backgrounds |
| `grey-10` | Grey 10% | `#ECECEC` | 236 236 236 | 0 0 0 10 | n/a | Section backgrounds, footers, image placeholders |
| `white` | White | `#FFFFFF` | 255 255 255 | n/a | n/a | Main background, breathing space |
| `ink` | Ink | `#231F20` | 35 31 32 | n/a | n/a | Running text |

### 2.2 Proportions

- **Navy is always the protagonist**: it should carry the most visual weight.
- **Orange and grey are secondary.** Use them in graphic resources that complement the navy, and try to include both whenever possible.
- A good rule of thumb is **~60% white/light grey surfaces, ~30% navy, ~10% orange**. In covers and hero sections, navy can take over the whole surface.
- A **navy gradient** is allowed: `linear-gradient(135deg, #00205B 0%, #073275 100%)`. Use it for large backgrounds only. Do not use gradients with orange, and do not use multicolour gradients.

### 2.3 Accessibility (WCAG 2.2)

| Foreground on background | Ratio | Use |
|---|---|---|
| Navy `#00205B` on white | 15.5 : 1 | ✅ Any text |
| Ink `#231F20` on white | 16.3 : 1 | ✅ Any text |
| White on navy | 15.5 : 1 | ✅ Any text |
| Orange `#FE6B00` on navy | 5.4 : 1 | ✅ Any text. This is the brand's favourite highlight. |
| Navy on orange | 5.4 : 1 | ✅ Any text |
| Silver `#828789` on white | 3.6 : 1 | ⚠️ Large text (≥ 24px, or ≥ 19px bold) and the logo only |
| Text-muted `#5F6466` on white | 6.0 : 1 | ✅ Secondary text in UIs |
| **Orange on white** | 2.9 : 1 | ❌ Not for text. Use it only for shapes, rules, icons and decorative numerals. |
| **White on orange** | 2.9 : 1 | ⚠️ Brand CTA style. Keep it bold and ≥ 16px. In apps or forms that must meet WCAG AA, use **navy text on orange**. |

**Rule of thumb:** put orange text **on navy**, not on white. On white backgrounds, emphasise with **navy bold**.

---

## 3. Typography

### 3.1 Corporate typeface: Univers Pro

The Univers family is used in the logo, the tagline and all digital and printed communication. **Only these four styles are used:**

| Style | CSS | Use |
|---|---|---|
| **Univers Pro 45 Light** | `sans`, 300 | Copy, paragraphs, long text (the default body style) |
| **Univers Pro 55 Roman** | `sans`, 400 | Copy that needs more weight; highlights inside text |
| **Univers Pro 67 Condensed Bold** | `condensed`, 700 | **Titles** |
| **Univers Pro 57 Condensed** | `condensed`, 400 | **Subtitles** and short highlights |

### 3.2 Fallback: Arial

Univers is a licensed font. Where it cannot be used (**digital only**), use **Arial**, which is installed on every device:

- **Email signatures and newsletters:** always Arial.
- **Everything for Turkey:** always Arial, because Univers does not include some Turkish characters.
- **Web and apps:** load Univers Pro if the company licence covers web use (ask Marketing for the font files). Otherwise the CSS stack falls back to Arial.
- **Office documents (Word, PowerPoint) generated by AI:** use Univers if it is installed; otherwise use Arial.

Never use other typefaces, however similar they look.

### 3.3 Type patterns

- **Two-tone headlines.** This is the brand's signature, mirroring the logo (*United* light grey + **Barcode Systems** bold navy). Combine a light or regular part with a bold or coloured part:
  - On navy: white text with the **key word in orange bold**, e.g. *Título del* **Post**, *MANUAL DE IDENTIDAD* **2026**.
  - On white: navy text with the key word in navy bold, or the section number in orange (*A.3* Variaciones y usos).
- **Display, cover titles and labels** use Condensed Bold in **UPPERCASE**.
- **Section titles** use Light in sentence case, often white on a navy band.
- **Body text** uses Light, ink colour, left-aligned on screen (justified is acceptable in print), and line-height around 1.6.
- **Numbering:** section codes such as `A.1` or `B.3` put the letter and number in orange before the title.

---

## 4. Logo

### 4.1 Elements

The logo has three parts. Their relative position must **never** change:

1. **Imagotype**: the navy rounded "pastilla" (badge) with grey **UBS** letters and a vertical barcode.
2. **Logotype**: *United* (light, grey) **Barcode Systems** (bold, navy).
3. **Tagline**: *Etiquetado, Codificación y Marcaje* / *Labeling, Coding & Marking* (optional; it changes with the language).

### 4.2 Files (use these; never recreate the logo)

| File | When to use |
|---|---|
| [`ubs-logo-horizontal-en.svg`](assets/logos/ubs-logo-horizontal-en.svg) | **Default** on white backgrounds, international / English |
| [`ubs-logo-horizontal-es.svg`](assets/logos/ubs-logo-horizontal-es.svg) | On white backgrounds, Spanish-speaking markets |
| [`ubs-logo-vertical-es.svg`](assets/logos/ubs-logo-vertical-es.svg) | Square or vertical layouts where the horizontal logo does not fit |
| [`ubs-wordmark-es.svg`](assets/logos/ubs-wordmark-es.svg) | Wordmark without the badge on white or light backgrounds (social templates, colour backgrounds, cut vinyl) |
| [`ubs-wordmark-on-dark-two-tone.svg`](assets/logos/ubs-wordmark-on-dark-two-tone.svg) | On navy and dark backgrounds (*United* white + *Barcode Systems* grey) |
| [`ubs-wordmark-on-dark-white.svg`](assets/logos/ubs-wordmark-on-dark-white.svg) | On navy, dark or photographic backgrounds (all white) |
| [`ubs-claim-the-right-choice.svg`](assets/logos/ubs-claim-the-right-choice.svg) | The claim on light backgrounds (navy) |
| [`ubs-claim-the-right-choice-white.svg`](assets/logos/ubs-claim-the-right-choice-white.svg) | The claim on navy or grey backgrounds (white) |

Each file also has a transparent PNG next to it. These files were extracted from the 2026 brand-book PDF. For print production, ask Marketing for the master files.

### 4.3 Which version, where

| Context | Version |
|---|---|
| **White background**, landscape formats, large surfaces | Full logo (imagotype + logotype). This is the **only** version that can appear with or without the imagotype. |
| **Navy or dark background**, offset, vinyl | **Wordmark only, without the badge.** Two colour variants. |
| **Grey backgrounds** | Wordmark: white on mid grey, navy on light grey |
| **Social profiles, avatars, favicons, square or circular formats** | The **UBS badge (imagotype) alone** |
| **Aluminium machinery** | Wordmark in navy only |
| **Greyscale / one-colour printing**, fax, one-colour vinyl | Greyscale or black-and-white version (ask Marketing) |

### 4.4 Clear space and construction

- Keep a **clear space of X** on every side. X is the width from the left edge of the badge to the end of the letters "UBS". Nothing may enter this area.
- The barcode in the badge starts at the cap height of "United Barcode Systems" and ends at the baseline of the tagline.
- The gap between the imagotype and the logotype equals the width of the barcode.
- Recommended minimum size on screen *(derived)*: full logo ≥ 160px wide; wordmark ≥ 120px wide.

### 4.5 Tagline languages

The tagline follows the country where the piece is used. If the language is not available, use **English** or the logo **without the tagline**.

| Language | Tagline |
|---|---|
| English (default) | Labeling, Coding & Marking |
| Spanish | Etiquetado, Codificación y Marcaje |
| Portuguese | Etiquetagem, Codificação e Marcação |
| Italian | Etichettatura, Codifica e Marcatura |
| French | Étiquetage, Codage et Marquage |
| German | Etikettierung, Codierung und Kennzeichnung |
| Russian | Маркировка, Кодировка и Этикетирование |
| Turkish | Etiketleme, Kodlama & Markalama |
| Chinese | 標籤,編碼,記號 |

### 4.6 Incorrect use (never)

- ❌ **Position:** do not swap or rearrange the elements, for example putting the badge on the right.
- ❌ **Font:** do not retype the logo in any font, however similar.
- ❌ **Distortion:** do not stretch, squash or rotate it.
- ❌ **Colour:** do not use any colours other than the corporate ones, for example a light-blue badge.
- ❌ Do not add shadows, outlines, glows or effects, and do not put it on busy backgrounds without a solid area.
- ❌ Do not put the **badge** on navy backgrounds. Use the wordmark instead.

---

## 5. Graphic elements

### 5.1 45° geometry (backgrounds and covers)

The defining graphic resource: **combine navy, orange, grey and white in shapes cut at 45°**. These are diagonal bands, right-angled triangles and corner wedges.

- Typical cover: a navy field, with a large **grey triangle** and a smaller **orange triangle** stacked along a 45° diagonal in one corner, and white space around them.
- Business cards and folders: the white area holds the logo and text, and a **navy 45° wedge** with an orange and a grey triangle fills one corner.
- Photographs can be placed **inside** the geometric shapes.
- Use flat colours only. Avoid curves, blobs, organic shapes, glassmorphism and heavy shadows.

CSS hint: `clip-path: polygon(...)` with 45° angles, or `linear-gradient(135deg, …)` hard stops, for example `linear-gradient(135deg, #00205B 50%, transparent 50%)`.

### 5.2 Combined images

Combine several images in **squares rotated 45°** (a diamond mosaic). Solid colour **pills or triangles** in navy, orange or grey can fill gaps and corners.

### 5.3 Cloudtag

A typographic collage of brand and sector keywords (*MARKING, CODIFICACIÓN, INKJET, LABELING, PRINT & APPLY, UVLED CURING, THERMAL, ETIQUETADO, TAKE CODING TO THE NEXT LEVEL…*) set in Univers Condensed / Condensed Bold at mixed sizes in navy, with the claim and the UBS badge on top. Use it for roll-ups, posters and backgrounds.

### 5.4 Subsidiary map

A dotted world map in navy tones on a navy background, with **orange location pins** for HQ and subsidiaries (Spain, Mexico, USA, Brazil, Italy, Turkey). It appears on back covers, folders and notebooks.

### 5.5 Imagery

- Use **real equipment and real applications**: printers on production lines, coded boxes, labels, pallets, bottles, close-ups of print quality.
- Prefer clean, well-lit, industrial settings. Product shots should be on white or light-grey backgrounds, or as isometric renders (manual covers).
- Avoid generic stock clichés (handshakes, people pointing at screens) and illustrations that do not show the product world.

### 5.6 Product logos

Each product line has its own logo (TJX, APLINK, LCX, LRX, MRX, HRX, RCX, UVLED, APL, UBS LabMan, UBS Designer, UBS Label Library). They are drawn in a geometric, wide, thin-stroke style in navy with an **orange model suffix** (e.g. *HRX* **BICOLOR**, *LRX* **72e**). The APL family uses orange as its main colour and carries "By United Barcode Systems". There are positive (white background) and negative (navy background) versions. **Always use the official files; never recreate them with a font.** Ask Marketing for them.

---

## 6. Layout

- **Structure:** clear blocks, generous white space, strong left alignment, and a grid of 12 columns (web) with `24px` gutters and a maximum content width of `1200px`.
- **Header pattern:** a full-width navy band holds the section title in white (Light) with an orange number or code. In apps, the top bar is navy with the white wordmark.
- **Footer pattern:** a light-grey band (`grey-10`) with small text *"United Barcode Systems | …"* in navy and a thin **orange horizontal rule**. On websites, a navy footer with white text and orange links on hover is also correct.
- **Rules and separators:** thin orange or light-grey lines (1–2px). An orange rule is a typical divider between an image and a navy band.
- **Spacing:** 4px base scale (4, 8, 12, 16, 24, 32, 48, 64, 96). Sections breathe, with 64–96px vertical padding on web.
- **Corners:** the brand is mostly **square-cut**. Rounded corners are limited to buttons (`6px`), cards (`8px`), inputs (`4px`), the logo badge and business cards. Do not round the bands or geometric shapes.
- **Elevation:** flat. If needed, use one subtle shadow for floating elements (`0 2px 8px rgba(0,32,91,0.12)`). Separate surfaces with colour and borders, not with shadows.

---

## 7. Components

### 7.1 Buttons

| Variant | Style |
|---|---|
| **Primary / CTA** | Orange `#FE6B00` background, white text, **rounded rectangle (6px)**, Condensed Bold UPPERCASE ~15–16px, padding 12×24px. Hover: `#E05E00`. *(Brand rule for mailings, also applied to web.)* |
| **Secondary** | Navy background, white text, same shape. Hover: `#001640`. |
| **Outline** | Transparent background, 2px navy border, navy text. Use white on navy backgrounds. |
| **Accessible CTA (apps/forms)** | Orange background with **navy** text when WCAG AA is mandatory. |

Use one primary CTA per view. Focus state: 2px orange outline with a 2px offset.

### 7.2 Title band

A full-width horizontal "pastilla" in navy `#00205B` with the title in white (Condensed Bold or Light), optionally with the key word in orange. It is **mandatory for titles in newsletters** and recommended for section titles in documents and slides.

### 7.3 Cards

White surface, 1px `grey-20` border, 8px radius, 24px padding. The title is navy Condensed Bold. An optional orange 3–4px top border or a small 45° orange corner triangle highlights a card. For product cards, an image goes on top on a white or light-grey background.

### 7.4 Forms

Inputs have a white background, a 1px `grey-35` border and a 4px radius; labels use the `label` style in navy. The focus border is orange. Error messages use `#CD171A` with an icon.

### 7.5 Tables and spec sheets

Spec tables, as in the brochures, have a navy header row with white uppercase condensed labels, and rows alternating white and `grey-10`. Values use Light ink and labels use Roman. Units always come after the number (*Hasta 72 mm (2,83")*, *220 m/min*).

### 7.6 Data visualisation

Series order: navy `#00205B`, orange `#FE6B00`, silver `#828789`, grey-35 `#BDBCBD`, `#073275`. Use flat fills, no 3D, and light-grey gridlines.

---

## 8. Channel specifications

### 8.1 Newsletter / mailing (D.1)

- Keep the same structure, composition and style across newsletters (Mailchimp or similar).
- **Header:**
  - *Standard*: logo, claim and corporate background.
  - *Custom*: built for the content of a specific issue, and must **always** include the UBS logo.
- **Font: Arial.**
- **Titles** go on a horizontal **navy `#00205B` band across the full width**.
- **CTA buttons** are **rounded rectangles in orange `#FE6B00`** with white uppercase text, e.g. *CONTACTAR AHORA*.
- Footer: navy band with the company name and address in white, and social icons.

### 8.2 Email signature (D.2)

All text is **Arial 10pt**. Signatures can be personal or departmental. Example (personal):

```
Name Surname | Job Title | United Barcode Systems
Pol. Industrial Els Garrofers, Avda Progrés 56 | 08340 Vilassar de Mar - Barcelona - Spain
phone: +34 937 540 410 | mobile: +34 … | email: name.surname@ubscode.com | website: www.ubscode.com
```

| Element | Style |
|---|---|
| Name or department | Arial **Bold**, `#00205B` |
| Job title | Arial Regular, `#9D9D9C` |
| "United" | Arial **Bold**, `#9D9D9C` |
| "Barcode Systems" | Arial **Bold**, `#00205B` |
| Address | Arial Regular, `#9D9D9C` |
| Labels (phone:, mobile:, email:, website:) | Arial Regular, `#9D9D9C` |
| Values (numbers, email, web) | Arial Regular, `#00205B` |
| Separator ` \| ` | Arial Regular, `#FE6B00` |

### 8.3 Social media (D.3)

- Template size: **2362 × 1265 px**. The format can change if the post requires it.
- Layout: the image fills the top area. A **thin orange rule** separates it from the bottom band, where a white area on the left holds the wordmark (no badge) and is cut at **45°** into a **navy band** on the right with the post title in white, its last word in **orange bold** (*Título del* **Post**).
- Posts about a specific product or range carry a small **identifying colour triangle in the top-right corner**.
- Profile pictures use the UBS badge (imagotype) alone, in a circle or square.

### 8.4 Teams background (D.4)

Use the official meeting background; ask Marketing for the file. It shows the wordmark on a wall in an office setting.

### 8.5 Print formats (reference)

| Piece | Size | Notes |
|---|---|---|
| Business card | 80 × 50 mm (+3 mm bleed); USA 89 × 50.9 mm | Front: imagotype on navy. Back: contact details. 350 g, front lamination, rounded corners, offset printing (metallic silver Pantone). |
| Notebook | A5, 148 × 210 mm | Front: logo + claim. Back: HQ and subsidiary map, social media, QR code, web. |
| Folder | 455 × 320 mm, inner rounded flap 225 × 130 mm | Offset, matt lamination |
| Envelopes | DL 220 × 110 mm (right window), C5 229 × 162 mm, C4 360 × 270 mm | Each subsidiary uses its own address |
| Sample board | A4 | Subsidiaries may adapt it and use their language's logo |
| Brochure / diptych | A4 (Letter 216 × 279 mm for the USA) | Front: equipment or application image + logo + claim. Inside: features with uppercase labels. Back: spec table + certificates. |
| Manuals | A4 | Cover: isometric product image. Back cover: navy with subsidiary contacts. |
| Roll-up | n/a | Product image with feature list, or cloudtag |

---

## 9. Implementation snippets

### 9.1 CSS custom properties

```css
:root {
  /* Brand */
  --ubs-navy: #00205B;
  --ubs-orange: #FE6B00;
  --ubs-silver: #828789;
  --ubs-grey-50: #9D9D9C;
  --ubs-grey-35: #BDBCBD;
  --ubs-grey-20: #DADADA;
  --ubs-grey-10: #ECECEC;
  --ubs-ink: #231F20;
  --ubs-white: #FFFFFF;

  /* Roles */
  --color-bg: var(--ubs-white);
  --color-surface-muted: var(--ubs-grey-10);
  --color-border: var(--ubs-grey-20);
  --color-text: var(--ubs-ink);
  --color-text-muted: #5F6466;
  --color-heading: var(--ubs-navy);
  --color-primary: var(--ubs-navy);
  --color-primary-hover: #001640;
  --color-accent: var(--ubs-orange);
  --color-accent-hover: #E05E00;
  --color-error: #CD171A;
  --color-success: #3BB54B;
  --gradient-navy: linear-gradient(135deg, #00205B 0%, #073275 100%);

  /* Type */
  --font-sans: "Univers Pro", "Univers LT Pro", Univers, Arial, Helvetica, sans-serif;
  --font-condensed: "Univers Pro Condensed", "Univers LT Pro Condensed", "Univers Condensed", Arial, Helvetica, sans-serif;

  /* Shape & space */
  --radius-sm: 4px;
  --radius-md: 6px;
  --radius-lg: 8px;
  --container: 1200px;
}

body { font-family: var(--font-sans); font-weight: 300; color: var(--color-text); line-height: 1.6; }
h1, h2 { font-family: var(--font-condensed); font-weight: 700; color: var(--color-heading); }
h3 { font-family: var(--font-condensed); font-weight: 400; color: var(--color-heading); }
.btn-primary {
  background: var(--ubs-orange); color: #fff; border-radius: var(--radius-md);
  font: 700 15px/1 var(--font-condensed); text-transform: uppercase; letter-spacing: .04em;
  padding: 12px 24px; border: 0;
}
.title-band { background: var(--ubs-navy); color: #fff; padding: 16px 24px; }
.title-band em { color: var(--ubs-orange); font-style: normal; font-weight: 700; }
```

### 9.2 Tailwind (theme extension)

```js
// tailwind.config.js → theme.extend
colors: {
  ubs: {
    navy: '#00205B', orange: '#FE6B00', silver: '#828789',
    'grey-50': '#9D9D9C', 'grey-35': '#BDBCBD', 'grey-20': '#DADADA', 'grey-10': '#ECECEC',
    ink: '#231F20',
  },
},
fontFamily: {
  sans: ['"Univers Pro"', '"Univers LT Pro"', 'Univers', 'Arial', 'Helvetica', 'sans-serif'],
  condensed: ['"Univers Pro Condensed"', '"Univers LT Pro Condensed"', '"Univers Condensed"', 'Arial', 'sans-serif'],
},
borderRadius: { sm: '4px', DEFAULT: '6px', lg: '8px' },
```

### 9.3 Office documents and slides

- **Slides (16:9):** for the cover, use the navy background with a 45° grey and orange triangle composition in one corner, the white wordmark top-left, the white claim, and the title in white Condensed Bold UPPERCASE with the key word or year in orange. For content slides, use a white background, a navy title band at the top with the section code in orange, and a footer rule in orange with *United Barcode Systems | <document title>* in small navy text.
- **Word/PDF:** use the Univers (or Arial) body at 10–11pt in ink colour, navy condensed headings, navy table headers, and the logo top-left on the first page.

---

## 10. Do's and don'ts

**Do**
- ✅ Let **navy dominate**, and add orange and grey as supporting accents.
- ✅ Use the **official logo files** and pick the right version for the background.
- ✅ Use **45° geometry** (triangles and diagonal bands) for visual interest.
- ✅ Use two-tone headlines with the key word in orange on navy.
- ✅ Show real equipment and real applications.
- ✅ Keep layouts clean, aligned and spacious.
- ✅ Use Arial for email and newsletters, and for everything in Turkish.

**Don't**
- ❌ Don't confuse UBS with the bank UBS: no red, no keys, no financial look.
- ❌ Don't invent new brand colours, tints of orange, or gradients other than the navy one.
- ❌ Don't use orange as the main background of whole pages or put orange text on white.
- ❌ Don't use fonts other than Univers or Arial.
- ❌ Don't retype, recolour, distort or rearrange the logo, and don't place the badge on navy.
- ❌ Don't set the claim "The right choice" in a font. Use the lettering asset.
- ❌ Don't use rounded, bubbly or playful styles, heavy shadows, glassmorphism, neon or emoji-heavy designs.

---

## 11. Notes on the source

This file is v1, built from the *Manual de Identidad Corporativa 2026*. Values marked *derived* (UI roles, hover states, muted text, error and success colours, the type scale in px, minimum logo sizes) are proposals for digital products and are not part of the brand book. Discrepancies found in the source PDF:

- The brand book prints the 20% grey's hex as `#FE6B00` (a typo; it is the orange). Its RGB 218/218/218 corresponds to **`#DADADA`**, which is used here.
- The PDF renders the orange as `#FF6C00` on screen. The official specification is **`#FE6B00`**, which is used here.
- The metallic silver (Pantone 877 C) has no CMYK or RGB equivalent. On screen, the logo uses `#828789`.

Brand questions and official files: **marketing@ubscode.com**.
