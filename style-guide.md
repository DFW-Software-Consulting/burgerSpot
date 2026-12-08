# The Burger Spot Style Guide

Design tokens mirror the `:root` variables in `assets/css/style.css`. Keep the two in sync.

## Fonts

Google Fonts, loaded in `index.html` (preconnect + `display=swap`). Icons are an inline SVG sprite at the top of `<body>`, so there is no icon-font or CDN script.

``` html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link
  href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;500&family=Rubik:wght@400;500;600;700;800;900&family=Shadows+Into+Light&display=swap"
  rel="stylesheet">
```

---

## Colors

Rule of thumb: saffron surfaces always carry ink text (9.1:1; this includes the saffron gradient buttons, 7.2:1 at the darkest end). Orange used as text on light surfaces must be `--burnt-orange` (5.3:1 or better). White text only on `--cinnabar` or ink (including the deep ink surfaces below). On dark sections (hero, CTA, reviews, footer band) eyebrows and highlighted words use `--deep-saffron` (5.1:1 or better on those backgrounds); `--ketchup-bright` is for decoration on ink only, never text.

``` css
--rich-black-fogra-29: hsl(210, 26%, 7%);   /* ink */
--champagne-pink_20: hsla(23, 61%, 86%, 0.2);
--independence_30: hsla(245, 17%, 29%, 0.3);
--gray-x-11-gray: hsl(0, 0%, 73%);
--champagne-pink: hsl(23, 61%, 86%);
--spanish-gray: hsl(0, 0%, 46%);            /* placeholders, 4.6:1 */
--sonic-silver: hsl(0, 0%, 33%);            /* body copy, 7.5:1 */
--deep-saffron: hsl(34, 100%, 56%);         /* brand accent */
--dark-orange: hsl(26, 100%, 56%);
--burnt-orange: hsl(22, 90%, 36%);          /* NEW: accent text on light, 5.7:1 */
--desert-sand: hsl(23, 49%, 85%);
--isabelline: hsl(38, 44%, 96%);            /* warm alt surface */
--gainsboro: hsl(0, 0%, 87%);
--tangerine: hsl(31, 84%, 50%);
--cinnabar: hsl(3, 76%, 42%);               /* ketchup red, white text 6.2:1 */
--black_95: hsla(0, 0%, 0%, 0.95);
--cultured: hsl(0, 0%, 91%);
--white: hsl(0, 0%, 100%);
--black: hsl(0, 0%, 0%);
--onyx: hsl(0, 0%, 27%);
--success: hsl(145, 63%, 24%);
--success-bg: hsl(145, 55%, 94%);
--error: hsl(3, 76%, 40%);

/* derived: deeper surfaces, gradients and glows built from the palette above */
--burgundy: hsl(355, 70%, 20%);             /* hero and CTA base behind the photo texture */
--ink-deep: hsl(350, 42%, 8%);              /* warm near-black: ticker, action bar, dark sections */
--ketchup-bright: hsl(3, 82%, 52%);         /* decorative accents on ink only (ticker diamonds, hero dot) */
--glow-saffron: hsla(34, 100%, 56%, 0.5);
--gradient-saffron: linear-gradient(135deg, hsl(42, 100%, 62%) 0%, hsl(34, 100%, 56%) 45%, hsl(26, 100%, 54%) 100%);
--gradient-ember: linear-gradient(160deg, hsl(355, 62%, 22%) 0%, hsl(352, 50%, 12%) 55%, hsl(350, 42%, 8%) 100%);
--gradient-warm-text: linear-gradient(100deg, hsl(3, 76%, 42%) 5%, hsl(22, 90%, 36%) 95%);   /* highlighted words on light surfaces */
```

Where the gradients are used:

- `--gradient-saffron`: primary buttons (ink text), the hero and dark-section highlighted words, eyebrow bars, card hover accent, action-bar Order button.
- `--gradient-ember` plus saffron / ketchup radial glows: the reviews section, the footer CTA band, avatars.
- `--gradient-warm-text`: the `<span class="span">` words in section titles on light surfaces (both ends at least 5.2:1 on `--isabelline` and white, so they also clear the 3:1 large-text bar). A saffron squiggle underline is drawn under each highlighted word.

