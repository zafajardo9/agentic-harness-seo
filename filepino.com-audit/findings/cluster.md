# Content Architecture: Topic Clusters, Cannibalization and Hub-Spoke Linking (filepino.com)

Audit date: 2026-11-25. Mode: analysis only, no content was written.
Inputs: raw/urls-service.txt (41), raw/urls-post.txt (517 rows, 515 unique), raw/urls-category.txt (14), raw/crawl.json (500 URLs with titles and H1s), 16 live SERP samples via WebSearch, and 3 WebFetch spot checks of in-body links.

## Method and limits

- Posts were mapped to the 12 money topics by slug, title and H1.
- SERP overlap was estimated from WebSearch result sets of about 15 to 20 URLs, not from a clean organic top 10. Overlap counts are approximate. They are good enough to separate "same intent" from "different intent", but they are not rank tracking.
- Several FilePino results appeared as `?p=ID` or legacy paths, which shows that Google has indexed alternate URLs. Redirect status could not be checked without HTTP tooling. The `/philippine-business-blog/...` and `/company-registration-philippines` URLs rendered the same content as the canonical posts, so they are probably WordPress redirects.
- crawl.json stores only link counts, not a link graph. Internal-link findings come from 3 spot-checked posts and should be confirmed with a full link crawl.

## Coverage map: service hubs and their blog spokes

| Money topic | Service hub(s) | Approx. related posts | Coverage | Main issue |
|---|---|---|---|---|
| Company incorporation / registration | company-incorporation-services-philippines, business-registration-philippines, company-formation, how-to-register-a-corporation-in-the-philippines (SEC), faqs (titled as a service page) | about 45 (registration guides, OPC, partnership, sole prop, branch, rep office, RHQ, holding co, foreign-ownership, cost, timelines) | Over-saturated | Severe cannibalization. 5 hub-like pages and 15+ near-duplicate guides |
| SEC registration and post-filing | how-to-register-a-corporation-in-the-philippines, business-compliance, business-compliance-post-registration-services-philippines, post-formation | about 25 (eSPARC, eSECURE, OneSEC, CRS, GIS, reportorial, amendments, ECIP, penalties) | Strong | Three overlapping compliance hubs, two of them thin (808 words, no H1) |
| BIR registration and tax | bir-registration-philippines, tax-compliance-services-philippines | about 50 (COR/2303 x2, ORUS, TIN, online sellers x3, VAT, EWT, income tax table, letters/notices x3, tax clearance x2) | Strong | 2303/COR duplicate, online-seller trio, and 3 "taxation in PH" overviews |
| Business permits | business-permit-processing, business-permit-renewal-service-philippines | about 12 (mayors-permit, renewal x3, penalties x2, quarterly, FSIC x2, sanitary, best cities) | Good | Renewal posts outrank the renewal service page. The processing hub uses an informational "How to apply" title |
| Accounting / bookkeeping | accounting-firm-philippines, accounting-services-philippines, bookkeeping-services-philippines, forensic-accounting-services-philippines | about 30 (outsourcing accounting x6, bookkeeping x6, forensic x5) | Strong | 6 "why outsource accounting" posts compete with each other. Two accounting hubs overlap |
| Tax advisory | tax-compliance-services-philippines | tax-consultation and philippine-tax-consulting-services, which are posts styled as service pages | Medium | Post-type pages act as competing service hubs |
| Payroll | payroll-services-philippines | about 20 (outsource-payroll-services, outsourced-payroll-service-provider, pros/cons x2, payroll officer vs outsourcing, 13th month x2, SSS/PhilHealth tables, holiday pay, sample computation, withholding) | Good | outsource-payroll-services (post) is a legacy duplicate of the hub. The 13th-month pair splits one query |
| HR outsourcing | hr-consulting-outsourcing-services-philippines | about 25 (leave types, termination, redundancy x2, independent contractors x6, EOR x2, HR policies) | Good | Independent-contractor sprawl (6 posts) |
| Background checks | background-check-services | about 45 (ultimate guide, pre-employment, 10 check-type pages, 10 role-specific pages, FAQs) | Very strong, the deepest cluster | Ultimate guide and pre-employment post split the head term. Check-type pages duplicate each other (identity-check vs identity-background-checks-prevent-identity-fraud, and similar pairs) |
| Visas and work permits (9G, AEP, PWP) | 9g-work-visa-philippines, alien-employment-permit-aep-philippines, provisional-work-permit-pwp-philippines, philippine-visas, philippine-visas-and-immigration-services | about 25 (9G x3, AEP x4, PWP, SWP, 13A, SRRV, SIRV, BLO x2, downgrade) | Good | Two visa hubs (one thin, no H1). The 9G hub title "Work Visa Application" leaves out "9G". 9G posts do not link to the 9G hub |
| Trademark / IP | trademark-registration-philippines, intellectual-property-rights-registration-philippines, copyright-registration-service-philippines | about 14 (TM vs R x2, trade name vs trademark x2, maintenance, opposition, logo mistakes, influencers) | Medium | No FilePino visibility for the head term. Two near-duplicate "TM vs R" posts |
| PEZA / BOI | company-registration-with-peza-accreditation, board-of-investments-boi-registration-service | about 8 (peza-boi-registration-accreditation, board-of-investments-boi-registration-philippines, PEZA incentives, delisting, pioneer status, AEPR) | Thin | Two posts copy the service-page keyword (BOI registration Philippines) |
| Virtual office | virtual-office | 1 (advantage-of-virtual-office...) plus office-space posts | Gap | Commercial hub with almost no supporting content |

