# GEO / AI Search Readiness: filepino.com

Audit date: 2026-11-25. Pages checked: homepage, /how-to-register-a-corporation-in-the-philippines/, /who-is-entitled-to-13th-month-pay-in-the-philippines/, /9g-work-visa-philippines/, /company-incorporation-services-philippines/. Site-wide data comes from raw/crawl.json (500 URLs, including 414 of the 517 posts).

## GEO Readiness Score: 53 / 100

| Dimension | Weight | Score | Weighted |
|---|---|---|---|
| Citability | 25% | 58 | 14.5 |
| Structural Readability | 20% | 55 | 11.0 |
| Multi-Modal Content | 15% | 30 | 4.5 |
| Authority & Brand Signals | 20% | 30 | 6.0 |
| Technical Accessibility | 20% | 85 | 17.0 |
| **Total** | | | **53** |

**AI Search Readiness (citability) sub-score: 53 / 100**

Platform estimates (these are judgement calls, not measured visibility; no DataForSEO data was available):
- Google AI Overviews: 55. Googlebot can crawl the pages and the topics match common queries. The pages have no tables, no visible dates or authors, and several posts cover the same topic.
- ChatGPT Search: 45. OAI-SearchBot gets a 200 response. The brand entity is weak: there is no Wikipedia or Wikidata entry, and the name is easy to confuse with "Filipino".
- Perplexity: 50. PerplexityBot gets a 200 response and new posts are recent. The guides cite no official sources, which Perplexity favours.
- Bing Copilot: 50. bingbot gets a 200 response. The sitemap line in robots.txt points to a non-www URL that redirects.

## AI crawler access (live UA test against /how-to-register-a-corporation-in-the-philippines/)

robots.txt is `User-agent: * / Allow: /` with no rules for specific AI crawlers. Every user agent below got HTTP 200 and the same 387,172-byte body. No Hostinger CDN or WAF bot blocking was seen.

| Crawler | What it governs | Status |
|---|---|---|
| OAI-SearchBot | ChatGPT Search citations | Allowed (200) |
| Claude-SearchBot | Claude search citations | Allowed (200) |
| PerplexityBot | Perplexity search | Allowed (200) |
| Googlebot | Google Search + AI Overviews / AI Mode | Allowed (200) |
| bingbot | Bing / Copilot grounding | Allowed (200) |
| GPTBot | OpenAI model training only | Allowed (200) |
| ClaudeBot | Anthropic model training only | Allowed (200) |
| Google-Extended | Gemini/Vertex training and grounding; does not affect Search or AI Overviews | Allowed (robots token, no UA block) |
| CCBot | Common Crawl / training | Allowed (200) |
| Applebot-Extended | Apple Intelligence training only | Allowed (robots token) |

Caveat: these tests spoofed the user-agent string only. Real bot IP ranges could still be treated differently by the CDN, so check server logs for 403 or 429 responses to the real bots.

## llms.txt / RSL

- /llms.txt: missing (404). /llms-full.txt: missing (404).
- RSL 1.0 (/license.xml, /.well-known/rsl.xml): missing (404).
- Google Search ignores llms.txt and no major AI search engine confirms it uses the file, so treat it as optional and low priority.

## Findings

### 1. Guides give no sources for regulatory claims
- Severity: High
- Evidence: The corporation, 13th-month and 9G pages have no outbound links to SEC, BIR, DOLE, the Bureau of Immigration or the Official Gazette. The 13th-month post names PD 851 and DOLE three times without linking to either. The only government link found is sec.gov.ph, on a card on /company-incorporation-services-philippines/. The SEC fee breakdown (PHP 3,310 total) gives no source and no "as of" date.
- Recommendation: Link each legal or fee claim to its primary source: the PD 851 text, DOLE labor advisories, the SEC fee schedule and eSPARC page, BI 9(G) requirements, and BIR RRs/RMCs. Add "Fees as of <month year>, per SEC MC No. x". Perplexity and AI Overviews favour passages they can attribute and verify.

### 2. No visible author or named expert; the author is a "Person" called FilePino
- Severity: High
- Evidence: JSON-LD author is `{"@type":"Person","name":"FilePino"}` (/author/filepino/), with a Gravatar placeholder image. No byline, reviewer or credentials appear on the page. The pages say "corporate lawyers" handle the work, but none is named.
- Recommendation: Add named authors or reviewers (for example, "Reviewed by Atty. X, corporate lawyer") with author pages that list credentials such as an IBP roll number and LinkedIn profile. In schema, use a real Person, or set author to the Organization. These are legal and tax (YMYL) topics, so this matters.

