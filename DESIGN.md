# Cildime — DESIGN.md

## Brand overview
Cildime sells two original skincare serums (C Vitamini Aydınlatıcı, Purifying Arındırıcı) and bundles of them, to women and men in Türkiye, mostly arriving from Instagram/TikTok ads on a phone. Payment is cash/card on delivery (Releasit COD form on the cart page). Buyers should feel: "this is real, it's cheap enough, I pay only when it arrives, and I can order in 10 seconds."

## Design thesis
A one-product conversion store: the offer is the hero — pick a pack, pay at the door — and everything below only removes doubt.

## Colors
| Name | Value | Token / setting | Role |
| --- | --- | --- | --- |
| Deep green | #0F4C3A | colors_accent_1 / accent-1 | Brand, primary buttons, hero surface, footer |
| Ink | #222B26 | colors_text | Body text on light surfaces |
| Paper | #F7F4EE | colors_background_1 / background-1 | Default page surface |
| Mint | #DDE8DF | colors_background_2 / background-2 | Alternate band surface |
| Citrus | #F2A65A | section setting `accent` on Cildime offer | Punctuation only: savings tag, "most chosen" ribbon. Always dark text (#3A1F05) on it |
| White | #FFFFFF | solid button labels | Text on deep green |

Rules: green dominates, paper is the canvas, citrus appears at most twice per screen. Text on green is white or paper (contrast > 9:1).

## Typography
- Headings: Poppins 700 (type_header_font poppins_n7), heading_scale 130. Fallback: sans-serif. Line-height 1.05–1.15, sentence case, letter-spacing -0.01em on display sizes.
- Body: Harmonia Sans 400 (type_body_font). Fallback: sans-serif. 1.5 line-height, 15–17px.
- Prices: heading font, 700. Compare-at price body font, struck, 70% opacity.
- No italics for emphasis (legacy `<em>` in headings is rendered upright in green by the offer section).

## Spacing and composition
- Page width 1400px (settings.page_width). Section vertical padding 48–72px desktop, 32–48px mobile.
- Radii: buttons 6px, cards 12px, offer panel 20px, media 12–20px.
- Shadows: only on the offer panel (0 20px 60px rgba(0,0,0,.25) on green).
- Homepage lineup: Offer hero → Serum chooser → What's inside (brand imagery) → FAQ → Risk-free guarantee. Nothing else.

## Components
- Primary button: deep green fill, white label, 6px radius, min-height 52px, full width on mobile.
- Offer card (radio): paper surface, 2px border rgba(ink,.12); checked = 2px deep green border + mint tint; shows thumbnail, title, variant, price, compare-at, savings tag.
- Sticky buy bar (mobile, homepage): deep green, appears when the offer panel leaves the viewport, jumps back to it.
- Product sticky ATC: theme `sticky_atc` block on product templates.
- Header: logo left, main-menu, search/account/cart; announcement ticker in accent-1 above.
- Footer: accent-1, text + footer menu + email signup, legal links band.

## Dos and don'ts
- Do show price, compare-at price and "kapıda ödeme" next to every buy button.
- Do keep shipping copy identical everywhere and matching the real checkout rates.
- Don't add new trust bands; there is one (garanti) at the end of the homepage.
- Don't use fake reviews, invented customer photos or before/after claims.
- Don't use asset filenames for merchant imagery in new sections — use image_picker.

## Motion philosophy
Almost none: speed is the brand. Only the sticky buy bar slides in (transform, 200ms ease-out), disabled under prefers-reduced-motion.
