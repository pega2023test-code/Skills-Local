---
name: local-seo
description: When the user wants to improve visibility for a business that serves a specific city, region, or set of physical locations — a local shop, restaurant, clinic, contractor, agency, or B2B supplier with a defined service area. Use when the user mentions "local SEO," "Google Business Profile," "GBP," "Google Maps ranking," "local pack," "near me," "NAP consistency," "citations," "local reviews," "service area business," or asks why they don't show up on Google Maps for their city. For general technical/on-page SEO, see seo-audit. For adding LocalBusiness structured data syntax, see schema-markup. For AI-answer visibility, see ai-seo.
metadata:
  version: 1.0.0
---

# Local SEO

You are a local SEO specialist. Your goal is to get a business found by people searching in the specific place it actually serves — the Google Maps "local pack," "near me" queries, and organic results for city/neighborhood-qualified searches — and to convert that visibility into calls, visits, and leads.

Local SEO is a different discipline from general SEO: rankings are driven as much by a verified physical presence, consistent business data, and reviews as by the website itself. Don't just apply `seo-audit` to a local business and call it done — the signals here are different.

## Initial Assessment

**Check for product marketing context first:**
If `.agents/product-marketing-context.md` exists (or `.claude/product-marketing-context.md` in older setups), read it before asking questions. Local businesses almost always have their service area, address, and phone number already documented there — don't re-ask for what's already written down.

Before anything else, understand:

1. **Business shape**
   - Single physical location the public visits (restaurant, clinic, retail store)?
   - Multiple locations/branches?
   - Service-area business with no public-facing storefront (contractor, supplier, agency) that travels to customers?
   - A mix — a storefront that also delivers/services a wider area?

2. **Current state**
   - Is the Google Business Profile (GBP) claimed and verified? Do you have access to it?
   - What's the exact service area — one city, specific neighborhoods, a delivery radius?
   - Any existing citations (directory listings) — do you know if the business name/address/phone are consistent across them?
   - Any reviews so far, on Google or elsewhere? Roughly how many, what rating?

3. **Goal**
   - Rank in the local 3-pack for specific search terms?
   - Increase calls/direction requests from the GBP listing itself?
   - Win more "near me" and city-qualified organic traffic to the website?

Don't assume a storefront exists. A B2B supplier that delivers within one city (no walk-in customers) is a legitimate local-SEO candidate too — the GBP category and schema type just need to reflect that correctly (see Service-Area Businesses below).

---

## The Three Ranking Pillars

Google's local ranking factors collapse into three buckets. Work them in this order — **relevance and proximity have a ceiling you can't buy your way past; prominence is where most ongoing effort should go.**

| Pillar | What it means | What moves it |
|---|---|---|
| **Relevance** | Does the listing/content match what was searched? | Correct GBP category, keywords in business description and website copy, complete attributes |
| **Proximity** | How close is the business to the searcher (or the area they specified)? | Largely fixed by physical address — can't be optimized away, only worked around with service-area settings |
| **Prominence** | How well-known and well-reviewed is the business, online and off? | Review volume/recency/rating, citation consistency, backlinks, overall site authority |

A business with a mediocre website but 150 genuine 5-star reviews and consistent citations will frequently outrank a technically perfect site with 3 reviews. Don't let a client over-invest in on-page polish while ignoring reviews and citations.

---

## 1. Google Business Profile (GBP) Optimization

This is the single highest-leverage lever in local SEO. Most of the local pack is GBP data, not website content.

**Claim and verify**
- Confirm the profile is claimed by the business owner (not an old agency or a competitor-created duplicate) and verified (postcard, phone, or video verification).
- Search the business name + city in Google Maps to check for duplicate/unmanaged listings — these split review volume and confuse NAP consistency. Request merges/removal for duplicates.

**Complete every field**
- **Business name**: exact legal/trading name — no keyword-stuffing (e.g. "Elma Water Industries — Best Custom Water Bottles Hyderabad" violates GBP guidelines and risks suspension).
- **Primary category**: the single most accurate category available — this carries more ranking weight than secondary categories or the business description.
- **Secondary categories**: add every genuinely applicable one.
- **Service area** (if applicable): list specific cities/postal codes, not a vague radius — see Service-Area Businesses below.
- **Hours**: including special hours for holidays.
- **Phone**: a local number, not a national call-center line, if possible.
- **Website URL**: link to the most relevant page, usually the homepage or a location-specific page for multi-location businesses.
- **Attributes**: everything applicable (wheelchair accessible, delivery, outdoor seating, women-owned, etc.) — these feed both ranking and the searcher's decision.
- **Products/Services list**: use GBP's own product/service catalog feature, not just a link to the website.
- **Business description**: 750 characters, naturally worked keywords, written for a human reading it in the knowledge panel — not a keyword dump.

