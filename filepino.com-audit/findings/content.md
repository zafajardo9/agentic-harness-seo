# Content Quality and E-E-A-T: filepino.com

Audit date: 2026-11-25. Scope: 500 crawled URLs (crawl.json), 492 re-downloaded for a full-text scan (412 BlogPosting pages), plus 13 pages read in full: homepage, /about-filepino/, /our-team/, /company-incorporation-services-philippines/, /how-to-register-a-corporation-in-the-philippines/, /9g-work-visa-philippines/, /who-is-entitled-to-13th-month-pay-in-the-philippines/, /what-happens-to-a-philippine-spouse-visa-after-separation-or-divorce/, the pre-2019 posts /minimum-capital-stock-for-stock-corporations/ (2018), /how-to-use-the-secs-online-company-registration-system/ (2018) and /cost-of-registration-in-the-philippines-corporations/ (2018), plus /our-ultimate-guide-to-registering-a-corporation-in-the-philippines/ and /requirements-for-obtaining-a-9g-working-visa-in-the-philippines/.
Tools: render_page.py (raw mode, no browser launched), content_quality.py, content_verify.py, metadata_template.py (site-wide, 499 pairs), and a regex scan of all posts for outdated regulatory markers.

Classification: YMYL-adjacent (corporate law, tax, labor, immigration). Accuracy and accountability carry the most weight here.

---

## Scores

| Dimension | Score |
|---|---|
| **Content Quality (overall)** | **48 / 100** |
| E-E-A-T (weighted) | 47 / 100 |
| - Experience (20%) | 55 |
| - Expertise (25%) | 45 |
| - Authoritativeness (25%) | 50 |
| - Trustworthiness (30%) | 40 |
| AI citation readiness | 52 / 100 (new 2025-26 posts ~70, legacy posts ~35) |
| Templated metadata risk | Low (templated_ratio 0.0, no shared CTA phrases) |

---

## Findings

### 1. Bulk date-bumping: "Updated" dates do not reflect real edits (Critical)
- **Evidence:** 380 of 500 URLs have `dateModified` 2026-08-14. All were stamped between 03:09 and 03:42 UTC (80 at 03:33, 59 at 03:15, 40 each at 03:32, 03:36 and 03:37). Pages show this date to readers as "Updated: August 14, 2026" and in `article:modified_time` and JSON-LD `dateModified`. Pages with this "updated" stamp still contain clearly outdated content:
  - /minimum-capital-stock-for-stock-corporations/ (Published Dec 5, 2018, "Updated Aug 14, 2026") explains the repealed Corporation Code (BP 68) Secs. 12-13 rule: 25% of capital subscribed, 25% of that paid, minimum P5,000. RA 11232 (Revised Corporation Code, 2019) removed it.
  - /how-to-use-the-secs-online-company-registration-system/ ("Updated Aug 14, 2026") is a step-by-step guide to SEC CRS, which has been replaced by eSPARC/OneSEC. It also tells readers to go to "Secretariat Bldg., PICC Complex, Pasay City", which is no longer the SEC's office.
  - 75 legacy titles still carry the old "- Trusted Company Formation Service Provider in the Philippines" suffix, which shows they were never re-edited.
- **Why it matters:** The QRG treats misleading freshness signals as a trust problem, and Google's guidance says not to change dates without substantive updates. On YMYL tax and legal pages, a false "Updated 2026" label makes a stale rule look current.
- **Recommendation:** Restore `dateModified` to the last real content edit for every page touched in the 2026-08-14 batch. Show "Updated" only when the content was materially revised, and add a "What changed" note. Find the plugin or bulk job that caused the bump (likely a template or SEO-plugin resave) and stop it from changing post dates.

