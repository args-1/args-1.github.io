---
name: Arghya Sahoo · Software Engineer
description: A career drawn as a transit system, set in Unimark-era signage.
colors:
  ground: "#f6f7f6"
  panel: "#ffffff"
  ink: "#111214"
  ink-2: "#3c3e42"
  rule: "#d3d6d4"
  ahead: "#c5c8c6"
  on-ink-muted: "#d9dbdc"
  on-ink-meta: "#b9bcbe"
  on-ink-rule: "#3a3c40"
  line-a: "#ff6319"
  line-s: "#0039a6"
  line-d: "#00933c"
  line-f: "#ee352e"
  line-t: "#6d6e71"
  line-y: "#fccc0a"
typography:
  display:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "4.25rem"
    fontWeight: 760
    lineHeight: 1.02
    letterSpacing: "-0.03em"
  display-min:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "2.35rem"
    fontWeight: 760
    lineHeight: 1.02
    letterSpacing: "-0.03em"
  display-terminus:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "4.5rem"
    fontWeight: 760
    lineHeight: 1.02
    letterSpacing: "-0.03em"
  display-terminus-min:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "2.25rem"
    fontWeight: 760
    lineHeight: 1.02
    letterSpacing: "-0.03em"
  figure:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "3.5rem"
    fontWeight: 780
    lineHeight: 1
    letterSpacing: "-0.03em"
    fontFeature: "\"tnum\""
  figure-min:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "2.5rem"
    fontWeight: 780
    lineHeight: 1
    letterSpacing: "-0.03em"
    fontFeature: "\"tnum\""
  figure-unit:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 700
    letterSpacing: "0em"
  figure-unit-min:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: 700
    letterSpacing: "0em"
  headline:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "2.375rem"
    fontWeight: 750
    lineHeight: 1.05
    letterSpacing: "-0.02em"
  headline-min:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1.625rem"
    fontWeight: 750
    lineHeight: 1.05
    letterSpacing: "-0.02em"
  headline-project:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "2.5rem"
    fontWeight: 760
    lineHeight: 1.05
    letterSpacing: "-0.025em"
  headline-project-min:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1.75rem"
    fontWeight: 760
    lineHeight: 1.05
    letterSpacing: "-0.025em"
  contact:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "2rem"
    fontWeight: 700
  contact-min:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 700
  title:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 720
    lineHeight: 1.2
    letterSpacing: "-0.01em"
  title-min:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 720
    lineHeight: 1.2
    letterSpacing: "-0.01em"
  wordmark:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1.375rem"
    fontWeight: 750
    letterSpacing: "-0.01em"
  wordmark-min:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 750
    letterSpacing: "-0.01em"
  lede:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 400
    lineHeight: 1.55
  lede-min:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.55
  body-lg:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.55
  body:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.55
    fontFeature: "\"tnum\""
  label:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "0em"
  small:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "0.875rem"
    lineHeight: 1.55
  caption:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 500
    lineHeight: 1.4
  bullet-now:
    fontFamily: "Archivo, Helvetica Neue, Helvetica, Arial, sans-serif"
    fontSize: "11px"
    fontWeight: 750
    lineHeight: 1
    letterSpacing: "0em"
rounded:
  none: "0px"
  full: "9999px"
spacing:
  pad-min: "16px"
  pad-max: "48px"
  band: "64px"
  now: "34px"
  max: "1280px"
  strip: "210px"
  column-gap: "48px"
  stop-indent: "64px"
  stop-gap: "44px"
