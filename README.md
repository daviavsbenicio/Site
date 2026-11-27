# Aurelian

Single-page site for Aurelian, a Brazilian software house making games, moving images and digital systems.

Everything lives in `index.html`: markup, styles and script, with no build step and no dependencies beyond Google Fonts. Open it in a browser or serve the folder from any static host.

## What moves, and why

- **Opening:** the facade elevation in the hero draws itself, the headline rises word by word, dust drifts in the doorway light, and stars twinkle with an occasional shooting star. The scene shifts slightly with the pointer and scroll.
- **Reading:** headings rise in as they scroll into view, the manifesto and studio quote ink in word by word as you read, and the "single line" under the manifesto heading draws itself.
- **Method:** a rail fills as you scroll through the four stages (Sketch, Rule, Build, Tend), lighting each stage and drawing its glyph.
- **Details:** a header that hides on scroll down and returns on scroll up, with a reading-progress line and an active-section marker; a crafts marquee that follows your scroll speed and direction; cursor-lit discipline cards with glyphs that animate on hover; a tilting studio seal with a rotating ring; a full-screen mobile menu; an EN/PT language switch (remembered per visitor); a copy-to-clipboard contact address; and the current time in Brazil.

Visitors who set `prefers-reduced-motion` get the finished, static page with no movement. Without JavaScript, the page still shows all of its content.

## Before going live

The contact address `contato@aurelian.com.br` is a placeholder. Replace it in `index.html` (it appears in the contact section and the mobile menu).
