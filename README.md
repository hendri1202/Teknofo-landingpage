# Teknofo Landing Page

Static landing page for Teknofo — AI Product Studio.

## Preview locally

Use any static server, for example:

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173`.

## Files

- `index.html` — semantic landing page markup
- `styles.css` — responsive accessible visual system
- `script.js` — mobile nav toggle and dynamic footer year

## Accessibility notes

- Semantic sections with one main `h1`
- Keyboard-visible focus states
- Skip link for keyboard/screen reader users
- High-contrast dark palette targeting WCAG AA
- Native `details/summary` FAQ controls
- Reduced-motion media query included
- Decorative icons marked with `aria-hidden`