components:
  signage-band:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.panel}"
    height: "{spacing.band}"
    rounded: "{rounded.none}"
  now-band:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.panel}"
    height: "{spacing.now}"
  now-band-bullet:
    typography: "{typography.bullet-now}"
    rounded: "{rounded.full}"
    size: "20px"
  route-bullet:
    backgroundColor: "{colors.line-a}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: "30px"
  route-bullet-s:
    backgroundColor: "{colors.line-s}"
    textColor: "{colors.panel}"
    rounded: "{rounded.full}"
    size: "30px"
  route-bullet-d:
    backgroundColor: "{colors.line-d}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: "30px"
  route-bullet-f:
    backgroundColor: "{colors.line-f}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: "30px"
  route-bullet-t:
    backgroundColor: "{colors.line-t}"
    textColor: "{colors.panel}"
    rounded: "{rounded.full}"
    size: "30px"
  route-bullet-y:
    backgroundColor: "{colors.line-y}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: "30px"
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.panel}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0 22px 0 14px"
    height: "54px"
  button-primary-hover:
    backgroundColor: "{colors.line-a}"
    textColor: "{colors.ink}"
  button-primary-s-hover:
    backgroundColor: "{colors.line-s}"
    textColor: "{colors.panel}"
  button-outline:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "0 22px 0 11px"
    height: "54px"
  button-outline-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.panel}"
  section-sign:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.panel}"
    typography: "{typography.headline}"
    rounded: "{rounded.none}"
    padding: "22px 20px 16px"
  diagram-panel:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "16px"
  terminus:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.panel}"
    typography: "{typography.display-terminus}"
    rounded: "{rounded.none}"
  terminus-foot:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-ink-meta}"
    typography: "{typography.small}"
---

# Design System: Arghya Sahoo · Software Engineer

## Overview

**Creative North Star: "The Strip Map"**

The page is drawn as Unimark-era transit signage. A cool signage-white ground carries enamel-black bands set in white Archivo grotesk, and every section is a line with its own solid colour and one-letter route bullet. Content is read as stations along a thick vertical line. The reader rides the page from the first band to an orange-barred terminus, and a strip map on the left shows the stops already passed and the stops still ahead.

Density is moderate and quiet. Long text sits in single columns of about 64ch. Weight and colour do the work, so there is no ornament. Depth comes only from ink bands and 2px ink frames. Shapes are either square-cornered panels and bands or perfect circles, the way a signage system draws them. Colour belongs to the lines: each hue identifies one section and appears nowhere else, except for A orange, which the system also uses as its action and accent colour.

Motion is short and purposeful. A bullet scales or nudges, a strip-map segment changes colour as its stop is passed, and a train dot runs the hero trunk once on load. Every transition uses one expo-out curve, and all motion stops under `prefers-reduced-motion`.

**Key Characteristics:**
- Signage-white ground, enamel-black bands, white mixed-case grotesk.
- Six line colours, each tied to one section and shown as a solid disc holding one letter.
- Thick lines at 90° and 45° only, with white station discs ringed in ink.
- Square corners, with circles kept for bullets and stations.
- Flat throughout: no shadows and no tonal gradients.
- One expo-out ease, and motion that tracks the reader's position.

## Colors

A neutral signage palette (ground, white, enamel ink) carries six saturated line colours, and each line colour belongs to exactly one section.

### Primary
- **Signal Orange, Line A** (line-a): The agentic line, and the system's only accent. It draws the hero route map strokes, fills the primary button's bullet, appears as the 2px link underline and the mail link's 4px underline, forms the terminus bar, and serves as the text-selection colour and the caret. Its bullet letter is ink. A button hovers into a full orange field with ink text.

### Secondary
- **Enamel Blue, Line S** (line-s): The systems line, with a white bullet letter. Inside the Tachyon section it also colours the schematic's bits, queue head and hot path (at 35% opacity for "set", solid for "hot"), plus the hover state of that section's button.

### Tertiary
- **Route Green, Line D** (line-d): The delivery line, with an ink bullet letter, including the "after" bar in the journey-time comparison.
- **Signal Red, Line F** (line-f): The finance line, with an ink bullet letter.
- **Platform Grey, Line T** (line-t): The toolkit line, with a white bullet letter. It also colours the letter in a not-yet-reached strip-map stop.
- **Line Yellow, Line Y** (line-y): The recognition line, with an ink bullet letter.

### Neutral
- **Signage White** (ground): The page ground. A cool near-white, never pure.
- **Panel White** (panel): The fill of diagram panels, station discs and route-map ticks, and the text colour on ink bands.
- **Enamel Ink** (ink): Bands, signs, the terminus, primary buttons, 2px panel frames, station rings, body text and the focus ring.
- **Ink Two** (ink-2): Secondary text such as ledes, intros, stat captions, "Built with" labels and diagram notes.
- **Hairline** (rule): The 1px dividers between toolkit rows.
- **Track Ahead** (ahead): Unreached track. It draws upcoming strip-map segments and stop rings, the "before" bar in the journey comparison, and unlit schematic links.
- **Band Meta** (on-ink-muted): Meta text in the section signs, on ink.
- **Footnote Grey** (on-ink-meta): The terminus footnote row (copyright and location), on ink at the small size. It sits a step below Band Meta so the footnote reads as the last, quietest line.
- **Ink Rule** (on-ink-rule): The 1px rule above the terminus footnote row, the only divider drawn on ink.

