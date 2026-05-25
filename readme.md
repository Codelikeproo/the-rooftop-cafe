# The Roof Top Cafe — Digital Menu

A beautiful, fully interactive digital menu for The Roof Top Cafe, deployable as a static site on Netlify.

## Key Technologies

- Pure HTML5 with embedded CSS3 and vanilla JavaScript — no build step required
- [QRCode.js](https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js) for QR code generation
- Google Fonts (Cormorant Garamond + DM Sans)
- Netlify static hosting

## Pages

| Path | Description |
|------|-------------|
| `/` | Full interactive menu with category filters, edit mode, and QR code modal |
| `/qr` | Dedicated printable QR code page for table cards |

## Running Locally

Open `index.html` directly in a browser — no server required. Or use the Netlify CLI:

```bash
netlify dev
```

The site runs at `http://localhost:8888`.

## Features

- **View mode**: Customers browse the full menu with category pill navigation
- **Edit mode**: Staff click "Edit Menu" to update item names, prices, and descriptions inline
- **Save**: Changes persist to `localStorage`
- **QR Code**: The "Get QR Code" button generates a scannable QR linking to the live public URL. Visit `/qr` for a dedicated printable QR card
