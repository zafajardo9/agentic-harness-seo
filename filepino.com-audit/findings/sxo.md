# SXO Findings: filepino.com (Search Experience Optimization)

Date: 2026-11-25. Scope: 3 money pages x 4 keywords. Pages rendered with `render_page.py --mode always` (Playwright, browser sandbox ON) and parsed with `parse_html.py`. SERPs collected with WebSearch (US index). Competitor pages fetched: Emerhub (9G, company registration), Healy Consultants.

**SXO Gap Score** (separate from the SEO Health Score):

| Page | Target keyword | SERP dominant type (confidence) | Page type | Mismatch | SXO Gap Score |
|---|---|---|---|---|---|
| `/` (homepage) | company formation Philippines | Informational guide / hybrid (~60%) | Service/Landing | HIGH | 58/100 |
| `/` (homepage) | company registration services Philippines | Service page (~80%) | Service/Landing | ALIGNED (but Google prefers `/business-registration-philippines/`) | (same) |
| `/company-incorporation-services-philippines/` | company incorporation Philippines | Informational/legal guide + government (~75%) | Service page | HIGH | 50/100 |
| `/9g-work-visa-philippines/` | 9g work visa Philippines | Informational guide + government (~85%) | Hybrid (guide + service) | MEDIUM | 55/100 |

## 1. SERP backwards analysis

**"company formation Philippines"**: Hawksford guide (Blog/Guide), expat.com guide (Blog), Medium (Blog), corpbiz.io (Service), Hawksford entity comparison (Comparison), lawyer-philippines.com article (Hybrid), Triple i Consulting (Blog), DFA Investors Guidebook PDF (Government), Global Law Experts (Blog), filepino incorporation page + filepino homepage (Service), Healy (Hybrid service with prices), Emerhub (Service). Roughly 6 of 10 are guides; entity-type, foreign-ownership and capital questions dominate result summaries.

**"company registration services Philippines"**: Emerhub x2, Kittelson & Carpo, filepino `/business-registration-philippines/` and `/company-registration-philippines`, Healy, philippinesbusinessregistration.com, voffice, Tetra (Service); Triple i (Blog); expat.com (directory/forum). About 8 of 10 are service pages. The FilePino URL Google picks is NOT the homepage.

**"company incorporation Philippines"**: SEC FAQ (Government), DLA Piper handbook, Forvis Mazars, Chambers practice guide, lawyerphilippines.org guide, Triple i step-by-step guide, Healy "incorporation steps", Tetra (Guide/legal), Enterslice (Hybrid), filepino `?p=20761` (blog) + filepino service page. About 75% informational/legal authority.

**"9g work visa Philippines"**: Baker McKenzie, Globalization Partners (several locales), PwC, DFA Guangzhou consulate, DFA Copenhagen form PDF, Chambers Corporate Immigration 2026, expat.com, Emerhub 9G. About 85% guide/government; the only provider page (Emerhub) is a hybrid with a 4-step process, 10-item checklist, 2026 timeline (3-5 months) and FAQ.

Benchmark competitor money pages: Emerhub company registration = client logo wall, "11,700+ companies", 7-step process, client-vs-firm document lists, Gantt timeline (6-8 weeks), 11 FAQs, "Schedule a call". Healy = published average engagement costs (domestic corp US$21,850, OPC US$24,473, etc.), timelines per entity, entity comparison tables, named testimonials (Zomato, JLL), named expert.

## 2. Findings (title / severity / evidence / recommendation)

### F1. Incorporation money page is a pure service page on an informational-dominant SERP
- Severity: HIGH (page-type mismatch, primary finding)
- Evidence: About 75% of "company incorporation Philippines" results are step-by-step or legal guides (SEC, DLA Piper, Chambers, Triple i, Healy steps). The page has a service list (11 H3 services), a "Why choose" block and 12 FAQs, but no numbered process, no timeline, no cost, and no document checklist. FilePino already owns guides that match the SERP (`/how-to-incorporate-a-company-in-philippines/` 3,870 words; `/a-foreigners-guide-to-business-incorporation-in-the-philippines/`; `/domestic-corporation-registration-philippines/`; `/cost-of-registration-in-the-philippines-corporations/`; `/company-formation-registration-timelines-philippines/`), and the money page links to none of them (0 links).
- Recommendation: Choose one of two options. (a) Let `/how-to-incorporate-a-company-in-philippines/` own the head term, retarget the service page to "company incorporation services Philippines" with a commercial modifier, and cross-link both ways. (b) Turn the service page into a Hybrid: add "How incorporation works: 7 steps (SEC name reservation > AOI/By-laws via eSPARC > SEC COI > Barangay/Mayor's permit > BIR COR > SSS/PhilHealth/Pag-IBIG > bank account)", a timeline graphic, a cost table and a document checklist, then link to the deep guides. Option (b) suits a firm that wants the money page to rank.

