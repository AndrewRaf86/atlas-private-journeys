# Navigation, first screen and conversion pass: handoff

Local only, 2026-12-01. Branch `claude/nav-conversion-pass` (built on `919d54b3`, Codex's navigation fix, which sits directly on `f19128f9`). Nothing is pushed, merged, deployed, indexed, posted or sent.

## What changed

- **Navigation:** Codex's `919d54b3` is included. The nav comes from one list in `i18n/build.mjs`: Lima Tours · Brazil Tours · Nightlife Guide (ES: Tours en Lima · Tours en Brasil · Guía nocturna; PT: Passeios em Lima · Passeios no Brasil · Guia de vida noturna), on desktop and in the mobile menu. The language switcher and page-specific WhatsApp buttons stay. Airport and group pages are linked from page content and the footers.
- **Promotion strip:** the big orange banner is now a compact strip (62 px at 375 px wide, 66 px on desktop). Same message and WhatsApp link. On phones the small kicker and second line are hidden by CSS only, so nothing was rewritten.
- **`/brazil-airport-transfer` first screen:** headline "Private airport transfers in Rio & São Paulo", a short description, a primary WhatsApp button, Rio and São Paulo pickup links, and a "Send:" line (city and airport, flight details, number of travelers, drop-off area). Prefills now ask for "Drop-off area".
- **`/private-guide-lima`:** new "A sample day in Miraflores and Barranco" near the top (morning, midday, afternoon, optional evening), with who it suits, what can be customized, and what Fidel confirms. It uses no times, fares or prices. Links to airport pickup and the nightlife guide. The older duplicate example further down was removed.
- **`/brazil-private-journeys`, Rio:** "Who you talk to" (Fidel), one example trip, and a list separating what Fidel coordinates from third-party items (meals, drinks, tickets, venue admission).
- **`/brazil-private-journeys`, São Paulo:** "Pickup only, or pickup plus a private city day?" The two are described as separate requests with separate quotes, not a package.
- **`/lima-airport-transfer`:** the taxi, ride app or pre-booked pickup comparison moved to a section directly under the hero, with a link in the hero ("Airport to Miraflores: your options"). It was not duplicated.
- **Titles and descriptions:** distinct titles and descriptions for the pages above, written for the searches "private guide in Lima", "private tour guide Rio de Janeiro", "São Paulo private city tour". These are searches to test, not proven volume.

## Competitor patterns used (structure only)

I opened all three pages on 2026-12-01 and borrowed structure only, none of their copy, photos, prices, reviews or claims.
- Private Lima Tours: a scannable sample itinerary with a "who it's for" and "what's included" feel.
- Marcio Rio Tours: a "meet the person" intro plus one concrete one-day example.
- Gregtur São Paulo: pickup offered as an optional add-on to a city tour (Atlas keeps them as separate requests). These pages show prices. Atlas does not.

## Preserved from `f19128f9`

Lodging wording (Fidel can find and arrange Airbnbs and other stays, no guarantee, not bundled), the sourced Lima and Rio safety sections with check dates, city-specific prefills, the `whatsapp_click` tracker and the QA event, Passport Bros as one neutral FAQ, Colombia and Mexico by inquiry, and every existing URL.

## Prices

No prices, rates, fares, budgets or travel times were added. A scan of the English pages found no currency amounts. Existing copy that says prices are confirmed directly stays. Flag for your review (not changed): the Lima airport page says Fidel "monitors flight updates" and offers "meet-and-greet", and the homepage says "flight monitoring". These are existing Lima claims. Please confirm them with Fidel, and note that the new Brazil page makes neither claim.

## What I checked locally

- 33 of 33 tests pass. ES and PT regenerated. Canonicals, hreflang, sitemap (including the Brazil airport page) are covered by the tests.
- Every WhatsApp link uses `51942299829`. No message was sent.
- No visible placeholders. Nav is the same list on every page (three language variants).
- **Brazil airport page first screen** (button bottom edge must be at or above the viewport height):

| Viewport | EN | ES | PT | Horizontal overflow |
| --- | --- | --- | --- | --- |
| 1440 × 900 | 824 px | 840 px | 843 px | none |
| 375 × 812 | 605 px or less | 619 px or less | 575 px | none |

  The headline is also in view in each case. The fixed phone bar starts at 750 px, so it does not cover the button.
- Screenshots could be viewed in the preview pane but not saved as files, so there are none in the repo.

## Could not verify

- **Google Search Console:** I have no read-only access from this session. Please inspect these six URLs and note the status and date:
  1. https://www.atlasjourneys.world/nightlife-solo-travel
  2. https://www.atlasjourneys.world/es/nightlife-solo-travel
  3. https://www.atlasjourneys.world/pt/nightlife-solo-travel
  4. https://www.atlasjourneys.world/brazil-airport-transfer
  5. https://www.atlasjourneys.world/es/brazil-airport-transfer
  6. https://www.atlasjourneys.world/pt/brazil-airport-transfer
- That `whatsapp_click` events register in Vercel (the tracker only fires on the production domain).
- Live behavior, indexing and rankings.

**One production test after approval:** on a phone, open the live Rio pickup button (add `?atlas_qa=1` to the page URL first), check that the prefill shows "Rio de Janeiro" and the four lines, and do not press Send. In Vercel Analytics, expect the separate `atlas_tracking_check` event, not a customer `whatsapp_click`.

## Question for Fidel (not sent)

"Which airports can you actually arrange pickups from: GIG, SDU, GRU, and/or CGH?" The site does not publish airport codes as coverage until he answers.

## Baseline (historical, not current)

Nov 3–30, 2026: 83 Google impressions, 3 Google clicks, 44 website visitors, 2 recorded WhatsApp taps. A tap is not a message or a booking. Oct 6–Nov 2 was 4 impressions, 0 clicks, 67 visitors, with WhatsApp tracking not comparable.

## 30-day acquisition test (drafts only, nothing sent)

Audience hypothesis: English-speaking solo travelers and small groups planning their first days in Lima. Treat any geographic preference as untested.

**Referral note to a Lima boutique hotel or vacation-rental host (English):**
Hi [name], I'm writing from Atlas Private Journeys. Fidel is a private guide and trip coordinator in Lima. Some guests ask for help with airport pickup, a private day in Miraflores and Barranco, or getting home after a night out. If that is useful to your guests, you are welcome to share our page: https://www.atlasjourneys.world/private-guide-lima?utm_source=referral&utm_medium=partner&utm_campaign=lima_hosts&utm_content=[property]. When guests message Fidel, he can ask how they heard about Atlas. There is no commission or obligation. Thanks, [name]

**Spanish:**
Hola [nombre], te escribo de Atlas Private Journeys. Fidel es guía privado y coordinador de viajes en Lima. Algunos huéspedes piden ayuda con el recojo en el aeropuerto, un día privado por Miraflores y Barranco o el regreso después de una noche de salida. Si le sirve a tus huéspedes, puedes compartir nuestra página: https://www.atlasjourneys.world/es/private-guide-lima?utm_source=referral&utm_medium=partner&utm_campaign=lima_hosts&utm_content=[propiedad]. Cuando alguien le escriba a Fidel, él puede preguntar cómo supo de Atlas. No hay comisión ni compromiso. Gracias, [nombre]

**Brazilian Portuguese (Rio):** not drafted, because the Rio service details are not confirmed (airports, what Fidel arranges himself). Draft it after Fidel answers.

**Honest-feedback request (no incentive, rating or public name suggested):**
Hi [first name], thanks for traveling with Fidel. If you are willing, we would value honest feedback about your experience, whatever it was. You can reply here, or write a review on a site of your choice if you like. There is no need to, and no reward either way. Please don't include private details.
Before using any review site or a Lima service-area Google Business Profile, check the platform's current rules (including rules on incentives and on asking only happy customers). Do not create a profile yet, and never claim offices in Rio or São Paulo.

**Three optional community replies (disclose Atlas, answer first, no link unless asked):**
1. Neighborhoods: "Disclosure: I work with Atlas Private Journeys in Lima. For a first night, Miraflores tends to suit an easy start with cocktails near the coast, and Barranco suits dinner and then a late room. Check each venue's hours, and decide your ride home before you go out."
2. Airport pickup: "Disclosure: I work with Atlas. The official Canadian travel advice for Peru says criminals pose as taxi drivers near Lima's airport and advises authorized cabs inside the terminal or reputable companies and apps. A pre-booked pickup is another option. Confirm the meeting point in advance."
3. Getting home: "Disclosure: I work with Atlas. Decide the ride back before you go out, use reputable taxis or ride apps, don't accept rides from new acquaintances, keep your drink with you and tell staff if you or a friend feel unwell."

**Four-week plan** (first two actions after approval are marked)
- **First action, week 1:** deploy after approval, verify the live pages and the tracking test, inspect the six URLs and request indexing for the updated English guide (not guaranteed).
- **Second action, week 1:** post the first Lima carousel (`growth-audit/21_LIMA_FIRST_NIGHT_CAROUSEL_AND_HANDOFF.md`) with the tagged bio link, and give Fidel the weekly tally sheet.
- Week 2: send the referral note to three Lima hosts you already know; ask Fidel the airport question.
- Week 3: post a second carousel (Meet Fidel, only with written traveler permission).
- Week 4: pull the numbers.

**Track separately for the first 28 complete days:** Google impressions and clicks by page, Instagram-tagged visits, WhatsApp taps, qualified inquiries and bookings. A qualified inquiry is a new conversation with a destination, a travel window and a request for an Atlas service. Fidel tallies outcomes without sharing private messages. Report unknown sources as unknown.

## Release checklist (later)

1. Verify the live pages and the WhatsApp test above.
2. Inspect the six priority URLs.
3. Request indexing where appropriate (not guaranteed).
4. After 28 days compare against the dated baseline. Don't promise indexing or rankings.

## Local preview

Start: `cd /Users/raf/Desktop/atlas-private-journeys/.claude/worktrees/multilingual-website-support-80c60c && python3 -m http.server 4173`

- http://localhost:4173/
- http://localhost:4173/private-guide-lima
- http://localhost:4173/brazil-private-journeys
- http://localhost:4173/lima-airport-transfer
- http://localhost:4173/brazil-airport-transfer
- http://localhost:4173/nightlife-solo-travel
