# The Silverline Disclosure — Windows DFIR write-up

A first-person **TryHackMe Windows DFIR write-up** reconstructing suspected insider data theft on `FIN-WKS-014` through ShellBags, Jump Lists, Chrome artifacts, registry evidence, the NTFS USN Journal, and deleted-file recovery.

**Author:** Badr Eddine BAKENA (`Pedr0X`)  
**Room:** [The Silverline Disclosure](https://tryhackme.com/room/thesilverlinedisclosure)  
**Website:** [Read the published walkthrough](https://badreddinebakena.github.io/tryhackme-silverline-disclosure-writeup/)

## Search engine discovery

The site uses a canonical URL and Zensical-generated `sitemap.xml`. A `robots.txt` file points crawlers to it. To monitor indexing, verify the URL-prefix property in Google Search Console, inspect the walkthrough URL, request indexing, and submit the sitemap. See [SEO.md](SEO.md) for the steps.

## Contents

- `docs/index.md` — full first-person walkthrough with 25 embedded screenshots.
- `docs/answer-key.md` — separate page with the ten room answers and corrected incident timeline.
- `docs/stylesheets/extra.css` — DFIR Field Notes styling.
- `silverline-images-800.tar.gz` — companion archive containing the 25 optimized WebP screenshots, uploaded separately.
