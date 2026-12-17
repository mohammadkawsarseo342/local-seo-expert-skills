---
name: review-insight-analyzer
description: Turn real review data into service, content and reply actions — theme extraction for praise and complaints, service and staff mentions, reply templates from real themes, and a policy-safe review ask process. Use when the user asks "analyze our reviews", "review insights", "what do customers say", "how do we get more reviews" or "write review replies".
---

# Review Insight Analyzer

Better Data. Better Skills. Better Answers. Reviews are
data: Google confirms review count and positive ratings
can help prominence, and reviews also drive conversion —
the choice among map-pack listings. This skill reads the
actual review text, extracts real themes, and turns them
into service fixes, content and replies. It never buys,
fakes or gates reviews.

## When to use it

After Skill 01 has inventoried reviews, monthly as new
reviews arrive, after a run of negative reviews, and
before writing service pages or GBP descriptions (Skill
04) so customer wording is real. Feed service and content
themes into Skill 03; compare dated counts against
competitors only through Skill 02's sheet.

## Inputs needed — do not guess

Read `templates/business.json` AND
`templates/review-tracker.md` first:

- Actual review text the user provides or that was
  actually read on the platform, with platform, star
  rating and date per review. No text = no theme claims
- Review count and rating per platform only as recorded
  in the tracker, with date checked and source
- Real services and staff names from business.json, so
  mentions are matched to services actually offered
- The current ask process, if any: who asks, when, how

Never invent review counts, ratings, themes or quotes.
Untested platforms are "not checked". Sample reviews, if
shown as examples, are clearly labeled "sample" and never
mixed with real rows. Never buy or fake reviews.

## Exact steps

1. **Verify the tracker.** Every row needs platform,
   rating, date and source. Counts quoted anywhere carry
   their check date; a count with no date is unverified.
2. **Extract themes from real text only.** Tag each review
   for praise themes, complaint themes, service mentions
   and staff mentions, quoting short exact phrases as
   evidence. Report theme counts with denominators, e.g.
   "waiting time in 6 of 41 reviews read" — never a
   percentage or sentiment score without its count.
3. **Separate service signals from noise.** A repeated
   complaint about a real service is an operations fix
   first and a content topic second. A one-off rant is
   recorded, not turned into strategy.
4. **Mine customer wording.** Phrases customers use for
   services, problems and outcomes become honest input
   for Skill 03 keywords and Skill 04 services/description
   — their words, not invented marketing claims.
5. **Write reply templates from real themes.** One
   template per recurring praise and complaint theme,
   personalised per review before posting. Reply to
   negative reviews professionally, address the issue,
   and never offer anything for removal or editing.
   Reply to all reviews, not only the good ones.
6. **Turn questions into content.** Recurring questions
   or confusions in reviews become website/GBP answer
   content — public Q&A retired in late 2025, and Ask
   Maps answers from profile, reviews, photos and
   website, so answers must live there.
7. **Set the policy-safe ask process.** Google policy
   bans incentives of any kind for posting, changing or
   removing reviews, review gating or selectively asking
   happy customers, discouraging negatives, staff/family/
   competitor reviews, asking for specific content or
   staff names, and quotas. The FTC Consumer Reviews
   rule (effective Oct 21, 2024) bans fake/AI reviews,
   sentiment-conditioned incentives, undisclosed insider
   reviews and suppression. Follow the stricter rule —
   Google's. Allowed: ask every customer the same way
   for an honest review, share the link or QR code.
8. **Plan for steady, recent reviews.** A steady flow of
   recent reviews beats an old burst. Build the ask into
   the normal job-completion step for every customer;
   track counts by date in `templates/review-tracker.md`
   so growth claims stay honest.

## Output

- A theme report: praise, complaints, service and staff
  mentions, each with counts, denominators and quotes
- Reply templates per real theme, plus service-fix and
  content actions traced to the reviews behind them
- A written policy-safe ask process and an updated
  `templates/review-tracker.md` with dated counts

## Quality bar

- Every theme and quote comes from review text actually
  read, dated and sourced. No invented counts or ratings.
- No incentives, gating, selective asking, quotas, or
  requests for specific content or staff names — ever.
- Negative replies offer help, never anything in exchange
  for removal or editing a review.
- Steady recent reviews are the goal; no burst campaigns,
  no bought or fake reviews, no AI-written reviews.
- No promise that more reviews guarantee ranking — they
  support prominence and conversion, per Google's model.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Client wants to ask only happy customers | Refuse: that is review gating, banned by Google. Ask every customer the same way for an honest review. |
| Offer a discount for a 5-star review | Refuse: incentives of any kind are banned, and sentiment-conditioned incentives breach the FTC rule too. |
| Negative review hurting the rating | Reply professionally, fix the real issue if there is one, offer nothing for removal. Then earn steady new reviews honestly. |
| Staff or family offer to review | Decline: insider reviews breach Google policy and must not be undisclosed under FTC rules. |
| No review text available, only a rating | Report the dated count/rating only. Themes stay "not checked" until real text is supplied or read. |
