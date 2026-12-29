# AniDub Hub — Stage 4 technical preparation

Reviewed: 29 December 2026

## Current architecture
The current public preview is a static HTML/CSS/JavaScript site hosted on Render. It retrieves catalogue metadata and cover-art URLs from AniList's public GraphQL API and stores the visitor's watchlist and theme preference in local browser storage.

Current preview capabilities:
- Catalogue search, genre filtering and sorting.
- Title information modal.
- Browser-local watchlist.
- Dark, light and orange/black themes.
- Links to official provider homepages.
- Rights, privacy and preview notices.

Current limitations:
- No user accounts or cloud-synced watchlists.
- No backend or database.
- No payment processing.
- No video hosting, player or download feature.
- No verified business contact address.
- No verified title-by-title availability checker for Uganda.

## Proposed architecture — only after permissions and adult-led approval
1. **Frontend:** responsive web application with accessible catalogue, search, title pages and account-independent browsing.
2. **Catalogue service:** structured records for titles, seasons, episodes, languages, age ratings, official providers and territory availability.
3. **Rights register:** private administrative records for each signed licence, territory, language, term, platform, permitted use, expiry and reporting requirements.
4. **Media delivery:** use an authorised video-hosting/CDN provider only after contracts permit the relevant streams and delivery method.
5. **Identity and accounts:** add only if necessary; use a reputable managed identity provider and minimise personal data.
6. **Payments:** add only after business eligibility, provider support, consumer terms, tax and refund handling have been reviewed by an eligible adult.
7. **Operations:** backups, monitoring, security updates, incident response and a clear content takedown/copyright contact.

## Content onboarding gate
A title must not be published as streamable until all boxes are confirmed:
- Signed agreement with a party verified as authorised to grant the relevant rights.
- Exact title, seasons, episodes and versions listed.
- Territory list includes the intended viewer countries.
- Languages, subtitles, dubs and captions are expressly covered.
- Streaming platform, monetisation, term and exclusivity are defined.
- Download/offline use is expressly granted if planned; otherwise downloads remain disabled.
- Promotional artwork, logos, clips and metadata permissions are separately checked.
- Age rating, accessibility, geo-restrictions and reporting rules are recorded.
- Licence start/end dates and renewal reminders are recorded.

## Security and privacy checklist
- Keep secrets and API keys out of browser code and Git history.
- Use HTTPS for every production route.
- Apply a restrictive Content Security Policy and other suitable security headers when a backend is introduced.
- Validate and encode user-supplied content; do not enable public uploads or comments by default.
- Use least-privilege access for administrators.
- Keep dependencies updated and review third-party services.
- Back up any server-side data and test restoration before accepting customer information.
- Publish privacy and cookie notices appropriate to the actual data collected.
- Establish a process for account deletion, privacy requests, complaints and copyright notices if accounts are added.

## Current safe implementation boundary
Until licences and the required adult-led arrangements exist, keep the existing discovery preview. Do not add episode playback, downloads, payment forms, subscription checkout, user accounts, public uploads or claims of licensed content.

## Handover to Stage 5
Stage 5 belongs to the project owner. The owner should carry out the final browser-based checks on desktop and mobile, confirm all links and interactions, review the content/rights notices, check the deployed version, and decide whether to approve any merge or launch. The assistant must not perform the final acceptance test or launch on the owner's behalf.