Other notes:
- Off-topic or low-value posts dilute topical focus: airline tickets, Australian visa types, driver's license, motorcycle deed of sale, the 2018 home-based business ideas, and about 15 "why outsource to the Philippines" BPO posts.
- About 15 "business ideas / start a business / startup tips" posts compete with each other.

## SERP overlap sample (approximate shared URLs among about 15 to 20 results)

| Query A | Query B | Shared | Reading |
|---|---|---|---|
| how to register a corporation in the Philippines | how to incorporate a company in the Philippines | 5-6 (forvismazars x2, lawyerphilippines, globallawexperts x2, emerhub) | Same cluster, and close to the same post. One informational guide should serve both |
| company incorporation Philippines cost | how much does it cost to register a corporation in the Philippines | 4-5 (emerhub, globallawexperts, tripleiconsulting, filepino x2) | One "cost" post |
| how to register a corporation | how to register a business in the Philippines | 2 (wonder.legal, globallawexperts) | Separate posts that should interlink. The "business" query is DTI and gov-led, with sole-prop intent |
| company registration Philippines service | how to register a corporation | 2 | Separate intent. The commercial hub and the informational guide must be different URLs |
| BIR registration Philippines | BIR certificate of registration form 2303 | 4 (emerhub COR, hitpayapp, filipiknow 2303, filepino) | Same cluster. The two FilePino COR/2303 posts overlap |
| 9g work visa requirements | alien employment permit requirements | 1-2 | Separate posts that should interlink |
| business permit renewal | mayor's permit requirements | 3 (emerhub, tripleiconsulting, unilever) | Interlink. Keep separate pages |

### Which FilePino URL appears for each seed

| Seed query | FilePino URL(s) observed | Intended hub shown? |
|---|---|---|
| how to register a corporation in the Philippines | /our-ultimate-guide-to-registering-a-corporation-in-the-philippines/ AND /registering-a-corporation-in-the-philippines/ (2 posts at once) | No. The service page /how-to-register-a-corporation-in-the-philippines/ has this exact title and does not appear |
| how to incorporate a company in the Philippines | /how-to-incorporate-a-company-in-philippines/, ?p=20761, ?p=2939 (3 FilePino results) | No |
| how much does it cost to register a corporation | /cost-of-registration-in-the-philippines-corporations/, /philippine-business-blog/how-much-does-it-cost.../, non-www /how-much-does-it-cost.../, ?p=21913, ?p=4322 | One article indexed under 5 URL variants |
| company incorporation Philippines cost | legacy /philippine-business-blog/ cost URL, ?p=21913 | Legacy URL is the one ranking |
| company registration Philippines service | /business-registration-philippines/ AND /company-registration-philippines (alias) | Yes, the correct hub ranks for this commercial query |
| how to register a business in the Philippines | none | About 10 posts target this query and none ranks |
| BIR registration Philippines | ?p=20977 ("BIR Registration: Ultimate Guide to Obtaining a COR") | No. The service page does not appear |
| BIR certificate of registration form 2303 | /bir-certificate-of-registration-form-2303/ | n/a (informational) |
| 9g work visa Philippines requirements | /requirements-for-obtaining-a-9g-working-visa-in-the-philippines/ | No. The post does not link to /9g-work-visa-philippines/ (verified) |
| alien employment permit requirements | none | No (4 AEP posts plus the hub) |
| business permit renewal Philippines | /business-permit-renewal-philippines/ (post), ?p=21694 | No. The post outranks /business-permit-renewal-service-philippines/ |
| mayor's permit requirements | /mayors-permit-philippines/, ?p=19909 | No (/business-permit-processing/ absent) |
| 13th month pay computation | none in the general SERP | Two posts split the topic |
| trademark registration Philippines | none | No |
| payroll outsourcing Philippines | none | No |
| background check Philippines employment | /background-check-philippines-ultimate-guide AND /pre-employment-background-checks-philippines/ | No. The two posts split the term and the hub is absent |

