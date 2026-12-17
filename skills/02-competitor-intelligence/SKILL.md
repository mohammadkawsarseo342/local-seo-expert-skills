---
name: competitor-intelligence
description: Analyze nearby competitor data from the competitor data sheet to find real, fixable gaps and opportunities — categories, services, areas, reviews with dates, and content — separating fixable gaps from structural advantages. Use when the user asks "analyze our competitors", "why do competitors rank above us", "competitor intelligence", "what are competitors doing better" or "find local SEO gaps".
---

# Competitor Intelligence

Better Data. Better Skills. Better Answers. Competitor
advice is only as good as the competitor data behind it.
This skill compares the business against nearby competitors
using recorded data only, then separates gaps the business
can actually fix from structural advantages it cannot.
Run Skill 01 first; feed findings into Skills 03, 04, 05.

## When to use it

After the data audit (Skill 01), when a client asks why a
competitor shows up first, before building new service or
location pages, and quarterly to refresh the picture. Use
it to choose where to compete, not to copy a competitor.
If `templates/competitor-data-sheet.md` is empty or undated,
collect the data first — analysis on empty rows is guessing.

## Inputs needed — do not guess

Read `templates/business.json` AND
`templates/competitor-data-sheet.md` first:

- The business's own categories, services, service areas,
  review count/rating and key pages, from business.json and
  the sheets — the comparison baseline
- 3–5 named competitors the client actually loses work to,
  in the same city or service area. No invented competitors
- Per competitor, only what was actually checked, with date
  and source: GBP categories, services listed, areas named,
  review count and rating on the date checked, website
  service/location pages, and visible content topics
- `templates/review-tracker.md` and
  `templates/rank-tracker.md` rows if they exist, so review
  and rank comparisons carry their dates

Never invent competitor numbers: no guessed review counts,
ratings, rankings, traffic, search volume or results. A
field nobody checked stays "not checked" in the sheet.

## Exact steps

1. **Verify the sheet before analyzing.** Every competitor
   row needs a date checked and source. Undated or unsourced
   rows are marked unverified and excluded from conclusions
   until re-checked.
2. **Compare categories.** List each competitor's primary
   and secondary GBP categories beside the business's own.
   A relevant category the business qualifies for but lacks
   is a fixable gap for Skill 04 — only if the business
   really offers that service.
3. **Compare services and areas.** Map services and service
   areas named on competitor profiles and pages against
   business.json. Flag services the business offers but
   never lists, and areas it really serves but never names.
   Never recommend fake locations or service areas.
4. **Compare reviews with dates.** Use counts and ratings
   exactly as recorded, with their check dates. Note review
   themes only from review text actually read (Skill 05
   goes deeper). Do not estimate a competitor's review
   velocity unless dated counts support it.
5. **Compare content and prominence signals.** List
   competitor service, location and guide pages actually
   seen, with URLs, plus visible links, articles,
   directory and local mentions (prominence inputs).
   Note topics customers ask about that the business has
   no page for — keyword candidates for Skill 03, not
   automatic pages. Copy-paste city-swap competitor pages
   are doorway/scaled-content abuse, not a model.
6. **Separate fixable from structural.** Use Google's
   model — relevance, distance, prominence. Fixable
   (relevance/prominence): missing category, unlisted
   service, no page for a real service, unanswered
   reviews, thin photos. Structural: competitor is closer
   to the searcher (distance, largely uncontrollable —
   never promise to overcome it), older profile, far more
   reviews built over years. Practitioner consensus
   (Whitespark survey, expert opinion) ranks primary
   category the strongest controllable map-pack factor
   and proximity next; a keyword-stuffed competitor name
   is a guideline risk to note, never a tactic to copy —
   the name must be the real-world name only.
7. **Rank opportunities by evidence.** Order fixable gaps
   by how directly the data supports them and how cheap
   they are to close. No invented impact scores, traffic
   promises or ranking guarantees.
8. **Update the sheet.** Write every newly checked fact
   back into `templates/competitor-data-sheet.md` with
   today's date and source, so the next run compares
   against a real previous snapshot.

## Output

- A comparison table: business vs each competitor on
  categories, services, areas, reviews (dated) and content
- Two lists: fixable gaps with the evidence for each, and
  structural advantages to compete around, not chase
- An updated `templates/competitor-data-sheet.md` with
  dates and sources on every row used

## Quality bar

- Every competitor number was actually checked, dated and
  sourced. Untested = "not checked", never a guess.
- Gaps are only claimed where the business really offers
  the service or serves the area in business.json.
- Fixable and structural advantages are never blurred to
  make the plan sound easier than it is.
- No invented rankings, traffic, volume or results, and
  no promise that closing a gap beats a named competitor.
- Sample competitor data, if shown, is clearly labeled.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Competitor sheet empty | Stop and collect: open each profile and site, record facts with date/source. Do not analyze from memory. |
| Competitor has far more reviews | Structural for now. Plan a policy-safe review ask process (Skill 05); never buy or fake reviews to catch up. |
| Competitor lists a service you do not offer | Not a gap. Record it and move on — never add services or areas the business does not really have. |
| Data is months old | Re-check before concluding. Label old rows with their date and say the comparison may be stale. |
| Client wants competitor traffic or volume | Refuse invented numbers. Offer what was checked: categories, services, reviews, pages, dated ranks if tracked. |
