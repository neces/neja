# neja.si

Neja Cesnik's personal website. One static page: `index.html` (HTML, CSS and JS in one file, no build step). `og-image.png` is the link-preview image and must be served at https://neja.si/og-image.png.

## Concept
Five cat-eye nails, one per colour. Each nail is a chapter (tab) of the site. The cursor is a magnet: while it's over the nail card, the shimmer line on each nail slides toward it, like real cat-eye polish. Off the card, the nails rest with a still line of light. These are Neja's real nails, not press-ons: never use "press-on" wording.

## Palette
- Periwinkle #8F97D6: no. 1, the day job
- Chartreuse #BBBE0D: no. 2, freelance
- Tyrian purple #66023C: no. 3, things I'm making
- Butter cream #F1E6C8: no. 4, elsewhere (travel, Notes and Nightcaps, @nejawonders)
- Espresso brown #3C2A21: no. 5, say hiya (contact)

## Style
A sibling to reading.neja.si (The Long Nights) and swoonlist.neja.si: Pinyon Script for the name, Cormorant Garamond for everything else, spaced small-caps labels, paper cards on a warm blurred gradient with grain, dashed stitching, silver star charm, ✦ as the bullet and accent symbol.

## Copy decisions
- Eyebrow: "Edinburgh-based, curiosity-led"
- Role: product software engineer at Auros (previously UserTesting)
- Email: hiya@neja.si
- Footer: Neja Cesnik · neja.si, plus LinkedIn, Instagram and email
- Project order: The Long Nights, Edinout (spelled like that), Swoonlist, Mi cuaderno de español, Nudge
- Travel stamps get a random ink colour on each load

## Where things live in index.html
- Nails: the `N` array in the script (colours, shine, rotation, labels)
- Tech list, projects and stamps: arrays in the script, rendered with map()
- Panels: `<section class="panel" id="p1">` to `p5`; the URL hash (#work, #freelance, #making, #elsewhere, #hello) opens one
- Magnet effect: the `frame()` loop at the end of the script; CSS custom properties --a, --p, --bw, --o drive the `.eye` and `.core` layers
