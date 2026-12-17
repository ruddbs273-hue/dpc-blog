---
title: "How to Find Broken Links and Redirect Chains on Your Website with an Apify Actor"
description: "Crawl a site with the Broken Link Checker Actor, list 404s with the page each one sits on, and turn the output into a fix list. Limits included."
template:
  name: Broken Link Checker on Apify
  url: https://apify.com/dpcompay/broken-link-checker
  note: the Actor used in this tutorial. Check its Pricing tab before a big run.
---
A broken link is a small annoyance for a visitor and a small waste for a search crawler. After a redesign, a domain move or a year of editing, a site can collect dozens of them without anyone noticing. This tutorial shows how to find them with the **Broken Link Checker**, an Apify Actor made by DPC (Digital Pioneer Company). It crawls your site, checks the links, images and other references on each page, and gives you one row per problem with **the page it sits on**, so you know where to fix it.

## What it does, and what it does not

The Actor starts from the URLs you give it and opens the HTML pages on the same site. It collects the links on those pages and checks each unique URL once. Broken ones (4xx, 5xx, DNS errors, timeouts, redirect loops) are written to the dataset. It reads pages as plain HTML, with no browser. See the limits section below.

## Step 1: Choose where to start

Open the Actor's page in the Apify Store and go to the input form. The only required field is **Website URLs**, for example `https://example.com`. Only pages on the same host are crawled. `www` and non-`www` count as one host. A subdomain such as `blog.example.com` counts as external, so add it as its own start URL if you want it crawled.

The form is pre-filled with a public test site (crawler-test.com) whose pages contain deliberately broken links. Run it once as is and look at the output before you enter your own site.

## Step 2: Start with a small input

Here is a first run on your own site. (`example.com` is a placeholder; use your own domain.)

```json
{
  "startUrls": ["https://example.com"],
  "maxPages": 20,
  "maxLinksToCheck": 100,
  "checkExternalLinks": true,
  "includeRedirects": false,
  "linkTypes": ["a", "img"]
}
```

What the fields do:

- `maxPages` is how many of your HTML pages are opened and read. The default is 200, up to 5,000. Links found on those pages are still checked after the limit is reached.
- `maxLinksToCheck` is how many unique link URLs are checked in this run (default 5,000). Extra links are counted in the summary but not checked.
- `checkExternalLinks` is on by default. External links get one status check each and are never crawled.
- `includeRedirects` also lists links that work but go through redirects. It is off by default. Broken links are always reported.
- `linkTypes` can contain `a` (page links), `img`, `script` and `stylesheet`. The default is `a` and `img`.

## Step 3: Read the results

You get one row per problem link per page it appears on. A link that is broken on 12 pages gives 12 rows, which is what you want when you are fixing pages.

| Field | What it holds |
|---|---|
| `sourcePage` | The page that contains the link. This is where you fix it |
| `linkUrl` | The link that has the problem |
| `linkText` | The anchor text or image alt text, up to 200 characters |
| `linkType` | `a`, `img`, `script` or `stylesheet` |
| `isExternal` | `true` when the link points to another website |
| `statusCode` | The final HTTP status after redirects, or `null` if nothing answered |
| `broken` | `true` for 4xx, 5xx, DNS failure, timeout, refused connection, TLS error or redirect loop |
| `redirectChain` | Each step of the redirect chain with its status |
| `finalUrl` | Where the link ends up |
| `error` | A plain-language reason, such as a DNS or timeout message. `null` when the server answered |

The run also saves a `SUMMARY` record in the key-value store. It lists pages crawled, links checked, unique and total broken links, redirects, links skipped because of `robots.txt`, links not checked because of your limits, and a count per HTTP status. Read it first. If one URL is broken on 30 pages, it is probably in a menu or footer, and you only need to fix it once.

## Step 4: Turn the output into a fix list

1. Export the dataset to CSV or Excel.
2. Filter `isExternal` for `false`. These are links on your own site that you can fix directly. Update the link, or add a redirect to the new page.
3. Group by `linkUrl` and sort by how often it appears. The most repeated broken URL is usually the best first fix.
4. Look at `isExternal` = `true` next. Decide for each one: replace the link, point to a new address, or remove it.
5. Before changing anything with a `403`, `429` or `999` status, open the link in a browser. Some sites refuse automated checkers even though the page works.

## Step 5: Find redirect chains (optional)

After a migration, old links often still work, but only through a chain of redirects. Turn on `includeRedirects` and the Actor also outputs working links that pass through one or more redirects, with the full chain.

```json
{
  "startUrls": ["https://example.com"],
  "maxPages": 50,
  "includeRedirects": true
}
```

Rows with a long `redirectChain` are candidates for a clean-up: point the link straight at `finalUrl`. This is optional, and a short redirect is not an error.

## Three practical uses

1. **Monthly health check.** Schedule a run and read the list of 404s before your visitors do.
2. **After a redesign or migration.** Find old internal URLs that now return 404, and redirect chains that could be shorter.
3. **Outbound link clean-up.** Find external sites you link to that have moved or disappeared.

## Limits to keep in mind

- **No JavaScript rendering.** Links added by JavaScript after the page loads (single-page apps) are not seen. Pages behind a login are not checked.
- **False alarms are possible.** Sites that block automated checkers can answer 403, 429 or 999 and show up as broken. Check by hand first.
- **Not everything is checked.** `srcset` images, iframes, video and CSS `url(...)` references are skipped. `mailto:`, `tel:` and `javascript:` links are ignored.
- **robots.txt is obeyed.** Disallowed URLs are skipped and listed in `SUMMARY`, for external links and redirect steps too. If a site's `robots.txt` cannot be loaded because of a server error or a network failure, that site is skipped.
- **No bot-protection bypass, no proxies, no login.** The Actor identifies itself as DPC-Apify-Actor in its User-Agent header.
- **A start URL that redirects to another domain.** The new domain is crawled as the same site.
- Only check sites you own or have the right to audit, and make sure your use follows each site's terms and the laws that apply to you.

## Cost

The Actor charges $0.0015 per crawled page, meaning each HTML page of your site that is opened and read. Checking the links themselves is not charged separately. With the default of 200 pages, a run costs up to about $0.30 in page charges, so set `maxPages` lower for a first test. You can also set a maximum cost per run in Apify. The Actor then stops opening new pages and finishes checking the links it already found. Check the Pricing tab for the current price and any other charges before a large run.
