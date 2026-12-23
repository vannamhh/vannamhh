# freshbrand.co: fast landing pages for ad traffic on a bilingual WordPress site

- **Site:** https://freshbrand.co/en/
- **My role:** I run the technical side of this site: theme customisation, plugins, server, caching and updates.
- **How I work:** I use AI agents for much of the hands-on work. I set the task, approve the changes and answer for the result.
- **Stack:** WordPress, Elementor, Polylang, PHP 8.4, Cloudflare, Varnish, Redis, Ubuntu VPS

## The problem

The site runs Google Ads. Every ad click adds a unique ID to the URL (`?gclid=...`), so Cloudflare treated each click as a new page. Paid visitors skipped the cache and waited for WordPress to build the page.

## What I did

- Set Cloudflare to cache public pages, and to skip the admin area, login, API and logged-in users.
- Added a rule that drops ad-tracking parameters before the cache lookup. The visitor's address bar keeps them, so analytics and ad tracking still work.
- Limited the rule to URLs that contain only tracking parameters. Site search and other dynamic URLs still go to WordPress.

## Result

I checked the live site on 23 December 2026:

| Request | Cache | Time to first byte |
|---|---|---|
| 5 ad clicks, each with a different click ID | 5 of 5 served from cache | 0.20–0.25 s |
| 3 requests that skip the cache | 0 of 3 | 0.65–0.80 s |

This is a small check from one location, so your numbers will differ. You can run it yourself. Run it twice: the first request may show `MISS` if the cached copy has just expired.

```bash
curl -sI -A "Mozilla/5.0" "https://freshbrand.co/en/?gclid=anything123" | grep -i cf-cache-status
```

## Other work on this site and server

- Wrote [custom-polylang-slugs](https://github.com/vannamhh/custom-polylang-slugs), a small plugin for translated URL slugs. It runs on this site.
- Moved seven WordPress sites from PHP 8.3 to 8.4, with a backup and a rollback script ready for each site.
- Redirected about 600 old English URLs after the English site moved from a subdomain to `/en/`.
- Set up daily off-site database backups with 14-day retention.
