---
name: local-seo-data-audit
description: Collect and audit all local data before making any local SEO decision — business.json completeness, Google Business Profile data, website pages, citations, reviews, competitors, keywords and a rank baseline, scored by completeness only. Use when the user asks "audit our local SEO data", "what data do we have", "start local SEO for this client", "local SEO data audit" or before any other skill in this pack.
---

# Local SEO Data Audit

Better Data. Better Skills. Better Answers. Expert answers
come from skills PLUS real local data. This skill runs first:
it inventories what exists, what is missing, and what nobody
has checked yet — the gate for Skills 02, 03, 04 and 05.

## When to use it

At the start of any local SEO engagement, when taking over a
client, and quarterly or after a move, rebrand or service
change. Use it whenever an answer would depend on data
nobody has collected. If data is not in a sheet with a date
and source, it does not exist yet.

## Inputs needed — do not guess

Read `templates/business.json` AND the relevant data sheets
first, before saying anything about the business:

- `templates/business.json` — name, address or service area,
  phone, website, hours, categories, services, service
  areas. Empty field = ask the client, never invent it
- `templates/competitor-data-sheet.md`,
  `templates/keyword-data-sheet.md`,
  `templates/review-tracker.md`,
  `templates/rank-tracker.md` — note which exist, which are
  empty, and the date/source on every filled row
- Google Business Profile access or client-supplied exports
  or screenshots, with the date range they cover
- Website URL and a list of service and location pages
- Citation sources the client knows about (directories,
  maps, social profiles) — supplied, not assumed

Never invent rankings, review counts, ratings, search
volume, traffic or results. Never create fake locations or
service areas the business does not really serve.

## Exact steps

1. **Check business.json field by field.** Mark each field
   complete, empty, or unverified (filled but no source or
   date). Confirm name, address, phone and hours match what
   the client confirms today, not an old listing.
2. **Inventory the GBP data.** Record primary and secondary
   categories, services listed, attributes, photos count
   only if actually counted, Q&A present or not, and whether
   performance data was supplied. Anything not opened and
   seen is "not checked".
3. **Inventory website pages.** List home, service and
   location pages with URLs. Note services with no page and
   areas claimed with no page. Check LocalBusiness schema
   if present: real NAP/hours/geo/sameAs matching the page
   and GBP, and flag any self-serving AggregateRating or
   Review markup — ineligible for Google stars since 2019
   and never to be added. Note whether robots.txt blocks
   Googlebot, Bingbot or OAI-SearchBot. Inventory only —
   do not judge content quality yet.
4. **Inventory citations.** Citations/NAP are a hygiene and
   trust factor, not a numbers game: hundreds of generic
   directories is outdated advice. Check the core set —
   GBP, own website (NAP matching GBP exactly), Apple
   Business Connect, Bing Places, Facebook, key review
   platforms, main industry directories, genuine local
   mentions. Record one canonical NAP string and quote
   every mismatch exactly, with date and source URL;
   inconsistent NAP on major platforms hurts trust and
   can create duplicates (suspension risk).
5. **Inventory reviews.** Count only reviews actually seen
   or supplied, per platform, with rating and date recorded
   in `templates/review-tracker.md`. If nobody counted,
   write "not checked" — never estimate a review count.
6. **Inventory competitors and keywords.** Check whether
   `templates/competitor-data-sheet.md` and
   `templates/keyword-data-sheet.md` have real, dated rows
   or are empty shells. Empty means Skills 02 and 03 cannot
   run yet.
7. **Set the rank baseline.** Record positions only from a
   check actually run, with date, source and the defined
   point/area searched from, in `templates/rank-tracker.md`.
   Map pack and local organic are different mixes, and
   proximity means rank varies by searcher location — so
   record pack and organic separately and report a range,
   not one number. No check run = no baseline. No ranking
   guarantees, ever; Google states there is no way to pay
   for better local ranking.
8. **Score data quality by completeness.** For each area
   (business.json, GBP, website, citations, reviews,
   competitors, keywords, ranks) give filled/total fields,
   e.g. "citations 4 of 12 checked". Never an invented
   health score, grade or percentage without its count.
9. **Write the missing-data list.** Every gap gets an owner:
   client provides it, you check it, or a tool export is
   needed. Sample data, if shown as an example, is clearly
   labeled "sample" and never mixed with real rows.

## Output

- A data audit report: inventory per area, completeness
  counts with denominators, mismatches quoted exactly
- Filled-sheets status: each template sheet marked complete,
  partial, empty or not checked, with last date and source
- A missing-data list with who provides each item and which
  skill (02, 03, 04 or 05) it unblocks

## Quality bar

- Every number traces to something actually checked, with
  date and source. Untested = "not checked".
- Empty field = a question for the client, never a guess.
- Completeness scoring only — no invented metrics, scores,
  rankings, volume, traffic or results.
- No fake locations, service areas or review data.
- The report says plainly which later skills can run now
  and which must wait for data.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| business.json mostly empty | Stop. Send the client the exact empty fields as questions. Do not fill from a directory listing and call it confirmed. |
| Client quotes rankings from memory | Record as "client-reported, not checked" with date. Run a real check for the baseline in `templates/rank-tracker.md`. |
| Sheets exist but rows have no dates | Treat undated rows as unverified. Re-check or mark "date unknown" — do not present them as current. |
| No GBP access | Audit only what is publicly visible and label it so. Performance data stays "not checked" until the client supplies it (Skill 04). |
| Pressure for recommendations now | Give only fixes proven by checked data (e.g. a quoted NAP mismatch). Everything else waits for its data. |
