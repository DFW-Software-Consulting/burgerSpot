# Site overview

The Burger Spot is a demo restaurant site for a fictional Dallas burger place, made by DFW Software Consulting. Plain HTML, CSS and JavaScript: no build step, no dependencies, no backend. See [README.md](../../README.md) and [style-guide.md](../../style-guide.md).

## Layout

- `index.html`: the single page. Icons are an inline SVG sprite at the top of `<body>` (no icon font or CDN script). Fonts come from Google Fonts links in the head.
- `assets/css/style.css`: styles and design tokens in `:root`.
- `assets/js/script.js`: all behaviour.
- `assets/images/`: photos and illustrations. `assets/displayImage/`: the preview screenshot used in the README.
- `.vscode/settings.json`: Live Server port only.

## Behaviour in `assets/js/script.js`

Commented sections, in order: mobile nav, header, back-to-top and sticky action bar on scroll, scroll reveal (`[data-reveal]`), nav link highlight, animated delivery rider tied to scroll (`[data-delivery-boy]`), menu filter and search, search overlay, toast notices, demo forms.

- Elements are found through `data-*` attributes (`data-menu-item`, `data-filter`, `data-search-*`, `data-toast`). Keep HTML and script in sync when renaming.
- The menu filter keeps state in `menuState` (`category`, `query`). Search matches only dish name, description and category, using a precomputed `searchText` map, so prices and button labels never match.
- "Order Now" buttons and forms are demos: they validate and show a toast or message, and send nothing.
- Reduced-motion preference is honoured (`reduceMotion`). All new motion follows the same rule: CSS motion sits behind `prefers-reduced-motion` queries, JS motion checks `reduceMotion`.
- Scroll reveal: `[data-reveal]` elements below the fold get `.reveal` (hidden) from the script and `.is-in` when seen. The hidden state exists only once JS added the class, so with JS off, with reduced motion, or without `IntersectionObserver` everything stays visible. New content blocks can opt in with `data-reveal`. Once the reveal transition ends (or after 1.2s), the script removes `.reveal`, `.is-in` and `--reveal-delay` so the element returns to its own styles (card hover lift, shadow transitions). Print CSS forces everything visible.
- Breakpoints worth knowing: the footer CTA band and the contact section (Find us / Reserve a table) stack below 992px and go side by side from 992px. The action bar and its back-to-top/toast/footer offsets apply below 768px only.
- Below 768px the `.footer-bottom` bottom padding must clear both the action bar and the back-to-top button above it: bar height (`--action-bar-h`, 66px) + the button's 14px offset + its 48px height + a 16px gap (78px in total beyond the bar), plus `env(safe-area-inset-bottom)`. If the bar height, the button's offset or its size changes, change that padding with it (the toast offset uses the same 78px).
- Sticky action bar (`[data-action-bar]`, Menu / Hours & Location / Order Now, below 768px only): `onScrollState` adds `.active` after 420px of scroll. While active, CSS lifts the back-to-top button and toast above it (`.action-bar.active ~ ...`). Its Order Now button uses `data-demo-order`, so it shows the same demo toast.
- No-JS fallback: a one-line inline script at the top of `<head>` adds `js` to `<html>` before the stylesheet loads, so JS users never see a flash. The solid header (white background, dark text, shadow) is the default and the no-JS look; the transparent white-on-hero header applies only to `.js .header:not(.active)`. With `html:not(.js)` the search button and mobile menu toggle are hidden (they need JS), below 768px the action bar (Menu and Hours & Location only; the script-only Order Now item is hidden) is shown permanently, and the back-to-top link is shown permanently at every width (lifted above the action bar below 768px), instead of waiting for the scroll class. The `<script src>` tag for `script.js` has an `onerror` that removes `js`, so a failed script load gets the same fallback. Without JS the demo forms submit as a plain GET back to the same page (no error page), and the Order Now buttons do nothing. New header styles for the scrolled state must also cover `html:not(.js) .header`.
- Menu search matches `.card-title`, `.card-text` and `.category` inside each `[data-menu-item]`. Do not add those classes to new elements inside a menu item.

## Page structure and design layer

Sections keep their ids and order: hero, ticker strip (decorative, `aria-hidden`), promo, about, menu (`#food-menu`) with a CTA band after the list, CTA, delivery, reviews (`#reviews`, dark) with a CTA band, specials, crew, blog (`#blog`), contact (`#contact`, `#reservation`), footer with a CTA band. The hero carries the first existing review (Marcus T.) as a proof card; no new reviews, ratings, counts or claims were added, and every new line of copy is framing only.

CSS layers in `assets/css/style.css`: base styles and breakpoints, then a `#POLISH` block (ticker, dark review section, CTA bands, action bar, hover states, reveal), then the reduced-motion and motion blocks at the end. The polish block is placed after the breakpoints on purpose so it can refine them.

Dark sections (hero, CTA, reviews, footer band) set `--focus-color` to white. Wave dividers between sections use `shape-white.png` / `shape-grey.png`, whose colour must match the next section; the reviews section draws its own white top wave and the contact section drops its bottom wave because the next block is dark.

## Design tokens

`style-guide.md` documents the `:root` variables and says to keep the two in sync. Contrast rules from it: saffron surfaces carry ink text, orange text on light surfaces must use `--burnt-orange`, white text only on `--cinnabar` or ink. Update both files when changing a colour or adding a token. The derived tokens (gradients, glows, deep ink) and the new type, shadow, transition and layout tokens are documented there too.

## Running and deploying

- Open `index.html` or run `python3 -m http.server 8000`. All paths are relative so it works under a repository sub-path.
- Fonts come from Google Fonts (Rubik 400 to 900). Headless Chrome in a locked-down environment may not reach Google Fonts and the render-blocking stylesheet can stall page load; for screenshots, use a scratch copy that points at local font files.
- Published as a static site by GitHub Pages. No CI, lint or tests.

## Conventions and gotchas

- The page is marked `noindex` because the business is fictional. Keep names, addresses, prices and 555-01xx phone numbers fictional.
- The site started from a free third-party template; a past fix removed baked-in third-party brand text from an image (commit 11532c1). Check new images for third-party branding.
- Work goes through pull requests into `main`.
