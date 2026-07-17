# Cliniva Dental Clinic — Website

A fast, mobile-first static website for Cliniva Dental Clinic (Sector 45, Gurgaon).
Pure HTML/CSS/JS — no frameworks, no build step, no backend. Host it anywhere for free.

## Pages

| File | Purpose |
|---|---|
| `index.html` | Home — hero, why-us, services preview, doctors, testimonials, FAQ, map |
| `services.html` | All 8 treatments with details and per-treatment WhatsApp CTAs |
| `about.html` | Clinic story, doctor profiles, facility highlights |
| `gallery.html` | Photo gallery with Clinic / Equipment / Smiles filter |
| `contact.html` | Contact details, opening hours, Google Map, booking CTAs |

Conversion features on every page: **"Call Now" button in the sticky navbar** (always visible, even on mobile) and a **floating WhatsApp button** (bottom-right) that opens a pre-filled appointment message.

## 🔴 Before going live — replace ALL placeholders

Everything below is dummy content. Search-and-replace across all `.html` files:

1. **Phone number** — replace every `+919876543210` (in `tel:` and `wa.me` links) and the displayed `+91 98765 43210` with the clinic's real number. The WhatsApp number must have WhatsApp Business installed.
2. **Address** — replace `SCO 12, First Floor, Sector 45 Market, Gurugram, Haryana 122003` everywhere (footer, contact page, JSON-LD schema in `index.html` and `contact.html`).
3. **Email** — replace `hello@clinivadental.in`.
4. **Domain** — replace `https://www.clinivadental.in/` in meta tags, JSON-LD, `sitemap.xml` and `robots.txt` with the real domain.
5. **Doctor names/bios** — `Dr. Ananya Sharma` and `Dr. Rohit Verma` are placeholders; update names, qualifications and bios (home + about pages).
6. **Stats & testimonials** — years of experience, patient count, rating and all four reviews are illustrative; replace with real, client-approved ones (never fabricate reviews on a live site).
7. **Images** — every `<div class="img-ph" data-label="Replace: …">` block is a labelled placeholder. Swap each for a real `<img>` tag, e.g.:
   ```html
   <img src="images/reception.jpg" alt="Cliniva Dental Clinic reception" loading="lazy">
   ```
   Compress photos first (e.g. squoosh.app, export ~1200px wide WebP/JPEG).
8. **Google Map** — replace the iframe `q=` query on `index.html` and `contact.html` with the clinic's exact Google Maps location (Share → Embed a map).
9. **Opening hours** — currently Mon–Sat 10–8, Sun 10–2; update in the footer, contact page, and both JSON-LD blocks.
10. **Geo coordinates** — update `latitude`/`longitude` in the JSON-LD to the clinic's actual pin.

## Run locally

```bash
cd cliniva-dental
python3 -m http.server 8080
# open http://localhost:8080
```

## Deploy (free options)

- **Netlify**: drag-and-drop the `cliniva-dental` folder at app.netlify.com — done.
- **Vercel**: `vercel` CLI in this folder, or import the repo and set the root directory to `cliniva-dental`.
- **GitHub Pages**: push this folder as the repo root (or use a `docs/` folder) and enable Pages.

Then point the client's custom domain (e.g. `clinivadental.in`, ~₹800/yr) at the host — both Netlify and Vercel give free HTTPS automatically.

## Boost inquiries after launch (tell the client)

1. **Google Business Profile** — create/claim it, add the website link, photos and services. For a local clinic this drives more calls than the website itself.
2. Add the website link to the clinic's Instagram/Facebook bio and WhatsApp Business profile.
3. Ask happy patients for Google reviews — the 4.9★ badge on the site should match reality.
4. Submit `sitemap.xml` in Google Search Console after the domain is live.

## Customising the look

All brand colours are CSS variables at the top of `css/style.css` (`--primary`, `--accent`, etc.) — change them once to re-theme the whole site.
