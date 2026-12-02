# Search visibility checklist

The canonical publication is GitHub Pages:

`https://badreddinebakena.github.io/tryhackme-silverline-disclosure-writeup/`

## Already configured in the site

- A descriptive page title and meta description for the walkthrough.
- A separate title and description for the answer-key page.
- A canonical site URL through Zensical's `site_url`.
- Zensical's generated XML sitemap.
- A `robots.txt` file that points crawlers to the sitemap.
- Descriptive headings, image filenames, alt text and captions placed beside the relevant forensic explanation.

## Google Search Console

1. Open [Google Search Console](https://search.google.com/search-console) and add a **URL-prefix** property:
   `https://badreddinebakena.github.io/tryhackme-silverline-disclosure-writeup/`
2. Choose **HTML file** verification and download the unique verification file.
3. Add that file to the repository's `docs/` directory (the root of the generated website), commit it to `master`, and let GitHub Pages redeploy.
4. Open the exact verification-file URL in a private browser window. If it loads, return to Search Console and click **Verify**. Keep the file in the repository so verification remains active.
5. Use **URL Inspection** on the walkthrough URL. Run a live test, then choose **Request indexing** if Google says the URL is eligible.
6. Open **Sitemaps** and submit `sitemap.xml`. The full sitemap URL is:
   `https://badreddinebakena.github.io/tryhackme-silverline-disclosure-writeup/sitemap.xml`

Google says a sitemap is a discovery hint, not a guarantee of indexing. URL recrawling can take days to weeks, and repeated requests do not make it happen faster.

## Bing Webmaster Tools

After Google Search Console verifies the property, sign in to [Bing Webmaster Tools](https://www.bing.com/webmasters) and choose **Import from Google Search Console**. This imports the verified site and sitemap, then verifies the property in Bing.

## Earn relevant discovery links

The best next step is to make the write-up discoverable in places where people already discuss TryHackMe and Windows forensics:

- Add the published Pages URL to the repository's GitHub **About → Website** field and add relevant repository topics such as `tryhackme`, `windows-forensics`, `digital-forensics`, and `dfir`.
- Link to the write-up from your GitHub profile README.
- Share a useful, non-spammy summary on LinkedIn or a relevant DFIR community. Link to the full guide.
- Share it in the appropriate TryHackMe room/community channel, following the room's spoiler and write-up rules.

Do not buy links, mass-post identical comments, or repeat keyword lists unnaturally. Google treats manipulative link schemes and keyword stuffing as spam.

## Optional: Medium

Keep GitHub Pages as the canonical source. If you want an additional discovery channel, use Medium's **Import a story** tool with the published Pages URL. Medium says the import tool automatically sets the original page as the canonical link. Review the import, especially screenshots and code blocks, before publishing.

I did not add a personal email address to the website. It is not needed for search indexing or Google verification. The Google account used to manage Search Console remains private; adding an email address as a public contact is optional.

## Important distinction

Being crawlable, being indexed, and ranking for a search query are three different things. Search Console is the reliable place to check the first two. No title, sitemap, or indexing request can guarantee a particular ranking.