### F2. No fee or price transparency on any money page, which contradicts the homepage promise
- Severity: HIGH
- Evidence: 0 instances of pricing/package/"starting at"/PHP fee amounts on any of the 3 pages; the only amounts are regulatory capital figures in one FAQ (PHP 5,000 / US$200,000). The homepage "Why Choose FilePino" says "we get straight to all the details... scopes, requirements, fees, timelines, and all", but none of these appear. Healy publishes engagement costs in the SERP. FilePino's own cost article (`/cost-of-registration-in-the-philippines-corporations/`, updated 2026-08) is not linked.
- Recommendation: Add a "Fees & what's included" block, for example "Domestic corporation setup from PHP X (government fees itemised separately)", with packages for OPC, Domestic 100% foreign and Branch/RO, plus a per-hire 9G package (AEP + 9G + ACR I-Card). If fixed prices are not possible, show government fee ranges and "typical total" bands, and link the cost guide.

### F3. Timelines are missing (incorporation) or buried and possibly outdated (9G)
- Severity: HIGH (incorporation) / MEDIUM (9G)
- Evidence: The incorporation page states no duration at all, while SERP competitors state 3 weeks (SEC), 6-8 weeks (Emerhub) and 4 months (Healy). The 9G page puts "2 to 3 months" only in FAQ item 8. Emerhub's 2026 page states 3-5 months for AEP + 9G.
- Recommendation: Add a timeline strip near the top ("SEC: 1-3 wks > LGU: 2-4 wks > BIR: 1-2 wks"; "AEP 4-6 wks > 9G 6-10 wks > ACR I-Card"). Re-verify the 9G duration against current BI/DOLE practice and add an "as of [month 2026]" stamp.

### F4. Homepage does not route to the money pages; service cards go to thin H1-less hubs
- Severity: HIGH
- Evidence: The homepage has 0 links to `/company-incorporation-services-philippines/` and 0 to `/9g-work-visa-philippines/`. The "Company Formation & Business Registration" card links to `/company-formation/` and the visas card to `/philippine-visas/`. Both hubs have no H1, are about 810 words, and were last modified 2025-03. Google ranks `/business-registration-philippines/` (not the homepage) for "company registration services Philippines".
- Recommendation: Add direct "Popular services" links on the homepage (Company Incorporation, 9G Work Visa, Business Registration, Virtual Office). Give the hubs H1s and intro copy. Decide which URL owns "company registration services Philippines" (probably `/business-registration-philippines/`) and stop the homepage from competing for it. Keep the homepage on the brand + "company formation services Philippines" intent.

### F5. Keyword cannibalisation across incorporation/registration and 9G clusters
- Severity: MEDIUM
- Evidence: Incorporation/registration cluster: homepage, `/company-formation/`, `/business-registration-philippines/`, `/company-registration-philippines` (also surfaced), `/company-incorporation-services-philippines/`, `/how-to-incorporate-a-company-in-philippines/`, `/how-to-incorporate-a-company-in-the-philippines-2026-complete-guide/` (in sitemap, not in crawl), `/a-foreigners-guide-to-business-incorporation...`, `/guide-to-business-registration-philippines/`, `/domestic-corporation-registration-philippines/`. Two FilePino URLs appear in the same SERPs for "company formation" and "company registration services". 9G cluster: `/9g-work-visa-philippines/`, `/requirements-for-obtaining-a-9g-working-visa-in-the-philippines/`, `/9g-work-visa-application-employers-guide-philippines/`, `/9g-visa-renewal-...`.
- Recommendation: Build a keyword-to-URL map: one service page per commercial intent, one pillar guide per informational intent, with supporting posts linking up to both. Consolidate the two "how to incorporate" guides (301 the older one into the 2026 guide). Run `/harness-seo cluster "company incorporation philippines"` to confirm the groupings.

### F6. Lead forms add friction for the exact personas the pages target
- Severity: MEDIUM
- Evidence: The primary WPForms form has 7 visible fields, and Last Name, Email, Phone, **Company Name**, Client Needs and **Message** are all required. A reCAPTCHA follows, and the button says "Submit". A pre-incorporation founder has no company name yet, and an individual expat on the 9G page may not either. The "Client Needs" dropdown is not pre-selected per page. There are 4-5 forms per page (header popup, sidebar, inline, footer). Six different CTA labels point to `/contact-us/` or a popup: "Talk to Us", "Schedule a Call", "Request a Free Quote", "Book a Consultation" (also links to an external filepino.eunika.site), "START A BUSINESS", and "FREE 30-MIN CONSULTATION".
- Recommendation: Use 4 fields (Name, Email, WhatsApp/Phone, "What do you need?"). Make Company Name optional and label it "(if already registered)". Pre-fill the service from the page. Change the button to an outcome label ("Get my incorporation quote in 24h" / "Check my 9G eligibility"). Use one primary CTA label site-wide. Show a response-time promise and WhatsApp next to the form.