## Findings

### F1. Incorporation and registration cluster: severe cannibalization (more than 15 URLs on one query family)
- Severity: Critical
- Evidence: These posts all target "how to register/incorporate a corporation/company/business in the Philippines":
  - /our-ultimate-guide-to-registering-a-corporation-in-the-philippines/ (title "How to Register a Corporation in the Philippines (Basic Guide)")
  - /registering-a-corporation-in-the-philippines/ ("Registering a Corporation in the Philippines (Basic Guide)")
  - /a-comprehensive-guide-to-corporation-registration-in-the-philippines-2026/
  - /how-to-incorporate-a-company-in-philippines/ (H1 still says "2025")
  - /how-to-incorporate-a-company-in-the-philippines-2026-complete-guide/
  - /how-to-register-a-company-in-the-philippines-2026-complete-guide/
  - /your-guide-to-company-registration-in-the-philippines/
  - /a-guide-to-company-registration-in-the-philippines-in-the-new-normal/
  - /guide-to-business-registration-philippines/
  - /business-registration-requirements-process-fees-philippines/ ("How to Register a Business in the Philippines (Complete Guide)")
  - /business-registration-philippines-guidelines-for-start-ups/
  - /guide-to-setting-up-a-business-in-the-philippines/
  - /start-business-philippines/
  - /domestic-corporation-registration-philippines/
  - /step-by-step-sec-registration-guide-in-the-philippines-requirements-fees-and-process/
  - /business-registration-services-professional-assistance/
  - /common-mistakes-when-starting-business-registration-2026-guide/

  The service page /how-to-register-a-corporation-in-the-philippines/ uses the same informational title. The SERP for "how to register a corporation" shows two FilePino posts at once and does not show the hub. "How to incorporate" shows three FilePino URLs. "How to register a business" shows none.
- Recommendation: Consolidate into four canonical URLs.
  - (a) Informational pillar "How to Register a Corporation in the Philippines (2026)". Keep the strongest URL, either /how-to-incorporate-a-company-in-the-philippines-2026-complete-guide/ or /our-ultimate-guide.../ (check GSC clicks and backlinks first). Move to a year-less slug if possible.
  - (b) "How to Register a Business in the Philippines (DTI / SEC / CDA)". Keep /business-registration-requirements-process-fees-philippines/.
  - (c) Cost spoke: /cost-of-registration-in-the-philippines-corporations/.
  - (d) Commercial hub: /company-incorporation-services-philippines/.
  - 301 these to (a): /registering-a-corporation-in-the-philippines/, /our-ultimate-guide... (if not chosen), /a-comprehensive-guide-to-corporation-registration...-2026/, /how-to-incorporate-a-company-in-philippines/, /how-to-register-a-company-in-the-philippines-2026.../, /your-guide-to-company-registration.../, /a-guide-to-company-registration...-new-normal/, /domestic-corporation-registration-philippines/.
  - 301 these to (b): /guide-to-business-registration-philippines/, /business-registration-philippines-guidelines-for-start-ups/, /guide-to-setting-up-a-business-in-the-philippines/.
  - Merge /business-registration-services-professional-assistance/ into the hub.
  - Retitle /how-to-register-a-corporation-in-the-philippines/ to a commercial "SEC Registration Service" title, because the page is a service page. If possible, 301 it to the incorporation hub so that one commercial URL owns the topic.

