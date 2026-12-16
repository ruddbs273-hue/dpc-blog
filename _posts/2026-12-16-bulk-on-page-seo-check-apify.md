---
title: "How to Run a Bulk On-Page SEO Check on Your Pages with an Apify Actor"
description: "A hands-on tutorial: check titles, meta descriptions, H1s, canonicals and noindex for a list of URLs with the Bulk On-Page SEO Checker Actor, and read the issues it flags."
template:
  name: Bulk On-Page SEO Checker on Apify
  url: https://apify.com/dpcompay/seo-page-checker
  note: the Actor used in this tutorial. Check its Pricing tab before a big run.
---
Most on-page SEO problems are small and boring: a missing title, two H1 tags, a stray `noindex`, a canonical that points to the wrong page. They are easy to fix once you know where they are, and hard to spot by opening pages one at a time. This tutorial shows how to check many pages in one run with the **Bulk On-Page SEO Checker**, an Apify Actor made by DPC (Digital Pioneer Company). Each page becomes one row, with a ready-made list of issues.

## What it does, and what it does not

The Actor downloads the HTML of each page you list, the way a simple crawler would, and reads the SEO fields from it. It does **not** run JavaScript. If a page builds its title or text in the browser, the Actor sees only what the server sent. See the limits section below.

## Step 1: Choose your pages

Open the Actor's page in the Apify Store and go to the input form. The only required field is **Page URLs**. Enter full addresses such as `https://example.com/pricing`. A value without `https://` gets it added.

The form comes pre-filled with two public sites. That is a good first test: run it as is and look at the output before you enter your own pages.

## Step 2: Try a small input

Here is a typical input for a handful of your own pages. (`example.com` is a placeholder; use your own domain.)

```json
{
  "urls": [
    "https://example.com/",
    "https://example.com/pricing",
    "https://example.com/blog/my-latest-post"
  ],
  "crawlSameSite": false,
  "titleMaxLength": 60,
  "descriptionMaxLength": 160
}
```

With `crawlSameSite` off, every URL you list is checked exactly once. The two length fields set when the Actor reports "Title too long" or "Meta description too long". The defaults are 60 and 160 characters.

## Step 3: Read the results

Every row has these fields, among others:

| Field | What it holds |
|---|---|
| `url`, `finalUrl` | The address you gave and where it ended up after redirects |
| `statusCode` | The HTTP status, such as 200 or 404 |
| `title`, `titleLength` | The page title and its length in characters |
| `metaDescription`, `metaDescriptionLength` | The meta description and its length |
| `canonical`, `canonicalIsSelf` | The canonical URL and whether it points to the page itself |
| `robotsMeta`, `xRobotsTag` | Values from the robots meta tag and the `X-Robots-Tag` header |
| `indexable` | `true` when the status is 2xx, there is no noindex, and the canonical is missing or points to itself |
| `h1`, `h1Count`, `h2Count`, `h3Count` | Heading texts and counts |
| `wordCount` | Visible words in the body |
| `jsonLdTypes` | schema.org types found in JSON-LD, such as `Product` or `BreadcrumbList` |
| `imagesTotal`, `imagesWithoutAlt` | Image count and how many have no `alt` attribute |
| `issues`, `issueCount` | A list of plain-language problems, and how many there are |
| `error` | Why a page could not be checked, otherwise `null` |

The `issues` list is the part you will use most. It uses messages like these:

- `Missing title`, `Title too long (72 > 60)`
- `Missing meta description`
- `Missing H1`, `Multiple H1`
- `Noindex`
- `Canonical points elsewhere`
- `Redirected`
- `Images without alt (n)`
- `Invalid JSON-LD (n)`

The run also saves a `SUMMARY` record in its key-value store. It shows how many pages were checked, how many have issues, and **how many pages have each issue**. Read it first: if 40 pages share "Missing meta description", you have found a template problem, not 40 separate ones.

## Step 4: Turn the output into a fix list

1. Export the dataset to CSV or Excel.
2. Sort by `issueCount`, highest first. Fix the worst pages first.
3. Filter `indexable` for `false` and ask for each page: is this on purpose? A page you want in search results should not be there by accident.
4. Filter `canonicalIsSelf` for `false` and check that each canonical points where you meant it to.

A note on `Canonical points elsewhere`: the Actor compares URLs literally, so a trailing slash counts as a different URL. Look at the row before you change anything.

## Step 5: Check a whole small site (optional)

Turn on **Crawl the same site** and the Actor also follows links from your start pages on the same host (`www` and non-www count as one). The default is 100 pages per site, which costs up to about $0.20 at $0.002 per page, so set a lower limit if you only want a sample. The Actor identifies itself as DPC-Apify-Actor in its User-Agent header. A small crawl looks like this:

```json
{
  "urls": ["https://example.com/"],
  "crawlSameSite": true,
  "maxPages": 50
}
```

`maxPages` is the limit per site, and the start pages count toward it. Nofollow links, file links such as PDFs and images, and URLs blocked by `robots.txt` are not followed. Links to other sites are never followed. Start with a small `maxPages` and raise it once the output looks right.

## Three practical uses

1. **Pre-launch check.** Run a list of new or staging pages before release to catch missing titles, a leftover `noindex` or a wrong canonical.
2. **Content inventory.** Export titles, descriptions, H1s and word counts of your pages into a spreadsheet.
3. **Regular spot checks.** Schedule a run on your key pages and look at the rows where `indexable` has become `false`.

## Limits to keep in mind

- **No JavaScript rendering.** Pages that build their title, text or links in the browser can look empty or incomplete in the results.
- **robots.txt is obeyed.** Disallowed URLs are not fetched. If a site's `robots.txt` cannot be loaded because of a server error, the site is skipped.
- **No bot-protection bypass.** If a site answers 403 or shows a challenge page, you get a row with an error. The Actor does not work around it.
- **Characters, not pixels.** Search engines cut titles by pixel width, so treat the length limits as a guide.
- **A checklist, not a ranking tool.** The Actor finds technical on-page issues. It does not tell you how a page will rank.
- Only check sites you own or have the right to analyse, and make sure your use follows each site's terms and the laws that apply to you.

## Cost

The Actor charges $0.002 per page checked. Pages that could not be checked (errors, 4xx or 5xx status, non-HTML files, robots.txt skips) are free. You can set a maximum cost per run in Apify, and the Actor stops cleanly when it is reached. Check the Pricing tab for the current price before a large run.
