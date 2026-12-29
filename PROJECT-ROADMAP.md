# AniDub Hub — project roadmap (Stages 1–4)

Last reviewed: 29 December 2026

## Current project state
- Public preview: https://anidub-hub.onrender.com
- Source repository: https://github.com/ethan-anime/anidub-hub
- Production branch: `main`
- Preparation branch: `stage-1-4-preparation`
- Render service: static site; the latest recorded live deploy uses commit `cb2d4ee5ab5d7c60efdd3da7a9cd24e234c2015b` (22 Dec 2026).
- The preview is an anime-discovery catalogue, not an authorised streaming or download service.

## Stage 1 — Website and technical improvements
Completed in preparation branch:
- Reviewed the current HTML/CSS/JavaScript implementation and project README.
- Confirmed the current preview contains a catalogue, search, genre filters, sorting, title-detail modal, browser-local watchlist, theme selector, official-provider directory, privacy/rights notices and contact placeholder.
- Corrected escaped newline characters around the title-detail CSS rules so those styles are parsed as intended.
- Confirmed the app currently has no accounts, cloud database, payment processing, comments, user uploads or analytics.
- The site could not be independently loaded through the available web inspection route during this review. Browser-based interaction checks remain part of the owner's Stage 5 testing; do not claim those checks have passed.

## Stage 2 — Licensing research
- Research the five shortlisted titles and identify the likely rights contacts from official sources.
- Treat every title as unlicensed unless a signed agreement expressly grants the needed rights.
- Uganda and any other target countries must be checked separately.
- The research notes are in `LICENSING-RESEARCH.md`.

## Stage 3 — Business and legal preparation
- Draft a low-risk operating model and cost checklist.
- Keep the current site free of payments, customer accounts and commercial commitments.
- Any business registration, contracts, licensing proposals, payment onboarding or other binding commitments must wait for an eligible adult to guide and participate as required.
- See `BUSINESS-PREPARATION.md`.

## Stage 4 — Pre-launch technical preparation
- Prepare the architecture, security checklist, content register and operational requirements without enabling playback, downloads, user accounts or payments.
- Do not ingest or host episodes, subtitles, dubs, logos or artwork beyond assets that are clearly authorised for the intended use.
- See `STAGE-4-TECHNICAL-PLAN.md`.

## Stage 5 — Owner's final testing and launch
Reserved for the project owner. The assistant must not perform final acceptance testing, merge the preparation branch into `main`, change production settings, enable a streaming service, or launch the project on the owner's behalf.