## Typography

Fluid sizes (`clamp`) replace the old per-breakpoint overrides.

``` css
--ff-shadows-into-light: 'Shadows Into Light', cursive;   /* hero eyebrow only */
--ff-roboto: 'Roboto', system-ui, -apple-system, 'Segoe UI', sans-serif;
--ff-rubik: 'Rubik', 'Roboto', system-ui, sans-serif;

--fs-hero: clamp(4.6rem, 2.2rem + 7.6vw, 8rem);
--fs-1: clamp(3.4rem, 2.2rem + 3.4vw, 5.6rem);
--fs-2: clamp(2.2rem, 1.9rem + 1vw, 2.8rem);
--fs-3: 1.9rem;
--fs-4: 1.5rem;
--fs-5: 1.3rem;

--fw-500: 500;
--fw-600: 600;
--fw-700: 700;
--fw-800: 800;   /* hero and section headings (h1 and h2), prices, ticker */
--fw-900: 900;   /* loaded with the font link, reserved for future use */
```

Display headings are Rubik 800 with tight tracking (`-0.035em` to `-0.045em`) and a line height near 1. Eyebrows (`.section-subtitle`) are small uppercase Rubik with a saffron bar on each side. `--ff-shadows-into-light` is still used only for the hero eyebrow pill.

## Spacing and shape

``` css
--section-padding: clamp(64px, 6vw + 32px, 120px);
--gutter: 20px;
--radius-1: 10px;   /* buttons, inputs */
--radius-2: 18px;   /* cards */
```

## Shadow

``` css
--shadow-1: 0 2px 8px hsla(0, 0%, 0%, 0.14);
--shadow-2: 0 2px 4px hsla(210, 26%, 7%, 0.06), 0 8px 24px hsla(210, 26%, 7%, 0.08);
--shadow-3: 0 4px 8px hsla(210, 26%, 7%, 0.08), 0 18px 40px hsla(210, 26%, 7%, 0.16);
--shadow-4: 0 10px 20px hsla(210, 26%, 7%, 0.1), 0 34px 64px hsla(210, 26%, 7%, 0.22);   /* review cards, hovered specials */
--shadow-glow: 0 12px 28px -8px hsla(30, 100%, 50%, 0.65);                              /* primary buttons */
```

## Transition

``` css
--transition-1: 0.25s ease;
--transition-2: 0.5s ease;
--transition-3: 0.8s cubic-bezier(0.2, 0.7, 0.2, 1);   /* scroll reveal, image zoom on hover */
```

All motion is disabled under `prefers-reduced-motion: reduce`: hero float, badge pulse, hero eyebrow dot pulse, the CSS ticker strip (it becomes a static wrapped row), scroll reveal, hover lift and image zoom on cards and buttons, the running footer rider and the delivery-rider scroll slide.

Scroll reveal is progressive enhancement: `script.js` adds `.reveal` (hidden start state) only to `[data-reveal]` elements that are below the fold, and only when `IntersectionObserver` exists and reduced motion is off. `.is-in` is added when they enter the viewport. With JS off, with reduced motion, or for anything already on screen at load, content is simply visible.

## Layout

``` css
--action-bar-h: 66px;   /* sticky mobile action bar (below 768px); back-to-top and toasts lift above it while it shows */
```

## Focus

``` css
--focus-color: var(--rich-black-fogra-29);   /* swapped to white on dark surfaces */
```

Every `:focus-visible` gets a 3px outline in `--focus-color`.

## Clip path

``` css
--clip-path-1: polygon(0 40%, 100% 0%, 100% 100%, 0 100%);
--clip-path-2: polygon(0 0%, 100% 0%, 100% 100%, 0 100%);
```

## Breakpoints

Mobile first. Layout steps at 520, 550, 768, 992 and 1200px. Checked at 360, 768 and 1280px.
