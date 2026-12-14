# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary: residents and expatriates living in Las Terrenas and the Samaná peninsula who want a regular yoga practice close to home. They read the site in French or English, mostly on a phone, and act through WhatsApp.

Secondary (unranked, present in the current offer): visitors staying in villas or hotels for a short period, and hotels, spas, retreat organisers or event hosts asking for a quote.

## Product Purpose

The site is the shop window and booking entry for Aurore Challet's yoga teaching in Las Terrenas. It lets a visitor understand what she offers, where, when and at what price, then send a ready-written WhatsApp booking request that Aurore confirms personally.

Success: more booking requests on WhatsApp, above all for private sessions (individual, duo, villa), which are the offer the business most wants to grow.

Open tension, to resolve in the brief of any page: the priority audience is residents, while the priority offer (private/villa sessions) has historically been the classic tourist purchase. Do not silently pick one over the other.

## Positioning

A single, named local teacher (not a studio chain) who teaches in French and English (not Spanish for now; the site itself stays in FR/EN/ES), practises on Las Terrenas beaches, gardens, villas and partner venues, and runs a recurring full moon yoga & cacao ceremony.

## Operating Context

- Booking runs only through WhatsApp (+1 829 934 4433): the site's form builds a prefilled message and opens wa.me. No online payment, no account, no calendar sync.
- Aurore confirms each booking by hand and answers within 24 h.
- Payment on site: cash in RD$ or USD, or bank transfer.
- Group classes (La Pala, SoulDream) have no booking and no online payment: visitors just let Aurore know they are coming (user, Dec 2026). Partner logos open the venue in Google Maps. No free-cancellation promise on the site (removed at the user's request).
- Recurring group classes: La Pala (Wednesday 9:00 a.m., Friday 5:30 p.m., 500 RD$) and SoulDream, Playa Bonita (Monday 5:00 p.m., 600 RD$).
- Full moon dates are entered by hand and must be updated each month.
- Times are local (America/Santo_Domingo).

## Capabilities and Constraints

- Static site on GitHub Pages, custom domain auroreyoga.do (`CNAME` must stay). The `main` branch publishes live; work happens on other branches.
- French at the root and English in `en/`, each with its own legal page. Spanish version paused (Dec 2026, Aurore does not teach in Spanish for now): `es/` pages only redirect to the French ones; Spanish texts remain in `app.js` and the old pages in git history. All copy lives in `app.js` (per-language dictionaries) and must change in all three languages together.
- Prices are in RD$; USD equivalents are indicative only.
- Displayed prices (Dec 2026): private villa session 6 500 RD$ for a private group of 3 to 6 people; full moon & cacao 1 800 RD$ per person. In `app.js`, later `Object.assign` blocks override earlier keys: the last value is the one shown, and the static HTML must match it (search engines read the HTML).
- Unused legacy keys remain in `app.js` (old prices `villaPrice` 7 500 DOP, `collectivePrice`, `privatePrice`, `notice`, `portrait`, `aboutText`, `meet`). They are not displayed and must not be revived as current facts.

## Brand Commitments

- Name: "Aurore Yoga & Bien-être" (schema.org), teacher Aurore Challet.
- Partner logos in use: La Pala, SoulDream.
- Voice: warm, simple, second person, no medical promises.
- Naturopathy is not presented on the site as a service. It appears only in the Instagram handle (aurore_naturopathie_et_yoga). The Spanish meta description calls her "naturópata": confirm with the user before keeping it.

## Evidence on Hand

- Real photographs of Aurore and her practice in `assets/` (hero, hatha, sunset, tree and warrior poses, contact) and venue logos.
- Aurore holds a yoga training or certification: its exact name and body are not yet provided. Do not state one until given.
- No biography text yet. No client testimonials or reviews: do not invent any.

## Product Principles

1. Every page leads to one action: a WhatsApp booking request.
2. Facts first: price, place, day and time must be visible without searching, in all three languages.
3. Real over promised: only real photos, real dates and confirmed credentials; nothing invented.
4. Local and personal: one teacher known by name, not a faceless studio.
