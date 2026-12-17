# Local SEO When Claude Is an Expert

Better Data. Better Skills. Better Answers.

Save a skill once. Use it again for every client — MedSpa,
roofing, landscaping, or any local service business.

Claude already knows local SEO in general. What it does not
know is *your client's* local reality: their real services
and areas, who actually beats them in the map pack, what
their reviews say, where they rank from which streets, and
what their Google profile recorded last month. Generic
prompts get generic answers because the data is missing.

This pack fixes that. Each of the 10 skills is paired with
a simple data sheet you fill from real checks — competitor,
keyword, review, rank, Google profile performance and
citation sheets, plus one `business.json` holding the
client's real facts. Skills plus your real local data equal
expert answers: decisions about this business, in this
town, against these competitors, from evidence.

The honesty rule runs through everything: **Claude never
invents the data.** No invented rankings, review counts,
ratings, search volume, traffic or results. Data is
recorded only from what was actually checked, with date and
source. Untested means "not checked". An empty field means
ask, never invent. Sample data is labelled sample. And no
skill here guarantees a ranking — Google decides local
results by relevance, distance and prominence, distance is
largely uncontrollable, and there is no way to pay for a
better local ranking. Anyone who promises #1 is guessing
with your client's money.

## The 10 skills

| # | Skill | What it does |
| --- | --- | --- |
| 1 | Local SEO Data Audit (`01-local-seo-data-audit`) | Collect and audit all local data before making any decision. |
| 2 | Competitor Intelligence (`02-competitor-intelligence`) | Analyze nearby competitor data to find real gaps and opportunities. |
| 3 | Keyword Opportunity Finder (`03-keyword-opportunity-finder`) | Find keyword opportunities from real local search data. |
| 4 | GBP Performance Optimizer (`04-gbp-performance-optimizer`) | Optimize the Google Business Profile using performance data. |
| 5 | Review Insight Analyzer (`05-review-insight-analyzer`) | Turn review data into service, content and reply actions. |
| 6 | Service Area Strategy (`06-service-area-strategy`) | Decide service areas and location pages from data, never fake locations. |
| 7 | Local Content Planner (`07-local-content-planner`) | Plan local content from customer questions and keyword data. |
| 8 | Citation & Authority Builder (`08-citation-authority-builder`) | Build consistent citations and trusted local authority signals. |
| 9 | Rank Data Analyst (`09-rank-data-analyst`) | Read rank data honestly and separate real movement from noise. |
| 10 | Local SEO Report Builder (`10-local-seo-report-builder`) | Build client reports from real numbers only. |

## How to use

New here? Read `examples/local-seo-expert-example.md` once
to see the full workflow before starting. Beginners: follow
the 30-day plan in `WORKFLOW.md` and copy your prompts from
`templates/starter-prompts.md` — weak prompt, weak output.
Better data = better answers.

### 1. Fill in business.json and the data sheets first

For each client, copy `templates/business.json` to
`work/<client>-business.json` and fill it from the client's
website and their own words — name, address, phone, hours,
services, real areas. Never invent these. Then start the
six data sheets in `templates/` (competitor, keyword,
review, rank, GBP, citation), recording only what you
actually check, with date and source. Every skill reads
`business.json` and its sheet first. This step is the whole
point of the pack: it is what turns Claude into an expert
on this client instead of a generalist.

### 2. Install the skills

**Claude Code / Muse:**
```bash
cp -r skills/* ~/.claude/skills/
# or, for this project only:
cp -r skills/* .claude/skills/
```

**Claude.ai (Project):**
Create a Project for the client, paste the skill text into
the project instructions (or upload the SKILL.md files as
project knowledge), and add the client's `business.json`
and filled data sheets too.

**Muse (custom skills):**
Copy a skill folder into your custom-skills folder and use
it the same way as any other skill.

### 3. Use them in this order

1. Local SEO Data Audit (01) — what data exists, what is
   missing, what decisions can we make yet?
2. Competitor Intelligence (02) — who beats us, where, and
   which gaps are fixable?
3. Keyword Opportunity Finder (03) — which searches are
   worth a page, based on evidence?
4. GBP Performance Optimizer (04) — is the Google profile
   complete, accurate and earning actions?
5. Review Insight Analyzer (05) — what do customers praise
   and complain about, and what do we change?
6. Service Area Strategy (06) — which areas are real, which
   towns earn a page, which go on the hub?
7. Local Content Planner (07) — content from real customer
   questions, in publishing order.
8. Citation & Authority Builder (08) — identical NAP on the
   core listings, genuine local mentions.
9. Rank Data Analyst (09) — same-conditions checks, ranges
   across areas, snapshot vs trend.
10. Local SEO Report Builder (10) — the client report from
    real numbers only, honest limits included.

Then repeat monthly: refresh the sheets, re-run the
decision skills, execute the next fix, report. `WORKFLOW.md`
has the full 30-day plan and the monthly cycle.

## Rules every skill follows

