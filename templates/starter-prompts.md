# Starter Prompts — Copy, Paste, Get Expert Output

Weak prompt = weak output. "Do local SEO for my client"
gives you generic advice anyone could write without knowing
the business. The prompts below force expert output: they
make Claude read `business.json` and the relevant data sheet
first, refuse to invent numbers, and mark unknowns
"not checked" or `[NEEDS]`.

**Better data = better answers.** The same skill with empty
sheets gives you a checklist. The same skill with a month
of real competitor, keyword, review and rank data gives you
decisions. Fill the sheets; the answers improve on their own.

**How to use:** copy one prompt, replace the `[bracket]`
blanks with your client's real details, paste it into Claude
(with the skill installed or pasted, and `business.json` plus
the data sheets attached or in the project). One skill at
a time.

Every prompt below states this rule inside itself so it works
even on its own: *facts come from `business.json` and the
data sheets I give you — never invent a ranking, review
count, rating, search volume, traffic figure or result;
anything not in the data is "not checked" or `[NEEDS]`; no
ranking guarantees, ever.*

---

## 1. Local SEO Data Audit (skill 01)

```text
Use the local-seo-data-audit skill for [business name] in [city].
First read business.json and every data sheet I have provided
(competitor, keyword, review, rank, GBP, citation). List what
data exists, how fresh it is, and what is missing or stale.
Do not invent any ranking, review count, rating, search
volume or traffic figure. Anything not in the files is
"not checked".
Output: (1) data inventory table: sheet | last updated |
complete / partial / missing, (2) contradictions between
files (NAP, hours, services, areas), (3) the exact checks I
must run by hand to fill the gaps, in priority order,
(4) what decisions we can and cannot make yet with this data.
```

## 2. Competitor Intelligence (skill 02)

```text
Use the competitor-intelligence skill for [business name] in [city].
First read business.json, then templates/competitor-data-sheet.md
as filled for this client. Use only competitor facts recorded
there, with their dates. If a competitor fact is not on the
sheet, mark it "not checked" — do not fill it from memory.
Output: (1) comparison table: us vs each competitor
(category, rating + review count with dates, services,
areas, hours), (2) gaps split into "fixable by us" vs
"structural" (extra locations, years of reviews), (3) the
3 highest-value gaps to close first and why, (4) what to
re-check next month.
No traffic estimates, no invented rankings, no guarantees.
```

## 3. Keyword Opportunity Finder (skill 03)

```text
Use the keyword-opportunity-finder skill for [business name]
in [city]. Main services: [service 1, service 2, service 3]
First read business.json, then templates/keyword-data-sheet.md
and the competitor sheet. Search volume may only come from a
real tool recorded on the sheet with its name and date —
where the sheet says "not checked", keep it "not checked".
Never invent a volume or a current position.
Output: (1) opportunity table: keyword/question | intent |
city (real service areas only) | target page | evidence
(question log, reviews, competitor gap, tool data) |
priority, (2) which opportunities need a new page vs fixing
an existing one, (3) what data would change this order.
```

## 4. GBP Performance Optimizer (skill 04)

```text
Use the gbp-performance-optimizer skill for [business name].
First read business.json, then templates/gbp-data-sheet.md
as filled, plus the review tracker. Use only the numbers
recorded there, with their date ranges. A metric marked
"not shown" stays "not shown" — never estimate it.
Check the profile against Google's relevance signals:
primary category (the strongest controllable map-pack
factor, per practitioner surveys), additional categories
(few, all true), services with descriptions, attributes
(only true ones), description, hours including special
hours, real photos, posts, booking and chat links.
Output: (1) what the performance data actually shows,
(2) profile fixes in priority order with exact text to use,
(3) anything waiting on client facts, marked [NEEDS].
Never suggest adding keywords to the business name.
```

## 5. Review Insight Analyzer (skill 05)

```text
Use the review-insight-analyzer skill for [business name].
First read business.json, then templates/review-tracker.md
as filled. Use only the ratings, counts, dates and themes
recorded there. Do not invent review text or counts.
Output: (1) review trend by platform with dates (count,
rating, new reviews, replies done as X of Y), (2) theme
analysis: what customers praise and complain about, with
counts from the tracker, (3) service or content actions
each theme points to, (4) reply templates for the common
positive and negative themes, (5) a policy-safe plan to ask
every customer the same way for an honest review.
Never suggest buying, faking, gating or incentivising
reviews — those break Google policy and FTC rules.
```