### F2. Five overlapping formation hubs and an FAQ page titled as a service page
- Severity: High
- Evidence: /company-formation/ ("Company Formation Service Provider", 810 words, no H1), /company-incorporation-services-philippines/, /business-registration-philippines/ (ranks for "company registration Philippines service"), /how-to-register-a-corporation-in-the-philippines/ ("SEC Registration"), and /faqs/ (title "Company Incorporation and Registration Services Philippines").
- Recommendation: Assign one primary keyword to each URL.
  - company-incorporation-services-philippines: "company incorporation Philippines" and "corporation registration services".
  - business-registration-philippines: "business registration services" (sole prop, partnership, DTI).
  - company-formation: turn it into a category or index page with an H1 that links out to every formation service, with no competing commercial copy.
  - faqs: retitle to "FilePino FAQs" and add FAQPage schema.

### F3. Duplicate visa and compliance hubs (thin, no H1)
- Severity: High
- Evidence: /philippine-visas/ (808 words, no H1) vs /philippine-visas-and-immigration-services/. /business-compliance/ (810 words, no H1) and /post-formation/ (808 words, no H1) vs /business-compliance-post-registration-services-philippines/. Blog posts link to both visa hubs. The 9G requirements post links to /philippine-visas-and-immigration-services/ and also to /philippine-visas/.
- Recommendation: 301 /philippine-visas/ to /philippine-visas-and-immigration-services/. 301 /business-compliance/ and /post-formation/ to /business-compliance-post-registration-services-philippines/, or noindex them if they are menu landing templates. Update the menu links.

### F4. Posts that act as service pages compete with the real hubs
- Severity: High
- Evidence: These posts carry service-page titles:
  - /outsource-payroll-services/ (legacy suffix title) vs hub /payroll-services-philippines/
  - /outsource-accounting-and-bookkeeping/ vs /accounting-services-philippines/
  - /tax-consultation/ and /philippine-tax-consulting-services/ vs /tax-compliance-services-philippines/
  - /board-of-investments-boi-registration-philippines/ and /peza-boi-registration-accreditation/ vs /board-of-investments-boi-registration-service/ and /company-registration-with-peza-accreditation/
  - /philgeps-registration/ vs /philgeps-registration-service/
  - /pcab-license-philippines/ vs /pcab-license-service/
  - /real-estate-transactions/ vs /real-estate-transaction-services/
- Recommendation: 301 the legacy service-type posts to their hubs: outsource-payroll-services, outsource-accounting-and-bookkeeping, tax-consultation, philippine-tax-consulting-services, real-estate-transactions, peza-boi-registration-accreditation. Keep the "how to" guides (philgeps-registration, pcab-license-philippines, BOI guide) but retitle them as clearly informational ("How to Register with PhilGEPS: Step-by-Step") and add a prominent CTA link to the matching service hub. Use one accounting hub (accounting-services-philippines) and position accounting-firm-philippines as the brand/about page.

### F5. One article indexed under several URL variants (cost of incorporation)
- Severity: Medium
- Evidence: The SERP for "how much does it cost to register a corporation in the Philippines" shows /cost-of-registration-in-the-philippines-corporations/, /philippine-business-blog/how-much-does-it-cost-to-register-a-corporation-in-the-philippines/, non-www /how-much-does-it-cost-.../, ?p=21913 and ?p=4322. The legacy /philippine-business-blog/ path ranks for "company incorporation Philippines cost". `?p=` URLs also show up for BIR (?p=20977), 9G (?p=20887, ?p=17541) and permits (?p=19909, ?p=21694).
- Recommendation: Confirm that every legacy and `?p=` variant returns a single 301 hop to the canonical URL, not a 200 with a canonical tag. Make sure no internal link, sitemap or feed points to a legacy path. Resubmit the canonical URLs in GSC.

