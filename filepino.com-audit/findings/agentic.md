# Agent readiness: filepino.com (checked 2026-11-25)

Lighthouse Agentic Browsing: unavailable (PSI keyless HTTP 429 daily quota, mobile and desktop). No X/N reported.
Agent-UX heuristic (separate from Lighthouse): home 74, /contact-us/ 81, /company-incorporation-services-philippines/ 72 (all complete). Site sub-score ~76/100.

## Findings
- P1 Contact forms use reCAPTCHA v2 (checkbox) on WPForms and Forminator (not MetForm as assumed). An autonomous agent cannot complete the visual challenge; the conversion path blocks user-triggered agents. Fix: use invisible/score-based captcha, Turnstile or honeypot plus server-side rate limiting.
- P1 Placeholder-only field naming. WPForms labels are hidden (wpforms-label-hide, caps text) and there is a stray decoy label ("FIRST Phone LAST") on a honeypot field; Forminator Company Name lacks aria-required. 4 inputs lack accessible labels on contact page (6 unnamed interactive nodes on home). Fix: visible or sr-only labels, aria-label on unlabeled controls, aria-required consistently.
- P1 Duplicate forms (two WPForms with same field ids/names, plus Forminator) on /contact-us/: ambiguous which is the primary inquiry form. Fix: one form per page, distinct form names/headings.
- P1 Unnamed interactive nodes (6 home, 1 contact, 4 service page): likely icon links/megamenu toggles. Fix: aria-label.
- P2 No Content-Signal, no AI-specific robots groups (all agents fall to * Allow). Policy choice; Content-Signal is a draft proposal (checked 2026-09-23).
- P2 WebMCP: no registerTool, 3 forms unannotated (toolname/tooldescription). Opportunity; WebMCP is a draft proposal (2026-09-23).
- P3 No /llms.txt (404), no Markdown delivery (Accept: text/markdown returns HTML, no Vary: Accept, /index.md 404), no ai-catalog.json, api-catalog, agent-card, oauth well-known, ucp: all 404. Opportunities, not defects. Adding a valid llms.txt would add a counted Lighthouse audit.
- Pass: server-rendered (1783 words without JS), robots.txt reachable, true 404s (no catch-all), no agent UA blocked, 17 landmarks, real buttons/anchors, 0 div onclick widgets.

## Access policy
- Training: allowed by default (* Allow /), no stated preference
- Search: allowed
- User-triggered: allowed by robots; captcha blocks form completion

Drafts via agentic_fix.py not generated.
