---
name: Personal Design — Shop-sign board
description: The page reads like a well-made shop sign: flat panels, confident grotesk lettering, thin rules, real job photos shown large and unframed, one red signal per screen.
colors:
  paper: "#f1efec"
  panel: "#e7e4df"
  white: "#ffffff"
  ink: "#141412"
  graphite: "#55524d"
  rule: "#d3cfc8"
  edge: "#858078"
  signal: "#c4120f"
  signal-hover: "#a90f0c"
typography:
  display: { fontFamily: "Archivo, Arial, sans-serif", fontStretch: "112%", fontWeight: 600, fontSize: "clamp(48px, 7vw, 104px)", lineHeight: 0.98, letterSpacing: "-0.03em" }
  headline: { fontFamily: "Archivo, Arial, sans-serif", fontStretch: "112%", fontWeight: 600, fontSize: "clamp(34px, 4vw, 56px)", lineHeight: 1.05, letterSpacing: "-0.025em" }
  title: { fontFamily: "Archivo, Arial, sans-serif", fontStretch: "112%", fontWeight: 600, fontSize: "clamp(26px, 2.4vw, 34px)", lineHeight: 1.15, letterSpacing: "-0.015em" }
  index: { fontFamily: "Archivo, Arial, sans-serif", fontWeight: 500, fontSize: "18px", fontVariantNumeric: "tabular-nums" }
  lead: { fontFamily: "Atkinson Hyperlegible Next, Arial, sans-serif", fontSize: "22px", lineHeight: 1.5 }
  body: { fontFamily: "Atkinson Hyperlegible Next, Arial, sans-serif", fontSize: "19px", lineHeight: 1.6 }
  small: { fontFamily: "Atkinson Hyperlegible Next, Arial, sans-serif", fontSize: "17px", lineHeight: 1.45 }
  button: { fontFamily: "Atkinson Hyperlegible Next, Arial, sans-serif", fontSize: "19px", fontWeight: 700 }
rounded: { photo: "0", panel: "0", control: "4px" }
spacing: { scale: "4 8 12 16 24 32 48 64 96 128", section: "clamp(64px, 9vw, 128px)", container: "1240px", gutter: "24px / 16px under 640px", columns: 12 }
---

# Personal Design: shop-sign board

## Idea
A sign maker's site should look like good signage. That means large, firm lettering on a calm ground, with nothing extra, and real jobs shown big. The approach takes two things from the user's references. From iverson.inc it takes confident grotesk headlines, numbered service rows with short tags, and editorial restraint. From identia.com it takes a warm light-grey ground, fluid spacing, and a single warm accent.

## Colour
- `--paper` #f1efec is the page ground.
- `--panel` #e7e4df is used for one calm band and the form sheet.
- `--white` is reserved for form fields.
- `--ink` #141412 is the colour for all headings and body text.
- `--graphite` #55524d is for captions and secondary text (7:1 on paper).
- `--rule` #d3cfc8 is for 1px dividers only.
- `--edge` #858078 is for field and outline-button borders, at 3:1 or better.
- `--signal` #c4120f is the logo red. It marks the main action only, and appears once per screen.
- No gradients and no blue or purple. Colour comes from the photographs.

## Type
- Archivo at semi-expanded width (112%) and weight 600 is used for headlines and indices, like letters cut for a fascia.
- Atkinson Hyperlegible Next is used for all reading text, because it was designed for low-vision readers.
- **Sixteen floor:** no visible text under 16px, and body text is 19px. When text doesn't fit, cut words; never shrink type.
- Sentence case throughout. No uppercase tracking labels and no eyebrows above headings.

## Layout
- The container is 1240px wide, on a 12-column grid with a 24px gutter (16px under 640px). Every block starts and ends on a column line.
- Spacing only uses steps of 4, 8, 12, 16, 24, 32, 48, 64, 96 or 128. Section padding is clamp(64px, 9vw, 128px).
- There is more space above a heading than below it.
- Each service is a numbered row: index, title, a line of text with tags, then its photos.
- Photos are shown large with square corners, no frame, no padding and no shadow. A single 17px graphite line underneath gives client · town (or client · product).

## Borders and depth
- 1px `--rule` lines separate things. There are no shadows anywhere.
- Only buttons and fields have rounded corners, at 4px.

## Components
- **Primary button:** `--signal` fill, white 19px bold text, 56px tall, 4px radius. One per screen.
- **Secondary button:** transparent, 2px `--edge` border, ink text.
- **Link:** ink, 1.5px underline at 0.2em offset.
- **Field:** white, 2px `--edge` border, 56px tall, ink focus border.

## Motion
- The hero fades in once on load.
- Hovering a photo scales it to 1.03 inside its box, and the caption turns ink.
- Buttons move by 2px.
- Nothing else moves.

## Bans
- 3-column icon or feature card grids, and cards inside cards.
- Gradients, glass, glowing icons, blobs, and decorative shadows.
- Eyebrow labels, rows of big statistics, and invented reviews or numbers.
- More than one red button per screen, and the phone number shown more than once on the first screen.
- Emoji used as icons, and filler copy ("soluții complete", "calitate superioară").
- Inter, Roboto, Young Serif, and serif display faces in general.

## Open items
- The photos carry the client's red "www.personaldesign.ro" watermark. Clean originals have to come from the owner.