- **Real data only.** No invented rankings, review counts,
  ratings, search volume, traffic or results. Data is
  recorded only from what was actually checked, with date
  and source. Untested = "not checked". Empty field = ask,
  never invent. Sample data is clearly labelled.
- **No ranking guarantees.** Google's local model is
  relevance, distance and prominence. Skills improve
  relevance and prominence; distance is largely
  uncontrollable and is explained in reports, not hidden.
  There is no way to pay for better local ranking.
- **Google's rules, followed.** The business name is the
  real-world name only — never stuffed with city or service
  keywords (a suspension risk). Categories, services and
  attributes are few and true. Hours, including special
  hours, are accurate. No fake locations or service areas;
  virtual offices and PO boxes are not eligible unless
  staffed in business hours.
- **Honest reviews only.** Never buy or fake reviews, and
  no incentives, gating, quotas or staff reviews — Google
  policy and the FTC Consumer Reviews rule ban them. Ask
  every customer the same way for an honest review, share
  the link or QR code, reply to all.
- **Accuracy over volume.** Citations mean identical NAP on
  the core platforms (Google profile, own website, Apple
  Business Connect, Bing Places, Facebook, key review and
  industry sites, genuine local mentions) — not hundreds of
  generic directories. Schema matches the visible page and
  profile, with no self-serving star-rating markup.
- **No doorway pages.** A town earns its own page only with
  steady work and town-specific proof. If swapping the town
  name leaves every sentence true, the page has no local
  content and does not get built.
- **Business facts come from the client.** Name, city,
  services, prices and hours are copied from `business.json`,
  never invented. Never ask for a password in chat — profile
  access is granted through Google's own screen.

## Repo layout

```text
local-seo-expert-skills/
  README.md
  LICENSE
  WORKFLOW.md                30-day expert workflow, monthly cycle
  GLOSSARY.md                Plain-English term meanings
  examples/
    local-seo-expert-example.md  Full worked example (sample data)
  templates/
    business.json            Fill in once per client
    business-example.json    Sample, filled in — copy the format
    competitor-data-sheet.md Competitor observations, dated
    keyword-data-sheet.md    Keywords, intent, honest volume
    review-tracker.md        Monthly review log by platform
    rank-tracker.md          Manual rank checks, same conditions
    gbp-data-sheet.md        Google profile performance log
    citation-tracker.md      Core listings and NAP accuracy
    starter-prompts.md       Copy-paste prompt per skill
    output-quality-checklist.md Check output before sending
    client-intake.md         Facts to collect from the client
    audit-report-template.md Audit + monthly client report
  skills/
    01-local-seo-data-audit/SKILL.md
    02-competitor-intelligence/SKILL.md
    03-keyword-opportunity-finder/SKILL.md
    04-gbp-performance-optimizer/SKILL.md
    05-review-insight-analyzer/SKILL.md
    06-service-area-strategy/SKILL.md
    07-local-content-planner/SKILL.md
    08-citation-authority-builder/SKILL.md
    09-rank-data-analyst/SKILL.md
    10-local-seo-report-builder/SKILL.md
```

## FAQ

**Will this get my client to rank #1?**
No one can promise that, and you should not trust anyone
who does. Google ranks local results by relevance (profile
match), distance (closeness to the searcher) and prominence
(links, mentions, review count and rating). These skills
strengthen the parts you control — a complete profile in
the right category, consistent listings, steady honest
reviews, pages answering real questions — and measure the
result honestly from defined areas. Distance still means a
competitor across the street from the searcher can outrank
you for that search. That is Google's model, not a failure
of effort, and the report template explains it to clients
in plain words.

**Do I need Claude Code?**
No. Claude Code is one option. You can also paste a skill
into a Claude.ai Project, or copy a skill folder into Muse
custom skills — see the install options above. The skills
are plain text instructions; they work wherever Claude can
read them. What matters is attaching `business.json` and
the filled data sheets, whichever route you choose.

**Can I use these for clients?**
Yes. The pack is MIT licensed, so you can use it for your
own business or for client work, and adapt it as you like.
See `LICENSE`.

**Where does the data come from?**
From checks you actually run, recorded on the sheets with
date and source: the client's own facts and Google profile
performance screen, competitor profiles and websites you
open, review profiles you read, core listings you verify,
and manual rank searches from defined areas under the same
conditions each month. Search volume only ever comes from
a real keyword tool, named with its date — otherwise the
sheet says "not checked" and priorities are set by customer
questions and competitor gaps. Claude reads the sheets; it
never supplies the numbers.

**How long do results take?**
Honestly: it depends, and anyone giving you an exact date
is guessing. Profile and listing fixes (category, hours,
NAP) can show effect as soon as Google re-reads them.
Reviews, content and prominence build over months of steady
work. Distance caps what is possible in areas far from the
business no matter how good the profile is — a business
will usually be strongest near its own location. Judge by
the monthly sheets: same checks, same conditions, trend
over three or more months, not one good or bad week. The
30-day workflow builds the system and the baseline; the
monthly cycle is where movement is earned and proven.

## Licence

MIT — see `LICENSE`. Use it for your clients, share it, improve it.
