# ZenoIPTV Blog SEO Content Plan

Last updated: 26 December 2026

The blog is written for English-speaking readers in many countries, not only the US. This plan replaces the earlier seven-article plan from October 2026.

## Keyword data source

- **Source:** a Semrush broad-match export, `iptv_broad-match_us_2026-12-26.csv`.
- **US data only.** The export uses Semrush's **US database**. Volumes are monthly searches in the US, not worldwide figures. The export contains no data for any other country.
- **Columns copied:** volume, keyword difficulty (KD), CPC and intent, exactly as exported.

## Keyword mapping (10 articles)

| # | Article | URL | Primary keyword (volume / KD / CPC / intent) | Secondary keywords | Release | Status |
|---:|---|---|---|---|:---:|---|
| 1 | IPTV Service Guide: What It Is and How to Choose One | `/blog/iptv-service-buying-checklist.html` | iptv service: 9,900 / 5 / 1.41 / Commercial | none | 1 | Published 2026-12-26 |
| 2 | Best IPTV Services: How to Compare Providers | `/blog/best-iptv-services.html` | best iptv: 8,100 / 39 / 1.68 / Commercial | best iptv service: 4,400 / 35 / 0.00 / Commercial; iptv providers: 5,400 / 27 / 0.00 / Commercial | 1 | Published 2026-12-26 |
| 3 | IPTV Subscription Guide: Plans, Devices and Terms | `/blog/iptv-subscription-guide.html` | iptv subscription: 8,100 / 12 / 0.00 / Informational, Commercial | subscribe iptv: 1,000 / 18 / 1.79 / Informational, Commercial | 1 | Published 2026-12-26 |
| 4 | IPTV Free Trial: What to Check Before Subscribing | `/blog/iptv-free-trial-checklist.html` | free iptv trial: 480 / 5 / 0.00 / Informational, Commercial | none | 1 | Published 2026-12-26 |
| 5 | IPTV Chrome Extensions and Browser Players Explained | `/blog/iptv-chrome-extension-guide.html` | iptv plug in for chrome: 1,900 / 30 / 0.00 / Informational, Transactional | none | 2 | Planned |
| 6 | IPTV Reseller Guide: How It Works and What to Check | `/blog/iptv-reseller-guide.html` | iptv reseller: 880 / 6 / 0.00 / Informational, Commercial | none | 2 | Planned |
| 7 | IPTV on Fire Stick: Setup and Compatibility Guide | `/blog/iptv-fire-stick-guide.html` | iptv fire stick: 390 / 33 / 0.00 / Commercial | none | 2 | Planned |
| 8 | IPTV in the UK: How to Choose a Compatible Service | `/blog/iptv-uk-guide.html` | iptv uk: 880 / 15 / 0.00 / Informational, Commercial | none | 3 | Planned |
| 9 | IPTV in Canada: A Complete Guide | `/blog/iptv-canada-guide.html` | iptv canada: 880 / 48 / 0.00 / Commercial | none | 3 | Planned |
| 10 | Latino IPTV: A Guide to Spanish-Language Streaming | `/blog/latino-iptv-guide.html` | iptv latino: 590 / 24 / 0.00 / Commercial | none | 3 | Planned |

CPC is in USD.

### Keeping the articles from competing with each other

- **Service (1) vs. Best (2):** the service guide covers what IPTV is and how to judge one provider. "Best" covers comparing several providers side by side.
- **Service (1) vs. Subscription (3):** the subscription guide covers plans, devices, payment, renewal and cancellation. It does not repeat "how IPTV works".
- **Subscription (3) vs. Free trial (4):** the subscription guide mentions trials in one paragraph and links to Article 4.
- **Best (2) vs. UK/Canada (8, 9):** the country guides cover local rules and practicalities. They are not "best IPTV in [country]" rankings.
- **Chrome (5) vs. Fire Stick (7):** each covers its own device. Each links to the other but does not repeat its steps.

### Keywords not targeted

| Keywords | Reason |
|---|---|
| smartifilix iptv, reddit iptv, iptv professional, g2g iptv, 4klive iptv, b1g iptv, eaglecast iptv | Searches for another brand or website. Don't target them with articles. |
| great iptv (1,000 / 0 / 2.07 / Informational, Commercial) | May be a brand name: the results page shows sitelinks. Check the Google results before using it. |
| best iptv usa (1,000), best iptv for usa (720), best us iptv (720), best usa iptv (720) | US-only searches. Keep them for a possible future "IPTV in the USA" article (an 11th article). |

