# The Silverline Disclosure — Windows DFIR write-up

A screenshot-backed **TryHackMe Windows DFIR walkthrough** documenting the investigation of suspected insider data theft on `FIN-WKS-014`.

**Author:** Badr Eddine BAKENA (`Pedr0X`)  
**Room:** [The Silverline Disclosure](https://tryhackme.com/room/thesilverlinedisclosure)  
**Website:** [Read the published walkthrough](https://badreddinebakena.github.io/tryhackme-silverline-disclosure-writeup/)

## Contents

- `docs/index.md` — full first-person walkthrough with 25 embedded screenshots.
- `docs/answer-key.md` — separate page with the ten room answers and corrected incident timeline.
- `docs/assets/images/` — restored by the Pages workflow from `silverline-images.tar.gz`.
- `docs/stylesheets/extra.css` — DFIR Field Notes styling.

## One-time screenshot upload

The screenshot archive is supplied separately because the GitHub connection's file-writing interface accepts text files but not local binary files.

1. Download [silverline-images.tar.gz](https://github.com/BadrEddineBakena/tryhackme-silverline-disclosure-writeup) from the companion download supplied with this project.
2. Open this repository, choose **Add file → Upload files**, and upload `silverline-images.tar.gz` to the repository root.
3. Commit the upload to `master`. The Pages workflow restores the 25 WebP screenshots and builds the site.

The deployment workflow deliberately fails with a clear message until the archive is present; it will not publish a page with broken screenshot links.

## Preview locally

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\\Scripts\\activate
pip install zensical
zensical serve
```

Open `http://127.0.0.1:8000`. Run `zensical build --clean` to build the static site into `site/`.