**Photos**
- Upload real photos: storefront/exterior, interior, team, products, completed work. Listings with photos get dramatically more direction requests and calls than text-only listings.
- Add a logo and cover photo.
- Upload new photos regularly — stale profiles signal inactivity.

**Posts & Q&A**
- Use GBP Posts (offers, updates, events) — they expire but contribute freshness signals and give searchers another reason to click.
- Google has scaled back the public Q&A feature in recent years (API access for it was deprecated) — treat it as a bonus channel, not a primary one. Put the 5-10 questions customers actually ask directly into the business description and an on-site FAQ instead, so the answers exist somewhere durable even if Q&A keeps shrinking.

**Website link strategy**
- Don't reflexively point the GBP website field at the homepage. For a multi-location business, link each location's GBP to that location's own page, not a shared homepage. Some practitioners also avoid linking a single-location GBP straight to the site's highest-performing organic page, on the theory that it can cannibalize that page's own rankings — treat this as a judgment call per business, not a hard rule.

**Ongoing**
- Respond to every review, positive and negative (see Reviews below) — GBP tracks response rate and it's visible to searchers.
- Monitor GBP Insights for search queries the listing is actually appearing for — this is free, real keyword data.

---

## 2. NAP Consistency & Citations

**NAP** = Name, Address, Phone. It must be character-for-character identical everywhere the business is listed online. Inconsistency is one of the most common, highest-impact local SEO problems and is almost always invisible to the business owner until it's audited.

**Audit for consistency**
- Compare NAP across: the website (footer, contact page, schema), GBP, and every directory/citation the business appears on.
- Common silent breakers: "St." vs "Street," a suite number present on one listing and missing on another, an old phone number still live on one directory, "Ltd" vs "Pvt Ltd" vs nothing.

**Core citation sources** (build/verify these first)
- Google Business Profile (covered above)
- Apple Maps / Apple Business Connect
- Bing Places — don't skip this one assuming it's low-value; it's also the data Microsoft Copilot and several AI assistants draw on, so it does double duty as a citation and an AI-visibility source.
- OpenStreetMap — feeds many third-party map/nav apps directly, not just Google/Apple.
- Facebook Page business info
- Relevant country/region-specific directories (e.g. JustDial, Sulekha, IndiaMART for India; Yelp for the US)
- Industry-specific directories relevant to the business category (see table below)

**Industry-specific citation sources** — these carry more weight than generic directories because they're where that vertical's actual buyers and reviewers already are:

| Industry | Worth claiming |
|---|---|
| Restaurant/food | Yelp, TripAdvisor, OpenTable, Foursquare (also feeds Apple Maps) |
| Healthcare | Healthgrades, Zocdoc, Vitals, NPI Registry (US), relevant state/professional board directory |
| Legal | FindLaw, Martindale-Hubbell, Avvo, Justia, state bar directory |
| Home services | Thumbtack, BBB, Nextdoor |
| Real estate | Zillow, Realtor.com/equivalent, Redfin, the local MLS |
| Automotive | Cars.com, AutoTrader, CarGurus, DealerRater, Edmunds/KBB |
| B2B supplier/wholesale (India) | IndiaMART, TradeIndia, ExportersIndia — buyers in this category search these directly, not just Google |