## 6. Service Area Strategy (skill 06)

```text
Use the service-area-strategy skill for [business name].
First read business.json (real service areas only), then the
keyword and competitor sheets. Base every recommendation on
recorded data: where work actually comes from, where reviews
come from, what competitors cover.
Rules: no fake locations or service areas, ever. A town
earns its own page only with steady work plus town-specific
proof (jobs done there, reviews from there, local details).
Copy-paste city-swap pages are doorway abuse — apply the
swap test: if replacing the town name leaves every sentence
true, the page has no local content.
Output: (1) keep / add / remove recommendation per area with
evidence, (2) which areas get a page, which go on one
"Areas we serve" hub, (3) GBP service-area settings to use
(one profile, address hidden if customers do not visit,
areas within about 2 hours' drive of base), (4) [NEEDS]
items only the client can confirm.
```

## 7. Local Content Planner (skill 07)

```text
Use the local-content-planner skill for [business name] in [city].
First read business.json, then the keyword sheet and review
tracker themes. Plan content from real customer questions
and recorded keyword data — not from invented search volumes.
Where volume is "not checked", say so and rank by customer
value instead.
Output: (1) content plan table: page/post title | exact
customer question it answers | intent | target keyword from
the sheet | existing page it links to | evidence, (2) an
8-week publishing order, quality over volume, (3) for each
item, the real facts needed from the client, marked [NEEDS]
where missing. No page may claim a service, price, area or
result that is not in business.json.
```

## 8. Citation & Authority Builder (skill 08)

```text
Use the citation-authority-builder skill for [business name].
First read business.json and state the one canonical NAP
(name, address, phone) exactly as it must appear everywhere.
Then read templates/citation-tracker.md as filled.
Output: (1) mismatch table from the tracker: platform |
NAP shown | what is wrong | exact corrected text,
(2) fix order: core listings first (Google profile, own
website, Apple Business Connect, Bing Places, Facebook,
key review and industry sites), (3) genuine local authority
ideas that fit this business (associations, chamber, local
news, sponsorships) — real ones only, no invented mentions,
(4) duplicates to merge or remove, (5) anything not yet
checked, marked "not checked".
Accuracy over volume: do not recommend hundreds of generic
directories, and never add keywords to the business name.
```

## 9. Rank Data Analyst (skill 09)

```text
Use the rank-data-analyst skill for [business name].
First read business.json, then templates/rank-tracker.md as
filled. Use only recorded checks, with their dates, areas
and conditions. A keyword with no recorded check is
"not checked" — never estimate a position.
Output: (1) per keyword: map pack and organic positions by
area checked from, reported as a range across areas, with
dates, (2) snapshot vs trend judgement: is there same-
conditions movement over 3+ checks, or only noise,
(3) who sits above us and what the competitor sheet says
they do differently, (4) honest explanation of distance
effects where rank drops further from base, (5) next
actions. Do not claim a fix caused a movement without
direct evidence, and never guarantee a future position.
```

## 10. Local SEO Report Builder (skill 10)

```text
Use the local-seo-report-builder skill for [business name].
First read business.json and all filled data sheets
(competitor, keyword, review, rank, GBP, citation). Build
the report from templates/audit-report-template.md using
only recorded numbers, each with its date and source.
Anything not recorded is "not checked", stated plainly.
Output: (1) summary in plain words a business owner
understands, (2) GBP performance, keyword/rank table with
dates and areas, reviews, citations, competitor snapshot,
(3) work done, mapped to skills, (4) next month's plan,
(5) the honest limits paragraph, kept in full.
No invented rankings, volumes, review counts or results.
No ranking guarantees. No score without a denominator.
```

---

## Follow-up prompts (use after any output)

**Make it shorter**

```text
Same content, half the length. Keep every fact, number, date,
source and [NEEDS] / "not checked" marker. Cut filler and
repetition only. Do not add anything new.
```

**Show me only what is missing**

```text
List only what is missing, wrong, or unverified in that
output: missing facts ([NEEDS]), anything marked
"not checked", any number without a date and source, any
claim the data sheets do not support. One line each, in
priority order. Nothing else.
```

**Turn this into a client report**

```text
Turn that output into a client report using
templates/audit-report-template.md. Plain words a business
owner understands. Keep every number exactly as recorded,
with dates, areas and sources. Keep the honest limits
paragraph. No new claims, no guarantees, no invented scores.
```
