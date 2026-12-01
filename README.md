# The Silverline Disclosure — Windows DFIR write-up

A screenshot-backed **TryHackMe Windows DFIR walkthrough** documenting the investigation of suspected insider data theft on `FIN-WKS-014`.

**Author:** Badr Eddine BAKENA (`Pedr0X`)  
**Room:** [The Silverline Disclosure](https://tryhackme.com/room/thesilverlinedisclosure)  
**Website:** [Read the published walkthrough](https://badreddinebakena.github.io/tryhackme-silverline-disclosure-writeup/)

## Contents

- `docs/index.md` — full first-person walkthrough with 25 embedded screenshots.
- `docs/answer-key.md` — separate page with the ten room answers and corrected incident timeline.
- `docs/stylesheets/extra.css` — DFIR Field Notes styling.
- `silverline-images-800.tar.gz` — companion archive containing the 25 optimized WebP screenshots, uploaded separately.

## One-time screenshot upload

The screenshot archive is supplied as a companion file with this project. In the repository root, choose **Add file → Upload files**, upload `silverline-images-800.tar.gz`, and commit it to `master`.

The Pages workflow restores the images into `docs/assets/images/` before building the site. It deliberately fails with a clear message until the archive is present; it will not publish a page with broken screenshot links.

## Preview locally

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\\Scripts\\activate
pip install zensical
zensical serve
```

Open `http://127.0.0.1:8000`. Run `zensical build --clean` to build the static site into `site/`.

## Publishing

Configure **Settings → Pages → Build and deployment → Source → GitHub Actions** once. The workflow deploys the site on pushes to `master` or `main`. See [DEPLOY.md](DEPLOY.md).