## Old URL mapping (Release 1)

| Old URL | Treatment | Response |
|---|---|---|
| `/blog/iptv-service-buying-checklist.html` | Reused for Article 1 (same search intent) | 200 |
| `/blog/iptv-free-trial-checklist.html` | Reused for Article 4 (same search intent) | 200 |
| `/blog/best-iptv-services-2026.html` | One-to-one 301 to `/blog/best-iptv-services.html`, set in `vercel.json` | 301 |
| `/blog/iptv-player-apps-explained.html` | Retired, with no equivalent replacement | 404 |
| `/blog/iptv-hdmi-encoder-guide.html` | Retired, with no equivalent replacement | 404 |
| `/blog/4k-iptv-checklist.html` | Retired, with no equivalent replacement | 404 |
| `/blog/indian-iptv-service-checklist.html` | Retired, with no equivalent replacement | 404 |

Retired URLs return 404 because their files no longer exist. Vercel then shows `404.html`.

**Rules for redirects:**

- Never redirect a retired URL to the homepage or the blog index.
- Add a 301 only when a replacement covers the same topic under a different URL.
- Vercel's `"permanent": true` sends a 308 code. Use `"statusCode": 301` when you want a 301.

## Confirmed business facts

The owner confirmed these on 26 December 2026. They are the only ZenoIPTV claims the articles may make, apart from what the pricing, FAQ and terms pages already state.

- A free trial is available. It lasts 24 hours. Do not add payment requirements, device limits or country conditions unless they are confirmed.
- ZenoIPTV has a reseller programme.
- The service is available in multiple countries worldwide. Do not imply it is available in every country.
- Spanish/Latino channels are available.
- Support recommends these player apps: **IBO Player Pro**, **TiviMate** and **Smarters Player Pro**. Use those exact names.
- Do not describe IBO Player Pro as owned by ZenoIPTV unless ownership is verified.
- Prices come only from `assets/js/config.js`, in euros. Do not hardcode prices in articles.

## Open items before Release 2 and Release 3

- **Reseller guide (6):** the terms of service (sections 3 and 5) currently forbid reselling. Update the terms to cover the reseller programme before publishing.
- **Fire Stick guide (7):** check which current Fire TV models allow installing apps from outside the Amazon Appstore, and what the setting is called now.
- **Chrome guide (5):** check the current Chrome Web Store options. Do not recommend specific extensions unless they are verified.
- **UK guide (8):** check current TV Licence rules, UK copyright enforcement and blocking orders, the Consumer Contracts Regulations on digital-service cancellation, and Ofcom's broadband guidance.
- **Canada guide (9):** check the Copyright Act and Federal Court site-blocking orders, the CRTC's role, consumer protection rules in each province (including Quebec), and internet providers' data cap practices.
- **Latino guide (10):** the results page for "iptv latino" shows a Knowledge panel. Check whether people are searching for one brand before relying on this keyword.
- **Other pages:** the FAQ, pricing and features pages do not mention the free trial yet. They are outside the scope of the blog work.

## How articles are built

- **URLs:** flat `blog/<slug>.html` files with `.html` URLs.
- **Host:** canonical URLs, `og:url`, structured data and sitemap entries all use `https://www.zenoiptv.com`.
- **Template:** reuse the shared header, footer and navigation, and the `page-hero`, `prose` and `notice` styles. Articles don't need new CSS.
- **Structured data:** `BreadcrumbList` and `BlogPosting`, with ZenoIPTV as author and publisher. Visible FAQ sections have no `FAQPage` markup, because those rich results are limited to government and health sites. Do not use `HowTo`, `Review` or `AggregateRating` markup.
- **Dates:** keep the visible date, `datePublished`/`dateModified`, the sitemap `lastmod` and the `blog.html` card date in sync.
- **Legal topics:** present them as general information and point readers to local official sources. Do not cite US agencies as if their rules applied everywhere.
- **Publishing:** when an article goes live, add it to `blog.html` and `sitemap.xml` in the same deploy.
