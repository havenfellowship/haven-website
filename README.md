# Haven Fellowship Church — website

Static single-page site for **havenfellowship.church** (Hội Thánh Haven), built to replace
the Squarespace site and run **free** on Cloudflare Pages (same pattern as Glory Games and
the HFC payment form).

## Structure
- `index.html` — the whole site (inline CSS + minimal JS). No build step.
- `img/` — all assets as `.webp` (pulled from the live Squarespace site, downscaled to 1500w).
  - `logo-white.webp` header/footer logo · `hero-group.webp` hero · `about.webp` About
  - `pastor-dan.webp` leadership portrait · `g02`–`g13` + `church-interior` gallery (13)
  - `favicon.png` generated brand mark
- Sections: Hero (Watch Live + mission) · About (bilingual EN/VN) · Our Story + Leadership ·
  Gallery (lightbox) · Plan Your Visit (service times + Google Map) · Footer (FB/YouTube/IG).

## Design tokens (from the live site)
- Brand periwinkle `#8da4c9`, deeper `#6e86b4` / `#56688f`; text `#4a4c4f`; light bg `#ededE8`
- Font: **Lexend** (Google Fonts)

## External links
- Watch Live → YouTube `@elevatecommunitychurch-hoi1153/streams`
- Facebook `/hoithanhhaven` · Instagram `/hoithanhhaven` · Google Maps (920 Central Dr, Bedford TX)

## Local preview
```
python3 -m http.server 8787
```
Then open http://localhost:8787 (paths are root-absolute, so it must be *served*, not opened as a file).

## Deploy (Cloudflare Pages)
- Build command: **none** · Output directory: **/** (root) · Framework preset: none
- Custom domain `havenfellowship.church` + `www` — added once the domain's DNS is on Cloudflare
  (nameserver switch at GoDaddy). Keep Google Workspace MX + Resend records intact.

## Content notes (differ slightly from the original — review)
- "Our Story": fixed an original typo "stead decline" → "steady decline".
- "Plan Your Visit": added one welcoming sentence ("Whether it's your first time…").
  Remove if you want a verbatim copy.
- No online-giving link and no contact form existed on the original; none added.
- A full EN/VN language toggle would need Vietnamese translations for all sections
  (the original only has VN for the About bullets + church name); not built.