### F6. Informational posts outrank service hubs, and the posts do not pass equity to the hubs
- Severity: High
- Evidence:
  - The 9G requirements post ranks for "9g work visa requirements", but its body has no link to /9g-work-visa-philippines/ or /alien-employment-permit-aep-philippines/ (verified with WebFetch). The AEP is mentioned in the text without a link.
  - /business-permit-renewal-philippines/ (post) ranks instead of /business-permit-renewal-service-philippines/.
  - The BIR COR guide (?p=20977) ranks instead of /bir-registration-philippines/.
  - On the cost post, the anchor "Registering a corporation in the Philippines" points to /start-business-philippines/, and the anchor "Cost to Register a Corporation" points to an unrelated tax-expense post. Anchors and targets do not match.
  - Positive: the 13th-month post links to /payroll-services-philippines/ and /hr-consulting-outsourcing-services-philippines/.
- Recommendation: Apply the link plan below. Each spoke needs one contextual in-body link to its hub in the first 30% of the copy, with keyword-descriptive anchor text, plus a closing CTA. Fix mismatched anchors.

### F7. Duplicate spokes inside clusters (merge candidates)
- Severity: Medium
- Evidence and recommendation (keep the first URL, 301 the rest):
  - 13th month: keep /how-to-compute-13th-month-pay-in-the-philippines/ and merge /who-is-entitled-to-13th-month-pay-in-the-philippines/ into it as an eligibility section. Neither currently appears in the general SERP.
  - BIR COR: keep /bir-registration-certificate-of-registration-philippines/ and merge /bir-certificate-of-registration-form-2303/. This one is a judgment call: the 2303 post ranks for its query, so it may be better to keep it as a narrow "Form 2303" spoke with a link to the COR guide.
  - Online sellers BIR: keep /bir-registration-for-online-sellers-a-comprehensive-guide-for-lazada-shopee-and-other-platforms/ and merge /guide-to-bir-registration-for-online-businesses/ and /do-online-businesses-and-social-media-sellers-need-to-be-registered-in-the-philippines/.
  - Tax overviews: keep /taxation-philippines-updated-guide/ and merge /taxation-in-the-philippines-all-you-need-to-know-about-taxes-in-the-ph/ and /your-complete-guide-to-understanding-taxes-in-the-philippines/.
  - Business permit renewal: keep /business-permit-renewal-philippines/ and merge /business-permit-renewal-in-the-philippines-2027-complete-guide/. Merge /late-business-permit-renewal-avoiding-fines/ into /business-permit-renewal-penalties-in-the-philippines/.
  - Change of address: keep /change-of-office-address-in-the-philippines/ and merge /learn-how-you-can-change-your-registered-office-address.../ and the "part 1 / part 3" series. All of them should link to the service page /change-business-address-philippines/.
  - SEC amendments: keep /a-guide-to-sec-amendment-of-articles-of-incorporation-bylaws/ and merge /how-to-amend-articles-of-incorporation-and-by-laws/.
  - SEC reportorial: keep /knowing-the-reportorial-requirements-with-the-securities-and-exchange-commission-sec/ and merge /reportorial-requirements-of-corporations-registered-with-the-sec/.
  - Trademark symbols: keep /difference-between-tm-and-r-and-c-symbol-in-trademark-in-the-philippines/ and merge /difference-between-tm-and-r-symbol-in-trademark/.
  - Trade name: keep /trade-name-vs-trademark-difference/ and merge /tradename-why-is-it-important/. The two DBA posts (/doing-business-as-dba-in-the-philippines/, /doing-business-as-dba-trade-name-registration-philippines/) should merge into one.
  - Background check head term: keep /background-check-philippines-ultimate-guide/ as the informational pillar. Refocus /pre-employment-background-checks-philippines/ on "pre-employment screening process". Merge the duplicate check-type pairs: /identity-check/ + /identity-background-checks-prevent-identity-fraud/, /reference-check/ + /character-reference-checks.../, /global-dataset-check/ + /global-database-background-check.../, /prc-professional-check/ + /professional-license-verifications.../, /criminal-background-checks-nbi.../ + /nbi-clearance-criminal-record-check-philippines/.
  - Opc vs sole prop: /opc-vs-sole-proprietorship/ appears twice in the post sitemap. Remove the duplicate sitemap row.
  - Payroll provider: keep /choosing-the-best-payroll-provider-in-the-philippines/ and merge /outsourced-payroll-service-provider-philippines/ ("How to Choose the Right Payroll Service Provider"), which targets the same intent.
  - Outsourcing accounting: keep /a-guide-to-outsourcing-accounting/ and merge /why-should-i-consider-an-outsource-accounting-service/, /5-reasons-why-you-should-outsource-your-finance-and-accounting-services-today/ and /the-pros-and-cons-of-outsourcing-your-accounting-processes/.
  - Bookkeeping basics: keep /bookkeeping-in-accounting/ and merge /book-keeping-or-book-writing-in-accounting/ and /why-is-bookkeeping-services-important/.

