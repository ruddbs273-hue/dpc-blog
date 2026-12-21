---
title: "How to Take Screenshots of a List of URLs with an Apify Actor (Full Page, Phone and Desktop)"
description: "Capture full-page PNG or JPEG screenshots for a list of public URLs with the Website Screenshot Actor on Apify. Input settings, output fields, limits and costs."
template:
  name: Website Screenshot Actor
  url: https://apify.com/dpcompay/website-screenshot
  note: run it on your own list of URLs from the Apify Store.
---
Taking one screenshot by hand is easy. Taking forty of them, at phone and desktop widths, after every site update, is not. This guide shows how to capture a whole list of public pages in one run with the Website Screenshot Actor on Apify, and what to check in the result.

## When a screenshot list helps

- **Release checks:** look at your key pages at 390 px (phone) and 1440 px (desktop) after a deploy.
- **A dated visual archive:** keep a picture of your own landing or pricing pages over time.
- **Reports:** add page images to an SEO, design or accessibility report.
- **Thumbnails:** make preview images for a list of websites.

## Step 1: Prepare your URLs

Make a plain list, one address per line. A missing `https://` is added for you and duplicates are removed. Local and private-network addresses are not accepted. Only list pages you are allowed to capture: a screenshot shows whatever the page shows, which can include names or e-mail addresses.

## Step 2: Choose the settings

The input is small. These are the fields and their defaults:

| Field | What it does | Default |
|---|---|---|
| `urls` | Pages to capture | required |
| `fullPage` | Whole scrollable page, or only the visible screen | on |
| `viewportWidth` / `viewportHeight` | Browser size, 320-3840 by 200-4320 px | 1280 x 800 |
| `format` | `png` (sharp) or `jpeg` (smaller) | png |
| `jpegQuality` | 1-100, JPEG only | 80 |
| `waitUntil` | `load`, `domcontentloaded` (fastest) or `networkidle` | load |
| `delaySeconds` | Extra wait for animations, 0-10 | 0 |
| `maxHeight` | Full-page shots are cut here, up to 20,000 px | 15000 |

A minimal input looks like this:

```json
{
  "urls": ["https://example.com", "https://www.wikipedia.org"],
  "fullPage": true,
  "viewportWidth": 1280,
  "format": "png"
}
```

For a phone view, run the same list again with `"viewportWidth": 390, "viewportHeight": 844`. For long, image-heavy pages choose `jpeg`, because PNG files of tall pages get large.

## Step 3: Run it and read the output

Open the Actor in the Apify Store, paste your URLs and press Start. You get one dataset row per URL:

- `statusCode`, `finalUrl` and `title`: did the page load, and where did redirects end up?
- `screenshotUrl`: a link to the saved image in the run's key-value store.
- `width`, `height`, `bytes`, `format`, `takenAt`: the size and time of the capture.
- `error`: empty when the capture worked, otherwise the reason.

A `SUMMARY` record in the key-value store lists the settings, counts, and the pages that failed or were skipped. The dataset table also shows a thumbnail of each image, which is a quick way to scan a batch.

## What it will not do

Read these before you rely on it:

- It reads each site's `robots.txt` first. Disallowed pages are skipped, not captured, and shown in the row's `error` field and in `SUMMARY`. It does not get around robots.txt, logins or CAPTCHAs.
- Pages behind a login show the login page. Sites with bot protection may show a challenge page.
- Endless feeds are cut at `maxHeight`.
- A page that answers with an HTTP error (404, 500) is still captured so you can see what was shown, but it is marked with an error and not charged.

## What it costs

The Actor is priced per captured screenshot: $2 per 1,000 ($0.002 each). Failed, skipped and HTTP-error pages are not charged. In one of our own test runs, two pages (example.com and wikipedia.org) cost about $0.0009 in platform usage. That is one small test, not a benchmark, and costs on your pages will differ. You can also set a maximum cost per run in Apify so a long list cannot surprise you.

## A simple routine

1. Keep your key URLs in one list.
2. Run it at 1440 px and at 390 px after each release.
3. Sort the dataset by `statusCode` and open any row with an `error`.
4. Look through the thumbnails for layout breaks.

Screenshots can contain copyrighted designs and text. Make sure you have the right to capture and use them under each site's terms and the laws that apply to you.
