# Publish this write-up

Repository: https://github.com/BadrEddineBakena/tryhackme-silverline-disclosure-writeup  
Intended website: https://badreddinebakena.github.io/tryhackme-silverline-disclosure-writeup/

## 1. Upload the screenshot archive

Download the companion `silverline-images-800.tar.gz` file. In the repository root, choose **Add file → Upload files**, upload that archive, and commit it to `master`.

The Pages workflow checks for exactly 25 `.webp` screenshots, extracts them to `docs/assets/images/`, then builds the site. It exits with a clear error if the archive is missing, rather than publishing broken image references.

## 2. Enable GitHub Pages

Open **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**. This is a one-time setting.

## 3. Verify deployment

Open the **Actions** tab. A successful `Documentation` workflow should build and deploy the Zensical site. The website URL is:

https://badreddinebakena.github.io/tryhackme-silverline-disclosure-writeup/

## Local preview

Requires Python 3 and pip:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\\Scripts\\activate
pip install zensical
zensical serve
```

Open `http://127.0.0.1:8000`. For a production build, run `zensical build --clean`.

## Updating the write-up

- Edit the main article in `docs/index.md`.
- Edit the spoiler page in `docs/answer-key.md`.
- Replace or add screenshot files in the archive and upload the updated archive.
- Commit and push to `master`; GitHub Actions rebuilds and redeploys the site.

## Medium cross-post

Keep GitHub Pages as the canonical version. Once it is live, Medium's **Import a story** feature can import the Pages URL. Review the imported images and canonical link before publishing.

## Publication checks

- Q10 uses the redacted screenshot; the unredacted original is excluded.
- The Jump List's August 1, 2026 target timestamp is not presented as an event time.
- The Recent Items cleanup time is sourced from the USN Journal deletion burst.