### F8. Hub titles and H1s omit the head term
- Severity: Medium
- Evidence: /9g-work-visa-philippines/ has the title "Work Visa Application in the Philippines" and the H1 "Work Visa in the Philippines", with no "9G" in either. /business-permit-processing/ has the informational title "How to Apply for Business Permit (Mayor's Permit) Philippines" but is a service page. /virtual-office/ has the H1 "Virtual Office" with no location or offer. About 194 titles run over 60 characters, many because of the legacy suffix " - Trusted Company Formation Service Provider in the Philippines".
- Recommendation: Use these titles. "9G Work Visa Philippines: Application Service | FilePino". "Business Permit (Mayor's Permit) Application Service | FilePino". "Virtual Office in BGC, Taguig: Business Address and Mail Handling". Strip the long legacy suffix site-wide (Yoast/RankMath title template).

### F9. Content gaps on commercial hubs
- Severity: Medium
- Evidence: Virtual office has 1 supporting post. Trademark, AEP and payroll outsourcing have no FilePino visibility on the sampled head terms. PEZA has only incentives and delisting posts, with no "how to register with PEZA" guide. There is no "SEC registration requirements checklist" or "AEP vs 9G vs PWP" comparison.
- Recommendation: Add these priority spokes:
  - "Virtual office for SEC/BIR registration: is it allowed?" (links to virtual-office and incorporation)
  - "How to register with PEZA (2026)"
  - "9G vs AEP vs PWP: which permit do you need?"
  - "Payroll outsourcing cost in the Philippines"
  - "Trademark registration cost and timeline in the Philippines"
  - "AEP processing time and DO 248 changes" (refresh the existing AEP posts for DOLE DO 248-2025)

### F10. Off-topic and low-value posts dilute topical authority
- Severity: Low
- Evidence: /airlines-to-the-philippines-book-the-cheapest-ticket-to-the-islands/, /australian-visa-types-requirements-and-application-process/, /how-to-get-a-drivers-license-in-the-philippines-with-the-lto/, /deed-of-sale-of-a-motorcycle-vehicle/, /home-based-business-ideas-for-2018/, /work-from-home-bill-signed-by-rodrigo-duterte/, /new-sss-mobile-app-released-at-the-end-of-2019/, plus about 15 near-identical "why outsource to the Philippines" and about 15 "business ideas" posts.
- Recommendation: Prune or noindex the posts with no traffic and no links. Consolidate the business-ideas posts into one evergreen "/what-are-the-best-business-to-start-in-the-philippines-in-2026/" (use a year-less slug). Consolidate the BPO "why outsource" posts into one guide.

## Internal-link plan (priority clusters)

Rules:
- Every spoke links to its hub in-body. The anchor uses the hub's primary keyword or a close variant.
- The hub links back to its top 4 to 8 spokes in a "Guides" block.
- Spokes within a cluster link to 2 or 3 siblings.
- Each spoke has at least 3 incoming links.