### Named Rules
**The One Line, One Colour Rule.** Each line colour belongs to one section and identifies only that section: in its bullet, its station line, its strip-map segment and its "now" stripe. Don't use a line colour for decoration or reuse it for another section. A orange is the only exception, because it is also the system's action and accent colour.

**The Ink-on-Orange Rule.** Text on an orange field is ink: the hovered button, the skip link, text selection, the A bullet letter and the button bullet's arrow all follow it. Don't set white text on orange.

**The Legible Letter Rule.** A bullet letter takes whichever of ink or white reaches WCAG AA on its line colour: ink on A, D, F and Y (about 6.3, 4.7, 4.6 and 12.3:1), white on S and T (about 9.8 and 5.1:1). The letter colour travels with the line as `--k` beside `--c`, so the band nav, section sign, "now" band and current strip-map stop all agree. A new line picks its letter colour by the same test.

**The Yellow Takes Ink Rule.** The Y bullet and the current Y stop always carry an ink letter, never white.

## Typography

**Display Font:** Archivo (self-hosted variable font, weights 100–900; falls back to Helvetica Neue, Helvetica, Arial)
**Body Font:** Archivo
**Label/Mono Font:** Archivo. No mono face is used, and numbers are tabular site-wide.

**Character:** A single Swiss-style grotesk across the whole page, in the manner of transit signage. Headings are heavy with tight tracking, text is always mixed-case, and the variable axis supplies in-between weights (650, 720, 750, 760, 780), so hierarchy comes from weight rather than from extra families.

### Hierarchy
Fluid roles are `clamp()`s that run from the role's `-min` token at narrow widths up to the role's token size; the exact curves are recorded in the sidecar.

- **Display** (760, display-min to display, 1.02): The hero headline, max 14ch.
- **Display Terminus** (760, display-terminus-min to display-terminus, 1.02): The terminus headline, max 16ch. It is the one heading that outgrows the hero.
- **Figure** (780, figure-min to figure, 1): Stat numerals in the figure column. The unit beside the numeral is **Figure Unit** (700, figure-unit-min to figure-unit, no tracking).
- **Headline** (750, headline-min to headline, 1.05): Section names in the sign band.
- **Headline Project** (760, headline-project-min to headline-project, 1.05, -0.025em): The Tachyon project title, the one headline set on the ground rather than in a sign.
- **Contact** (700, contact-min to contact): The terminus email address above its 4px orange underline.
- **Title** (720, title-min to title, 1.2): Station headings along a line.
- **Wordmark** (750, wordmark-min to wordmark, -0.01em): The name at the left of the signage band.
- **Lede** (400, lede-min to lede, 1.55): The hero lede, in ink-2 at a 40ch measure.
- **Body Large** (400, 1.55): Section intros (ink-2, 64ch); the diagram caption title takes the same size at 700.
- **Body** (400, 1.55): Running text, with a 58–64ch measure. The primary button sets its 700-weight text at this size.
- **Label** (600, sentence case, no tracking): Nav, the strip map, "Built with" lines, journey legs, stat captions and the location line. The active nav or strip item goes to 750; the "now" band label is 650.
- **Small** (weight by use): The route map caption's "via" line (600), the strip-map stop letters (750) and the terminus footnote (400).
- **Caption** (500): Diagram headers ("Diagram not to scale") and hints, in ink-2.
- **Bullet letter** (750, 0.58 × disc diameter, line-height 1): The single letter inside a route bullet. The 20px "now" band bullet is the exception, fixed at bullet-now.
- **Diagram text** (SVG): Route map and schematic labels at 17px / 700 (the body size) and sub-labels and tags at 13px (the caption size), all in Archivo.

### Named Rules
**The Signage Case Rule.** All text is mixed case, with no positive letter-spacing and no uppercase labels. Hierarchy comes from weight steps on the variable axis.

**The One Face Rule.** Archivo sets everything, SVG text included. Self-host it. Don't fall back to a system face on purpose.

## Layout

