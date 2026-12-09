---
name: Personal Design
description: A workshop's real jobs, framed in white panels and hung in rows by service on a warm white wall.
colors:
  logo-red: "#c00000"
  logo-red-bright: "#d10a0a"
  warm-white: "#faf8f5"
  calm-band: "#f2eee8"
  card-white: "#ffffff"
  hairline: "#e0d9ce"
  control-edge: "#8f8679"
  field-edge: "#8f8679"
  quiet-stone: "#c9bfb0"
  soft-ink: "#2a2724"
  muted-ink: "#5e5952"
typography:
  display:
    fontFamily: "Young Serif, Georgia, serif"
    fontSize: "clamp(44px, 5.4vw, 80px)"
    fontWeight: 400
    lineHeight: 1.04
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Young Serif, Georgia, serif"
    fontSize: "clamp(36px, 3.8vw, 56px)"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Young Serif, Georgia, serif"
    fontSize: "28px"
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
    lineHeight: 1.45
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
  photo: "4px"
  control: "6px"
  card: "8px"
  sheet: "10px"
spacing:
  frame: "6px"
  frame-mobile: "5px"
  gap-tight: "12px"
  gap-wall: "18px"
  gap-cards: "26px"
  block: "44px"
  head-gap: "48px"
  row: "56px"
  section: "88px"
  wrap: "1320px"
components:
  button-primary:
    backgroundColor: "{colors.logo-red}"
    textColor: "{colors.card-white}"
    typography: "{typography.button}"
    rounded: "{rounded.control}"
    padding: "0 26px"
    height: "56px"
  button-primary-hover:
    backgroundColor: "{colors.logo-red-bright}"
    textColor: "{colors.card-white}"
  button-line:
    backgroundColor: "{colors.card-white}"
    textColor: "{colors.soft-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.control}"
    padding: "0 26px"
    height: "56px"
  panel:
    backgroundColor: "{colors.card-white}"
    rounded: "{rounded.card}"
    padding: "{spacing.frame}"
  panel-label:
    textColor: "{colors.soft-ink}"
    typography: "{typography.label}"
    padding: "10px 8px 6px"
  panel-label-hover:
    textColor: "{colors.logo-red}"
  input:
    backgroundColor: "{colors.warm-white}"
    textColor: "{colors.soft-ink}"
    typography: "{typography.body}"
    rounded: "{rounded.control}"
    padding: "13px 14px"
    height: "56px"
  input-focus:
    backgroundColor: "{colors.card-white}"
  header:
    backgroundColor: "{colors.card-white}"
    textColor: "{colors.soft-ink}"
    height: "80px"
---

# Design System: Personal Design

## Overview

**Creative North Star: "The Workshop Wall"**

The site is a light, quiet wall on which a workshop hangs its real jobs. Work is arranged in rows by service, each row named on a thin ruled band, and every photograph sits in a white frame with a hairline edge and a soft shadow, captioned with the client and the town. The wall is dense rather than airy: the volume of named, real work is the argument, and the photographs are both the content and the only ornament.

The palette is deliberately light, simple and low in contrast between surfaces: warm white ground, slightly deeper calm bands, white frames and cards. Text stays soft dark grey rather than black. Colour arrives in one place only, the logo's red, which marks what the visitor can do. Depth is a gentle lift of white frames off the wall, never dark blocks or heavy borders.

Legibility is a hard constraint. The owner reads poorly below 16px, so every visible text is at least 16px, body is 19px, text contrast stays strong even though surface contrast is soft, and tap targets are large (48px minimum, 56px for primary controls).

**Key Characteristics:**
- Warm white ground with calm bands; surfaces are told apart by tone and hairlines, not by strong contrast.
- Every photograph in a white frame (6px) with a 1px hairline edge and a soft warm shadow.
- Named provenance on every work panel: client in bold, then town or object.
- A solid, friendly serif for headings over a highly legible sans body.
- One red, kept for actions, the hovered panel label and the focus ring.
- No visible text below 16px, anywhere, at any breakpoint.

## Colors

A warm-paper palette: three near-whites for ground, band and frame, two soft greys for text, quiet stone hairlines, and the logo red as the only colour.

### Primary
- **Logo Red** (logo-red): the primary action button ("Cere o ofertă", "Trimite cererea"), the label of a hovered panel, the hover colour of the large phone and email links, the keyboard focus ring, the text caret in fields, and an invalid field's border.
- **Bright Red** (logo-red-bright): the primary button on hover only.

