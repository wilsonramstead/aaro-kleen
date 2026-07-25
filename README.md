# Aaro Kleen Maid Services — demo site

Single-page marketing demo for **Aaro Kleen Maid Services LLC**, a maid service in
Clearwater, FL serving Clearwater & Pinellas County.

- **Live (Pages) URL:** https://wilsonramstead.github.io/aaro-kleen/
- **Status:** demo — `noindex` until the client goes live.

## Business facts (as built — invent nothing)

- **Name:** Aaro Kleen Maid Services LLC
- **Address:** 25941 US Hwy 19 N, Unit 14702, Clearwater, FL 33763
- **Serves:** Clearwater & Pinellas County
- **Phone:** (727) 501-5343 → `tel:+17275015343` / `sms:+17275015343`
- **Google:** perfect **5.0 stars**, **89 reviews** (headline)
- **Hours:** unknown — no hours section, no 24/7 claims
- No email, no license/insurance claims, no founding year, no owner-personality
  section (company/process framing only). Reviewer quotes are used verbatim/trimmed.

## The angle

Decade-deep trust. One client used them weekly for many years ("I've known the team
for over a decade"); recurring twice-monthly clients; move-in deep cleans that convert
to ongoing recurring service. Themes: consistency over years, thoroughness, speed
without cutting corners, personal trust.

## Services (review-backed)

Recurring cleaning (weekly / twice-monthly) · deep cleaning · move-in / move-out ·
detail-work on request · room-by-room cleans.

## Domains

Business has no known website. Both of these were **AVAILABLE (~$11)** at build time:

- **aarokleen.com** — AVAILABLE (~$11)
- **aarokleenmaids.com** — AVAILABLE (~$11)

Register the preferred one at purchase and point it at the Pages site after payment.

## Design

- **Palette:** eucalyptus green (`#3f7d6a` / deep `#265246`) + soft sage + pale sage
  mist + warm linen off-white + crisp white. Pristine, calm, spa-clean — one confident
  eucalyptus accent. Deliberately unlike the other cleaning demo
  (**angies-cleaning** = periwinkle `#4d59d6` + apricot).
- **Fonts:** Playfair Display (serif headings) + Urbanist (body) — both unused elsewhere
  in the registry; serif-forward and editorial vs Angie's geometric Jost/Readex Pro.
- Sticky header call button (no fixed bottom call bar). Brand name wraps on mobile.
- IntersectionObserver fade-ins (respect `prefers-reduced-motion`), LocalBusiness
  (`HouseCleaningService`) JSON-LD with `aggregateRating` 5.0 / 89, AA contrast,
  focus states, lazy-loaded below-fold images, semantic HTML + alt text.
- Single self-contained `index.html`, inline CSS + minimal JS, works from `file://`.

## Imagery (Unsplash — all verified HTTP 200 + viewed, no reuse vs angies-cleaning)

| Slot | Unsplash photo ID |
|------|-------------------|
| Hero + og:image (sage-wall living room) | `photo-1616486338812-3dadae4b4ace` |
| Feature (serene neutral living room) | `photo-1631679706909-1844bbd07221` |
| Gallery — Kitchens | `photo-1556911220-bff31c812dba` |
| Gallery — Bathrooms | `photo-1584622650111-993a426fbf0a` |
| Gallery — Living spaces | `photo-1616137466211-f939a420be84` |
| Gallery — Fresh linens | `photo-1631049307264-da0ec9d70304` |

Gallery images are labeled as example/placeholder results — swap for real photos of the
team's work after sale.

## After payment

Remove `noindex`, swap in real photos, register/point the domain, wire up the Stripe
payment link ($1,000 one-time + $300/mo). Footer credit: Website by Wilson Innovations
(https://wilsoninnovations.net).
