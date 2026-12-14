# Custom HTML & CSS Authoring Guide for Tali

Build a bespoke wedding website as a single HTML document (up to 300 KB) while Tali runs the working RSVP, gift registry, cash gifts page, day-of guest app, seating chart, photo gallery and Apple Wallet passes underneath.

## 1. Tali Link Hooks (never build your own RSVP form)

Custom pages run inside a strict sandbox without JavaScript or HTML forms, so guests interact with Tali's live backend through four special anchor links. Style them however you like:

- `<a href="tali:rsvp">RSVP</a>` — Opens Tali's working party-aware RSVP modal directly over the page (no reload).
- `<a href="tali:registry">Gift Registry</a>` — Opens the couple's gift registry page (when `get_wedding` returns `hasRegistry: true`).
- `<a href="tali:gifts">Cash Gifts</a>` — Opens the couple's GCash, Maya and bank QR page (when `get_wedding` returns `hasCashGifts: true`).
- `<a href="tali:day-of">Wedding Day App</a>` — Optional link to the day-of table finder, live program and photo gallery.

**Bottom bar behavior:** Any active link (`tali:rsvp`, plus `tali:registry` if `hasRegistry`, plus `tali:gifts` if `hasCashGifts`) not placed in your HTML is automatically shown in a clean bottom bar (~56 px + safe-area inset). When your page places every active link itself, no bottom bar appears.

## 2. What Works (HTML & CSS)

- Full HTML5 document with `<meta charset="utf-8">` and `<meta name="viewport" content="width=device-width, initial-scale=1">`.
- CSS inside `<style>` and inline `style="..."`: Grid, Flexbox, custom properties, `clamp()`, `aspect-ratio`, `backdrop-filter`.
- Google Fonts (`https://fonts.googleapis.com` / `https://fonts.gstatic.com`).
- CSS-only motion & interactivity: `@keyframes`, `transition`, `:hover`, `:focus-visible`, `animation-timeline: view()`, `<details>/<summary>`, `#anchor` links.
- Always include `@media (prefers-reduced-motion: reduce)` calming animations and transitions.
- Inline SVG ornaments & dividers.
- External `https://` links (Google Maps, Waze, hotels) open automatically in a new tab.

## 3. What Is Stripped & Blocked (Sandbox & CSP)

- `<script>` blocks and inline `on*=` handlers.
- `<form>`, `<input>`, `<button>`, `<select>`, `<textarea>`.
- `<iframe>`, `<object>`, `<embed>`.
- External stylesheets other than Google Fonts.
- External image/video URLs (`https://...` in `src`, `srcset`, or CSS `url()`). Upload photos via `start_upload` and use the returned Tali `imageUrl`.

## 4. Photo Upload Flow

1. Call `start_upload` with `fileName`, `contentType` (`image/jpeg`, `image/png`, or `image/webp`), and exact byte size `contentLength` (max 15 MB).
2. Upload via HTTP PUT to `uploadUrl`:
   ```bash
   curl --upload-file photo.jpg -H "Content-Type: image/jpeg" "<uploadUrl>"
   ```
3. Reference the returned `imageUrl` in `<img src="..." alt="...">`.

## 5. Verification Before Publishing

1. Save draft with `save_custom_site`.
2. Run `check_custom_site` and fix every entry in `removed` and `notes`.
3. Share `previewUrl` from `get_custom_site` so the couple reviews phone and desktop previews.
4. Call `publish_custom_site` only after the couple explicitly says yes.
