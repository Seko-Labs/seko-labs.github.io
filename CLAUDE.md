# Seko-Labs website

Public site for the Seko-Labs iCUE widgets, published by GitHub Pages at https://seko-labs.github.io/.
This repository is public: never add private information, local paths, or code and specs of the widgets.

## Rules
- Work in French with the owner; everything on the site is in English.
- No commit, push or release without the owner's explicit approval.
- Static HTML and CSS only: no framework, no build step, no JavaScript.
- No cookies, trackers, or external fonts, images or scripts. The CSP in each page enforces this.
- Light and dark modes follow the system setting. Keep the site responsive and accessible (WCAG AA).
- Seko-Labs is independent: no CORSAIR or Elgato logos. No invented reviews, figures or testimonials.
- Until a widget is on the Marketplace, write "Coming soon" without a link.
- Screenshots show the real widgets, in English, with fictional music, artwork and device names.
- Check any privacy or security claim against the source code before publishing it.

## Structure
- `index.html`, `timer/`, `soundstrip/`, `buddy/`, `support/`, `privacy/`, `404.html`: one file per page.
- `assets/css/site.css`: all styles. `assets/img/`: screenshots and icons.
- The header and footer are repeated in every page: change them everywhere.
- Preview from the repository root with any static server, for example `python -m http.server 8000`.

## Publishing the companion
1. The executable goes to GitHub Releases, never into the repository. Check that it contains no local paths.
2. Compute the SHA-256 of the file downloaded back from the release.
3. In `soundstrip/index.html`, section `#companion`, replace the "Download coming soon" notice with the
   version, size, release link and SHA-256.
