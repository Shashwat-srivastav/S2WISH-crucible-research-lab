# S²WISH — Crucible Research Labs

This package contains the supplied **Manga Ink Neon** website build, its extracted local artwork, and an untouched copy of the supplied single-file HTML.

## Contents

- `index.html` — deployment entry point. The visual design, CSS, site logic, Rough.js drawing engine, research content, simulator, navigation, and Proof Vault logic remain inline. Images are loaded from the local `assets/` directory.
- `assets/brand/` — site favicon and official header/footer logo lockups.
- `assets/hero/` — hero illustration and hand-drawn construction overlay.
- `assets/vault/` — all 12 individual Proof Vault illustrations.
- `source/S2WISH_Manga_Ink_Neon_original.html` — untouched backup of the supplied self-contained HTML.
- `ASSET_MANIFEST.json` — size and SHA-256 inventory of the extracted assets.

## Deploy to GitHub Pages

1. Extract this ZIP.
2. Upload the **contents** of the `S2WISH-crucible-research-lab/` folder to the root of the repository (not the enclosing folder itself).
3. Confirm `index.html` and the `assets/` folder are at the same repository level.
4. In GitHub, open **Settings → Pages** and select the intended branch and `/ (root)` folder.
5. Open the published site and hard-refresh once after deployment.

No build command, package manager, or framework install is required.

## External services used by the supplied page

The design and image assets are local. The page references Google Fonts and GSAP/ScrollTrigger from their public CDNs for typography and animation enhancement. The page retains its Cloudflare Web Analytics beacon from the supplied file. Core markup and the inline drawing system do not require a local build step; when an external CDN is unavailable, font fallbacks apply and GSAP-driven enhancement may be unavailable.

## Source repository

The supplied public repository is: https://github.com/Shashwat-srivastav/S2WISH-crucible-research-lab

At the time this package was assembled, the public repository listing showed a root `index.html` as its only listed project file. This package turns the all-in-one supplied build into a maintainable deployment layout with local assets, while retaining the supplied all-in-one HTML under `source/`.

## Integrity notes

- All 12 Proof Vault images are included under `assets/vault/`.
- The hero art, sketch overlay, favicon, and header/footer logos are included locally.
- The full page HTML, styling, and JavaScript remain in `index.html`.
- The original uploaded HTML is preserved unchanged under `source/`.