### Neutral
- **Warm White** (warm-white): the page ground and the resting fill of form inputs.
- **Calm Band** (calm-band): full-width alternate bands (process, clients, footer) and the backing of a photo while it loads.
- **Card White** (card-white): panel frames, the hero action card, the form panel, the sticky header, the mobile menu and action bar, the line button fill, the GDPR document sheet. Also the browser theme colour.
- **Hairline** (hairline): every 1px frame edge and rule: panel and card borders, row bands, header and footer rules, the section frieze.
- **Control Edge** (control-edge): the 2px resting border of line buttons, the menu toggle and social links.
- **Field Edge** (field-edge): the 2px resting border of form inputs.
- **Quiet Stone** (quiet-stone): the scrollbar thumb and the small round dots between client names.
- **Soft Ink** (soft-ink): all primary text, headings and links; also the hover border of line controls and the focus border of inputs.
- **Muted Ink** (muted-ink): secondary text: leads, section intros, row descriptions, step text, contact terms, footnotes, footer.

### Named Rules
**The Red Is The Action Rule.** Logo red marks what the visitor can do or is doing: the primary button, a hovered panel label or contact link, the focus ring, the caret, and an invalid field. It is never a heading colour, a background band, or decoration.

**The Soft Contrast Rule.** Surfaces differ gently (warm white, calm band, card white, hairline edges); text never does. Body text stays soft ink on light grounds and secondary text stays muted ink, both well above 4.5:1. Never lighten text to match the soft surfaces.

## Typography

**Display Font:** Young Serif (with Georgia, serif)
**Body Font:** Atkinson Hyperlegible Next (with Segoe UI, sans-serif)

**Character:** A solid, warm serif with the presence of sign lettering, set against a sans designed for low-vision readers. Headings are always weight 400; Young Serif carries its own mass.

### Hierarchy
- **Display** (400, clamp(44px, 5.4vw, 80px), 1.04): the hero h1 only.
- **Headline** (400, clamp(36px, 3.8vw, 56px), 1.1): section h2s; the process sidebar uses clamp(34px, 3.4vw, 50px). The clients list is set in the display face at clamp(24px, 2.4vw, 34px); the large contact links at clamp(30px, 3vw, 40px).
- **Title** (400, 28px, 1.3): row band titles and the clients heading (24px on mobile). Step h3s are 26px; the form title 30px.
- **Lead** (400, 22px, 1.5, max 40ch): the hero lead (20px on mobile) and contact values; section intros run 20-21px.
- **Body** (400, 19px, 1.6): running text, buttons (700), inputs, the hero card line.
- **Body Small** (400, 18px, 1.45): row descriptions, step text, nav links (500), field labels (700), contact notes.
- **Label** (400 with the client in 700, 17px, 1.35): panel captions, contact terms, form footnote, footer. Panel captions drop to 16px on mobile, which is the floor.

### Named Rules
**The Sixteen Floor Rule.** No visible text is ever set below 16px, at any breakpoint, including captions, footnotes, legal text and mobile labels. Body is 19px. This is an accessibility commitment to the owner, not a style choice; if something does not fit at 16px, cut words, never shrink type.

**The Solid Weight Rule.** Headings are Young Serif at weight 400 with -0.01em tracking and balanced wrapping. Never bold them, never set them in the sans.

## Layout

Content sits in a centred wrap of min(100% - 48px, 1320px). Sections breathe at 88px top / 96px bottom (64/72px on mobile); the hero is tighter at 56/64px. Section heads and the hero head use a 7fr / 5fr two-column grid with a 48px gap, bottom-aligned, collapsing to one column below 960px.

The work wall is a run of rows. Each row opens with a band: the title and a short description on one baseline, closed by a hairline rule. Below it a six-column grid (18px gap) holds one wide panel spanning two columns and four square panels. Rows sit 56px apart. The hero row is five panels across a 330px band, the outer two wider, with alternating panels dropped by 28px.

The process band is a 4fr / 8fr split on the calm band: heading, text and button on the left, three steps (26px gap) on the right, each with a 260px framed photo. Full-bleed bands align their inner padding to the 1320px wrap with max(24px, calc((100vw - 1320px) / 2)).

Breakpoints: below 1180px the header phone hides, the hero row shows three panels and the wall grid four columns; below 960px the nav collapses to a toggle, heads stack, the process stacks, steps become photo-beside-text rows, and the wall grid drops to two columns; below 640px the hero row shows two panels, the frame narrows to 5px, the form goes single-column, and a fixed bottom action bar (call / quote) appears.

## Elevation & Depth

Depth is soft and warm. White frames and cards sit just off the wall with one low, brown-tinted shadow and a hairline edge; a hovered panel lifts higher. The primary button carries a faint red glow beneath it. Bands are separated by tone and hairline rules, never by shadow, gradient or texture.

### Shadow Vocabulary
- **Resting card** (`box-shadow: 0 10px 24px -14px rgba(60, 45, 25, .28)`): every panel, the hero action card, the form panel, the open mobile menu, the GDPR sheet.
- **Lifted panel** (`box-shadow: 0 18px 30px -16px rgba(60,45,25,.35)`): a hovered panel, paired with translateY(-4px).
- **Action glow** (`box-shadow: 0 8px 18px -10px rgba(192,0,0,.55)`): the primary red button only.

