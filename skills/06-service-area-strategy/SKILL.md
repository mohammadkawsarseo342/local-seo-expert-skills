---
name: service-area-strategy
description: Decide which towns and neighbourhoods a local business should genuinely target, tier them core, secondary or not-served, and judge whether an area earns its own location page — from real jobs, distance, competitor presence and keyword data, never fake locations. Use when the user asks "which areas should we target", "do we need a page for every city", "service area strategy", "should we add this town to Google Business Profile" or wants location pages planned.
---

# Service Area Strategy

## When to use it

When a business wants more local visibility and the first instinct
is "add more towns". Google's own local ranking model is
relevance, distance and prominence — distance is largely
uncontrollable, so chasing far-away towns usually wastes effort
and tempts fake locations. This skill tiers areas honestly from
data, decides which (if any) earn a location page, and keeps the
Google Business Profile (GBP) service area truthful. It feeds the
content plan (Skill 07) and is reported through Skill 10.

## Inputs needed — do not guess

Read `templates/business.json` first, then the relevant sheets.
You need, from the client or records they actually hold:

- Real base location, and whether customers visit it or the
  business travels to them (this decides address shown or hidden)
- Real jobs or customers by area, if provided — invoices, CRM,
  booking list. If not provided, say so; do not estimate counts
- How far the business will genuinely travel, and any areas it
  refuses (too far, no parking, licensing limits)
- Competitor presence per area from
  `templates/competitor-data-sheet.md`, if filled
- Keyword data from `templates/keyword-data-sheet.md`, if filled
- Existing location pages and current GBP service areas, as seen

Empty field = ask. Never invent job counts, demand or travel
radius to make a tier look data-backed.

## Exact steps

1. **List candidate areas.** Start from where work already comes
   from, plus neighbouring areas the client names. Note distance
   or typical drive time from base for each, from a map check you
   actually ran, dated. Areas nobody serves and nobody asked
   about do not go on the list just because they are big.
2. **Score each area on evidence, not hope.** For each: real jobs
   or customers (count and period, or "not provided"), distance,
   competitor strength from the competitor sheet (or "not
   checked"), and keyword evidence from the keyword sheet (or
   "not checked"). No invented search volume — only figures a
   named tool actually returned, with date and source.
3. **Tier the areas.** Core: steady real work, reasonable travel,
   winnable competition. Secondary: some work or close enough to
   serve well, worth listing but not yet worth a page. Not-served:
   too far, no real work, or the client will not travel there —
   say so plainly instead of quietly targeting it anyway.
4. **Apply the location-page test.** A town earns its own page
   only with all three: real service there, real proof (jobs done,
   reviews from that town, photos of work there), and unique
   content (local conditions, permits, travel time, pricing
   factors that genuinely differ). Run the swap test: replace the
   town name — if every sentence is still true, the page has no
   local content and must not be published.
5. **Warn about doorway pages.** Copy-paste city-swap pages are
   doorway abuse and scaled content abuse under Google's spam
   policies; they risk the whole site, not just the page. Areas
   that fail the test go on one "Areas we serve" hub page in a
   browseable hierarchy, linked from the footer or service pages.
6. **Set the GBP service area honestly.** A service-area business
   gets one profile, hides its address if customers do not visit,
   and may list up to 20 service areas within roughly two hours'
   driving of base (Google's guidance). List only areas genuinely
   served. Never create extra profiles, virtual offices or P.O.
   boxes to fake presence — virtual offices and P.O. boxes are
   not eligible unless staffed in business hours, and fake
   locations risk suspension.
7. **Record the decision.** Save tiers, evidence and page
   decisions with dates and sources. Revisit when real job data
   changes, not when a competitor appears to rank somewhere —
   proximity means their rank from their doorstep says little
   about yours (Skill 09).

## Output

- A tiered area list: core / secondary / not-served, each with
  its evidence or an explicit "not checked"
- A location-page decision per core area: page justified (with
  the proof to use) or hub-only, with the swap-test result
- The exact GBP service-area list to set, matching real coverage
- Open questions where data was missing, for the client to answer

## Quality bar

- Every tier rests on named evidence or is labelled unproven.
- No fake locations, service areas, addresses or profiles, ever.
- No page exists that would fail the swap test.
- Distance limits are stated honestly; nobody is promised the
  map pack in a town an hour away over nearer competitors.
- Sample or illustrative areas are clearly labelled as sample.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Client wants a page for every town in the county | Show the swap test and doorway policy risk. Offer the hub page plus real pages for core towns only. |
| No job-by-area data exists | Tier on distance and client knowledge alone, label it provisional, and start recording job areas now for the next review. |
| Competitor ranks in a town we want | Check where the search was run from (Skill 09). Proximity may explain it; do not fake a location to match. |
| GBP lists areas never served | Remove them. An honest smaller area beats a suspension for misrepresentation. |
| Secondary area starts producing steady work | Promote it only when proof exists — jobs, reviews from there — then apply the page test again. |
