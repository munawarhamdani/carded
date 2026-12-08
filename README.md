# CARDED

**YOUR IDENTITY. ONE TAP.** — a static site served by GitHub Pages from the repository root.

```
index.html            page structure and content
css/styles.css        all styling (tokens, intro, card, sections, responsive)
js/main.js            intro, navigation, scroll effects, card slide/swipe, pointer polish
assets/emblem.svg     the angular red C emblem (standalone copy)
assets/favicon.svg    browser tab icon
assets/qr-placeholder.svg   DECORATIVE placeholder, not a scannable code
```

No build step. Open `index.html` through any static server (e.g. `python3 -m http.server`).

## Two logo treatments (keep them separate)

- **Header / footer:** the red C emblem only, via `<use href="#emblem">`, with "CARDED" as plain typography beside it.
- **Physical card (front):** the complete lockup — emblem, CARDED wordmark with red A, and the slogan — inside `.logo-full` in `index.html`.

## Things to swap later

| What | Where |
|---|---|
| Approved full-logo artwork on the card | Replace the contents of `.logo-full` (front face) with `<img src="assets/logo-full.svg" alt="CARDED — Your identity. One tap.">`. Add the file to `assets/`. |
| Real QR code | Replace `assets/qr-placeholder.svg` with the real QR once its destination exists. Until then it is a visual placeholder only. |
| Social accounts | The Instagram and TikTok links in `#contact` are temporary personal profiles. |
| WhatsApp number / email | Search `26771960894` and `munawarhamdani01@gmail.com` in `index.html`. |
| Prices | `#pricing` in `index.html`. Do not add fixed prices for services; they are quoted by scope. |

## Card interaction

`js/main.js` → `initCard()`. A single value `p` (0 = front, 1 = rear) drives the slide, the parallax inside each face and the UI state. Pointer events handle mouse, touch and pen; keyboard (← / →), the on-screen buttons and horizontal trackpad swipes also work. `touch-action: pan-y` keeps vertical page scrolling intact on mobile.

## Accessibility and performance

Honours `prefers-reduced-motion` (no intro, no parallax or tilt, instant card changes). The intro plays once per browser session and can be skipped with a click, Esc or Enter. Animation is limited to `transform`, `opacity` and `filter`.
