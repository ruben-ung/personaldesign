---
name: Personal Design
description: A workshop's work, framed in ochre panels on a deep Voroneț blue wall painted in horizontal registers.
colors:
  voronet-blue: "#1d3f8f"
  night-blue: "#142d66"
  ink-blue: "#0e1f47"
  limewash: "#f3ead6"
  ochre: "#b8862f"
  ochre-shadow: "#8a6220"
  oxblood: "#8e2a1e"
  signal-red: "#c00000"
  signal-red-deep: "#9c0000"
  lamp-black: "#1a1714"
  umber-ink: "#4a4238"
  sky-wash: "#d9e2f5"
  candle-amber: "#ffd27a"
  field-paper: "#fffaf0"
  field-edge: "#a8977a"
typography:
  display:
    fontFamily: "Young Serif, Georgia, serif"
    fontSize: "clamp(44px, 5.4vw, 82px)"
    fontWeight: 400
    lineHeight: 1.02
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Young Serif, Georgia, serif"
    fontSize: "clamp(36px, 3.8vw, 56px)"
    fontWeight: 400
    lineHeight: 1.08
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Young Serif, Georgia, serif"
    fontSize: "26px"
    fontWeight: 400
    lineHeight: 1.3
    letterSpacing: "-0.01em"
  lead:
    fontFamily: "Atkinson Hyperlegible Next, Segoe UI, sans-serif"
    fontSize: "22px"
    fontWeight: 400
    lineHeight: 1.5
  body:
    fontFamily: "Atkinson Hyperlegible Next, Segoe UI, sans-serif"
    fontSize: "19px"
    fontWeight: 400
    lineHeight: 1.6
  body-small:
    fontFamily: "Atkinson Hyperlegible Next, Segoe UI, sans-serif"
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Atkinson Hyperlegible Next, Segoe UI, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.35
  button:
    fontFamily: "Atkinson Hyperlegible Next, Segoe UI, sans-serif"
    fontSize: "19px"
    fontWeight: 700
    lineHeight: 1
rounded:
  none: "0px"
  control: "3px"
spacing:
  frame: "7px"
  frame-mobile: "5px"
  gap-tight: "12px"
  gap-wall: "18px"
  gap-cards: "26px"
  block: "44px"
  head-gap: "48px"
  section: "88px"
  wrap: "1320px"
components:
  button-primary:
    backgroundColor: "{colors.signal-red}"
    textColor: "#ffffff"
    typography: "{typography.button}"
    rounded: "{rounded.control}"
    padding: "0 26px"
    height: "56px"
  button-primary-hover:
    backgroundColor: "#d10a0a"
    textColor: "#ffffff"
  button-line:
    backgroundColor: "transparent"
    textColor: "{colors.limewash}"
    typography: "{typography.button}"
    rounded: "{rounded.control}"
    padding: "0 26px"
    height: "56px"
  button-line-hover:
    backgroundColor: "{colors.limewash}"
    textColor: "{colors.ink-blue}"
  panel:
    backgroundColor: "{colors.ochre}"
    rounded: "{rounded.none}"
    padding: "{spacing.frame}"
  panel-label:
    backgroundColor: "{colors.limewash}"
    textColor: "{colors.lamp-black}"
    typography: "{typography.label}"
    padding: "9px 14px 10px"
  panel-label-hover:
    backgroundColor: "{colors.signal-red}"
    textColor: "#ffffff"
  input:
    backgroundColor: "{colors.field-paper}"
    textColor: "{colors.lamp-black}"
    typography: "{typography.body}"
    rounded: "{rounded.control}"
    padding: "13px 14px"
    height: "56px"
  header:
    backgroundColor: "{colors.night-blue}"
    textColor: "{colors.limewash}"
    height: "80px"
---

# Design System: Personal Design

## Overview

**Creative North Star: "The Painted Facade"**

