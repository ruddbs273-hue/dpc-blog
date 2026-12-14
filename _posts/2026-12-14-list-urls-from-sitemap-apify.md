---
title: "How to List Every URL on a Website from Its Sitemap with an Apify Actor"
description: "Step by step: pull all URLs from a site's sitemaps, filter a section, and spot 404s or stale pages with the Sitemap URL Extractor Actor on Apify."
template:
  name: Sitemap URL Extractor on Apify
  url: https://apify.com/dpcompay/sitemap-extractor
  note: the Actor used in this tutorial.
---
A sitemap is the list of pages a site owner wants search engines to know about. If you can read it in bulk, you get a quick inventory of a site: how many pages it has, which sections exist, and when pages were last changed. This tutorial shows how to do that with the **Sitemap URL Extractor**, an Apify Actor made by DPC (Digital Pioneer Company). It reads only the sitemap files. It does not crawl the pages themselves.

## What problem it solves

Sitemaps are often split into many files: a sitemap index that points to child sitemaps, some of them compressed as `.xml.gz`. Opening them by hand is slow. The Actor finds the sitemaps through `robots.txt`, follows the index files, unpacks compressed files, and returns one row per URL.

## Step 1: Open the Actor and enter a site

On the Actor's page in the Apify Store, go to the input form. The only required field is **Websites or sitemap URLs**. You can enter:

- a website, such as `https://example.com`. The Actor reads the `Sitemap:` lines in `robots.txt`. If there are none, it tries `/sitemap.xml`, `/sitemap_index.xml` and `/sitemap-index.xml`.
- a direct file, such as `https://example.com/sitemap.xml`, a `.xml.gz` file or a `.txt` sitemap.

The form comes pre-filled with `https://www.sitemaps.org` and **Max URLs per site** set to 100. That makes a good first test: it keeps the run small while you see what the output looks like.

## Step 2: Read the output

Every row is one URL. These are the fields the Actor documents:

| Field | What it holds |
|---|---|
| `site` | The website the URL belongs to |
| `url` | The page address |
| `lastmod` | Last-modified date in ISO format, or `null` |
| `changefreq`, `priority` | Values from the sitemap, or `null` |
| `sitemapUrl` | Which sitemap file the URL came from |
| `imageCount` | Number of image entries listed for the URL |
| `newsTitle`, `newsPublishedAt` | Filled for Google News sitemaps, otherwise `null` |

The run also saves a `SUMMARY` record in its key-value store. For each site it lists the sitemaps found, URLs found, URLs output, and any errors, such as a blocked or missing sitemap or a limit that was reached. Read it first: if a site returns fewer URLs than you expected, the reason is usually there.

## Step 3: Focus on one section with patterns

Use **Include patterns** to keep only the URLs you care about. Wildcards work on the whole URL: `*` matches any text and `?` matches one character.

```json
{
  "startUrls": ["https://example.com"],
  "includePatterns": ["https://example.com/blog/*"],
  "excludePatterns": ["*?replytocom=*"],
  "maxUrlsPerSite": 100
}
```

This keeps the blog section and drops comment-reply links. For more precise rules, wrap a regular expression in slashes, for example `/\/products\/\d+$/` for product pages that end in a number. (`example.com` is a placeholder here; use your own domain.)

## Step 4: Check which URLs still work (optional)

Turn on **Check HTTP status of each URL**. The Actor then sends one `HEAD` request per URL, at most four at a time, and adds `statusCode` and `finalUrl` (the address after redirects). This helps you find 404s and redirects in your own sitemap.

Three things to know:

- It is off by default because it is slower and sends traffic to the site. Use it on sites you own or manage.
- URLs that the site's `robots.txt` disallows are not requested. They are still listed, with `robotsBlocked: true` and `statusCode: null`.
- A few servers answer `HEAD` differently from `GET` (for example with a 405). Treat odd codes as a hint, not proof.

## Three practical uses

1. **SEO audit of your own site.** Export the URLs, sort by `lastmod`, and look for sections nobody has touched in a long time.
2. **Redirect and dead-link cleanup.** Run the status check on your own sitemap and fix every row that is not a 200.
3. **A seed list for your own crawler.** Filter to the sections you need and hand the clean list to another tool.

## Limits to keep in mind

- A sitemap lists only what the owner chooses to publish. It can be incomplete or out of date.
- The Actor's documentation says it respects `robots.txt`. If a site's `robots.txt` cannot be read because of a server error or timeout, the site is treated as disallowed.
- Some sites answer 403 even for their sitemap. The Actor does not work around this; the site appears in `SUMMARY` with the error.
- Whether you may collect or check a site's URLs depends on that site's terms of use. Read them first, and use the status check only on sites you own or manage.

## Cost

The Actor charges per URL saved, and only for URLs that pass your filters. You can set a maximum cost per run in Apify, which caps what a run can charge. Check the Pricing tab for the current price, and start with a small `maxUrlsPerSite` like the 100 above.
