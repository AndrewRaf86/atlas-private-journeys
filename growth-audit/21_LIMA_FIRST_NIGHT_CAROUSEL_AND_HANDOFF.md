# Lima first-night carousel draft and approval handoff

Local draft, 2026-12-01. Nothing is committed, pushed, deployed, indexed or posted.

## Baseline (verified in the Atlas dashboards)

- Nov 3–30, 2026: 83 Google impressions, 3 Google clicks, 44 total visitors, 2 recorded WhatsApp taps.
- Oct 6–Nov 2: 4 impressions, 0 clicks, 67 visitors. WhatsApp tracking was not comparable.
- The English nightlife guide was not indexed when inspected on December 1. The Spanish guide had 8 impressions and 0 clicks in the later period. That is not current indexing status and is not evidence of bookings.
- Sources: [Atlas Search Console](https://search.google.com/search-console/performance/search-analytics?resource_id=https%3A%2F%2Fwww.atlasjourneys.world%2F&start_date=20261103&end_date=20261130&compare_start_date=20261006&compare_end_date=20261102) and [Atlas Vercel Analytics](https://vercel.com/andrewraf86s-projects/atlas-private-journeys/analytics?from=1793682000&to=1796101140). The Vercel API would not answer from this session, so these figures were not re-queried.

## Instagram carousel: "First night in Lima: Miraflores or Barranco?"

Photo-only, five slides, destination photos only (no guest photos, because consent for traveler photos is unknown). All are Pexels photos with documented rights in `IMAGE_SOURCES.md` (free commercial use, edits allowed, credit not required). Files are in `public/images/atlas-grid/`.

| Slide | Photo | Credit | Text on the slide |
| --- | --- | --- | --- |
| 1 | `miraflores-cliffs.webp` | Soly Moses | First night in Lima: Miraflores or Barranco? |
| 2 | `peruvian-ceviche.webp` | Nano Erdozain | Pick the night first. Dinner, cocktails, live music or dancing? |
| 3 | `lima-sunset.webp` | Cristian Loayza | Miraflores: cocktails near the coast. Barranco: dinner, then a late room. |
| 4 | `costa-verde.webp` | Cristian Loayza | Plan the ride back before you go out. Use reputable taxis or ride apps. |
| 5 | `miraflores-lighthouse.webp` | Anyela Málaga | Send Fidel your city, dates, number of travelers and what you want help with. Link in bio. |

With permission confirmed, a Meet Fidel slide with a real photo of him and a traveler can replace slide 5. Name him in the caption ("Fidel, your direct contact"). Add a small label on each photo for what it really shows (for example "Miraflores coast", "Costa Verde, Lima"). None of these photos shows a named venue.

**Caption:**
First night in Lima? Choose the kind of night first. Miraflores is a good place to start with cocktails near the coast. Barranco suits dinner followed by a late room or dancing. Then decide the ride back before you go out: reputable taxis or ride apps, never hailing a taxi on the street. Read the full guide, including what to check with each venue and what Fidel can coordinate. Link in bio. Official travel advice changes, so check the current Government of Canada advice for Peru before you go. Atlas does not guarantee entry or safety.

**Call to action:** "Link in bio. Message Fidel your city, dates, number of travelers and what you want help with."

**Tagged link (bio or Story):**
`https://www.atlasjourneys.world/nightlife-solo-travel?utm_source=instagram&utm_medium=social&utm_campaign=atlas_lima_first_night`

How tracking handles it: Vercel's own UTM breakdown records the campaign name on page visits. The site's `whatsapp_click` event keeps only the fixed category `instagram` (it stores a campaign only for four approved names), so Instagram-attributed WhatsApp taps will show as `source: instagram`. Instagram's in-app browser may strip referrers, so rely on the UTM link.

Do not post until you approve. No videos, no new account setup.

## What I checked locally

- 32 of 32 tests pass (`node --test tests/*.test.mjs`).
- ES and PT regenerated with the existing workflow (`node i18n/build.mjs`). Unused catalog entries removed.
- WhatsApp number `51942299829` on every contact link. Prefills now include the city (Lima, Rio, São Paulo, Brazil) plus travel dates, number of travelers and the help wanted.
- Local fragments `#rio`, `#sao-paulo`, `#rio-evening`, `#miraflores-or-barranco`, `#lima-planning-ideas` resolve (covered by the link test).
- Tracker code unchanged: `whatsapp_click`, `placement`, `source`, privacy controls, and the `atlas_tracking_check` QA event under `?atlas_qa=1`.
- Official guidance read on 2026-12-01: [Peru](https://travel.gc.ca/destinations/peru#safety), last updated 18 Nov 2026; [Brazil](https://travel.gc.ca/destinations/brazil#safety), last updated 26 Oct 2026. The Canadian advice does not use the name "Boa Noite Cinderela", and the page says so.

## What can only be tested after deployment

- That `whatsapp_click` events arrive in Vercel from the new buttons. The tracker only fires on the production domain.
- That the UTM link shows under Instagram in Vercel's UTM report.
- Indexing, impressions and rankings.
- That the Rio Scenarium and Sastrería Martínez links open for visitors. Both block automated checks, and I opened Sastrería in a browser.

## Fidel's answers (relayed by the owner)

- São Paulo: he guides city tours in all areas. The São Paulo section now says "across São Paulo's neighborhoods".
- Ride back: he handles it. Travelers send the venue, the time they want to leave, group size and where they are staying. The Lima and Rio sections now say so.
- Instagram posts may name him.
- Traveler photos: he has permission to use them. That is a verbal answer, so keep a written note (a WhatsApp message from each traveler is enough) before posting any, and add the names of photos used to `IMAGE_SOURCES.md`.
- Not added to the site: help finding accommodation. It is a real service, but the site doesn't offer it yet. Tell me if you want it added.
- Not added to the site: companionship or girlfriend introductions. Atlas's scope is tours, transport, dining and nights out, and the guide says it does not arrange dates, matchmaking or introductions. Adding that would contradict the site's own terms.

## After approval

1. Verify the live pages (`/nightlife-solo-travel`, `/es/…`, `/pt/…`, `/private-guide-lima`, `/brazil-private-journeys`, `/lima-airport-transfer`).
2. Inspect all three guide URLs in Search Console.
3. Request indexing for the updated English guide. Indexing and rankings are not guaranteed.
4. After 28 days, compare as separate numbers: Google impressions and clicks by page, Instagram-tagged visits, WhatsApp taps, qualified inquiries and bookings. A qualified inquiry is a new conversation with a destination, a travel window and a request for a service Atlas offers. Fidel can tally these without sharing private messages.

## Google Maps (separate follow-up, nothing created)

A Lima service-area profile with the address hidden might be eligible if Fidel serves customers in person in Lima and can verify a real business address privately with Google. Please check Google's current eligibility rules first. Do not claim Rio or São Paulo office locations. No profile was created.

## Added 2026-12-01 (owner request)

- New page `/brazil-airport-transfer` (EN/ES/PT, in the sitemap) for airport pickups in Rio and São Paulo, using Canada's Brazil advice. No fares, times or meeting points are published.
- Lodging help ("Fidel can find and arrange lodging, including Airbnbs and other stays") added to the homepage, private Lima guide, Brazil journeys, both airport pages, the nightlife guide and the new page. Pricing and inclusions are confirmed through Fidel.
- Smoothness: Google Fonts now load from the HTML head with preconnect (instead of a blocking CSS `@import`), and below-the-fold images lazy-load.
