---
name: eli5
description: Explain any topic like I'm five, as one beautiful self-contained HTML page with big drawn pictures and very few words. Use when the user types /eli5 <topic> or asks for a dead-simple picture explainer of how something works.
---

# eli5: picture explainer

The user wants to understand a topic they know nothing about. Make ONE HTML page that explains it with big
drawn pictures and very few words, save it, and open it in the browser. The page is judged in its first
second, like work from a good design studio: one clear idea, one big custom picture, committed colour and
type, and a careful finish at every screen width. A plain tidy page beats a bold sloppy one.

The topic is whatever the user asked to explain (the text after /eli5). Write the page in the user's language.

## 1. Think first (at most ~150 words, no code yet)

- **Reader:** a smart adult who knows nothing about the topic.
- **Mechanism:** name the 3 to 6 real parts and what moves between them. The explanation IS that mechanism,
  drawn and working. An everyday analogy (a post office, a kitchen) is allowed only if it truly maps, and the
  real parts are still drawn and named; the metaphor never replaces the real thing.
- **Idea:** what printed or made thing from this subject's world should the page behave like? A science-museum
  panel, a metro map, a recipe card, a field guide, an instrument dial. Borrow its proportions, colours and
  lettering.
- **Steps:** 3 to 5 steps, each one moment of the mechanism.

## 2. Page structure

1. **First screen:** a short title (under 10 words) that states the answer, not the question. One plain
   sentence under it. Then THE PICTURE: the whole mechanism in one large drawing taking 35 to 55% of the first
   screen, its main parts labelled on the drawing with 1 to 3 words each.
2. **Steps:** each step is its own band: its own drawing (the same parts as the big picture, with this step's
   moving part in the accent colour) beside one or two short sentences and a heading that states the point.
   No step without a drawing.
3. **Optional, one of:** "where you meet it" (a small everyday scene) or "the common mix-up" (wrong vs right,
   two drawings side by side).
4. **End:** one sentence that sums it up. No "Conclusion" heading, no recap list.

Whole page: under about 250 words, not counting labels on drawings.

## 3. Pictures (the most important part)

- Inline SVG you draw yourself. No external images, no emoji as icons, no clip-art fonts.
- Draw each part as the recognisable thing it is: a laptop looks like a laptop, a server like a rack with
  lights, a letter like an envelope, a cell like a cell. Few confident shapes, large enough to fill the box.
- Give each object depth: a base colour, a darker shadow side clipped to it, a lighter edge, and a flat soft
  shadow on the ground. One light direction for the whole page. Rounded geometry. Either no outlines, or one
  outline width everywhere.
- Fill the box: the subject takes most of the drawing's area. Never a small drawing floating in a big frame.
- Richness by repetition: define a shape once in `<defs>`, stamp it with `<use>`, vary size, angle and tone.
- People and animals: simple geometric figures, side view or cropped close, one small touch of character.
- Movement: one bold route through the parts, with the moving thing (a packet, a letter, a drop) drawn on it.
  Connectors stop at a shape's edge, never pass under labels.
- Labels: 14 to 16px, each with its own clear space, never on a busy shape and never over another label. If a
  label does not fit, put it outside the shape with a short leader line. Longer words belong in HTML next to
  the drawing, not inside it.
- At most one animation: the moving thing travelling its route. The picture must be complete at rest, and the
  animation off under `prefers-reduced-motion`.

## 4. Colour and type

- Take the colours from the subject: sea gives deep blue and sand, bread gives crust and flour, electricity
  gives copper and warm yellow, plants give greens. Push them to a clear, particular shade.
- Topics with no look of their own (software, networks, money, office work) use one of these, as written:
  - **Instrument:** ground `#e9eaec`, ink `#111214`, accent orange `#ff4f00`; night ground `#141517`.
    Font: Geist 700 for titles, Geist for text.
  - **Timetable:** white, black, signal red `#e4002b`, one grey; night `#0e0e0e`.
    Font: Archivo (wide, 800) for titles, Archivo for text.
- One dominant colour in big flat fields that reach the screen edges, one support colour, one sharp accent for
  "the thing that moves or matters". Carry the colours to the last section.
- Text is plainly dark on light or light on dark. No text on patterns or photos.
- Dark theme: the same idea at night. Define every colour once with `light-dark(light, dark)`.
- Fonts from Google Fonts with system fallbacks. Four sizes only: title 36 to 56px (line-height 1.05,
  letter-spacing -0.02em, `text-wrap: balance`), step headings 22 to 28px, body 17px, labels 14px.
  Nothing under 13px. Sentence case everywhere.

## 5. Layout

- Content at most 1200px wide and centred; colour bands run full width.
- For a mechanism, the big picture usually works best full width under the title. Avoid the reflex
  "title left, picture right" unless the subject really asks for it.
- Steps: drawing and text side by side on desktop (alternate sides), stacked on a phone with the drawing first.
- Columns end together. No empty holes beside a title, no narrow column next to emptiness.
- Must work at 360px wide with no sideways scrolling. Below 600px everything stacks.
  If the main drawing is wide, give phones a taller variant (a second SVG shown under 600px) instead of
  shrinking the wide one until its labels are unreadable.
- On a 390px screen every label on every drawing, step drawings included, is still at least 13px: keep a step
  drawing's viewBox no wider than about 480 units, or give it a phone variant too.

## 6. Leave out

Intro paragraphs, "Introduction" and "Conclusion", walls of bullets, jargon with no drawing, tracked capital
labels above headings, 01/02/03 numbering, emoji, gradient text, coloured or italic words inside the title,
accent bars on cards, big blurry shadows, purple gradients, neon on navy, cream with a serif and rust,
everything centred, slogans.

## 7. Build it

- One file: all CSS and JS inline. Only Google Fonts may load from outside, and the page must still read well
  without them.
- About 250 to 450 lines. Flat CSS, short class names. Script, if any, last in `<body>`, wrapped in `{ }`.
- Open `<style>` with a five-line comment, then build exactly that:
  `IDEA / PICTURE / COLOUR / TYPE / LAYOUT`.
- Start from:

```css
:root{color-scheme:light dark;--bg:light-dark(#...,#...);--ink:light-dark(#...,#...);--accent:#...}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:17px/1.55 "TextFont",system-ui,sans-serif;overflow-x:clip}
.band{padding:clamp(28px,4vw,64px) max(5vw,16px)}
.wrap{max-width:1200px;margin:0 auto}
svg{display:block;width:100%;height:auto}
svg text{paint-order:stroke;stroke:var(--bg);stroke-width:4px;stroke-linejoin:round}
@media (prefers-reduced-motion:reduce){*{animation:none!important}}
```

- Add `<meta name="viewport" content="width=device-width, initial-scale=1">` and a short `<title>`.
- Save to `eli5/<short-topic-slug>.html` in the open workspace (create the folder). With no workspace open,
  save to the Desktop.

## 8. Look once, fix once

- If you have a browser or screenshot tool, open the file at 1280px and 390px wide, in light and in dark.
  Check: the big picture fills its box; no label overlaps a shape edge, a line or another label; nothing
  scrolls sideways; every step has its drawing; at 390px no label on a drawing is smaller than 13px; body
  text is 17px in every band. Fix everything you found in one pass.
- Then open the page for the user: macOS `open <file>`, Windows `start "" "<file>"`, Linux `xdg-open <file>`.
- Reply with one sentence: what the page explains, and the file path.
