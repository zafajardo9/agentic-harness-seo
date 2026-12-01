# Technical SEO findings: https://www.filepino.com/ (checked 2026-11-25)

Scores: Technical 74/100, On-Page 72/100.

| # | Severity | Finding |
|---|---|---|
| 1 | High | Noindexed URLs listed in sitemap index. elementskit_content (3 URLs, X-Robots noindex) and metform-form (4 URLs, meta noindex,nofollow) sitemaps. Fix: exclude both post types in AIOSEO > Sitemaps. |
| 2 | High | 6,675 of 12,964 images (51%) lack alt text, and every one of the 499 crawled pages has at least one. The hero image on the homepage has alt="". Fix: add descriptive alt text to content images and mark decorative ones explicitly. |
| 3 | Medium | Sitemap host mismatch. robots.txt points to apex https://filepino.com/sitemap.xml, which returns 200 (it does not redirect) while the apex homepage 301s to www. Fix: declare https://www.filepino.com/sitemap.xml and 301 apex /sitemap.xml to www. |
| 4 | Medium | http://filepino.com goes http -> https apex -> https www (2 hops). Fix: redirect http apex straight to https www. |
| 5 | Medium | Missing security headers: no HSTS, X-Content-Type-Options, X-Frame-Options or frame-ancestors, or Referrer-Policy. Only CSP upgrade-insecure-requests and permissions-policy are present. x-powered-by: PHP/8.2.36 is exposed. Fix: add the headers via .htaccess or hPanel and remove x-powered-by. |
| 6 | Medium | 12 pages have no H1. Five are indexable money pages: /our-team/, /company-formation/, /philippine-visas/, /business-compliance/, /post-formation/. The other seven are elementskit and metform utility pages (noindexed). Fix: add one H1 to each indexable page. |
| 7 | Medium | Test and utility pages are indexable and in the sitemap: /try-test/ and /comment-approval/ (736 words each, identical, no meta description), also /payment-form/. Fix: delete them, or noindex and remove them from the sitemap. |
| 8 | Medium | Sitemap URL /what-every-startup-should-outsource/ returns 301 to /why-your-company-should-outsource-in-the-philippines/. The two pages also share a title and meta description (the only duplicate title). Fix: drop the redirected URL from the sitemap and make sure the target is the only version. |
| 9 | Medium | Blog pagination (/philippine-business-blog/page/2/) is meta noindex,nofollow with a canonical to page 1. Nofollow on paginated archives blocks link discovery of older posts, which then rely only on the sitemap. Fix: use "noindex, follow", or index the pages with self-canonicals. |
| 10 | Low | Titles and meta descriptions are over typical SERP lengths: 194 titles over 60 chars and 275 meta descriptions over 160. Many hub and category titles are thin ("Ebooks - FilePino", 7 meta descriptions under 70 chars), and 5 pages have no meta description (/try-test/, /comment-approval/, /category/featured/, 2 utility pages). 2 meta descriptions are duplicated. 14 pages have no og:image. |
| 11 | Low | 4 pages have 2 H1s: /ebooks/, /privacy-policy/ (same text twice), /visa-small-services/, /ebooks/business-startup/. |
| 12 | Low | /effect-of-the-corporation-code-to-filipino-businessmen/ timed out in the crawl, and the crawl p90 was 1.64s and max 11.2s. Retest it and check origin load. |
| 13 | Low | wp-sitemap.xml returns 302 (core sitemap redirect, which is fine). The Tribe /events/ page returns 200, but no events URLs are in the sitemap. Check that the plugin's archive pages are not creating thin or duplicate content. |
| 14 | Info | Positive: HTTPS with HTTP/2 and HTTP/3 (alt-svc h3), LiteSpeed and hcdn caching (x-litespeed-cache: hit), viewport meta is present and correct, canonicals are present on every page with no mismatches, server-rendered HTML (no JS-rendering dependency), median TTFB-ish fetch 0.38s, median 1,923 words per page, hreflang absent (not needed for a single-language site), fresh modified dates (423 of 485 pages modified in 2026). |
| 15 | Info | Security notes. /wp-json/wp/v2/users returns 403, /?author=1 returns 404 and /xmlrpc.php returns 403, so user enumeration and XML-RPC are blocked. /wp-json/ and the Tribe API root are advertised in headers, which is low risk. |
| 16 | Info | Not set up: no IndexNow key or ping (Bing, Yandex and Naver would benefit from it, for example through the AIOSEO IndexNow add-on), no llms.txt (404), and robots.txt has no AI-crawler policy (just Allow: /). Add Disallow rules for /wp-admin/ and internal search (/?s=). |
| 17 | Info | CWV (source inspection only, no CrUX data): 39 lazy-loaded images on the homepage, LCP image has fetchpriority=high (good), WebP via webpexpress, but the heavy Elementor and ElementsKit DOM, 234 KB median HTML and many plugins risk INP and LCP. Run PageSpeed Insights. Images carry width and height, which is good for CLS. |

## Scores
- Technical SEO: 74/100. The foundations are solid (HTTPS, canonicals, SSR, clean status codes, sitemap present). The deductions are for noindexed and redirected URLs in the sitemap, the apex and www host split, missing security headers, 2-hop redirects, indexable test pages and the pagination nofollow.
- On-Page SEO: 72/100. Strong content depth, 97% of pages have a single H1, canonical coverage is complete and internal linking is healthy (median 51 internal links). The deductions are for 51% of images missing alt text, 12 pages without an H1 (including core service pages), many overlong titles and meta descriptions, thin hub-page titles and a few duplicates.