Content sits in a 1280px container with a fluid side gutter, `clamp(16px, 4vw, 48px)`. The ink bands bleed full-width while their contents stay inside the container. At the top, the hero uses a 12-column grid with a 24px gap: copy spans 5 columns and the route-map panel spans 7. Below 1024px it collapses to one column with a 40px row gap.

From 1100px up, the main body is a two-column grid: a 210px strip map on the left (sticky 40px below the band) and the content column on the right, separated by 48px. Below 1100px the strip map is hidden, the band nav drops to bullets only, and a 34px "now" sub-band appears under the header to show the current section.

Within a section, stations hang off an 8px vertical line. Each station is indented 64px and separated by 44px. A station that carries a stat adds a 15rem figure column from 760px up. The Tachyon block splits 5:6 from 900px. Toolkit rows become a 14rem term column plus a description from 760px. Section spacing is fluid: hero padding `clamp(36px, 6vh, 72px)` above and `clamp(48px, 8vh, 96px)` below, and sections `clamp(56px, 9vh, 104px)` apart. In-page anchors offset by band + now + 16px, so a heading never lands under the sticky header.

Breakpoints in use: 640px (the route map swaps from wide to tall), 760px, 900px, 1024px and 1100px.

## Elevation & Depth

The system is flat, with no shadows anywhere. Depth comes from contrast and framing: the enamel-ink bands sit above the signage-white ground, diagram panels are white planes inside a 2px ink frame, and the header is set apart only by being sticky and solid black. Rules are drawn as solid strokes: the 2px white hairline across the top of every band and sign is a single-colour background stripe, not a tonal gradient.

### Named Rules
**The Enamel Plate Rule.** Surfaces are flat plates. Show layering with an ink band or a 2px ink frame, never with a shadow, blur or glow.

**The Solid Stroke Rule.** Single-colour `linear-gradient(#fff, #fff)` stripes are how this system paints rules (the band hairline and the 5px "now" stripe). Colour-to-colour or tonal gradients are not part of the world.

## Shapes

There are two forms: the square and the circle. Bands, signs, panels, buttons, tags, the terminus bar and the strip map's terminus block all have square corners. Circles are reserved for route bullets (solid line colour), stations (white fill with a 4–5px ink ring) and route-map ticks (white fill with a 3–3.5px ink ring). Interchange stations in the route diagram are white capsules with a 4px ink stroke.

Lines are thick, solid strokes: 12px in the route map and 8px on the page. They turn only at 90° and 45°, with round joins and butt ends. Borders are 2px ink for frames, 4px ink for a stat's top rule, 4px orange under the terminus mail link, and 1px hairline between toolkit rows.

## Components

### Route Bullet
The world's signature mark: a solid disc in a line colour holding one letter, 750 weight at 0.58 × the diameter. The letter is ink on A, D, F and Y and white on S and T (the Legible Letter Rule).
- **Sizes:** 20px (now band, letter fixed at bullet-now), 26–28px (band nav, diagram headers), 30px (buttons), 46px (section signs).
- **Behaviour:** In the band nav it scales to 1.12 on hover and on the current section (0.3s, expo-out). In a button it becomes a 30px orange disc with an ink arrow, and on hover it fills ink, its arrow turns white, and it moves 3px right.
- **Pairing:** A bullet is always paired with its section name as a visible label or an accessible label. On its own, the letter is decoration (`aria-hidden`).

### Buttons
- **Shape:** Square corners, minimum height 54px, padded 22px on the right and 14px on the left so the bullet sits close to the edge.
- **Primary:** Ink field with white 700-weight text at body size, led by an orange bullet holding an ink arrow icon.
- **Hover / Focus:** The field turns orange and the text ink, and the bullet turns ink with a white arrow (0.25s expo-out). In the systems section the button hovers to S blue with white text. Focus uses the global 3px ink ring.
- **Outline (secondary):** White plate in a 3px ink border with ink text, led by an ink bullet holding a white download arrow. It sits beside the primary button for the résumé download. On hover it inverts to an ink field with white text, and the bullet turns orange with an ink arrow and drops 2px.
- **Text link:** 650 weight, 44px minimum height, with an orange underline (2px, offset 4px) and an up-right arrow icon. On hover the underline takes the text colour.