### F7. Trust proof is generic and not specific to the service
- Severity: MEDIUM
- Evidence: The same 10-testimonial carousel appears on all pages. Testimonials are first-name only, and at least 3 concern background checks, not incorporation or visas. There is no Google review rating/count, no client logos, no case studies, and no named lawyer/specialist with credentials on the service pages. Claims like "thousands of clients" and "10+ years" are unquantified. Positive asset: the incorporation page mentions sister firm Duran & Duran-Schulze Law. Emerhub shows "11,700+ companies" and a client logo wall; Healy names clients and an in-house expert.
- Recommendation: Use service-filtered testimonials (incorporation clients on the incorporation page, 9G clients on the visa page) with country and company. Add a Google rating badge, add a "Reviewed by Atty. [Name], Duran & Duran-Schulze Law" box, put a number on it ("X companies incorporated since 20XX"), and add 1-2 short case studies (e.g. "100% foreign-owned BPO, SEC to BIR in N weeks").

### F8. 9G page title/H1 omit the target term "9G"
- Severity: MEDIUM
- Evidence: Title "Work Visa Application in the Philippines", H1 "Work Visa in the Philippines". Every SERP competitor uses "9G"/"9(g)" in the H1 (Emerhub: "9G Work Visa in the Philippines").
- Recommendation: Title "9G Work Visa Philippines: Requirements, Process & Fees (2026)". H1 "9G Work Visa Application in the Philippines". Move AEP > 9G > ACR I-Card into a numbered step block above the fold, and add the missing intent items: fees, PWP while waiting, dependents (9G dependents), employer change/downgrade, renewal, and overseas filing.

### F9. Incorporation page meta description is a broken auto-excerpt
- Severity: MEDIUM
- Evidence: The meta description is about 450 characters and starts "Company Incorporation ServicesCompany incorporation services refer to..." (heading and body concatenated with no space). The title "Company Incorporation Services Philippines" has no value proposition.
- Recommendation: Use a meta description of about 150 characters, e.g. "Incorporate your Philippine company (100% foreign-owned possible) with SEC, BIR and LGU registration handled end to end. Fees, timeline and free 30-min consult."

### F10. Schema does not express the services or FAQs
- Severity: LOW
- Evidence: Service pages carry only WebPage/Organization/Person/BreadcrumbList/WebSite. There is no `Service` (with provider, areaServed PH, offers) and no FAQPage markup despite 11-12 FAQs. The homepage has LocalBusiness + Organization. FAQ rich results are restricted for most sites, so FAQPage is a semantic/AI-citation aid only.
- Recommendation: Add `Service`/`ProfessionalService` with `offers` once prices exist. Run `/harness-seo schema`.

### F11. Rendering issues may affect interactive elements
- Severity: LOW (to verify in technical audit)
- Evidence: Chromium blocked 3 LiteSpeed-combined JS files because of SRI integrity mismatches, logged "Google identity services not found", and 114 of about 350 links (megamenu) exist only after JS.
- Recommendation: Regenerate the LiteSpeed combined assets or disable SRI on them. Check that the accordions, popups and forms work in a clean browser.

## 3. User stories (from SERP signals)

1. Awareness: As a foreign investor exploring the Philippines, I want to know which entity type and how much paid-in capital I need, so that I can judge feasibility. *Signal: Hawksford entity-comparison and Healy entity tables rank; Emerhub banner "100% foreign-owned in most sectors"; repeated US$200k / PHP 5,000 capital figures.*
2. Consideration: As a founder, I want a numbered process and realistic timeline, so that I can plan launch and hiring. *Signal: Triple i "Step-By-Step Guide", Healy "incorporation steps", Emerhub 7-step + Gantt, timelines of 3 weeks / 6-8 weeks / 4 months in results.*
3. Decision: As a founder comparing providers, I want to see fees and what's included, so that I can shortlist without three sales calls. *Signal: about 80% service pages for "company registration services Philippines"; Healy publishes US$ engagement costs.*
4. Decision: As a remote foreign owner, I want to know whether I must travel (bank account, notarisation, nominee director), so that I can budget the trip. *Signal: voffice "must be physically present at the bank"; Emerhub/Healy banking timelines.*
5. Awareness/Consideration: As an expat offered a Philippine job, I want to know whether I need an AEP first, how long it takes and whether I can work meanwhile. *Signal: Baker McKenzie, G-P, DFA consulate pages; "AEP before 9G", "Provisional Work Permit" in result summaries.*
6. Decision: As an HR manager sponsoring a foreign hire, I want the employer document list, per-hire cost and the 2026 processing time. *Signal: Chambers Corporate Immigration 2026, Emerhub 2026 "3-5 months", PwC overseas filing note.*

