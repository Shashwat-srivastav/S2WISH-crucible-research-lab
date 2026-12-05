# S²WISH Manga Editorial Redesign

A static-site redesign of the uploaded S²WISH Crucible Research Labs page. The visual language uses warm paper, black manga-style linework, cyan energy strokes, restrained orange/blue marks, asymmetrical editorial panels and original generated research artwork.

The supplied official S²WISH brand sheet is incorporated as a transparent ink-and-gold lockup in the paper header, a warm-white-and-gold lockup in the dark footer, and an emblem-only favicon. The approved rightmost emblem/wordmark variant is used to avoid introducing a competing logo treatment.

## Run locally

Open `index.html` in a browser, or serve this folder with any static web server. Keep `assets/` beside `index.html`.

## Deploy

For GitHub Pages, upload the **contents of this folder** to the repository's publishing root (or copy the folder contents into the configured Pages directory). Do not upload only `index.html`; it references `assets/s2wish-manga-hero.webp`.

## Included

- `index.html` — redesigned page
- `assets/s2wish-manga-hero.webp` — original generated hero artwork, compressed for the web
- `assets/s2wish-official-lockup-light.png` — supplied S²WISH logo adapted for the light paper header
- `assets/s2wish-official-lockup-dark.png` — matching light-on-dark lockup for the footer
- `assets/s2wish-official-mark.png` — emblem-only favicon asset

## Preserved functionality

- All 12 Proof Vault records, category assignments and outbound evidence links
- One-record-at-a-time Proof Vault reader with previous/next controls
- PAIEC simulator sliders, calculations, output IDs and singularity warning
- PAIEC BibTeX copy action, with a clipboard fallback
- Official S²WISH brand lockup in header/footer, brand favicon, research, GitHub, LinkedIn, OpenReview, partner and collaborator links
- Responsive navigation menu

## Dependencies

The uploaded source already used Tailwind's browser CDN. This implementation retains that static-page approach and additionally loads Google Fonts and GSAP/ScrollTrigger from CDNs. Those resources require a network connection. The hero artwork itself is bundled locally. When GSAP cannot load, the page falls back to a lightweight IntersectionObserver reveal; the content and controls still work.

## Source preservation

No research claims, artifact descriptions, data-category assignments, simulator formulae or evidence URLs were intentionally rewritten. The original uploaded HTML is separately available as `S2WISH_index_original_backup.html`.


## Logo visibility / standalone deployment

The standalone `index.html` embeds the official light and dark S²WISH logo lockups, favicon mark, and manga hero artwork as data URLs. It therefore does not require the `assets/` folder for those images to appear. The ZIP also includes the original PNG/WebP assets in `assets/` for editing and reuse. Upload the ZIP contents together when deploying the full site.

## Proof Vault artwork

Each of the 12 Proof Vault records now has its own manga-style illustration in `assets/vault/` in both WebP (runtime) and PNG (editable/high-quality source) formats. The illustrations were cropped from a single consistent 4×3 comic sheet to keep the linework, paper texture, cyan energy strokes and orange accents visually coherent. Artwork contains no generated project titles; all titles, publication details and evidence links remain authored in the HTML.

- `01-paiec` — Bayesian benchmark evaluation
- `02-abides-native` — C++20 market simulator / limit order book
- `03-avenir-hku` — live-capital quantitative trading
- `04-itu-water-quality` — satellite water-quality sensing
- `05-icip-sar-rfi` — Sentinel-1 SAR interference
- `06-worldquant-alpha` — quantitative alpha signals
- `07-veckit-geometry` — rotation-invariant point-cloud geometry
- `08-cyberforge` — AST security analysis and fuzzing
- `09-realpde-piv` — particle image velocimetry / fluid flow
- `10-falling-walls` — multilingual information integrity
- `11-neuroimaging` — neuroimaging and academic research
- `12-land-it-agents` — multi-agent document workflow

The standalone `S2WISH_Manga_Redesign_index.html` also embeds the 12 WebP files as data URLs. The regular `index.html` expects the complete `assets/` folder beside it.
## Contact and collaborator correction

The collaborator card lists Divyansh Vishwakarma only (no other unverified name). The footer contact CTA is labelled **Mail** and opens a `mailto:` link; the address is not rendered as visible page text.
## Founder and background polish

Founder profile links use high-contrast dark-surface buttons, profile copy is constrained to wrap within its card, and the cream paper dot field uses a slow, reduced-motion-aware drift.
