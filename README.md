# socialess-app.github.io

Public files for the Socialess app, served at https://socialess-app.github.io/.

## Landing page & static pages

`index.html` is the landing page at https://www.socialess.app/ (with crawlable localized routes at `/pt/` and `/es/`). It is plain self-contained HTML with no build step: styles and inline interactivity (feature phone screen switcher, time-reclaimed calculator, plan toggle, live filter status from `rules.json`, and English/Portuguese/Spanish selector) live in `index.html`, and the responsive WebP engravings, store badges, QR code, and Open Graph preview image live in `assets/`.

Additional editorial & launch pages (sharing `assets/pages.css`):
- `chrome/index.html` — Chrome extension landing page (EN/PT/ES; set `CHROME_STORE_URL` in `CONFIG` once the Chrome Web Store listing is live) with mobile app comparison & QR code.
- `welcome/index.html` — Post-install Chrome extension welcome page with toolbar pinning tip and iPhone & Android early-access waitlist form (EN/PT/ES).
- `get/index.html` — Language-aware waitlist router (redirects to `/#waitlist`, `/pt/#waitlist`, or `/es/#waitlist` with privacy-safe campaign `?src=` pass-through).
- `privacy/index.html` & `terms/index.html` — Plain-language Privacy Policy and Terms of Use (EN/PT/ES).
- `updates/index.html` — Live filter status page reading `rules.json`.
- `press/index.html` — Press & Creator Kit with quick facts and downloadable artwork.
- `guides/instagram-without-reels/`, `pt/guias/instagram-sem-reels/`, `es/guias/instagram-sin-reels/` — Organic search guides in EN, PT-BR, and ES.
- `robots.txt` & `sitemap.xml` — Search indexing metadata with `hreflang` alternates.

To preview it locally, run a static HTTP server here and open http://localhost:8000/.

## rules.json

What Socialess hides (Chrome extension and upcoming iPhone & Android apps): selectors, phrases, and blocked paths. Socialess downloads https://socialess-app.github.io/rules.json at launch, with `If-None-Match` and `If-Modified-Since`, and checks again when it comes back to the foreground after 15 minutes or more.

The app keeps its cached or bundled copy when this file is unreachable, is not valid JSON, has a `schema` other than `1`, needs a newer app (`minAppVersion`), or has a lower `version` than the copy bundled in the app.

To change it:

1. Edit `rules.json`, raise `version` by one, and set `updatedAt` to today.
2. Commit to `main`. GitHub Pages publishes it within a few minutes.
3. Copy the same file to `rules/rules.json` in the app repository, so the next release bundles it.

To try a change before it goes live, push it to a branch here and build the app with that branch's raw file:

```sh
flutter run --dart-define=SOCIALESS_RULES_URL=https://raw.githubusercontent.com/socialess-app/socialess-app.github.io/<branch>/rules.json
```