The site is an exterior wall painted in horizontal registers, after the Bucovina monastery facades that told stories to passers-by. Deep Voroneț blue is the wall and owns at least a third of every screen. Every piece of proof sits in a framed panel: an ochre frame, a thin oxblood inner line, and a limewash label strip naming the client and the town. Registers are parted by ochre friezes, and each row of work is named on an inscription band lettered into the frieze.

The wall is dense, not airy. Real job photographs are the content and the ornament at once; there are no decorative illustrations, saints, crosses or invented motifs. The ground is flat blue by intent: the wall is not textured with a generated noise or limewash overlay. Depth comes only from the panels sitting slightly proud of the wall.

Legibility is a hard constraint, not a preference. The owner reads poorly below 16px, so every visible text is at least 16px, body is 19px, contrast is strong and tap targets are large (48px minimum, 56px for primary controls).

**Key Characteristics:**
- Voroneț blue ground on at least a third of every screen; limewash panels carry the reading.
- Ochre frame (7px) with an oxblood inner line around every photograph and text panel.
- Named provenance on every work panel: client in bold, then town or object.
- Carved, solid serif headlines over a highly legible sans body.
- One red, kept for the action.
- No visible text below 16px, anywhere, at any breakpoint.

## Colors

A fresco palette: one deep blue wall, warm earth frames, limewash for reading, and a single logo red for the action.

### Primary
- **Voroneț Blue** (voronet-blue): the wall. Body background, the process sidebar, link color on limewash. Owns at least a third of every screen.
- **Night Blue** (night-blue): the deeper courses of the wall. Sticky header, hero call-to-action box, clients band, mobile action bar, and the top of the hero gradient. Also the browser theme color.
- **Ink Blue** (ink-blue): the darkest blue. Footer, page edge behind the body, headings on limewash, and the panel image backing while a photo loads.

### Secondary
- **Ochre** (ochre): every frame. Panel frames, friezes, inscription bands, header and footer rules, the hero action box border, clients-list diamonds, selection highlight, scrollbar thumb.
- **Ochre Shadow** (ochre-shadow): the 1px lower edge of a panel frame.
- **Oxblood** (oxblood): the thin inner frame line (1.5px) inside every panel, the frieze borders, inscription-band titles, and step numbers.

### Tertiary
- **Signal Red** (signal-red): the logo's red. The primary action button and the hover state of panel label strips. Nothing else decorative.
- **Signal Red Deep** (signal-red-deep): the underside of the primary button.

### Neutral
- **Limewash** (limewash): text on blue, and the reading surface of panels, labels, the process wall, the form and the GDPR document.
- **Lamp Black** (lamp-black): text on limewash.
- **Umber Ink** (umber-ink): secondary text on limewash (service and step descriptions, form footnote).
- **Sky Wash** (sky-wash): secondary text on blue (leads, section intros, contact labels, footer).
- **Candle Amber** (candle-amber): the keyboard focus ring on the blue wall and the hover color of the large phone numbers.
- **Field Paper** (field-paper) and **Field Edge** (field-edge): form input fill and its 2px resting border.

### Named Rules
**The One Wall Rule.** Voroneț blue (or its deeper courses) covers at least a third of every screen. A limewash band may interrupt the wall, but it never replaces it.

**The Red Is The Action Rule.** Signal red appears only on the primary action ("Cere o ofertă", "Trimite cererea") and on a panel label strip while that panel is hovered. Its one functional exception is an invalid form field's border. Never use red for decoration, headings, focus rings or secondary links.

## Typography

**Display Font:** Young Serif (with Georgia, serif)
**Body Font:** Atkinson Hyperlegible Next (with Segoe UI, sans-serif)

**Character:** A carved, solid serif with the weight of lettering cut into a facade, set against a sans designed for low-vision readers. Headlines are always weight 400; Young Serif carries its own mass.