| Cluster | Hub (commercial) | Informational pillar | Spokes that must link to the hub (anchor) |
|---|---|---|---|
| Incorporation | /company-incorporation-services-philippines/ ("company incorporation services") | consolidated "How to register a corporation" guide | cost-of-registration..., company-formation-registration-timelines-philippines, how-to-register-one-person-corporation-opc-philippines, foreign-ownership-restrictions...-2026, domestic-corporation-vs-branch-office-vs-representative-office, form-business-as-foreigner-philippines, a-foreigners-guide-to-business-incorporation, minimum-capital-stock..., sec-esparc..., holding-company-registration-philippines, subsidiary-company-philippines, how-to-set-up-branch-office-in-the-philippines |
| Business registration (DTI/sole prop) | /business-registration-philippines/ ("business registration services") | /business-registration-requirements-process-fees-philippines/ | dti-registration-philippines, sole-prop-registration-philippines, your-guide-to-registering-a-partnership, limited-partnership-philippines, opc-vs-sole-proprietorship, types-of-business-structures-philippines, cooperative-cda-registration |
| BIR | /bir-registration-philippines/ ("BIR registration service") | /bir-registration-certificate-of-registration-philippines/ | bir-certificate-of-registration-form-2303, bir-online-registration-and-update-system-orus..., bir-tin-application-foreign-nationals, BIR online sellers guide, basic-bir-authority-to-print..., book-of-accounts, essential-tax-obligations-for-newly-registered-companies |
| Business permits | /business-permit-processing/ ("business permit application service") and /business-permit-renewal-service-philippines/ ("business permit renewal service") | /mayors-permit-philippines/ and /business-permit-renewal-philippines/ | business-licenses-permits-philippines, barangay clearance content, fire-safety-inspection-certificate-fsic, sanitary-permit, best-metro-manila-cities..., penalties, quarterly payment. All renewal posts link to the renewal service page |
| Work visas | /9g-work-visa-philippines/ ("9G work visa application"), /alien-employment-permit-aep-philippines/ ("AEP application"), /provisional-work-permit-pwp-philippines/ | /requirements-for-obtaining-a-9g-working-visa-in-the-philippines/ | 9g-work-visa-application-employers-guide, 9g-visa-renewal..., do-you-need-to-get-an-alien-employment-permit-aep, alien-employment-permit-aep-application-requirements-process, aep-application-dole-regional-jurisdiction, aep-application-denials, how-to-get-a-provisional-work-permit, 9-common-reasons-foreigners-get-delayed-philippine-work-permits, working-permits-for-foreigners, visa-downgrade |
| Payroll | /payroll-services-philippines/ ("payroll outsourcing services") | /how-to-compute-13th-month-pay-in-the-philippines/ (seasonal traffic driver) | sample-payroll-computation, compute-withholding-tax-compensation, sss-contribution-table, philhealth-contribution-rates, computing-holiday-pay, de-minimis-benefits, payroll-processing-checklist, pros-and-cons-of-outsourcing-payroll, hiring-payroll-officer-versus-payroll-outsourcing, choosing-the-best-payroll-provider |
| Accounting | /accounting-services-philippines/ and /bookkeeping-services-philippines/ | consolidated outsourcing-accounting guide | bookkeeping-services-rates-in-the-philippines, hiring-accountant-versus-accounting-services-firm, filipino-startups-accounting-service-vs-cpa-firm, accounting-for-start-ups, who-is-required-to-submit-an-audited-financial-statement, zero-business-transactions-mandatory-bir-filing |
| Background checks | /background-check-services/ ("background check services Philippines") | /background-check-philippines-ultimate-guide/ | pre-employment-background-checks, every check-type page (NBI, credit, education, directorship, address, PRC, identity), and every role page (VA, BPO, TNVS, engineers, contractors, vendors, investors) |
| Trademark | /trademark-registration-philippines/ ("trademark registration service") | /trademark-registration-requirements-process-philippines/ | difference-between-copyright-patent-and-trademark, TM/R/C symbol, trade-name-vs-trademark, trademark-maintenance, trademark-opposition, business-logo-trademark-registration-mistakes, social-media-influencers-trademark-registration, a-complete-list-of-international-trademark-classes |

## Recommended action order
1. Consolidate the incorporation cluster and retitle its hubs (F1, F2). This has the highest commercial value.
2. Add hub links to all spokes in the 9G/AEP, BIR, permits, payroll and background-check clusters (F6, link plan).
3. Redirect service-type posts and duplicate thin hubs (F3, F4).
4. Run the spoke merges in F7, then the URL-variant cleanup in F5.
5. Fill the gaps (F9). Prune off-topic posts (F10).

## Structured findings (audit-data.json, Content Architecture)

