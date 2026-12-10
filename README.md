# goldenbug-engineering.github.io

The Golden Bug Games website, served by GitHub Pages at https://goldenbug-engineering.github.io/.

- `index.html`: the home page: the gold ladybug logo (`logo.png`, 192 px; `favicon.png`, 32 px), the name and tagline, and a card per game (Ribbit Rush's uses `ribbit-rush/feature.png`, its store feature graphic). No web fonts or outside requests. Every page's look is in `site.css`.
- `ribbit-rush/privacy/`: Ribbit Rush's privacy policy, linked from its Google Play listing. **Its source is `docs/privacy-policy.html` in the Ribbit Rush repository**: change it there first, then copy it here (only the text between its `<main>` tags; this copy wraps it in the site's head, home link, `<article class="page">` and footer, and takes its look from `site.css`), and move the effective date whenever what the game collects changes.
- `ribbit-rush/support/`: Ribbit Rush's support page (the listing's website).
- `ribbit-rush/press/`: Ribbit Rush's press kit, for writers and creators: the pitch, a factsheet, features, the trailer (`ribbit-rush-trailer.mp4`, the 30 s action trailer), screenshots (`screenshots/`: the store's captioned set and uncaptioned shots from the game), four GIFs (`gifs/`: a quick tap shot, the slow-time aim, a cattail grapple, passing your best), the logo, icon and feature graphic (`art/`), and all images in one zip (`ribbit-rush-press-kit.zip`; rebuild it after changing `screenshots/`, `gifs/` or `art/`). Its Google Play link is tagged `utm_source=press`, `utm_campaign=press-kit`. Keep its facts (price, version, features) in step with the store listing on every release.

- `googleb524753b5ead26a8.html`: proves to Google (Search Console) that this site is ours, which the Ribbit Rush Cloud project's OAuth branding needs for its home page link. Keep it: removing it un-verifies the site.

Plain static HTML, no build step. `.nojekyll` tells Pages to serve the files as they are.