### Hierarchy
- **Display** (400, clamp(44px, 5.4vw, 82px), 1.02): the hero h1 only, in limewash on blue.
- **Headline** (400, clamp(36px, 3.8vw, 56px), 1.08): section h2s. The process sidebar uses clamp(34px, 3.4vw, 50px).
- **Title** (400, 26px, 1.3): service and step h3s, inscription-band titles (22px on mobile). Form title is 30px; clients heading and row titles 28px.
- **Lead** (400, 22px, 1.5, max 40ch): the hero lead and contact list values; 20-21px for section intros.
- **Body** (400, 19px, 1.6): running text, buttons, inputs.
- **Body Small** (400, 18px): service and step descriptions, nav links (weight 500), field labels (weight 700).
- **Label** (400 with the client in 700, 17px, 1.35): panel label strips, contact list terms, footer. Drops to 16px on mobile, which is the floor.

### Named Rules
**The Sixteen Floor Rule.** No visible text is ever set below 16px, at any breakpoint, including captions, footnotes, legal text and mobile labels. Body is 19px. This is an accessibility commitment to the owner, not a style choice; if something does not fit at 16px, cut words, never shrink type.

**The Carved Weight Rule.** Display and headline text is Young Serif at weight 400 with -0.01em tracking and balanced wrapping. Never bold it, never set it in the sans.

## Layout

Content sits in a centred wrap of min(100% - 48px, 1320px). Sections breathe at 88px top / 96px bottom (64/72px on mobile); the hero is tighter at 56/64px. Section heads and the hero head use a 7fr / 5fr two-column grid with a 48px gap, bottom-aligned, collapsing to one column below 960px.

The work wall is a run of registers: each row opens with an ochre inscription band, then a six-column grid (18px gap) holding one wide panel spanning two columns and four square panels. Rows sit 48px apart. Services use three columns at a 26px gap. The hero register is five panels across a 330px band with alternating panels dropped by 28px, like an uneven painted course.

Breakpoints: below 1180px the hero register shows three panels and the wall grid four columns; below 960px the nav collapses to a toggle, grids drop to two columns and the process grid stacks; below 640px the hero register shows two panels, services go single-column, the frame narrows to 5px, and a fixed bottom action bar (call / quote) appears.

Full-bleed bands (process, clients) align their inner padding to the 1320px wrap with max(24px, calc((100vw - 1320px) / 2)).

## Elevation & Depth

The wall is flat. Depth exists only where a panel sits proud of it: each framed panel casts one soft, low, blue-black shadow, and lifts further on hover. The hero opens with a short vertical gradient from night blue to Voroneț blue over the first 220px, as if the wall darkens under the eaves. Friezes carry a faint inset top highlight. Nothing else is shadowed, glowing or blurred.

### Shadow Vocabulary
- **Panel at rest** (`box-shadow: 0 1px 0 #8a6220, 0 14px 26px -16px rgba(5,12,35,.8)`): every framed panel and the form panel (without the edge line).
- **Panel lifted** (`box-shadow: 0 1px 0 #8a6220, 0 24px 34px -18px rgba(5,12,35,.9)`): hover, paired with translateY(-5px).
- **Frieze highlight** (`box-shadow: inset 0 3px 0 rgba(255,255,255,.18)`): the top edge of the ochre frieze band.

### Named Rules
**The Flat Wall Rule.** The blue ground is a flat colour. Do not add noise, grain, plaster or limewash textures to it; the real photographs supply all the material.

## Shapes

Frames are square: panels, friezes, bands, the form panel and the hero action box have no radius. Framing is built in layers, never with a single border: an ochre field (7px padding, 5px on mobile), an oxblood 1.5px inner line drawn as an inset outline, then the image or limewash surface. Only interactive controls (buttons, inputs, the menu toggle, social links) take a barely softened 3px corner. The clients list is separated by small ochre diamonds (10px squares rotated 45 degrees).

## Components

