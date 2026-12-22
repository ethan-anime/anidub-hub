# AniDub Hub — public preview

AniDub Hub is an anime-discovery website prototype. It includes a curated catalogue of 12 real anime titles, AniList metadata and cover-art lookup, search, genre filters, title details, and a watchlist saved locally in the visitor's browser.

## Official viewing options

The site links visitors to official provider homepages only. A link does not imply a partnership, endorsement, or guarantee that a particular title is available. Provider catalogues, audio languages, subtitles, and download rules vary by country. Visitors must check availability and age ratings directly with each provider.

## Content and rights

- This preview does not host anime episodes, licensed streams, or downloadable media.
- Anime metadata and cover-art URLs are retrieved from AniList's public GraphQL API; AniList documentation: https://docs.anilist.co/.
- Anime artwork and underlying franchise rights remain with their respective rights holders. AniList metadata access does not grant streaming, distribution, or download rights.
- Do not add copyrighted titles, posters, logos, audio, subtitles, video, or download links unless you have permission from the relevant rights holders.
- Any future streaming or download feature must be separately authorized for the title, language, platform, download method, and territories.

## Privacy

- This prototype has no user accounts, cloud database, payments, comments, uploads, or analytics.
- Watchlists are stored only in the visitor's local browser storage.
- Have a parent or guardian review privacy, safety, hosting terms, and age requirements before public use.

## Run locally

Open `index.html` in a modern browser. No build step or dependencies are required.

## Deploy to Render

This is a static HTML site. The catalogue can retrieve metadata and cover images from AniList in the visitor's browser; if that service is unavailable, the site keeps its built-in title information and poster placeholders. Use:
- Repository: this GitHub repository
- Branch: `main`
- Build command: leave empty
- Publish directory: `.`

Render will provide an `onrender.com` URL after a successful deployment. Review the current plan and terms before publishing. Keep this prototype on the free option and do not add billing details or select paid services.

## Project status

This is a public preview, not a registered business or licensed streaming service.