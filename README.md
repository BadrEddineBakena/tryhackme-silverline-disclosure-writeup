# The Silverline Disclosure — Windows DFIR write-up

A screenshot-backed **TryHackMe Windows DFIR walkthrough** documenting the investigation of suspected insider data theft on `FIN-WKS-014`.

**Author:** Badr Eddine BAKENA (`Pedr0X`)  
**Room:** [The Silverline Disclosure](https://tryhackme.com/room/thesilverlinedisclosure)  
**Website:** [Read the published walkthrough](https://badreddinebakena.github.io/tryhackme-silverline-disclosure-writeup/)

## Contents

- [`docs/index.md`](docs/index.md) — full first-person walkthrough with 25 embedded screenshots.
- [`docs/answer-key.md`](docs/answer-key.md) — separate page with the ten room answers and corrected incident timeline.
- [`docs/assets/images/`](docs/assets/images/) — optimized WebP versions of the 23 investigation screenshots and two rabbit-hole screenshots. The Q10 screenshot is redacted.

## Preview locally

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\\Scripts\\activate
pip install zensical
zensical serve
```

Open `http://127.0.0.1:8000`. Run `zensical build --clean` to build the static site into `site/`.

## Publishing

The GitHub Actions workflow in `.github/workflows/docs.yml` builds and deploys the site to GitHub Pages on pushes to `master` or `main`. Configure **Settings → Pages → Build and deployment → Source → GitHub Actions** once in the repository. See [`DEPLOY.md`](DEPLOY.md) for details.