### 3. No visible dates on guides
- Severity: Medium
- Evidence: Dates exist only in metadata (datePublished and dateModified, e.g. 2025-03-28 and 2025-09-17 on the corporation guide). The page text shows no "Last updated". Every crawled post has a 2026 dateModified, which looks like a bulk update rather than real editorial changes.
- Recommendation: Show "Last updated / Reviewed on" under each H1 and change dateModified only when the content really changes. Fees, visa rules and tax rates change every year, and AI engines prefer content that is clearly current.

### 4. Fees, requirements and timelines are bullet lists, not tables
- Severity: Medium
- Evidence: All 5 pages have 0 `<table>` elements. The SEC fee breakdown is a bulleted list, and Elementor splits one item ("Stock and Transfer Book (STB) Registration") across broken markup. No page states processing times (for example, SEC approval in X days or the 9G timeline).
- Recommendation: Use HTML tables for fee breakdowns (item, basis, amount), timelines (step, agency, typical duration) and eligibility (employee type, entitled yes/no, legal basis). Add a one-line answer to "How long does it take?" on each process page.

### 5. Service and guide pages open with sales copy instead of the answer
- Severity: Medium
- Evidence: /how-to-register-a-corporation-in-the-philippines/ opens with "At FilePino, we specialize in guiding businesses..." before any definition, and /9g-work-visa-philippines/ starts the same way. By contrast, the 13th-month post gives a direct answer in its second paragraph ("entitlement ... is not limited to regular employees") and has a "Content Overview" summary, which is the right pattern.
- Recommendation: Open each guide with a 40-60 word answer: what it is, who needs it, the total cost, how long it takes and which agency handles it. Move the sales pitch below that.

### 6. Headings on service pages are labels, and boilerplate fills the heading outline
- Severity: Medium
- Evidence: The 13th-month post has 10 question-style headings out of 30, which is good. The service pages have only 2 to 5 of 40 to 46. Each page repeats "Stay In Touch" as an H2 three times, has 10 testimonial H3s, and uses an H4 for "Contents". Step headings such as "Avail Nominee Directors and Other Corporate Services." are sales steps, not process steps.
- Recommendation: Rename H2s as questions ("How much does SEC registration cost in 2026?", "How long does a 9G visa take?"). Change footer and testimonial widget titles from heading tags to styled `<p>` or `<div>`.

### 7. Several posts cover the same topic
- Severity: Medium
- Evidence: Posts on SEC registration include /how-to-register-a-corporation-in-the-philippines/, /step-by-step-sec-registration-guide-in-the-philippines-requirements-fees-and-process/ and /cost-of-registration-in-the-philippines-corporations/. Some posts are old, for example /2018-withholding-updates-the-latest-bir-guidance/.
- Recommendation: Pick one canonical, current guide per question and merge or redirect the rest. Add notes to old regulatory posts saying what has changed.

### 8. Weak entity graph
- Severity: Medium
- Evidence: The Organization node has no `sameAs`. Only the separate LocalBusiness node lists Facebook, Instagram and LinkedIn. The two nodes are not linked by @id. The Organization `email` value ends in a zero-width space (U+200B). Wikipedia and Wikidata have no entity. youtube.com/@filepino belongs to an unrelated creator. YouTube, Bing and Wikipedia searches autocorrect "FilePino" to "Filipino", so the brand name is easy to confuse.
- Recommendation: Merge Organization and LocalBusiness under one @id. Add sameAs for LinkedIn, Facebook, Instagram and any Google Business Profile or directory listings. Remove the U+200B character from the email. Add `alternateName`, `foundingDate`, `areaServed` and `knowsAbout`. Use "FilePino" the same way everywhere, and claim the matching YouTube handle.

### 9. No third-party brand signals found (YouTube, Reddit, Wikipedia)
- Severity: Medium
- Evidence: YouTube search returned no FilePino videos. Wikipedia returned 0 results. Wikidata has no entity. Reddit and DuckDuckGo blocked automated checks, and Bing returned unrelated results, so these checks were limited. No YouTube embeds were found on the site.
- Recommendation: Start a YouTube channel with short explainers that match the top guides (SEC registration, 9G visa, 13th month pay, BIR registration) and embed the videos on those guides. YouTube mentions correlate most strongly with AI citations. Answer real questions in r/Philippines, r/phinvest and r/PHBusiness, disclosing the affiliation. Get listed in business directories and the PH chamber of commerce, and seek coverage in PH business media.

### 10. Footer logo links to a dead staging domain on every page
- Severity: Medium
- Evidence: The footer logo links to `https://filepino.eunika.site/`, which does not resolve (curl returns code 000). It appears on all 5 pages checked and comes from the shared template.
- Recommendation: Point the footer logo to https://www.filepino.com/.

### 11. Broken internal link on the incorporation page
- Severity: Low
- Evidence: The Nominee Director card on /company-incorporation-services-philippines/ links to `href="http://nominee-director-services/"`, a URL with no valid host. Three other cards link to third-party sites in new tabs (duranschulze.com, telehrsolutions.com, akasyavirtualoffice.com).
- Recommendation: Change it to `/nominee-director-services/`. Check whether the partner links should carry `rel="sponsored"` or `rel="nofollow"`.

