---
title: "How to Check SSL Certificate Expiry and Redirects for a List of URLs with an Apify Actor"
description: "A hands-on tutorial: run the URL Status Checker Actor on a list of URLs, read status codes, redirect chains and SSL expiry dates, and build a fix list."
template:
  name: URL Status Checker on Apify
  url: https://apify.com/dpcompay/url-status-checker
  note: the Actor used in this tutorial. Check its Pricing tab before a big run.
---
An expired SSL certificate makes browsers show a full-page warning, and it usually happens on a domain nobody was watching. A long redirect chain after a site move quietly slows pages down. Both are easy to find if you can check many URLs at once. This tutorial uses the **URL Status Checker** (listed in the Apify Store as "Bulk URL Status, Redirect & SSL Certificate Checker"), an Apify Actor made by DPC (Digital Pioneer Company). You give it a list of URLs or domains, and it returns one row per URL with the HTTP status, the redirect chain, the response time and the SSL certificate details.

## What it does, and what it does not

For each URL the Actor normally sends one request (a HEAD request, repeated once as GET if the server refuses HEAD, and retried once after a dropped connection or a 429), plus one request per redirect hop it follows (up to 10 hops). It reads the certificate of each host with one TLS handshake per host. It does not crawl, log in, keep cookies or use proxies. It does not read page bodies, so it cannot tell you what is on the page. It only tells you how the URL answers.

## Step 1: Prepare a list

Collect the URLs or domains you care about: your own domains, key landing pages, old URLs that should redirect, or affiliate links. Full URLs and bare domains both work. A bare domain such as `example.com` is checked as `https://`. Duplicates are merged, and local or private addresses (`localhost`, `10.x`, `192.168.x`) are skipped.

## Step 2: Run a small first check

Open the Actor in the Apify Store and use the input form, or paste this JSON. (`example.com` and `example.org` are placeholders. Use your own domains.)

```json
{
  "urls": [
    "example.com",
    "http://example.org/old-page",
    "https://example.com/pricing"
  ],
  "checkSsl": true,
  "sslWarningDays": 30,
  "followRedirects": true,
  "timeoutSeconds": 20
}
```

The fields:

- `urls` is the only required field.
- `checkSsl` is on by default. It reads the certificate: issuer, expiry date, days remaining and whether browsers would trust it.
- `sslWarningDays` defaults to 30. A certificate that expires within this many days is flagged. You can set 1 to 365.
- `followRedirects` is on by default. It follows 301, 302, 303, 307 and 308 redirects and reports the full chain. Turn it off to read only the first response.
- `timeoutSeconds` defaults to 20 (1 to 120). It applies to each request and each TLS handshake.

The form is pre-filled with four well-known sites. Run it once as is to see what the output looks like.

## Step 3: Read the results

You get one row per URL. These are the fields to look at first:

| Field | What it tells you |
|---|---|
| `statusCode`, `ok` | The final status after redirects. `ok` is `true` for 2xx |
| `finalUrl`, `redirectCount` | Where the URL ends up and how many hops it took |
| `redirectChain` | Each hop with its status and `location` |
| `responseTimeMs` | Time until the response headers arrived, summed over all hops |
| `httpsRedirect`, `hsts` | Whether `http://` redirects to `https://`, and whether the final page sends an HSTS header |
| `ssl.validTo`, `ssl.daysRemaining` | The expiry date and the days left. A negative number means it has expired |
| `ssl.valid` | `true` when a browser would trust the certificate |
| `issues` | Plain-language findings, empty when all is well |
| `error` | Why a check failed, such as a DNS failure or timeout |

The `issues` list uses short phrases such as `SSL expires in 12 days`, `Redirect chain of 3`, `No HTTPS redirect`, `Slow response (4 s)` (over 3 seconds) or `4xx status`. The run also saves a `SUMMARY` record with counts per status class and lists of the URLs behind each problem, so you can start there.

## Step 4: Turn the output into a fix list

1. Export the dataset to CSV or Excel.
2. Filter rows where `issues` is not empty.
3. Sort by `ssl.daysRemaining`, lowest first. Renew anything that is close to expiring, or expired.
4. Look at `redirectCount` of 2 or more. Point the old link straight to `finalUrl`, or fix the redirect rule so it takes one hop.
5. For `No HTTPS redirect`, add a redirect from `http://` to `https://` on your server.
6. Before acting on a `403` or `503`, open the URL in a browser. Some sites refuse automated checkers even though the page works.

## Three practical uses

1. **Certificate watch.** Schedule a run over all your domains, and read the expiring ones before visitors see a browser warning.
2. **After a migration.** Paste the old URLs and check that each one reaches the right new page in one hop.
3. **Link list hygiene.** Check a list of landing pages or affiliate links for 4xx, 5xx and unreachable URLs.

## Limits to keep in mind

- **Bot protection.** Sites behind challenges may answer `403` or `503` to automated clients even though they work in a browser. The Actor reports what it receives and does not try to get around protection.
- **robots.txt is obeyed.** A URL disallowed by robots.txt is not requested. Its row shows `robotsBlocked: true`. If robots.txt cannot be loaded because of a server error or a network failure, the host is skipped for that run. There is no setting to switch this off.
- **No cookies are kept.** A site that sets a cookie and redirects back to the same page can show up as a `Redirect loop`.
- **Only `Location` redirects are followed.** Meta-refresh and JavaScript redirects are not, because page bodies are not read.
- **Response time is not page load time.** It is measured from the Actor's cloud location to the first response headers.
- **Certificate check is basic.** It reads the certificate the server presents for the host name. It does not test every IP behind a host or list TLS versions.
- Only check sites you own or have the right to test, and make sure your use follows each site's terms and the laws that apply to you.

## Cost

The Actor charges $0.0007 per URL checked, plus a small start charge of $0.00005 per GB of memory. A row is charged even when the site is down, because the check itself is the result. A URL blocked by robots.txt before any request is shown but not charged. A list of 1,000 URLs would come to about $0.70 in per-URL charges. You can set a maximum cost per run in Apify, and the Actor stops cleanly when it is reached. Check the Pricing tab for the current price before a large run.