### 2. Outdated or wrong regulatory facts in money and legal content (Critical)
- **Evidence (full-text scan of 412 posts):**
  - **BIR Annual Registration Fee of P500** (abolished by RA 11976 / EOPT Act, effective Jan 2024) is still presented as current in 6 posts. These include /cost-of-registration-in-the-philippines-corporations/ ("payable on or before January 31 every year", counted in the cost table), /guide-to-bir-registration-for-online-businesses/, and /bir-registration-for-online-sellers-a-comprehensive-guide-for-lazada-shopee-and-other-platforms/ (published 2025). The site's own post /tax-updates-eopt-bir-revenue-regulations-rr-3-2024/ covers EOPT, so the site contradicts itself.
  - **PHP 5,000 minimum paid-up capital / 25% rule** (pre-2019) appears on 7+ pages: the **service page** /company-incorporation-services-philippines/ FAQ ("as little as PHP 5,000 capital"), /domestic-corporation-registration-philippines/ (2025), /foreign-investment-in-the-philippines/ (2025), /our-ultimate-guide-to-registering-a-corporation-in-the-philippines/ (which says in the same article that the minimum capital was abolished and that PHP 5,000 plus a 25% paid-up Treasurer's Affidavit is required), /minimum-capital-stock-for-stock-corporations/, /a-foreigners-guide-to-business-incorporation-in-the-philippines/, and /revised-corporation-code-now-allows-single-person-registered-corporations/.
  - **Retail Trade USD 2.5M minimum** (changed to PHP 25M by RA 11595, 2022) appears in /understanding-retail-trade-law/ (published 2022) and /our-ultimate-guide-.../. /foreign-investment-negative-list-finl-in-the-philippines/ states the correct figure, so the site contradicts itself again.
  - **Old Corporation Code cited with no mention of the Revised Corporation Code:** 11 posts, including the /corporation-code-of-the-philippines-*/ series (stocks, books and records, mergers), /how-to-amend-articles-of-incorporation-and-by-laws/, /how-to-transfer-shares-of-stocks-in-the-philippines/, /reportorial-requirements-of-corporations-registered-with-the-sec/ and /how-to-register-a-non-stock-non-profit-in-the-philippines/.
  - **SEC CRS** (old system) appears in 6 posts. **SEC at PICC/Mandaluyong** appears in 9 posts (e.g. the ultimate guide says "SEC Main Office in Mandaluyong City").
  - "Official receipts" appears in 42 posts. EOPT replaced ORs with invoices as the primary document. Some mentions may be historical, so review them.
  - /who-is-entitled-to-13th-month-pay-in-the-philippines/ (Nov 2026) lists "certain domestic or personal services arrangements" as excluded and has a garbled line ("Employers who are paid on a purely commission..."). Kasambahay have been entitled to 13th month pay under RA 10361 since 2013.
- **Recommendation:** Run a regulatory accuracy sweep in this order: (a) service pages, (b) fee and cost posts, (c) the corporation and capital cluster, (d) BIR and EOPT. Keep a register of facts that can go stale (fees, capital thresholds, systems, office addresses) and the URLs that state each one, and update them together when a rule changes. Have a licensed lawyer or CPA review each fix and record the review (see Finding 3).

### 3. No accountable authorship or expert review on YMYL content (High)
- **Evidence:** Every sampled post has `<meta name="author" content="FilePino">`, and the BlogPosting `author` is a Person named "FilePino" (/author/filepino/) with the default gravatar. No visible byline, "Reviewed by", credentials or author bio appears on any of the 13 pages read. Only 1 of 412 posts has a "not legal advice / informational purposes" disclaimer (/how-to-get-a-drivers-license-...). The firm does have real expertise: Atty. Marie Christine Duran-Schulze (JD, MBA, founder) and "Atty. Wendy" (JD, California Foreign Legal Consultant) on /our-team/. None of that expertise is attached to the content.
- **Recommendation:** Add real author and "Legally reviewed by Atty. ___, Roll of Attorneys No. ___ / CPA Lic. ___" bylines with a review date on all tax, legal and immigration content. Create /author/ pages with credentials, IBP/PRC verification links and LinkedIn. Mark up `author` and `reviewedBy` as real Person entities with `sameAs`. Add a short legal disclaimer to YMYL posts.

### 4. Few primary-source citations (High)
- **Evidence:** 336 of 412 posts (82%) have no link to a .gov.ph, Official Gazette or LawPhil source in the body. content_verify.py found 100% of factual claims uncited on the cost-of-registration post (7/7), the incorporation service page (4/4), the SEC registration page (5/5) and minimum-capital (4/4). The 13th-month post names PD 851 but links nothing. Counter-examples worth copying: the spouse-visa post links BI's 13(a) page and the MC 2025-008 PDF, and the ultimate guide links SEC, BIR and DILG.
- **Recommendation:** Link every fee, deadline, threshold and legal rule to the primary source (SEC fee schedule and registration calculator, BIR RR/RMC, DOLE DO, BI MC, IPOPHL, LawPhil for RA/PD text). Put a "Sources" block at the end of each YMYL post.

### 5. Inconsistent facts across pages: fees, addresses, phones (High, Trust)
- **SEC fees for the same PHP 1M stock corporation:** /how-to-register-a-corporation-in-the-philippines/ lists STB PHP 150, By-laws PHP 1,000, Legal research PHP 30, DST PHP 30, total PHP 3,310. /cost-of-registration-in-the-philippines-corporations/ lists STB PHP 470, By-laws PHP 1,010, LRF PHP 10, DST ~PHP 1,575, total ~PHP 11,000.
- **NAP:** The homepage shows two HQ addresses: "1212 High Street South Corporate Plaza Tower 2, 26th St, BGC" (header pop-up) and "Unit 1007, One World Place, 32nd St, BGC" (footer and service menu). It also shows different landlines, (02) 8478 5826 vs (02) 7116 3477 / 7000 7500. Legacy posts still use (02) 8478-5826.
- **9G requirements** differ between the service page /9g-work-visa-philippines/ (CGAF, current BI list) and /requirements-for-obtaining-a-9g-working-visa-in-the-philippines/ (old "Form No. 2", "FA Form No. 11", 4 photos, "valid one year").
- **Recommendation:** Keep one canonical fee table and one current address/phone block, and make every page pull from them (Elementor global widget or a shortcode). Fix the legacy contact CTAs.

### 6. Unsubstantiated trust claims on the homepage and About page (Medium)
- **Evidence:** The "Our Key Partners and Accreditations" strip shows Bureau of Immigration and PAGCOR logos next to sister companies (Duran & Duran-Schulze Law, TeleHR, Akasya, FileDocsPhil), Security Bank, CMAP and M Lhuillier. There is no accreditation number, explanation or link, and every logo has an empty alt. In the static HTML the stat counters render as "Years of Experience / Global Partners / ... 0 + Clients Worldwide", so crawlers and AI extractors see "0+ clients". "Leading and most trusted" appears in the homepage meta with nothing to back it up. All 10 testimonials use first name plus initial (or a company with no link), with no photo, date, company or link to Google reviews.
- **Footer logo links to `https://filepino.eunika.site/`** (looks like a staging or dev domain) on every page.
- **Recommendation:** Explain each government logo (e.g. "BI-accredited liaison, accreditation No. ___") or remove it. Render counters server-side with real numbers. Link testimonials to the Google Business Profile or a third-party review platform, and use full names, companies and dates where clients consent. Point the footer logo to the production domain.

### 7. Keyword cannibalization between service pages and blog posts (High)
Clusters found from crawl.json titles (S = service page):
- **Register a corporation:** S /how-to-register-a-corporation-in-the-philippines/ ("SEC Registration: How to Register a Corporation...") and S /company-incorporation-services-philippines/ compete with /registering-a-corporation-in-the-philippines/ ("Registering a Corporation in the Philippines (Basic Guide)"), /our-ultimate-guide-to-registering-a-corporation-in-the-philippines/ ("How to Register a Corporation in the Philippines (Basic Guide)", nearly the same title as the service page), /how-to-incorporate-a-company-in-philippines/, /a-foreigners-guide-to-business-incorporation-in-the-philippines/, /step-by-step-sec-registration-guide-in-the-philippines-requirements-fees-and-process/, /a-comprehensive-guide-to-corporation-registration-in-the-philippines-2026/, /domestic-corporation-registration-philippines/ and /sec-esparc-company-registration-philippines/. That is about 10 URLs on one intent.
- **Corporation cost:** /cost-of-registration-in-the-philippines-corporations/ vs the fees sections of the step-by-step guide and the SEC service page (with conflicting numbers, see Finding 5).
- **BIR registration:** S /bir-registration-philippines/ vs /bir-registration-certificate-of-registration-philippines/ ("BIR Registration Process, Requirements, and Fees") vs /guide-to-bir-registration-for-online-businesses/ vs /bir-registration-for-online-sellers-.../.
- **9G visa:** S /9g-work-visa-philippines/ vs /requirements-for-obtaining-a-9g-working-visa-in-the-philippines/.
- **AEP:** S /alien-employment-permit-aep-philippines/ vs /alien-employment-permit-aep-application-requirements-process-philippines/ vs /do-you-need-to-get-an-alien-employment-permit-aep/ (2017).
- **Trademark:** S /trademark-registration-philippines/ vs /trademark-registration-requirements-process-philippines/. The two TM-symbol posts (/difference-between-tm-and-r-symbol-in-trademark/ and /difference-between-tm-and-r-and-c-symbol-in-trademark-in-the-philippines/) are near-duplicates.
- **Bookkeeping (7 URLs), payroll (12), background checks (29).** S /background-check-services/ vs /background-check-philippines-ultimate-guide/ and /how-background-checking-works-in-the-philippines/.
- **Business closure:** S /company-closure-service-philippines/ vs /business-retirement/ vs /bir-retirement-for-companies/.
- **Representative office:** two posts with "how to set up" intent.
- **Recommendation:** Pick one URL per transactional intent (the service page) and one comprehensive guide per informational intent. 301-merge the others (e.g. merge /registering-a-corporation-.../, /our-ultimate-guide-.../ and /how-to-incorporate-a-company-.../ into a single updated guide). De-optimize "how to register" wording in service page titles, or move the guide content off the service page. Link every guide to its service page with consistent anchor text.

### 8. Duplicate metadata pairs (Medium)
- **Evidence:** "Learn why your company should outsource to the Philippines, including cost savin..." is shared by /what-every-startup-should-outsource/ and /why-your-company-should-outsource-in-the-philippines/. The first now redirects to the second, but it is still in the sitemap/crawl, so remove it from the sitemap. "Take a deep dive into Philippine business culture, exploring key aspects such as relationship-building..." is shared by /a-deep-dive-into-the-philippine-business-culture/ (correct) and **/tips-on-how-to-start-a-business-the-right-way/** (wrong: that post is "5 Tips on How to Start a Business the Right Way", so its description is copied from another post). metadata_template.py site-wide: site_risk low, templated_ratio 0.0, no shared CTA phrases, so there is no sign of bulk-generated metadata. Of 499 pairs, 194 titles are over 60 characters and 275 descriptions over 160. Five pages have no description (/try-test/, /comment-approval/, /category/featured/, ...).
- **Recommendation:** Write a unique description for /tips-on-how-to-start-a-business-the-right-way/. Drop the redirected URL from the sitemap. Remove the 75 legacy "- Trusted Company Formation Service Provider..." title suffixes.

### 9. Thin, utility and test pages are indexable (Medium)
- **Evidence:** /try-test/ (about 0 words of main content, a test page, published 2026-08-17), /comment-approval/ (0 words, no description) and /payment-form/ (about 30 words, a currency form) are all `max-image-preview:large` with no noindex. The hub pages /company-formation/, /philippine-visas/, /business-compliance/ and /post-formation/ have about 80 words of unique main content, no H1, and descriptions with typos ("post-business formation service provide"). /our-team/ has no H1, and staff below the two attorneys are listed by first name only (Estella, Lhiza, Angelique, Patrick). The 7 /metform-form/ and /elementskit-content/ fragments are crawlable (4 are noindexed).
- **Recommendation:** Delete /try-test/ and /comment-approval/ (410 or noindex), noindex /payment-form/ and all builder fragments. Expand each hub to 500+ words of real overview content (who it is for, process, timelines, fees, links to children) with an H1. Give the team page an H1, full names, credentials and photos.

### 10. Legacy blog backlog (Medium)
- **Evidence:** 75 posts published before 2019, including year-dated titles: /home-based-business-ideas-for-2018/, /2018-withholding-updates-the-latest-bir-guidance/, /the-effects-of-new-tax-reform-on-filipino-consumers/, /new-bureau-of-immigration-satellite-office-now-open-in-sm-aura-taguig/, /airlines-to-the-philippines-book-the-cheapest-ticket-to-the-islands/ and /top-4-leading-startups-in-the-philippines/. A cluster of 2018 GDPR and data-privacy posts (8 posts) overlaps heavily. One post (/effect-of-the-corporation-code-to-filipino-businessmen/) timed out during the crawl.
- **Recommendation:** Triage with GSC clicks. Update and consolidate posts that have traffic or links. Noindex or 410 news posts with an expiry date and off-topic posts (airline tickets). Merge the 8 data-privacy posts into one current DPA/NPC guide.

### 11. Positive signals (Info)
- **Founder story with first-hand experience:** /about-filepino/ gives a specific history (founded 2012, partner buy-out in 2016, Security Bank Beyond Banking Partnership since Sept 2024) and names a lawyer founder with a sister law firm.
- **Strong recent content:** /what-happens-to-a-philippine-spouse-visa-after-separation-or-divorce/ (Oct 2026) cites the specific BI Memorandum Circular (Nov 20, 2025) and links the PDF, uses question-format H2s, a "Content Overview" summary and careful hedging. Use it as the template for all YMYL content.
- **No AI-content flags:** content_quality.py found no filler or AI-pattern phrases on 12 of 13 pages (About page: "navigating the", "cutting-edge", ai_pattern_score 30). Overall quality scores ranged 70-92. Prose is clean. The problems are accuracy and accountability, not genericness.
- **Real engagement:** comment threads on legacy guides (e.g. the CRS guide) get staff replies within a day.
- **Readability:** Flesch Reading Ease 20-51 (grade 9-16). Service and team pages are dense (FRE 13-25). Shorten sentences on service pages, because the audience includes non-native English speakers.

---

## AI citation readiness (52/100)
- **Strengths:** New posts use question H2s, a "Content Overview" lead summary, bullet lists and FAQ blocks on service pages. BlogPosting, Organization and Breadcrumb schema are present.
- **Weaknesses:** Facts conflict across pages (an LLM may quote the wrong fee). Primary sources are rarely cited. Authorship is anonymous. Stale "updated" dates make old rules look current. Counter stats render as "0+". Most legacy posts have no summary or quotable definitions. The Organization `email` in schema contains a zero-width space (`info@filepino.com​`).

## Priority actions
1. Correct the regulatory errors on service pages and fee posts (ARF, PHP 5,000/25%, Retail Trade, CRS/PICC), and reconcile the SEC fee tables. **Critical**
2. Revert the bulk 2026-08-14 `dateModified` stamps and show "Updated" only for real revisions. **Critical**
3. Add lawyer/CPA author and reviewer bylines, author pages, `reviewedBy` schema and disclaimers. **High**
4. Consolidate the corporation-registration cluster (about 10 URLs) and other service/blog duplicates. **High**
5. Add primary-source citations to every YMYL claim. **High**
6. Unify NAP, substantiate partner logos, fix the staging footer link, render counters server-side, and use verifiable testimonials. **High/Medium**
7. Noindex or delete test and utility pages, and expand the hub pages. **Medium**

## Score justification
The content is written fluently, covers the topics broadly (485 posts across formation, tax, HR, immigration and IP), and the newest posts show good structure and some primary-source citing. In a YMYL niche, though, the site loses most points on trust and accuracy. Repealed rules and abolished fees are presented as current, including on a service page. About 380 pages carry a bulk "Updated" date that hides how old they are. No named lawyer or accountant authors or reviews the content even though the firm employs them. Fees, addresses and phone numbers conflict between pages. Heavy cannibalization spreads authority over about 10 URLs for the core "register a corporation" intent. Result: Content Quality **48/100**.

## Structured findings (audit-data.json, category: Content Quality)
```json
{"category":"Content Quality","score":48,"eeat":{"experience":55,"expertise":45,"authoritativeness":50,"trustworthiness":40,"weighted":47},"ai_citation_readiness":52,
"metadata_template":{"site_risk":"low","templated_ratio":0.0,"shared_cta_phrases":{}},
"findings":[
{"id":"CQ-01","title":"Bulk dateModified bump (380 URLs on 2026-08-14 03:09-03:42 UTC) shown as visible 'Updated' date on unchanged legacy posts","severity":"Critical"},
{"id":"CQ-02","title":"Outdated/incorrect regulatory facts: BIR P500 ARF (6 posts), PHP 5,000/25% capital rule (7+ incl. service page), Retail Trade USD 2.5M, SEC CRS/PICC, old Corporation Code (11 posts)","severity":"Critical"},
{"id":"CQ-03","title":"No named author/reviewer on YMYL content; generic 'FilePino' Person author; 1/412 posts with disclaimer","severity":"High"},
{"id":"CQ-04","title":"82% of posts (336/412) cite no government/primary source","severity":"High"},
{"id":"CQ-05","title":"Conflicting SEC fee tables, two HQ addresses, multiple landlines, conflicting 9G requirements","severity":"High"},
{"id":"CQ-06","title":"Unsubstantiated BI/PAGCOR logos, '0+ clients' counter in HTML, first-name-only testimonials, footer link to staging domain filepino.eunika.site","severity":"Medium"},
{"id":"CQ-07","title":"Keyword cannibalization: ~10 URLs for 'register a corporation'; service vs blog overlap for BIR, 9G, AEP, trademark, closure, bookkeeping, payroll, background checks","severity":"High"},
{"id":"CQ-08","title":"Duplicate meta: /tips-on-how-to-start-a-business-the-right-way/ uses business-culture description; outsource pair (one redirected); 75 legacy title suffixes","severity":"Medium"},
{"id":"CQ-09","title":"Indexable test/utility pages (/try-test/, /comment-approval/, /payment-form/); ~80-word hub pages without H1","severity":"Medium"},
{"id":"CQ-10","title":"75 pre-2019 posts incl. year-dated and off-topic content needing triage/consolidation","severity":"Medium"},
{"id":"CQ-11","title":"Positive: founder story, strong recent spouse-visa post with BI MC citation, no AI-pattern flags","severity":"Info"}]}
```
