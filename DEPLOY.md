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

## Updating the write-up

- Edit the main article in `docs/index.md`.
- Edit the spoiler page in `docs/answer-key.md`.
- Replace or add screenshot files in the archive and upload the updated archive.
- Commit and push to `master`; GitHub Actions rebuilds and redeploys the site.

## Medium cross-post

Keep GitHub Pages as the canonical version. Once it is live, Medium's **Import a story** feature can import the Pages URL. Review the imported images and canonical link before publishing.

## Publication checks

- Q10 uses the original, unredacted evidence screenshot.
- The Jump List's August 1, 2026 target timestamp is not presented as an event time.
- The Recent Items cleanup time is sourced from the USN Journal deletion burst.

## Search engine indexing

Zensical generates `sitemap.xml` because `site_url` is configured. The site also publishes `robots.txt`, which points crawlers to that sitemap. Once the deployment is live:

1. Add the exact URL-prefix property in [Google Search Console](https://search.google.com/search-console): `https://badreddinebakena.github.io/tryhackme-silverline-disclosure-writeup/`.
2. Choose HTML file verification, download the unique file from Google, add it to the `docs/` directory at the same level as `index.md`, commit, and wait for Pages to deploy. Then click Verify in Search Console. Keep the file in the site afterwards.
3. In URL Inspection, inspect the walkthrough URL and use Request indexing if the live test is eligible.
4. In Sitemaps, submit `sitemap.xml`.
5. Import the verified property into Bing Webmaster Tools.

A sitemap and indexing request help discovery but do not guarantee inclusion or ranking. See [Google's recrawl guidance](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl) and [SEO.md](SEO.md).