### Diagram Panel
A white plate in a 2px ink frame, used by the hero route map and the Tachyon schematic.
- **Head:** A row with a bullet and a title at 700 weight, plus a caption-size note at the right ("Diagram not to scale"). It is closed by a 2px ink rule.
- **Body:** A full-width SVG. The route map swaps to a tall vertical variant below 640px.
- **Foot:** A caption row with a 2px ink top rule, holding a title, ink-2 text and a "via" line. It is a polite live region that updates with the active route.

### Navigation
- **Signage band:** A sticky 64px ink band with a 2px white hairline 7px from the top. The name sits at the left in 750 weight; the line bullets and labels sit at the right. The current section's label gets an orange underline (offset 6px), and its bullet scales.
- **"Now" sub-band (below 1100px):** A 34px strip inside the header that shows a 20px bullet and the current section name, closed by a 5px stripe in that section's line colour. The bullet takes the section's letter colour as well as its line colour. Labels in the main band are visually hidden at this width.
- **Strip map (1100px and up):** A sticky vertical line with 34px stops ringed in 5px ink. Passed and current segments take their line colour; segments and stop rings ahead turn the ahead grey. The current stop fills with its line colour, its letter takes that line's letter colour, and its label goes to 750. The line ends at Contact with a square 34×12 ink block. Colour changes take 0.3–0.4s.

### Section Sign
An ink band that opens each section: a 2px white hairline 7px from the top, a 46px bullet, the headline, and muted meta text pushed to the right. The meta wraps to its own row below 760px.

### Station Line
An `<ol>` hung on an 8px vertical line in the section's colour. Each item is a station: a 28px white disc with a 5px ink ring, and its content indented 64px. A station carrying a stat adds a figure block: a 4px ink top rule, a large numeral, and an ink-2 caption.

### Journey-Time Comparison
A before/after time bar. Each leg is an 8px run between two 26px white discs ringed in 4px ink. Before is ahead grey; after is the line colour. The run lengths are proportional, and the value label sits at the end in 750 weight. The whole bar exposes one `role="img"` label.

### Route Map (signature)
An SVG schematic. Routes are 12px orange strokes with 90°/45° turns, round joins and butt caps. Interchanges are white capsules; ticks are white discs. Impact tags are ink rectangles with white 700-weight text.
- **Interaction:** Hovering, focusing or clicking a route highlights it and the trunk, dims the other routes to 22% opacity (0.3s), and rewrites the panel caption. A focused route redraws its line in ink.
- **Motion:** A white train dot ringed in ink runs the trunk once, 350ms after load, over 2400ms with an exponential ease-out. Under reduced motion it starts at its final position.

### Terminus
The footer as the end of the line: an ink band with a 2px white rule 10px from the top, a 44×14 orange bar at its left end, a display-terminus headline, and the email address at contact size / 700 above a 4px orange underline (on hover the text turns orange). Secondary links follow on orange underlines. A footnote row in footnote grey at the small size sits below a 1px ink-rule line.

### Focus
Focus is shown by a 3px solid ink outline with a 3px offset. Inside the signage band and the terminus the outline is white. A skip link sits off-screen and drops into view on focus as an orange plate with ink text.

## Do's and Don'ts

### Do:
- **Do** give every section a line colour, a one-letter bullet, a section sign and a station line, and keep that colour to that section.
- **Do** draw lines as thick solid strokes (8px on the page, 12px in diagrams) that turn only at 90° and 45°, with white station discs ringed in ink.
- **Do** separate surfaces with ink bands and 2px ink frames.
- **Do** put ink text on orange fields, and give each bullet its line's letter colour: ink on A, D, F and Y, white on S and T.
- **Do** use the single expo-out ease `cubic-bezier(.16, 1, .3, 1)` at 0.25–0.4s, and drop every transition under `prefers-reduced-motion`.
- **Do** keep the 3px ink focus ring, switching it to white on ink bands.
- **Do** mark schematic diagrams as "not to scale" in their panel head.

### Don't:
- **Don't** add shadows, blurs, glows or tonal gradients. A single-colour stripe used to draw a rule is the only gradient the world uses.
- **Don't** round the corners of panels, buttons or bands. Circles are for bullets and stations only.
- **Don't** set text in uppercase or with positive letter-spacing.
- **Don't** set any text in white on A orange, bullet letters included.
- **Don't** let a line colour appear outside its own section, except A orange in its accent role.
- **Don't** ship a bullet without its section name, either visible or as an accessible label.
