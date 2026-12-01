# Lima nightlife guide sprint (draft, local only)

Prepared 2026-12-01. Nothing here is pushed, deployed, indexed, posted or sent until approved.

## 1. Evidence check

| Item | Result |
| --- | --- |
| Git | Branch `claude/multilingual-website-support-80c60c` equals `origin/main` and its own upstream (0 ahead, 0 behind) before this work. |
| Live vs local | Live `/nightlife-solo-travel`, `/es/…`, `/pt/…` return 200, `index,follow`, self-canonical, `cache-control: public, max-age=0, must-revalidate`, no `X-Robots-Tag`. robots.txt allows all and lists the sitemap. Sitemap has all three language URLs. |
| Dashboard figures | Verified by Codex in the Atlas dashboards on 2026-12-01. They come from the Search Console and Vercel reports, not from this session. The Vercel analytics API returned "Web Analytics not found" here and was not retried. |
| Search Console, Google | Nov 3–30: **83 impressions, 3 clicks**. Previous period, Oct 6–Nov 2: **4 impressions, 0 clicks**. |
| Vercel production visitors | Nov 3–30: **44 visitors**. Oct 6–Nov 2: **67 visitors**. Visitors fell while Google impressions rose. |
| WhatsApp taps (`whatsapp_click`) | Nov 3–30: **2 events**, one on `/es` and one on `/lima-bachelor-party`. The separate source breakdown showed one Google and one direct. The previous period is **not comparable**, because the tracking did not exist then. |
| Inquiries and bookings | **Unknown.** Neither is recorded anywhere yet, so Fidel's weekly tally is the only way to learn them. |
| Index status | Google URL Inspection says the **English nightlife guide is not indexed**. This replaces the earlier "could be indexed" note. |
| Reading the numbers | Counts this small show direction only. They do not show conversion, and they do not show demand for any query. |
| Technical blocks found | None. Canonical, hreflang (en, es, pt-BR, x-default), sitemap, robots, status and headers are fine. The English guide is linked from the homepage and all service pages (a test enforces it). |

Likely cause of "not indexed": a new or low-signal URL, since no technical block was found. The only action is an indexing request after approval and deployment:

`https://www.atlasjourneys.world/nightlife-solo-travel`

Use Search Console URL Inspection, then Request indexing, after the new section is deployed. Do the same for the `/es/` and `/pt/` guide URLs only if they show as not indexed.

## 2. Search questions

Current results for "Miraflores or Barranco first night in Lima" are mostly generic guides. The repeated question is easy first night versus atmosphere, plus how to get home. For Rio, results are tour-operator pages that bundle private transport. I did not use or invent search volumes. The guide now answers the question directly and links to venue sources.

## 3. Venue check (2026-12-01)

| Venue | Source used | What it supports | Left out |
| --- | --- | --- | --- |
| Isolina, Barranco | https://www.isolina.pe/ | Peruvian cooking, tribute to old Lima taverns, near the Bridge of Sighs, Barranco | Hours, prices, menu |
| Damián, Barranco | https://www.mesa247.pe/lima/restaurante/damianrest | Reservation listing says restaurant, then nightclub after midnight. Barranco. | Hours, address, reviews. Listing is a third party, so the page says "according to its reservation listing". |
| Sastrería Martínez, Miraflores | https://www.sastreriamartinez.com/ | Speakeasy-style cocktail bar behind a tailor-shop front, Miraflores | The page links the home page. The `/reservas/` URL loads, but only shows a booking-form shortcode to automated readers, so it is not used as a link. |
| Aprazível, Santa Teresa | https://www.aprazivel.com.br/home | Brazilian dishes and drinks, view over Santa Teresa | Michelin mention, phones, hours |
| Rio Scenarium, Centro | https://www.rioscenarium.com.br/ | Live-music house, 19th-century building, several rooms | Hours, ticket prices, schedule. Site lists them but they change. |
| Maido, La Noche de Barranco, A Casa do Porco, D-EDGE | Not used | Maido loads but does not state its cuisine on the page. La Noche blocked the automated check (HTTP 406). The São Paulo venues were not needed, so I did not check them. | |

No partnership, entry, table, price, booking or included service is implied. The guide says so in plain words.

## 4. Proof and photos

- Fidel: the existing approved photo and description stay in "A person to plan with."
- Guest quote: **none used.** OWNER_INPUT_REQUIRED.md says consent for named testimonials is unconfirmed.
- New image: `miraflores-cliffs` resized to 480/800 wide. License and credit are in IMAGE_SOURCES.md. No new downloads were needed and no venue photos are used.

## 5. WhatsApp message and measurement

- Destination unchanged: `wa.me/51942299829`. Tracking code unchanged: `whatsapp_click` with `placement` and `source`, plus `atlas_tracking_check` under `?atlas_qa=1`.
- On the guide, the buttons now say "Message Fidel", "Send Fidel my city and dates", "Send my plan to Fidel", and the prefill is a short form (city, dates, party size, help wanted) translated in ES and PT. The site-wide promo banner and the "other destinations" button keep their own messages.
- No test message was sent and no chat was read.

**Four numbers, kept separate**

| Number | Where it comes from | Definition |
| --- | --- | --- |
| Site visitors | Vercel Web Analytics | Unique visitors to the guide URLs (EN, ES, PT) |
| WhatsApp taps | `whatsapp_click` events | A tap. It does not mean a message was sent. |
| Qualified inquiries | Fidel's weekly tally | One travel party with a usable date window, a group size and a request inside Atlas services |
| Bookings | Fidel's weekly tally | A party that confirmed and paid or committed |

**Weekly anonymous tally for Fidel** (one line per travel party, no names, no phone numbers):