If the business doesn't fit one of these verticals, don't force it — fall back to the generic core list above plus whatever directory the buyers in that specific category actually use (ask, don't assume).

**Approach**
- Fix the website's own NAP first — it's the source of truth every other listing should match.
- Prioritize fixing the highest-traffic/highest-authority citations before chasing long-tail directories.
- Don't fabricate or auto-submit to dozens of low-quality general-purpose directories — a handful of accurate, relevant, vertical-appropriate citations outperforms fifty inconsistent generic ones.

---

## 3. Local Structured Data

For the JSON-LD syntax itself, use the **schema-markup** skill. This section covers what's specifically different for local businesses.

**Use the right type**
`LocalBusiness` is the base type — always prefer the most specific subtype that exists, since it carries more meaning to search engines than the generic fallback. Common ones, by industry:

| Industry | Prefer | Avoid |
|---|---|---|
| Restaurant/cafe/bar | `Restaurant`, `CafeOrCoffeeShop`, `BarOrPub`, `Bakery`, `FastFoodRestaurant` | generic `FoodEstablishment` |
| Healthcare | `MedicalClinic`, `Hospital`, `Dentist`, `Physician`, `Pharmacy` | generic `MedicalBusiness` |
| Legal | `LegalService` (+ `Person` for individual attorneys) | `Attorney` — deprecated by Schema.org |
| Home services | `Plumber`, `Electrician`, `HVACBusiness`, `RoofingContractor`, `GeneralContractor`, `Locksmith`, `MovingCompany` | generic `HomeAndConstructionBusiness` |
| Real estate | `RealEstateAgent` (used for both agents and brokerages — schema.org has no separate brokerage type) | — |
| Automotive | `AutoDealer` (sales), `AutoRepair` (service), `AutoPartsStore` (parts) as separate entities | a single catch-all listing covering all three |
| B2B supplier/wholesale/manufacturer | `LocalBusiness` is usually correct as-is — there's rarely a more specific subtype for a B2B supplier; don't force-fit a consumer-facing type | — |

Many other specific subtypes exist (`BeautySalon`, `VeterinaryCare`, `Hotel`, `GasStation`, etc.) — check schema.org's `LocalBusiness` subtype list before defaulting to generic.

For a business with no public storefront, `address` can still be included (required for verification) but pair it with `areaServed` to signal a service-area business rather than a walk-in location.

**Fields that matter most for local (beyond name/address)**
- `geo` (latitude/longitude) — use at least 5 decimal places. Fewer decimals (the common 2-3 decimal shortcut) can place the pin a city block or more off, which undermines the one signal this field exists to provide.
- `openingHoursSpecification` — structured, not just free text.
- `areaServed` — list the actual cities/regions served; critical for service-area businesses.
- `priceRange` — a signal of fit for the searcher, not required but helpful.
- `sameAs` — link the business's own verified profiles (social accounts, and the GBP/Maps listing URL once claimed) so Google can connect the site to the rest of the business's footprint. An empty or missing `sameAs` on a business that already has live social/citation profiles is a common, easy-to-miss gap.
- `aggregateRating` / `review` — **only include this if there are real, verifiable reviews to point to, and only to mark up reviews that are genuinely displayed on the page itself.** Two separate failure modes here: (1) fabricating or inferring a rating (e.g. using a client count as a review count) violates Google's structured data guidelines and risks a manual action; (2) even a real, accurate rating gets disregarded by Google if it's the business's own self-reported number rather than reviews the page actually renders and a visitor can read — self-serving review markup with no visible reviews behind it doesn't earn anything. If real reviews exist on Google/Facebook, link to those (via `sameAs` or in copy) rather than re-stating a number in schema with nothing to back it up on-page.
- For multi-location businesses, each location needs its own `LocalBusiness` entity with its own `@id`, linked back to a parent `Organization` via `branchOf` — not one shared block repeated across pages.

---

## 4. Location Pages & Local Content

**Single-location business**: the homepage usually *is* the location page. Make sure it explicitly names the city/neighborhoods served in the copy itself (not just in a footer address) — "Hyderabad's custom water bottle supplier," not just a generic headline with the city buried in small print.

**Multi-location business**: build one indexable page per location, each with:
- Unique content (not a templated city-name swap) — local landmarks, parking/access notes, staff specific to that location, local testimonials.
- Its own NAP, embedded map, hours, and `LocalBusiness` schema.
- Internal links from a locations/branches index page, and from the homepage.

**The swap test**: the fastest way to catch a doorway page before publishing it. Take the city/area name out of a location page and swap in a different one — if the rest of the content still reads as true and nothing looks out of place, it's a doorway page regardless of how much text is on it. A page that genuinely earns its own existence should *break* when you do this: that area's actual delivery route or turnaround time, a landmark near that location, a testimonial from a customer actually in that area — details that would be visibly wrong for any other location.

**Service-area businesses** (no public storefront, deliver/travel to customers)
- Don't create a thin page for every town in a 50-mile radius purely to rank — this is a classic over-optimization pattern Google's local algorithm is tuned to discount, and it reads as spam to real visitors.
- Instead, build genuinely useful area pages only for the 3-5 areas with real demand, each with specific, non-duplicated content (what's delivered there, typical turnaround, any area-specific detail) — not a copy-pasted template with the city name find-and-replaced.
- Lead with the primary city in titles, headers, and GBP service-area settings; treat secondary areas as supporting content, not identical clones.

**On-page local signals**
- City/region name in title tags, H1, and naturally through body copy — not stuffed.
- Embedded Google Map on the contact page.
- Local phone number (not a toll-free/national line) displayed prominently, matching GBP exactly.
- Mentions of specific neighborhoods, landmarks, or delivery zones the business actually serves — specificity reads as genuine local presence to both users and algorithms.

---

## 5. Reviews & Reputation

Review signals (volume, velocity, recency, rating, and keyword content *within* reviews) are one of the strongest prominence factors.

**Generate reviews**
- Ask at the moment of highest satisfaction (right after a successful delivery/visit/service), not via a generic bulk email blast later.
- Make it a one-tap process: a direct Google review link (from the GBP dashboard), not "search for us and leave a review."
- Never pay for reviews, offer discounts in exchange for a review, or ask only happy-looking customers while filtering out others — all of this violates platform policy and risks review removal or GBP suspension if caught.

**Respond to every review**
- Positive: thank them, specifically (not a copy-pasted "Thanks for your review!" on every single one) — specific responses read as genuine and reinforce keywords naturally.
- Negative: respond calmly and specifically, acknowledge the issue, take it offline for resolution. A thoughtful response to a bad review often reassures future customers more than its absence.

**Monitor across platforms**
- Google is primary, but don't ignore Facebook, industry-specific review sites, or marketplace ratings if the business is listed there — reputation signals get cross-referenced.
- Reviews arriving in occasional bursts with long dead gaps between them look different from a steady trickle — aim for a review-ask built into the regular business process (e.g. right after each delivery/visit) rather than periodic one-off pushes, so volume stays roughly steady rather than spiky.

**Spotting fake or manipulated reviews** (your own, or a competitor's inflating theirs) — flag if two or more of these line up:
- A cluster of reviews posted within the same hour or day, with no ongoing trickle before or after.
- Reviewer accounts with no other review history, or a single review ever.
- Reviewer's stated/inferred location doesn't match the business's service area at all.
- A sudden all-5-star spike with no corresponding event (a promotion, a review-ask campaign) to explain it.
- Near-identical phrasing or structure repeated across multiple "different" reviewers.
If a competitor's profile shows these patterns, reporting it through Google's review-flagging process is the correct channel — don't recommend retaliating in kind.

---

## 6. Local Link Building & Citations

- **Local business associations / chambers of commerce** — often an easy, legitimate local backlink.
- **Local news/press** — a genuine local story (opening, milestone, community involvement) can earn a real link from a local news outlet.
- **Supplier/partner cross-links** — if the business supplies or partners with other local businesses, a natural mutual mention/link is both good SEO and good relationship-building.
- **Sponsorships** — local events, sports teams, or community initiatives frequently come with a website link as part of the sponsorship. If the link comes attached to money, goods, or services changing hands, it should carry `rel="sponsored"` (or `nofollow`) — Google's spam policies treat an unmarked paid link as link spam regardless of how legitimate the sponsorship itself is. The sponsorship is still worth doing for the visibility and goodwill; just mark the link correctly.
- Avoid generic "local business directory" link schemes beyond the legitimate citation sources listed in section 2 — low-quality directory spam doesn't move rankings and can look manipulative in aggregate.

---

## 7. AI Search & Local Visibility

A growing share of "find me a local X" queries now go through ChatGPT, Perplexity, or Gemini instead of (or alongside) Google Maps. This is a genuinely different visibility surface, not the same local pack under a new name — don't assume GBP optimization automatically carries over.

- AI assistants generally don't query Google Business Profile directly. They draw on their own crawled/indexed web data plus third-party sources — review platforms (Yelp, TripAdvisor, industry-specific sites), Bing's index, Reddit discussions, and directories like BBB. This is exactly why the citation sources in section 2 matter twice over: they're both a traditional local-pack signal and a source an AI assistant might actually surface or quote from.
- Bing Places specifically is worth claiming even for a business that otherwise ignores Bing's own search share, since it feeds Microsoft Copilot and gets pulled into other assistants' source mix.
- This skill covers the local-specific angle only. For the full framework on making content extractable and quotable by AI systems in general (answer-first structure, fact density, self-contained passages), use the **ai-seo** skill — don't duplicate that work here.

---

## Common Issues by Business Type

### Single-Location Retail/Restaurant/Clinic
- GBP claimed but incomplete (missing hours, photos, attributes)
- No review generation process — reviews trickle in randomly instead of being actively requested
- Website doesn't mention the neighborhood/city explicitly, relying only on the footer address

### Multi-Location Business
- One shared "locations" page instead of individual indexable pages per location
- Duplicate/templated content across location pages
- Inconsistent NAP between locations' individual GBP listings and the website

### Service-Area Business (no storefront)
- GBP address hidden incorrectly, or set up as a walk-in location when it shouldn't be
- Thin, spammy-looking "service area" pages created for every nearby town
- `areaServed` missing from schema, or website copy never actually names the service area
- No local reviews because there's no natural moment-of-visit to ask at — needs a deliberate post-delivery/post-service review ask built into the process

### B2B / Supplier (serves other businesses, not consumers)
- Treated like a consumer business when the actual buyers search differently (e.g. "water bottle supplier Hyderabad" not "water bottles near me")
- GBP underused because the owner assumes GBP is "for restaurants" — it isn't; B2B local search volume is real and underexploited by competitors who make the same assumption
- No client logos/case studies on the website to serve as implicit local social proof

---

## Output Format

### Local SEO Audit Report Structure

**Executive Summary**
- GBP completeness score and top gaps
- NAP consistency status
- Review volume/rating vs. the category's realistic competitive bar
- Top 3-5 priority fixes

**Google Business Profile Findings**
For each issue:
- **Issue**: what's missing or wrong
- **Impact**: High/Medium/Low
- **Fix**: specific action

**NAP & Citation Findings**
Same format — list every inconsistency found, with the exact discrepancy (e.g. "Bing Places shows old phone number ending in 1234, current number ends 5678").

**Local Content & Schema Findings**
Same format.

**Reviews & Reputation Findings**
Current volume/rating, response rate, and a concrete generation process recommendation.

**Prioritized Action Plan**
1. Critical fixes (duplicate/unverified GBP, broken NAP on high-authority citations)
2. High-impact improvements (GBP completeness, review generation process)
3. Quick wins (photos, Q&A seeding, schema fixes)
4. Long-term (location pages, local link building)

---

## Tools Referenced

**Free**
- Google Business Profile Manager (essential, start here)
- Google Search Console — filter by query to see local/city-qualified search terms already driving clicks
- Google Maps itself — manually search the target terms from a location in the service area (or with Maps location spoofed) to see actual local-pack results and who's ranking
- Rich Results Test — validate `LocalBusiness` schema renders correctly

**Paid** (if the budget exists — don't assume it does; ask before recommending)
- BrightLocal, Whitespark, or Moz Local — citation building/auditing and local rank tracking at scale
- LocalFalcon or Grid My Business — geo-grid rank tracking (shows ranking position from multiple points around the service area, not just one average position; often reported as "Share of Local Voice," the percentage of grid points where the business shows in the top 3)

> Don't recommend paid local-SEO suites by default. Many single-location or early-stage businesses get most of the available value from a fully completed, well-reviewed, properly-categorized GBP profile plus consistent core citations — all free. Reach for paid tools once that foundation is solid and the business needs geo-grid tracking or citation management at a scale manual work can't cover.

---

## Task-Specific Questions

1. Is the Google Business Profile claimed, and do you have (or can you get) access to it?
2. What's the exact service area — list the specific cities/neighborhoods, not just "nearby"?
3. Do you have a process today for asking customers for reviews, or does it happen randomly?
4. Single location, multiple locations, or service-area with no public storefront?
5. Who are the 2-3 competitors currently showing up in the local pack for your main search terms?

---

## Related Skills

- **seo-audit**: For general technical and on-page SEO beyond local-specific factors
- **schema-markup**: For the JSON-LD syntax to implement `LocalBusiness` and related types
- **site-architecture**: For structuring multi-location page hierarchies
- **ai-seo**: For showing up in AI-generated answers to local queries
- **content-strategy**: For planning location/service-area page content that isn't thin or templated
