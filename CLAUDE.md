# neja.si

Neja Česnik's personal website. One static page: `index.html` (HTML, CSS and JS in one file, no build step), plus `404.html`. `og-image.png` is the link-preview image and must be served at https://neja.si/og-image.png. Deploy by pushing `main` (remote: git@github.com:neces/neja.git).

## Concept
Five cat-eye nails, one per colour. Each nail is a chapter (tab) of the site. The cursor is a magnet: only while it's over the nail card, a small horseshoe magnet follows it and the shimmer line on each nail slides toward it, like real cat-eye polish. Off the card, the nails rest with a still line of light. These are Neja's real nails, not press-ons: never use "press-on" wording.

Don't over-explain the magnet. Part of the joy is discovering it. The only nudge is "go on, pick one" on the nail card.

## Palette
- Periwinkle #8F97D6: no. 1, the day job
- Chartreuse #BBBE0D: no. 2, freelance
- Tyrian purple #66023C: no. 3, things I'm making
- Butter cream #F1E6C8: no. 4, elsewhere (travel, Notes and Nightcaps, @nejawonders)
- Espresso brown #3C2A21: no. 5, say hiya (contact)

Background: dark gradient with a periwinkle glow top left and a Tyrian purple glow on the right, plus grain, on a fixed layer behind the page.

## Style
A sibling to reading.neja.si (The Long Nights) and swoonlist.neja.si: Pinyon Script for the name, Cormorant Garamond for everything else, spaced small-caps labels, paper cards, dashed stitching, silver star charm on the selected nail, ✦ as the list bullet and accent symbol.

Paper textures are subtle and differ per card: the nail card has a fine grain, the intro note has a few flecks, project tiles have faint writing-paper lines, and the big chapter cards have no texture. Neja found stronger textures too much.

Switching chapters crossfades: the old card fades and lifts out, the new one drifts up and settles, and the container height glides (the `swap()` function). Reduced motion switches instantly.

## Copy decisions
- Eyebrow: "Edinburgh-based, curiosity-led"
- Under the name: "product software engineer · building the things i wish existed" (lowercase i on purpose)
- "✦ Available for freelance projects" under the tagline opens the freelance card
- "Say hiya" luggage tag, top right, with no symbol on it
- Intro note beside the nails, labelled "hiya"
- Role: product software engineer at Auros (previously UserTesting)
- Email: hiya@neja.si
- Footer: "Neja Česnik · neja.si", plus LinkedIn, Instagram and email
- Projects, in order: The Long Nights, Edinout (spelled like that), Swoonlist, Mi cuaderno de español, Nudge. Don't describe side projects as "small".
- Travel stamps: Edinburgh (home), Mexico City, Puebla, Taxco, San Cristóbal, Palenque, Mérida, Bacalar. Each gets a random ink colour on load, never the same as its neighbour.
- Neja dislikes: "I'm all ears", "maker of small useful things", hostel mentions, a "next on the list" travel wishlist, postmark stamps.

## Where things live in index.html
- Nails: the `N` array in the script (colours, shine, rotation, labels)
- Tech list, projects and stamps: arrays in the script, rendered with map()
- Panels: `<section class="panel" id="p1">` to `p5`; the URL hash (#work, #freelance, #making, #elsewhere, #hello) opens one
- On phones the per-nail labels hide and a single caption (`#picked`) shows the selected nail; tapping a nail scrolls to its card
- Magnet effect: the `frame()` loop at the end of the script; CSS custom properties --a, --p, --bw, --o drive the `.eye` and `.core` layers
- 404 page: `404.html`, served by Vercel for unknown URLs. A bare, unpainted nail on the note, and the five nails as links to `/#work` etc. It is standalone, so changes to the nails, magnet or footer in index.html need copying over
