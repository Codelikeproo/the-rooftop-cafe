# AGENTS.md

## Project Architecture

This is a zero-build static site — no framework, no bundler. Everything runs directly in the browser.

```
/
├── index.html       # Full cafe menu (self-contained: HTML + CSS + JS)
├── qr.html          # Dedicated printable/downloadable QR code page
├── netlify.toml     # Redirect: /qr → /qr.html (clean URL)
└── README.md
```

## Key Decisions

- **Single-file menu** (`index.html`): All styles and scripts are inline. This makes the menu portable and avoids any asset-loading complexity.
- **Hardcoded production URL in QR code**: Both `index.html` and `qr.html` use `https://starlit-biscochitos-d6e9e6.netlify.app/` as the QR target, so the QR works correctly whether you scan it from a print-out or from a dev environment.
- **localStorage persistence**: Menu edits made in edit mode are saved to `localStorage` under the key `rooftopCafeMenu`. This is intentional for a simple owner-operated menu — no backend needed.
- **No build step**: Adding `netlify.toml` only for the `/qr` clean-URL redirect; no build command is set.

## Coding Conventions

- Vanilla JS only — no frameworks, no imports
- CSS custom properties (`:root` variables) for the colour palette
- Edit mode toggled via `body.edit-mode` class + `contenteditable` attributes
- QR code generated via the CDN-loaded `QRCode` constructor (qrcodejs)