### Buttons
Solid, large and plain-spoken.
- **Shape:** barely softened (3px), 56px tall (48px in the header, 52px in the mobile bar), 26px side padding, 19px bold label.
- **Primary:** signal red with white text and a warm pale border (#e7b9a6). Used only for the quote action.
- **Line:** transparent with a 2px limewash border and limewash text; used for the call action. Hover fills limewash with ink-blue text.
- **Hover / Focus:** both lift 2px over 160ms on cubic-bezier(.2,.8,.2,1); active presses 1px down. Focus is a 3px candle-amber outline offset 3px.
- **Icons:** a 20px inline stroke SVG phone glyph may precede the call label.

### Panels (signature component)
The framed scene on the wall: the unit of proof.
- **Structure:** ochre frame (7px) around an image with a 1.5px oxblood inner line, then a limewash label strip below, separated by another 7px of ochre.
- **Label:** client name in bold, a middle dot, then town or object ("**Nobilia** · Iași"). Every work panel names real provenance; never caption a panel generically.
- **Hover:** the panel lifts 5px out of its frame (280ms), the photo scales to 1.04 (500ms), and the label strip turns signal red with white text.
- **Service variant:** 4:3 image with a taller label holding a 26px title and an 18px umber-ink description.

### Registers and Friezes
- **Frieze:** a 14px ochre band with 2px oxblood borders top and bottom, spanning the full width between major sections.
- **Inscription band:** an ochre band with oxblood borders; the row name sits on an inset limewash plaque in oxblood Young Serif (26px), followed by an 18px weight-500 ink-blue description lettered directly on the ochre.

### Inputs / Fields
- **Style:** field-paper fill, 2px field-edge border, 3px corners, 56px minimum height, 19px text, red caret. Labels above in 18px bold.
- **Focus:** border turns Voroneț blue with a 3px rgba(29,63,143,.25) ring.
- **Error:** border turns signal red after user interaction (:user-invalid).
- **Container:** the form sits on a limewash surface inside an ochre panel frame.

### Navigation
- **Header:** sticky, night blue, 80px tall (68px on mobile), 3px ochre bottom rule. Logo at 46px height.
- **Links:** 18px weight 500, limewash, a 2px ochre underline on hover.
- **Mobile:** below 960px, a 52px square toggle with a limewash 2px border opens a stacked night-blue menu with 22px links.
- **Mobile action bar:** below 640px, a fixed night-blue bar with an ochre top rule holds the line call button and the red quote button side by side.

### Motion
Registers are painted in, never bounced. On load the hero heading, lead and action box rise 18px (800ms, cubic-bezier(.16,1,.3,1), staggered 80ms); the five hero panels then paint in top-down with a clip-path reveal, 100ms apart. Lower registers fade up 24px as they enter view, 70ms apart. Everything is visible without JavaScript, and all entrance motion is skipped under prefers-reduced-motion.

## Do's and Don'ts

### Do:
- **Do** keep Voroneț blue on at least a third of every screen.
- **Do** frame every photograph and every reading surface in the ochre field plus oxblood inner line (7px, 1.5px).
- **Do** caption every work panel with the real client and town or object, client in bold.
- **Do** set every visible text at 16px or larger, with body at 19px; cut copy before shrinking type.
- **Do** keep tap targets at least 48px, and primary controls at 56px.
- **Do** use the candle-amber 3px focus ring on blue surfaces.
- **Do** separate major sections with the ochre frieze and name each work row on an inscription band.

### Don't:
- **Don't** use signal red for anything but the primary action, the hovered panel label, and an invalid field border.
- **Don't** set any visible text below 16px, including legal text, captions and mobile labels.
- **Don't** add texture, noise or a fake limewash overlay to the blue wall.
- **Don't** add saints, crosses, folk ornaments or decorative illustrations; real job photographs are the only imagery.
- **Don't** round frames or panels; only controls take the 3px corner.
- **Don't** bold Young Serif headlines or set headlines in the sans.
