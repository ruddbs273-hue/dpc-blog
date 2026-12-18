---
title: "How to Check SPF, DMARC and MX Records for Many Domains with an Apify Actor"
description: "A hands-on tutorial: run the Bulk DNS Lookup Actor on a list of domains, read MX, SPF and DMARC results, and list the domains with email setup gaps."
template:
  name: Bulk DNS Lookup on Apify
  url: https://apify.com/dpcompay/bulk-dns-lookup
  note: the Actor used in this tutorial. Check its Pricing tab before a big run.
---
If you send email from a domain, three DNS records decide whether it reaches the inbox: MX (where mail is received), SPF (which servers may send for you) and DMARC (what receivers should do when a message fails the checks). Checking them one domain at a time with a command-line tool gets old fast. This tutorial uses the **Bulk DNS Lookup** Actor (listed in the Apify Store as "Bulk DNS Lookup & Email Security Check (MX, SPF, DMARC)"), made by DPC (Digital Pioneer Company). It takes a list of domains and returns one row per domain with the DNS records and a ready-made email security check.

## What it does, and what it does not

The Actor looks up public DNS records only: A, AAAA, MX, NS, TXT, CNAME, CAA and SOA. With the email check on, it also reads the DMARC record and checks SPF syntax. It does not visit websites, run WHOIS or log in. The answers come from public resolvers (Cloudflare 1.1.1.1, with Google Public DNS as a fallback), so you see what the public internet sees.

## Step 1: Prepare a domain list

Use domains you own, or domains you have a reason to check, such as your own sending domains or your suppliers. You can enter `example.com` or a full URL such as `https://www.example.com/pricing`. Scheme, path, port and a leading `www.` are removed, names are lowercased, and international names are converted to punycode. Duplicates are merged.

## Step 2: Run a small first check

Open the Actor in the Apify Store and use the input form, or paste this JSON. (`example.com` and `example.org` are placeholders. Use your own domains.)

```json
{
  "domains": ["example.com", "example.org"],
  "recordTypes": ["A", "MX", "NS", "TXT"],
  "emailSecurity": true,
  "dkimSelectors": ["google", "selector1"]
}
```

The fields:

- `domains` is the only required field.
- `recordTypes` can contain any of `A, AAAA, MX, NS, TXT, CNAME, CAA, SOA`. The default is all eight. Fewer types means fewer queries and a faster run.
- `emailSecurity` is on by default. It reads `_dmarc.<domain>` and checks SPF syntax. TXT is added automatically because SPF lives there.
- `dkimSelectors` is optional. A DKIM key cannot be found without knowing its selector, so nothing is guessed. Only the selectors you list are queried, as `<selector>._domainkey.<domain>`. Common examples are `google`, `selector1`, `selector2` and `k1`, but your mail provider's documentation tells you the real one.

The form is pre-filled with `github.com`, `apify.com` and a domain that does not exist, so you can see what a failed lookup looks like.

## Step 3: Read the results

| Field | What it tells you |
|---|---|
| `resolves` | `false` when the domain does not exist (NXDOMAIN) |
| `mx`, `hasMx` | Mail servers sorted by priority. `hasMx` is `true` only when a real mail server is published. A "null MX" does not count |
| `spf`, `spfValid` | The SPF record, and a basic syntax check. `false` when there is no SPF record or there is more than one |
| `dmarc`, `dmarcPolicy` | The DMARC record and its policy: `none`, `quarantine` or `reject` |
| `dkim` | The record for each selector you listed, with `null` for any selector that was not found |
| `dnssecAd` | `true` when the resolver reports the answer as DNSSEC-validated |
| `ns`, `a`, `aaaa` | Name servers and addresses |
| `errors` | Problems for this domain. Empty when all went well |

Record types you did not request come back as empty lists, except `soa`, which is `null`. If the first lookup says the domain does not exist, the remaining types are skipped.

## Step 4: Build a list of email setup gaps

1. Export the dataset to CSV or Excel.
2. Filter `resolves` = `false`. These domains do not exist. Check for typos, or remove them from your lists.
3. Filter `spfValid` = `false` among domains that send mail. Add or fix the SPF record.
4. Filter `dmarcPolicy` empty. These have no DMARC record. A common first step is a record with policy `none`, which collects reports without blocking anything. Move to `quarantine` or `reject` only after you have reviewed the reports.
5. For domains you only receive mail on, check `hasMx` = `true`.

## Three practical uses

1. **Audit your own sending domains.** Confirm that SPF, DMARC and DKIM are set up for each domain that sends email.
2. **Tidy a list of domains you manage.** Find domains that no longer resolve or have no mail server (`hasMx` = `false`), and decide whether to renew, redirect or drop them.
3. **Watch for changes.** Schedule a run over your domain portfolio and compare NS, MX and CAA records from one run to the next.

## Limits to keep in mind

- **Caching.** Public resolvers cache answers, so a very fresh change can lag by the record's TTL.
- **SPF check is basic.** `spfValid` is a syntax check. It does not walk the include chain or test the 10-lookup limit, so a "valid" result is not proof that SPF will pass.
- **DKIM needs your selector.** The Actor cannot discover it.
- **Large TXT sets can be truncated** by the resolver.
- **Email addresses are removed.** The Actor replaces email addresses found in `txt`, `spf`, `caa`, `dmarc` and `dkim` with `[email removed]`, and leaves out the SOA contact. The values are therefore not byte-for-byte copies of the DNS answer. The policy checks are computed before removal.
- **Speed.** Domains are checked at most 8 at a time. A run of a few hundred domains takes a few minutes.
- Subdomains such as `mail.example.com` are checked as their own names. The domain names you enter are sent to Cloudflare and Google as DNS queries. Make sure your use follows the laws that apply to you.

## Cost

The Actor charges $0.001 per domain checked, however many record types you ask for, plus a small start charge of $0.00005 per GB of memory. A list of 500 domains would come to about $0.50 in per-domain charges. You can set a maximum cost per run in Apify, and the Actor stops cleanly when it is reached. Check the Pricing tab for the current price before a large run.
