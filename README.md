# GoSwift – Uganda's Video Marketplace

A modern, mobile-first video & image marketplace built for buyers, sellers, and affiliate marketers in Uganda.

**Pricing currency:** UGX (Ugandan Shilling)

---

## Features

### Discovery Feed
- Vertical TikTok/Reels-style product cards on mobile
- 3–4 column responsive grid on desktop
- Short promo videos with **muted autoplay** + tap-to-unmute
- High-resolution image carousels
- “Disappearing Promo” stories bar with live countdown timers
- Category filter pills + instant search

### Seller Actions (on every listing)
- **WhatsApp Chat** – pre-filled message with product title, price & link
- **Direct Call** – one-tap `tel:` link
- **Buy Safe** – simulated escrow checkout supporting MTN MoMo, Airtel Money & Card

### Affiliate System
- “Share & Earn” button on every product
- Generates unique referral URL with one-click copy
- Shows commission % and UGX earnings per sale
- Affiliate dashboard with clicks, conversions & payout tracking

### Seller Dashboard
- Upload product form (video/image preview, title, price, description, WhatsApp, category)
- 24-hour disappearing promo toggle
- Configurable affiliate commission rate

### Design
- Dark / Light theme toggle
- Color palette: Deep charcoal (`#111315`), Gold (`#F5B800`), Red (`#E63946`)
- Fully responsive, mobile-first

---

## Project Structure

```
goswift/
├── index.html          # Main application shell
├── css/
│   └── styles.css      # All styles (themes, layout, components)
├── js/
│   └── app.js          # Sample data, rendering, video logic, interactions
└── README.md
```

---

## Running the App

No build step required. Simply open `index.html` in a modern browser:

```bash
# Option 1 – open directly
open index.html

# Option 2 – local server (recommended for full video autoplay)
npx serve .
# or
python3 -m http.server 3000
```

Then visit `http://localhost:3000`

---

## Technical Notes

- **Vanilla HTML / CSS / JS** – zero dependencies
- Videos use Intersection Observer for:
  - Lazy loading (`data-src` → real `src` when near viewport)
  - Autoplay (muted) when ≥55% visible
  - Single active video at a time
- Sample product videos are loaded from Google’s public sample video bucket
- All interactive modals, filters, and affiliate link generation work client-side

---

## Browser Support

Chrome, Firefox, Safari, Edge (latest two versions).  
Video autoplay requires the video to be muted (standard browser policy).

---

Built for the Ugandan market · GoSwift 2026
