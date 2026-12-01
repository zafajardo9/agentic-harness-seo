# Sitemap findings: https://www.filepino.com/

Index: AIOSEO v5.0.0.1, 6 children, 603 listed / 601 unique URLs. All XML valid, no file near 50k/50MB limits, no nested indexes, not gzipped (sitemap.xml.gz returns 200 but is not referenced).

## Pass
- XML valid for index + 6 children; sizes well within limits (post-sitemap 261 KB).
- 101 posts beyond crawl cap: all 101 returned 200 on HEAD. Crawl: 499/500 200 (1 timeout: /effect-of-the-corporation-code-to-filipino-businessmen/, recheck).
- Inline image entries present (image:loc x678 in post-sitemap); no separate image sitemap needed.
- XSL stylesheet (default-sitemap.xsl) is served by AIOSEO; no issue.

## Findings
1. **Noindex URLs in sitemap (High).** Evidence: 3 elementskit_content URLs (X-Robots-Tag noindex), 4 metform-form URLs (meta noindex,nofollow). Rec: exclude both post types from the AIOSEO sitemap (Search Appearance > Content Types > disable "Include in sitemap" / set noindex off sitemap) so elementskit_content-sitemap.xml and metform-form-sitemap.xml disappear.
2. **Redirected URL listed (Medium).** /what-every-startup-should-outsource/ 301s to /why-your-company-should-outsource-in-the-philippines/ (canonical points there). Rec: remove the old URL; the target is presumably already listed.
3. **Junk/utility pages indexable and listed (Medium).** /try-test/ (test page, modified 2026-08-17), /comment-approval/ (title "Comment Approval"), /payment-form/ (form page) all 200, indexable, in page-sitemap. Rec: delete or noindex test/utility pages, then drop from sitemap. /sitemap/ (HTML sitemap) and the form pages (hr-legal-templates-purchase-form, background-check-services-form, corporate-post-formation-compliance-services-form) are also candidates for noindex/exclusion; review.
4. **Duplicate entries within post-sitemap (Low).** 2 URLs listed twice: /ideal-services-to-outsource-to-the-philippines/ and /opc-vs-sole-proprietorship/. Rec: dedupe (likely plugin/CPT overlap or duplicate post IDs with same slug; check).
5. **Bulk-bumped lastmod (Medium).** Sitemap lastmod matches the page's own modified date (477/478 compared), so the sitemap is faithful to WordPress, but WordPress itself was bulk-updated: 482 of 601 URLs share lastmod date 2026-08-14 (post-sitemap lowest lastmod is 2026-08-14; oldest value across all posts), including posts published 2013-2019 (crawl: 423/499 pages "modified" 2026, only 27 published in 2026). Post-sitemap lastmod identical share by timestamp is low (0.04) because times differ by seconds, but the date is effectively uniform. This looks like a bulk save/search-replace/plugin update, not significant edits. Google learns to ignore lastmod when it is unreliable. Rec: avoid bulk re-saves (or restore real modified dates via DB), only touch modified on substantive edits. Also, index-level post-sitemap lastmod 2026-11-24 is fine.
6. **category-sitemap lastmod is 1970-01-01 for all 14 URLs (Medium).** Invalid/epoch dates (AIOSEO has no term modified date). Rec: omit lastmod for terms or upgrade AIOSEO; check whether category archives deserve to be indexed (thin archives) before keeping them.
7. **Host mismatch in robots.txt (Low-Medium).** robots.txt (served from www) declares https://filepino.com/sitemap.xml (apex). That URL returns 200 directly (no redirect observed on HEAD) and lists only www URLs/children, so crawlers get valid data, but it is cross-host and the apex serves duplicate content rather than redirecting. Rec: change the declaration to https://www.filepino.com/sitemap.xml; make apex 301 to www (also verify the apex page URLs redirect). Also submit the www sitemap in GSC for the www/domain property.
8. **Deprecated tags (Info).** Every post URL carries priority and changefreq (517 each). Ignored by Google; safe to leave or disable in AIOSEO.
9. **Coverage gaps (Low).**
   - Homepage links to /background-check-services (no slash) and /background-check/ which are not in the sitemap; both 200 with no redirect from the slashless form, so a duplicate URL variant exists. Verify canonical and fix the internal link to the canonical listed URL.
   - /events/ (Tribe Events, 200, indexable, self-canonical) is not in any sitemap; individual event URLs are not listed either. Add via AIOSEO custom/CPT option if events are meant to rank, otherwise ignore.
   - /ebooks/ and /ebooks/business-startup/ are in the sitemap; /ebooks/ links to no further child URLs. No gaps.
   - No author archive: /author/admin/ and /author/ 404, nothing listed. Fine.
   - /feed/ is not a sitemap candidate.
10. **Quality gates.** 41 "service" URLs: below 50-location threshold; no location doorway pattern detected from URL structure (not content-reviewed). No gate triggered.
