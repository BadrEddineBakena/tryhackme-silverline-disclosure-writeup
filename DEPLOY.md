# Publish this write-up

Repository: https://github.com/BadrEddineBakena/tryhackme-silverline-disclosure-writeup  
Intended website: https://badreddinebakena.github.io/tryhackme-silverline-disclosure-writeup/

## One-time Pages setting

Open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. The workflow in `.github/workflows/docs.yml` builds the Zensical site and deploys it to GitHub Pages on pushes to `master` or `main`.

The screenshots are stored as a compressed payload under `assets/images-payload/`. The workflow reconstructs the image files under `docs/assets/images/` before running the site build. This keeps the repository compact while preserving the full-resolution evidence images used by the article.

## Local preview

Requires Python 3 and pip:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install zensical
zensical serve
```

Open `http://127.0.0.1:8000`. To test a production build, run `zensical build --clean`.

## Updating the write-up

- Edit the main article in `docs/index.md`.
- Edit the spoiler page in `docs/answer-key.md`.
- Add screenshots to the image payload or update the asset restoration step.
- Commit and push to `master`; GitHub Actions rebuilds and redeploys the site.

## Medium cross-post

Keep GitHub Pages as the canonical, maintained version. Once the site is live, Medium's **Import a story** feature can import the Pages URL. Review the imported images and canonical link before publishing.

## Publication checks

- The Q10 screenshot is the redacted version; the unredacted original is not included.
- The Jump List's August 1, 2026 target timestamp is not presented as a user-access event.
- The Recent Items cleanup time is sourced from the USN Journal deletion burst.