### 12. FAQ answers have no matching schema
- Severity: Low
- Evidence: Each service page has a good FAQ block of self-contained 40-80 word answers, but no page has FAQPage markup.
- Recommendation: Keep the FAQ blocks. Google limits FAQ rich results to government and health sites, so FAQPage markup is optional. Marking the guides up as Article or BlogPosting with a real author is worth more.

### 13. Multi-modal content is thin
- Severity: Low
- Evidence: The pages have no video, no tables and no process diagrams. 34 of 56 images on the homepage have no alt text.
- Recommendation: Add process infographics with descriptive alt text and captions, short videos, and the tables from Finding 4.

### 14. Technical access is good, with minor issues
- Severity: Info / Low
- Evidence: Pages are server-rendered (WordPress, Elementor, LiteSpeed cache and Hostinger CDN cache hits). is_spa is false, so all content is in the raw HTML. robots.txt has `Sitemap: https://filepino.com/sitemap.xml`, which is non-www and returns a 301. llms.txt is missing.
- Recommendation: Change the Sitemap line to the www URL. A curated llms.txt listing the top 30 guides is optional.

## Top 5 highest-impact changes

1. **Cite primary sources and add "as of" dates to fees and legal claims** on the top 50 regulatory guides. Effort: Medium (2-4 days of editorial work).
2. **Add named, credentialed authors or reviewers, show "Last updated" dates, and fix the author schema.** Effort: Medium (1-2 days of template and schema work, plus author bios).
3. **Open each guide with a 40-60 word answer and add fee, timeline and eligibility tables.** Effort: Medium (about 1 hour per page; start with the top 20 pages by traffic).
4. **Build the entity: merge Organization and LocalBusiness schema, add sameAs, launch a YouTube channel with explainers embedded on the guides, and take part on Reddit.** Effort: High (ongoing), schema part Low (1 hour).
5. **Clean up the templates: replace the boilerplate headings, fix the dead eunika.site footer link and the broken nominee link, and merge posts that cover the same topic.** Effort: Low to Medium (template fixes take under 2 hours; merging posts takes 1-2 days).

## Structured findings (audit-data.json, category "AI Search Readiness")

```json
{
  "category": "AI Search Readiness",
  "score": 53,
  "dimensions": {"citability": 58, "structural_readability": 55, "multimodal": 30, "authority_brand": 30, "technical_accessibility": 85},
  "platform_scores": {"google_aio": 55, "chatgpt_search": 45, "perplexity": 50, "bing_copilot": 50},
  "crawler_access": {"OAI-SearchBot": "allowed", "Claude-SearchBot": "allowed", "PerplexityBot": "allowed", "Googlebot": "allowed", "bingbot": "allowed", "GPTBot": "allowed", "ClaudeBot": "allowed", "Google-Extended": "allowed", "CCBot": "allowed", "Applebot-Extended": "allowed"},
  "llms_txt": "missing",
  "rsl": "missing",
  "findings": [
    {"id": "geo-sources", "title": "Regulatory guides cite no primary sources", "severity": "high"},
    {"id": "geo-author", "title": "No named author or reviewer; author schema is a Person named FilePino", "severity": "high"},
    {"id": "geo-dates", "title": "No visible last-updated dates; dateModified bulk-bumped to 2026", "severity": "medium"},
    {"id": "geo-tables", "title": "Fees, timelines and eligibility not in tables; no processing times", "severity": "medium"},
    {"id": "geo-answer-first", "title": "Service and guide pages open with sales copy instead of the answer", "severity": "medium"},
    {"id": "geo-headings", "title": "Label-style headings and boilerplate headings in the outline", "severity": "medium"},
    {"id": "geo-cannibal", "title": "Several posts on SEC registration and cost; old regulatory posts", "severity": "medium"},
    {"id": "geo-entity", "title": "Organization lacks sameAs; split Organization and LocalBusiness nodes; U+200B in email", "severity": "medium"},
    {"id": "geo-brand", "title": "No Wikipedia, Wikidata or YouTube presence; brand name easily confused with 'Filipino'", "severity": "medium"},
    {"id": "geo-staging-link", "title": "Footer logo links to dead filepino.eunika.site on every page", "severity": "medium"},
    {"id": "geo-broken-link", "title": "http://nominee-director-services/ broken link", "severity": "low"},
    {"id": "geo-faq", "title": "FAQ blocks are good but have no FAQPage schema (optional)", "severity": "low"},
    {"id": "geo-multimodal", "title": "No video, tables or diagrams; 34/56 homepage images missing alt", "severity": "low"},
    {"id": "geo-robots-sitemap", "title": "robots.txt Sitemap points to non-www URL that redirects", "severity": "low"}
  ]
}
```
