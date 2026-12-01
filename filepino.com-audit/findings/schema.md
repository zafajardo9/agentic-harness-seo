# Schema audit: filepino.com (score 62/100)

## Detected
- Homepage block 1 (AIOSEO @graph): BreadcrumbList (1 item), Organization (name, url, email, phone, logo), WebPage, WebSite. Valid.
- Homepage block 2 (hand-added, 1.4KB): LocalBusiness, @id #localbusiness, address (BGC Taguig), openingHoursSpecification Mon-Fri 09:00-17:00, sameAs x3, priceRange "$$$", parentOrganization -> #organization. Valid JSON, absolute URLs, no placeholders.
- Inner pages: Organization, WebSite, WebPage, BreadcrumbList. Posts add BlogPosting + Person (author "FilePino"). Category: CollectionPage. No LocalBusiness, Service, Event, FAQPage, Review or AggregateRating found on any sampled page.

## Findings
1. HIGH - LocalBusiness is disconnected and thin. It sits in a separate block, only on the homepage, with a second entity for the same business (Organization plus LocalBusiness, linked only via parentOrganization). Missing: geo, hasMap, areaServed, contact page linkage, `@type` more specific than LocalBusiness. Recommend a single ProfessionalService node (see snippet A), merged into the Organization node or kept with `@id` references.
2. HIGH - No Service schema on service pages (41 in sitemap; /company-incorporation-services-philippines/ and /9g-work-visa-philippines/ are typed WebPage only, with the Person "FilePino" as author). Not a rich result but it helps entity understanding. Snippet B.
3. MEDIUM - Organization node is weak: email contains a zero-width space (U+200B, "info@filepino.com​"), which is invalid. No address, sameAs, or foundingDate. Fix in AIOSEO Local Business/Organization settings. The email also differs from the LocalBusiness block, so they should be reconciled.
4. MEDIUM - Blog author is a Person named "FilePino" (the brand), not a real person. Weak E-E-A-T. Use real author Persons with jobTitle, sameAs and a bio page. BlogPosting has headline, datePublished and dateModified, which is good. Some posts have datePublished equal to dateModified, which is fine for new posts. Check that image, publisher and mainEntityOfPage are present in the BlogPosting.
5. MEDIUM - /our-team/ has no Person schema (WebPage only). Add Person nodes per member with worksFor -> #organization (snippet C).
6. LOW - Breadcrumb inconsistencies. Homepage BreadcrumbList has a single item, and its ListItem `@id` is "https://www.filepino.com#listItem" (no trailing slash, not a valid page ID). Inner pages list "Home" twice, and the breadcrumb for service pages inserts a parent ("Company Formation Services") that is itself the page name. Review the AIOSEO breadcrumb settings.
7. LOW - priceRange "$$$" is vague for a B2B firm. Use a PHP range or drop it. The LocalBusiness phone is mobile-format. Consider adding contactPoint.
8. INFO - FAQPage: none detected in the sampled pages (including /faqs/). FAQ rich results were retired for all sites on May 7, 2026, so no action is needed for Google.
9. INFO - /compliance-calendar/ emits no Event schema, so no The Events Calendar output was detected. Nothing to fix.
10. INFO - Reviews/AggregateRating: none present. Do not add self-serving reviews of FilePino itself to Organization or LocalBusiness, because they are not eligible for rich results. Only mark up third-party review excerpts if shown, and only with caution.
11. PASS - HTTPS `@context`, absolute URLs, ISO 8601 dates with offset, server-rendered (present in raw HTML).

## Snippets
A. Homepage / Contact (replace block 2; confirm coordinates before use):
```json
{"@context":"https://schema.org","@type":"ProfessionalService","@id":"https://www.filepino.com/#localbusiness","name":"FilePino","url":"https://www.filepino.com/","image":"https://www.filepino.com/wp-content/uploads/2025/09/filepino-office.webp","logo":"https://www.filepino.com/wp-content/uploads/2024/11/Filepino-e1737536290175.png","telephone":"+639178922337","email":"info@filepino.com","address":{"@type":"PostalAddress","streetAddress":"Unit 1007, One World Place, 32nd Street, Bonifacio Global City","addressLocality":"Taguig City","addressRegion":"Metro Manila","postalCode":"1630","addressCountry":"PH"},"geo":{"@type":"GeoCoordinates","latitude":14.5496,"longitude":121.0453},"hasMap":"https://www.google.com/maps/search/?api=1&query=FilePino+BGC+Taguig","areaServed":{"@type":"Country","name":"Philippines"},"openingHoursSpecification":{"@type":"OpeningHoursSpecification","dayOfWeek":["Monday","Tuesday","Wednesday","Thursday","Friday"],"opens":"09:00","closes":"17:00"},"sameAs":["https://www.facebook.com/filepinoph/","https://www.instagram.com/filepinoinc/","https://ph.linkedin.com/company/filepino"],"identifier":"https://www.filepino.com/#organization"}
```
(Latitude/longitude are approximate for BGC. Verify against the real office pin.)

B. Service page template (company incorporation example):
```json
{"@context":"https://schema.org","@type":"Service","@id":"https://www.filepino.com/company-incorporation-services-philippines/#service","name":"Company Incorporation Services in the Philippines","serviceType":"Company incorporation","provider":{"@id":"https://www.filepino.com/#localbusiness"},"areaServed":{"@type":"Country","name":"Philippines"},"url":"https://www.filepino.com/company-incorporation-services-philippines/","description":"SEC registration and business incorporation support for local and foreign-owned companies in the Philippines."}
```

C. Team member (repeat per person; fill real data):
```json
{"@context":"https://schema.org","@type":"Person","@id":"https://www.filepino.com/our-team/#REAL-SLUG","name":"REAL NAME","jobTitle":"REAL TITLE","worksFor":{"@id":"https://www.filepino.com/#organization"},"url":"https://www.filepino.com/our-team/","sameAs":["https://www.linkedin.com/in/REAL-PROFILE"]}
```
Placeholders in C must be replaced before deploying.

## Score: 62/100
Solid AIOSEO baseline, valid markup, and a LocalBusiness block that most sites lack. Points lost for no Service schema, generic brand-as-author, no Person schema for the team, the invalid email character, a thin Organization node, and breadcrumb quirks.