```json
{
  "category": "Content Architecture",
  "score": 48,
  "findings": [
    {"id": "CA-1", "title": "Incorporation/registration cluster cannibalization (15+ URLs)", "severity": "critical", "evidence": "2-3 FilePino URLs co-rank for 'how to register a corporation' and 'how to incorporate a company'; service page with identical title absent; 0 FilePino results for 'how to register a business'", "recommendation": "Consolidate to 1 informational pillar + 1 business-registration guide + cost spoke + 1 commercial hub; 301 ~11 duplicates"},
    {"id": "CA-2", "title": "Five overlapping formation hubs; /faqs/ titled as service page", "severity": "high", "evidence": "company-formation (no H1, 810w), company-incorporation-services, business-registration, how-to-register-a-corporation (SEC), faqs", "recommendation": "One primary keyword per hub; company-formation becomes index; retitle faqs"},
    {"id": "CA-3", "title": "Duplicate thin visa/compliance hubs without H1", "severity": "high", "evidence": "/philippine-visas/, /business-compliance/, /post-formation/ ~808 words, 0 H1, duplicating fuller hubs", "recommendation": "301 to /philippine-visas-and-immigration-services/ and /business-compliance-post-registration-services-philippines/"},
    {"id": "CA-4", "title": "Service-styled posts compete with service hubs", "severity": "high", "evidence": "outsource-payroll-services, outsource-accounting-and-bookkeeping, tax-consultation, philippine-tax-consulting-services, peza-boi-registration-accreditation, real-estate-transactions, BOI/PhilGEPS/PCAB guides", "recommendation": "301 legacy service posts; retitle how-to guides as informational with hub CTA"},
    {"id": "CA-5", "title": "Same article indexed under multiple URL variants", "severity": "medium", "evidence": "Cost article ranks as /cost-of-registration..., /philippine-business-blog/..., non-www, ?p=21913, ?p=4322", "recommendation": "Verify single-hop 301s; purge legacy internal links; resubmit canonicals"},
    {"id": "CA-6", "title": "Ranking posts do not link to service hubs; mismatched anchors", "severity": "high", "evidence": "9G requirements post ranks but has no link to /9g-work-visa-philippines/ or AEP hub; renewal and BIR posts outrank their service pages; cost post anchors misdirected", "recommendation": "Contextual hub link in first 30% of every spoke + CTA; fix anchors"},
    {"id": "CA-7", "title": "Duplicate spokes within clusters", "severity": "medium", "evidence": "13th month x2, COR/2303 x2, online sellers BIR x3, tax overview x3, renewal 2026/2027, address change x4, SEC amendment x2, TM symbol x2, background check-type pairs x5, payroll provider x2, outsourcing accounting x4", "recommendation": "Merge and 301 per F7 list"},
    {"id": "CA-8", "title": "Hub titles/H1s omit head terms; legacy long title suffix", "severity": "medium", "evidence": "9G hub lacks '9G'; business-permit-processing has informational title; 194 titles >60 chars", "recommendation": "Retitle hubs; remove ' - Trusted Company Formation Service Provider in the Philippines' suffix"},
    {"id": "CA-9", "title": "Content gaps on commercial hubs", "severity": "medium", "evidence": "Virtual office 1 spoke; no FilePino visibility for trademark, AEP, payroll outsourcing head terms; no PEZA how-to", "recommendation": "Add 6 priority spokes listed in F9; refresh AEP posts for DOLE DO 248-2025"},
    {"id": "CA-10", "title": "Off-topic and redundant thin-topic posts", "severity": "low", "evidence": "Airline tickets, Australian visa, LTO license, motorcycle deed, 2018-2019 news, ~15 'why outsource' and ~15 'business ideas' posts", "recommendation": "Prune/noindex or consolidate"}
  ],
  "cluster_plan_summary": {
    "seed_keyword": "company incorporation Philippines",
    "pillar": {"keyword": "how to register a corporation in the Philippines", "url": "consolidated guide (see F1)", "template": "ultimate-guide", "status": "written-needs-consolidation"},
    "hub_commercial": "/company-incorporation-services-philippines/",
    "serp_matrix": {
      "keywords": ["how to register a corporation in the Philippines", "how to incorporate a company in the Philippines", "how to register a business in the Philippines", "company registration Philippines service", "company incorporation Philippines cost", "how much does it cost to register a corporation"],
      "scores": [[10,6,2,2,1,1],[6,10,2,2,1,1],[2,2,10,1,0,0],[2,2,1,10,1,1],[1,1,0,1,10,5],[1,1,0,1,5,10]],
      "note": "Approximate shared-URL counts from WebSearch result sets (~15-20 URLs), not a strict organic top 10"
    },
    "cannibalization_count": 11
  }
}
```