### Named Rules
**The Gentle Lift Rule.** Only white frames and cards cast shadows, and only the resting or lifted value above. No dark blocks, glows (beyond the red button), gradients or hard offset shadows.

## Shapes

Corners are softly rounded on a small, stepped scale: photos inside frames 4px, controls (buttons, inputs, toggle, social links) 6px, panels and the hero card 8px, the form panel and document sheet 10px. Frames are built as white padding (6px, 5px on mobile) inside a 1px hairline border, with the photo clipped to its own 4px corners. Interactive controls use 2px borders; frames and rules use 1px. Client names are separated by 8px round quiet-stone dots.

## Components

### Buttons
Solid, large and plain-spoken.
- **Shape:** softly rounded (6px), 56px tall (48px in the header, 52px in the mobile bar), 26px side padding, 19px bold label, 2px border.
- **Primary:** logo red with white text and the action glow. Used for the quote action.
- **Line:** white fill, control-edge 2px border, soft-ink text; used for the call action. Hover darkens the border to soft ink.
- **Hover / Focus:** both lift 2px over 160ms on cubic-bezier(.2,.8,.2,1); active presses 1px down. Focus is a 3px logo-red outline offset 3px.
- **Icons:** a 20px inline stroke SVG phone may precede the call label.

### Panels (signature component)
The framed photograph of a real job: the unit of proof.
- **Structure:** white frame (6px padding, 1px hairline border, 8px corners, resting shadow) around a photo with 4px corners, then the caption below inside the same frame.
- **Caption:** client in bold, a middle dot, then town or object ("**Nobilia** · Iași"). Every work panel names real provenance; never caption a panel generically.
- **Hover:** the panel lifts 4px (280ms), the photo scales to 1.04 inside its clip (500ms), and the caption turns logo red.
- **Wall variants:** square photos in the grid; the wide panel spans two columns and fills the row height (16:9 below 960px).

### Row Bands
- **Band:** a row title (28px Young Serif) and an 18px muted description sharing a baseline, closed by a 1px hairline rule, 20px above the row grid.
- **Frieze:** a 1px hairline full-width rule between major sections.

### Cards / Containers
- **Hero action card and form panel:** card white, 1px hairline border, resting shadow, 8px and 10px corners, 26-28px and 40px internal padding (20px and 24px on mobile).

### Inputs / Fields
- **Style:** warm-white fill, 2px field-edge border, 6px corners, 56px minimum height (150px textarea), 19px text, red caret. Labels above in 18px bold.
- **Focus:** the border turns soft ink and the fill turns white.
- **Error:** the border turns logo red after user interaction (:user-invalid).

### Navigation
- **Header:** sticky, white, 80px tall (68px on mobile), 1px hairline bottom rule. Logo at 46px height (38px mobile). Phone number in 19px bold with a red phone icon, then the red quote button.
- **Links:** 18px weight 500, soft ink, a 2px logo-red underline on hover.
- **Mobile:** below 960px, a 52px square white toggle with a control-edge border opens a stacked white menu with 22px links divided by hairlines.
- **Mobile action bar:** below 640px, a fixed white bar with a hairline top rule holds the line call button and the red quote button side by side.

### Motion
Calm and short. On load the hero heading, lead and action card rise 18px (800ms, cubic-bezier(.16,1,.3,1), staggered 80ms), then the five hero panels rise in turn, 100ms apart. Lower rows fade up 24px as they enter view (700ms), panels 70ms apart. Everything is visible without JavaScript, and entrance motion and smooth scrolling are skipped under prefers-reduced-motion.

## Do's and Don'ts

### Do:
- **Do** keep the ground light: warm white with calm bands, white frames and cards.
- **Do** frame every photograph in the white panel: 6px frame, 1px hairline border, 8px corners, resting shadow.
- **Do** caption every work panel with the real client and town or object, client in bold.
- **Do** set every visible text at 16px or larger, with body at 19px; cut copy before shrinking type.
- **Do** keep tap targets at least 48px, and primary controls at 56px.
- **Do** use the 3px logo-red focus ring, offset 3px, on every focusable element.
- **Do** name each work row on a band closed by a hairline rule.

### Don't:
- **Don't** use logo red for headings, bands, numbering or decoration; it marks actions, the hovered caption, focus and invalid fields only.
- **Don't** set any visible text below 16px, including legal text, captions and mobile labels.
- **Don't** reintroduce dark or saturated background blocks; the palette is light and low in surface contrast by the owner's request.
- **Don't** lighten text to match the soft surfaces; text stays soft ink or muted ink.
- **Don't** add decorative illustrations, ornaments or textures; real job photographs are the only imagery.
- **Don't** bold Young Serif headings or set headings in the sans.
