---
name: keyword-opportunity-finder
description: Find local keyword opportunities from real search data — GBP search terms, Search Console queries, real customer questions and competitor pages — mapping intent and city to pages, with volume only from a real tool. Use when the user asks "find local keywords", "keyword opportunities", "what should we rank for", "keyword research for [city]" or "which pages should we build".
---

# Keyword Opportunity Finder

Better Data. Better Skills. Better Answers. A keyword list
invented from imagination is not research. This skill builds
opportunities from data the business already generates —
profile search terms, Search Console, customer questions —
plus competitor pages recorded in Skill 02. Volume comes
from a real tool or stays "not checked".

## When to use it

After Skills 01 and 02, before building service or location
pages, writing GBP services (Skill 04), or planning content.
Use it when the client asks what to target, which city pages
are worth building, or why a page gets no local traffic.
Re-run when new GBP or Search Console data is supplied.

## Inputs needed — do not guess

Read `templates/business.json` AND
`templates/keyword-data-sheet.md` first:

- Real services, service areas and money services from
  business.json — keywords must map to work the business
  actually does, in places it actually serves
- GBP insights / search terms, only if the client provides
  them, with the date range they cover
- Search Console queries, only if provided or access is
  granted, with date range and the property they came from
- Real customer questions: call notes, messages, GBP Q&A,
  review text. Ask the client; do not invent "typical"
  questions and present them as real
- Competitor pages from `templates/competitor-data-sheet.md`
  (Skill 02), with URLs and check dates
- Existing website pages with URLs, so opportunities map
  to a page that exists or one honestly missing

Search volume, difficulty and traffic are recorded only
from a real tool export, named with its date. Otherwise
the field reads "not checked" — never an estimate dressed
as data. No ranking guarantees for any keyword.

## Exact steps

1. **Collect from each real source separately.** List GBP
   search terms, Search Console queries, customer questions
   and competitor page topics in their own groups, each
   with source and date range. Do not merge sources so
   their origin is lost.
2. **Clean without inventing.** Remove duplicates, brand
   misspellings kept as their own row, and terms for
   services or areas not in business.json. Note removals;
   a term people search for a service you do not offer is
   information, not a target.
3. **Classify intent.** Tag each term: hire/buy ("[service]
   near me", "[service] in [city]"), cost ("how much does
   [service] cost"), compare, or learn/how-it-works. Use
   the customer's wording where you have it.
4. **Map intent + city to a page.** Each opportunity names
   its target: an existing page URL, a GBP service entry
   (Skill 04), or a missing page worth building. One clear
   target per term — no two pages chasing the same term.
   A town earns a city page only with steady work there
   plus town-specific proof (jobs, reviews from there,
   local conditions, permits, travel time); apply the
   swap test — replace the town name, and if every
   sentence still holds, the page has no local content
   and is doorway/scaled-content abuse. Other areas go on
   one "Areas we serve" hub. No fake locations, ever.
5. **Record volume honestly.** Fill volume only from a
   named tool export with date. No export = "not checked"
   in `templates/keyword-data-sheet.md`, and the term is
   judged on the other signals below.
6. **Score opportunity from observed signals.** Rate each
   term on relevance to a money service, intent strength,
   and competition actually observed (competitor pages and
   profiles recorded in Skill 02, dated rank rows in
   `templates/rank-tracker.md`). Show the reasoning per
   term; no fake volume-based score.
7. **Prioritise a short list.** Pick the top opportunities
   the business can act on now: page exists but weak,
   service unlisted on GBP, question unanswered. State
   what data would change the order. For AI answers,
   Google says AI Overviews/AI Mode need no special
   optimization or schema — crawlable site, a page per
   service, complete GBP, accurate facts; ChatGPT local
   answers lean on web search, websites, directories and
   reviews, so consistent facts matter. Test AI answers
   manually with fixed prompts, record date/platform, and
   judge trends over months — one answer is a snapshot.
8. **Write back to the sheet.** Every term, source, date,
   intent, city, target page and volume status goes into
   `templates/keyword-data-sheet.md` for re-checking later.

## Output

- An opportunity list grouped by intent, each term with
  source, date range, city, target page and next action
- A short priority list with the observed-signal reasoning
  shown, and volume marked real-tool or "not checked"
- An updated `templates/keyword-data-sheet.md` that later
  rank checks (`templates/rank-tracker.md`) can measure

## Quality bar

- Every term traces to a named real source with a date.
  Invented terms are labeled as ideas, never as data.
- Volume, difficulty and traffic appear only from a real
  tool export; otherwise "not checked".
- Targets map to real services and really served areas
  from business.json — no fake locations or services.
- Scoring reasoning is visible and based on observed
  competition, not invented numbers.
- No promise any term will rank, convert or bring traffic.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| No GBP or Search Console data supplied | Build from customer questions and competitor pages only, label the list partial, and ask for the exports by name. |
| Client demands search volume | Ask which tool export to use, or mark "not checked". Never estimate volume from gut feel. |
| Terms target cities not served | Remove or park them with a note. Building pages for unserved areas is fake-location SEO; refuse it plainly. |
| Two pages target the same term | Pick one target page, note the other as supporting content, and record the decision in the sheet. |
| High-volume term, wrong intent | Intent wins. A cost or learn term gets a helpful answer page, not a sales page pretending to match. |