## 4. Persona scoring (Relevance / Clarity / Trust / Action, 25 each), weakest first

| Persona | Page | R | C | T | A | Total | Top fix |
|---|---|---|---|---|---|---|---|
| Local SME owner (Filipino, OPC/DTI) | Homepage | 12 | 10 | 13 | 13 | 48 | Add a "Local entrepreneurs: OPC / sole prop / DTI" path with PHP fee bands; link `/sole-proprietorship-registration-philippines/`, `/dti-registration-philippines/` |
| Remote foreign founder (nominee director, virtual office, bank) | Incorporation | 17 | 11 | 10 | 11 | 49 | "Can I do this remotely?" section: what needs travel (bank), apostille, nominee director cost |
| Investor researching how incorporation works | Incorporation | 14 | 13 | 15 | 10 | 52 | 7-step process + timeline + link to the pillar guide; soft CTA "Get the incorporation checklist (PDF)" |
| Foreign founder comparing providers | Incorporation / Homepage | 18 | 12 | 11 | 12 | 53 | Fee table + "what's included" + named-lawyer review box + service-specific testimonials |
| HR manager sponsoring a foreign hire | 9G | 16 | 14 | 11 | 12 | 53 | Per-hire package price, employer document list split (company vs employee), volume/renewal tracking offer |
| Expat employee needing a 9G | 9G | 18 | 15 | 12 | 9 | 54 | Make Company Name optional, CTA "Check my 9G eligibility", fees + 2026 timeline above the fold, WhatsApp |

## 5. Wireframe guidance (summary, not full IST/SOLL)

Incorporation page target order (SOLL): H1 + 1-line promise + timeline chips ("SEC 1-3 wks / Fully operational 6-8 wks") + CTA "Get my incorporation quote" > entity selector (Domestic 100% foreign / OPC / Branch / RO) with capital minimums > 7-step process > fees & inclusions table > documents you provide vs. we prepare > remote-setup box > named lawyer + service testimonials + client count > 12 FAQs > 4-field form.

## 6. Limitations
- WebSearch does not expose PAA, AI Overview, ads, local pack or related searches, so stories rely on result composition and result summaries. Result order from WebSearch is not true Google rank, and the index is US-based, not Google.com.ph.
- There was no GSC/rank data, so cannibalisation is inferred from co-appearance in SERPs, not from query-level impressions.
- Visual/above-the-fold judgements come from DOM order, not screenshots.
- Form field "requiredness" comes from label asterisks. Scrambled labels (WPForms honeypot) were ignored.
- Competitor pages were sampled (Emerhub x2, Healy), not exhaustively audited.

## 7. Structured findings (audit-data.json, category "Search Experience")

```json
{"category":"Search Experience","scores":{"homepage":58,"company-incorporation-services-philippines":50,"9g-work-visa-philippines":55},
"findings":[
{"id":"SXO-1","title":"Incorporation service page mismatched to informational SERP","severity":"high","page":"/company-incorporation-services-philippines/"},
{"id":"SXO-2","title":"No fee/price transparency on money pages","severity":"high","page":"all"},
{"id":"SXO-3","title":"Timelines missing or buried/outdated","severity":"high","page":"incorporation, 9g"},
{"id":"SXO-4","title":"Homepage does not link money pages; hubs lack H1","severity":"high","page":"/"},
{"id":"SXO-5","title":"Keyword cannibalisation in incorporation and 9G clusters","severity":"medium","page":"multiple"},
{"id":"SXO-6","title":"Lead form friction (required Company Name, 7 fields, generic Submit, 6 CTA labels)","severity":"medium","page":"all"},
{"id":"SXO-7","title":"Generic, non-service-specific trust proof","severity":"medium","page":"all"},
{"id":"SXO-8","title":"9G page title/H1 omit '9G'","severity":"medium","page":"/9g-work-visa-philippines/"},
{"id":"SXO-9","title":"Broken auto-excerpt meta description on incorporation page","severity":"medium","page":"/company-incorporation-services-philippines/"},
{"id":"SXO-10","title":"No Service/FAQ schema on service pages","severity":"low","page":"incorporation, 9g"},
{"id":"SXO-11","title":"SRI-blocked JS bundles may break interactive UX","severity":"low","page":"all"}]}
```

Cross-skill: `/harness-seo content` (E-E-A-T: named authors/lawyers), `/harness-seo schema` (Service), `/harness-seo cluster` (cannibalisation), `/harness-seo local` (BGC GBP; no local pack observed in this data). Generate a PDF report? Use `/harness-seo google report`.
