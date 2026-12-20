# Cildime — DESIGN.md

## Brand overview
Cildime sells two original skincare serums (C Vitamini Aydınlatıcı, Purifying Arındırıcı) and bundles of them in Türkiye. Buyers arrive mostly from Instagram/TikTok ads on a phone and pay at the door (Releasit COD form on the cart page). The site should stop the scroll like a campaign poster, then make buying a pack take seconds.

## Design thesis
A campaign magazine you can buy from: giant condensed headlines, lemon-and-ink pages, chunky black-outlined cards — and the pack picker is always the loudest thing on the page.

## Colors
| Name | Value | Token / setting | Role |
| --- | --- | --- | --- |
| Ink | #121212 | colors_text, colors_accent_1 / accent-1 | Text, primary buttons, outlines, footer, announcement |
| Paper | #FFFEF6 | colors_background_1 / background-1 | Default page surface |
| Lemon | #F3EE5B | colors_background_2 / background-2 | Hero, alternate bands, selected state |
| Violet | #5B2EE8 | colors_accent_2 / accent-2 | Punctuation: headline accent, ribbons, "Kargo bedava" chip, focus ring. White text on it |
| Lilac | #C9B8FF | section colors only | Secondary band and tiles, always ink text |
| White | #FFFFFF | solid button labels | Text on ink / violet |
Rules: ink on lemon/paper/lilac; white on ink/violet. Never violet text on ink. Lemon text only on ink.

## Typography
- Display: Anton 400 (type_header_font anton_n4), heading_scale 140, UPPERCASE via cildime-cards.css, line-height ~0.98 (Turkish İ/Ö dots need room), fallback sans-serif.
- Body: Harmonia Sans 400/600/800 (type_body_font). 15–18px, 1.45 line-height.
- Buttons and labels: body font 800, uppercase, +0.04em tracking.
- Prices: Anton, ink.

## Spacing and composition
- Page width 1400px. Section padding 56–72px desktop, ~60% of that on mobile.
- Radii: buttons pill (40), cards/media 18px, offer panel 20px.
- Outlines: 2–3px solid ink on cards, tiles, offer panel, hero image.
- Shadows: hard offset only (6–10px 6–10px 0 ink). No soft blur shadows.
- Homepage lineup: Offer hero (lemon) → Ink ticker → Magazine collage → Formül → SSS → Lilac ticker → Sıfır riskle dene.

## Components
- Primary button: ink pill, white uppercase label, min-height 52–60px.
- Offer option card: white, 2px ink outline; hover/checked = lemon fill + 4px hard shadow.
- Magazine tile (cildime-magazine): full-bleed product photo, outlined label plate with Anton headline, price, "İncele" pill. Sizes: large (7/12, 2 rows), small (5/12), wide (12/12).
- Ticker band (cildime-ticker): Anton uppercase marquee with pause button; stops under prefers-reduced-motion.
- Product cards: theme card with uppercase titles; one "Sepete ekle" button (Releasit button hidden in cards).
- Header: paper background, ink nav, ink announcement bar. Footer: ink.

## Dos and don'ts
- Do keep price, compare-at price, "Kapıda öde" and the 500 TL free-shipping rule next to every buy button.
- Do use real product imagery only; no stock people, no fake UGC, no before/after.
- Don't use soft drop shadows, gradients or beige.
- Don't put more than one lemon and one lilac band on the same screen.
- Don't use italics; emphasis = violet color or weight.

## Motion philosophy
Loud type, quiet motion: tickers scroll slowly with a pause button, cards nudge 2px on hover, the mobile buy bar slides up. Everything stops under prefers-reduced-motion.