`week of | city | how they found us (Instagram / Google / other / unknown) | IG-LIMA code seen (Y/N) | date window given (Y/N) | party size | request in scope (Y/N) | qualified (Y/N) | booked (Y/N)`

Fidel counts a party once, even if they message several times. Suggested template: the existing `growth-audit/WHATSAPP_INQUIRY_LOG_TEMPLATE.csv`.

**Instagram breakdown in Vercel.** The tracker stores only a fixed category (`instagram`, `google`, and so on, plus the `atlas-nightlife` campaign). In Web Analytics you can filter visitors by referrer and UTM source, and break events down by `source` and `placement`. I could not confirm which of these your plan includes, because the analytics API would not answer for this project. Check the project's Analytics tab after the first Instagram link tap. In-app browsers sometimes strip the referrer, so rely on the UTM link, not the referrer.

## 6. Instagram drafts (photo only, nothing posted)

Bio link: https://www.atlasjourneys.world/nightlife-solo-travel?utm_source=instagram&utm_medium=organic_social&utm_campaign=atlas-nightlife

**Bio draft (verified scope only):**
Private tours, airport pickups, transport and nightlife planning in Lima and Brazil. Colombia and Mexico by inquiry. Message Fidel your city, dates and group size. 👇

**Handle:** no official Instagram handle appears in the repository. Drafts are ready without one.

### Carousel 1: Miraflores or Barranco for your first night in Lima?

1. Cover. Image `miraflores-cliffs.webp`. Text: "Miraflores or Barranco for your first night in Lima?"
2. Image `peruvian-ceviche.webp` (credit Nano Erdozain, Pexels). Text: "Miraflores: cocktails near the coast. A good start if you want a quieter first hour."
3. Image `lima-sunset.webp` (credit Cristian Loayza, Pexels). Text: "Barranco: dinner, then a late room or dancing. Check each venue's agenda and hours."
4. Image `fidel-clients-airport.webp` (Atlas owner photo). Text: "Plan the ride back before you go out. Who picks you up, where, and when?"
5. Image `fidel-with-friend.webp` (Atlas owner photo). Text: "Send Fidel your city, dates, party size and what you want help with. Link in bio."

Credit: Pexels photographers as above. Credit is not required but the caption lists them.
Caption: "First night in Lima? Miraflores is a good start for cocktails near the coast. Barranco suits dinner followed by a late room or dancing. Whichever you choose, decide the ride back first. Message Fidel your city, dates, party size and what you want help with. Link in bio. Venues, hours and entry are confirmed with each venue. #Lima #Miraflores #Barranco #SoloTravel"
CTA: "Link in bio. Message Fidel."

### Carousel 2: Meet Fidel

1. Cover. `fidel-with-friend.webp`. "Meet Fidel."
2. `fidel-clients-airport.webp`. "Your direct contact at Atlas Private Journeys. A person, not a call center."
3. `fidel-brazil-beach.webp`. "Private tours, airport pickups and transport in Lima and Brazil."
4. `fidel-brazil-night.webp`. "Dinner and nights out, planned with you. Colombia and Mexico by inquiry."
5. `atlas-travelers-night-out.webp`. "Tell Fidel your city, dates and group size. He confirms what Atlas can arrange before you commit."

Caption: "Say hello to Fidel. He plans with you directly over WhatsApp and confirms scope, availability and quote before you commit. Link in bio." CTA: "Link in bio."
Check before posting: written consent of the people shown in each photo (the Ica-style consent question applies to all traveler photos).

### Carousel 3: Planning a night in Rio

1. Cover. `rio-mountains.webp` (Lucas Rodrigues, Pexels). "Planning a night in Rio."
2. `rio-beach.webp` (Jonathan Borba, Pexels). "Pick your neighborhoods first. Santa Teresa and Centro can connect in one evening."
3. `fidel-brazil-night.webp`. "Dinner in Santa Teresa, then live samba in Centro. An example to discuss, not a booking."
4. `fidel-brazil-beach.webp`. "Agree the ride back before you go. Venue hours and entry are confirmed with each venue."
5. `fidel-with-friend.webp`. "Send Fidel your dates, group size and how late you want to stay. Link in bio."

Caption: "Rio nights go better with a plan. We suggest Aprazível for dinner and Rio Scenarium for live music as places to research, independent of any partnership. Confirm hours and tickets with each venue. Message Fidel for transport. Link in bio." CTA: "Link in bio."
Do not tag venues in a way that implies a partnership.

## 7. Two-week test (starts with the Lima carousel)

- Day 1: post carousel 1. Day 4: Story with the link. Day 8: Meet Fidel. Day 12: Rio.
- Offer a voluntary code: "Mention IG-LIMA if you found us on Instagram." Only the first carousel uses it.
- Track: Instagram profile link taps (Instagram Insights), guide visits with `utm_source=instagram` (Vercel), WhatsApp taps with `source=instagram:atlas-nightlife`, and qualified inquiries Fidel attributes to Instagram.
- Success call after 14 days: report the four numbers separately. Do not claim conversion from a handful of events.
- A "passport bros" wording test is a later step, only if the first two weeks give enough activity to compare.

## 8. Finished slide images

`growth-audit/instagram/` holds the 15 ready-to-post slides (1080 × 1350 JPG, folders `01-…`, `02-…`, `03-…`), `contact-sheet.jpg`, and `atlas-instagram-carousels.zip`. Each slide carries a small label saying what the photo actually shows ("Lima coast at sunset", "Peruvian ceviche", "Fidel with travelers at an airport") so no photo reads as a named venue. Post in slide order with the captions above. Meet Fidel slide 5 shows a partial venue sign in the background; crop or swap it if you prefer.
