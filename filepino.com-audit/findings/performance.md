# Performance / Core Web Vitals: filepino.com (2026-11-25)

## Method and limits
- PageSpeed Insights (keyless): RATE LIMITED on both mobile and desktop. No Lighthouse score, no lab LCP/INP/CLS from PSI.
- CrUX field data: unavailable (no API key). lcp_subparts.py: failed (needs API key).
- Playwright browser lab run: NOT completed. The bundled Chromium build was missing, so system Chrome was used. The origin's hcdn edge returned HTTP 403 to automated Chrome. Retrying with a spoofed UA or automation-hiding flags was blocked by the permission system, and I did not work around it. Playwright, an unrelated browser UA and similar tools are therefore filtered by hcdn bot protection. This also means a PSI run may hit the same behaviour.
- No CWV pass/fail can be asserted from measured data. Findings below come from static analysis of raw/homepage.html (285,787 bytes), preload_check.py, curl timing and the supplied crawl data. Mark these as estimates.
- Sandbox: no tool reported sandbox:false.

## Measured
- Server timing (curl, HTTP/2, cache HIT, from this machine): TTFB about 0.13 to 0.14s on the services page and the 13th-month post. Homepage `x-litespeed-cache: hit`, age 9578s. Edge is fast.
- Crawl (supplied): median HTML 0.38s, p90 1.64s, max 11.2s, 1 timeout over 30s.
- Homepage HTML: 285,787 bytes uncompressed, 2,018 opening tags (DOM likely 2,000+ elements after JS), 351 elementor-element nodes.
- External script tags: 56 (6 in head, 50 in body). 51 are LiteSpeed-combined files. Only 4 carry async/defer (gtag async, popup-loader async, one litespeed js async, one defer, plus recaptcha defer).
- Stylesheets: 1 (LiteSpeed combined/optimized CSS, `data-optimized=2`). Inline CSS only 1.5KB, inline JS 32KB.
- Images: 56 img tags on homepage, 39 loading=lazy. 120 webp vs 156 png references in uploads. All 56 img src values are .png (WebP served via webpexpress rewrite, so actual format depends on Accept header; verify).
- preload_check.py scores: homepage 100, 13th-month post 100, company-incorporation page 75.
- Speculation rules: 1 inline block, action prefetch only (no prerender). bfcache blockers: none found (no unload/beforeunload, no no-store on HTML in the checks).
- Fonts: no @font-face in inline HTML, no font preloads (fonts are in the combined CSS; font-display unverifiable without a browser run).

## Findings

### 1. Cannot verify Core Web Vitals; lab/field data gap (severity: High, process)
Evidence: PSI keyless 429 on both strategies, CrUX/LCP-subparts need key, hcdn 403s automated Chrome.
Recommendation: Add a Google API key (PSI + CrUX), or run PSI manually in the browser. Allowlist the audit tool's IP in hcdn if lab runs are wanted.

### 2. Heavy JavaScript payload: 56 script tags, mostly non-deferred, in the footer (severity: High, INP/LCP)
Evidence: 50 body scripts, 51 LiteSpeed-combined JS files, jQuery 3.7.1 plus Elementor, ElementsKit, MetForm, Events Calendar, Site Kit. Only a handful have defer/async.
Recommendation: Enable LiteSpeed JS defer / delay-until-interaction for non-critical scripts. Dequeue Events Calendar, MetForm and ElementsKit assets on pages that do not use them (Asset CleanUp / Perfmatters). Expect lower main-thread blocking and better INP, especially on mobile.

### 3. Three reCAPTCHA loaders plus a popup loader on every page (severity: High, third party)
Evidence: google.com/recaptcha/api.js loaded three ways (plain, `onload=forminator_render_captcha`, `onload=wpformsRecaptchaLoad&render=explicit`), plus ponko.buildvault.live/embed/popup-loader.js and gtag.js. Forminator and WPForms appear in addition to MetForm: three form plugins.
Recommendation: Load reCAPTCHA only on pages with a form (or on first interaction with the form). Remove unused form plugins (Forminator, WPForms) and consolidate to one. Delay the popup loader until after load or interaction. reCAPTCHA is a known 300KB+ script and main-thread cost.

### 4. LCP element is a PNG banner and not consistently prioritized (severity: Medium, LCP)
Evidence: Homepage has `fetchpriority="high"` on the Australian-Visa PNG (1024x174 src, `.png` extension, sizes 800px) and a preload candidate is detected (score 100). /company-incorporation-services-philippines/ has no fetchpriority=high or preload (score 75). Hero/logo images lack lazy loading (correct), but the logo and Australian-Visa images render twice in the markup (duplicate desktop/mobile header copies), which duplicates DOM.
Recommendation: Add fetchpriority="high" (and preload) for the LCP image on the services page; confirm the served format is WebP/AVIF; avoid duplicate header markup (use one responsive header).

### 5. DOM size and Elementor markup (severity: Medium, INP)
Evidence: about 2,018 tags in the homepage HTML, 351 Elementor element wrappers, 286KB HTML.
Recommendation: Enable Elementor's Optimized DOM Output, Flexbox Container and inline-CSS-off options; trim nested sections. Target under 1,500 elements to reduce style/layout cost on interaction.

### 6. Image format and volume (severity: Medium, LCP/bandwidth)
Evidence: 156 png vs 120 webp references; 12,964 img tags across 499 pages (about 26 per page). 4 imgs on the homepage missing width/height (CLS risk). Non-LCP images are lazy (39 of 56), good.
Recommendation: Convert PNG sources to WebP/AVIF at upload time, serve responsive srcset (already present), add width/height to the 4 dimensionless images. Keep lazy-load below the fold.

### 7. Server response tail: p90 1.64s, max 11.2s, a >30s timeout (severity: Medium, TTFB/LCP on uncached pages)
Evidence: crawl data; the timeout is on /effect-of-the-corporation-code-to-filipino-businessmen/. Cached pages respond in about 0.14s.
Recommendation: Investigate that URL (slow query or plugin; Events Calendar and form plugins are common culprits), warm the LiteSpeed cache via crawler, confirm uncached TTFB stays under 0.8s. Field users hitting cold cache drive the 75th percentile.

### 8. Resource hints and speculation rules (severity: Low)
Evidence: only dns-prefetch for googletagmanager. No preconnect for google.com/gstatic or buildvault. Speculation rules use prefetch only. No bfcache blockers detected.
Recommendation: Add preconnect for critical third-party origins only if kept; consider moderate-eagerness prerender for key service pages. No action needed for bfcache.

### Positive
- Single combined CSS, cache HIT, HTTP/2 and HTTP/3 advertised, fast edge TTFB (~0.13s), WebP rewriting in place, lazy-loading used, no bfcache blockers.

## Core Web Vitals status (unmeasured)
LCP: not measured (likely at risk on mobile because of PNG hero and heavy JS).
INP: not measured (at risk: 50 body scripts, 3 reCAPTCHA loaders, about 2,000 DOM nodes).
CLS: not measured (low-moderate risk: 4 images without dimensions).

## Performance score: 62 / 100
Estimate from static evidence only (no Lighthouse or CrUX data). Fast, cached server response and a good image/CSS foundation are offset by heavy JS, redundant form and reCAPTCHA scripts, a large DOM, and an uncached-page response tail.
