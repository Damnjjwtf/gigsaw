# Predictions

Predictions is a Gigsaw career ops feature for being right in public, with receipts.

Most career advice expires quietly. Predictions does the opposite. Gigsaw writes dated, falsifiable calls about work, companies, and roles, then grades them in public when the review date arrives. Hits become reputation proof. Misses stay visible and teach the system.

## Source

Bonnie Dilber, @bonniedilber, Instagram reel, Dec 18, 2026:
https://www.instagram.com/reel/DhG2djnT682/

Her nine predictions for work in 2027:

1. Death of the job application. Senior and tech roles filled without public ads.
2. Reputation over resume. Digital footprint and public evidence beat AI generated resumes.
3. Corporate influencers go mainstream. Companies build creators in house.
4. Return of the working manager. Management alone stops being a job. Managers do real individual contributor work again.
5. Nobody non-technical anymore. AI fluency means building sophisticated workflows, not just using AI.
6. Headcount stops being status. Leaders get rewarded for output without growing teams.
7. Portfolio careers become norm. Multiple roles and income sources become normal.
8. End of the traditional job description. Hire people to solve problems and deliver outcomes.
9. Human interaction becomes premium. Human centered process becomes a competitive advantage.

## Framework

Threat Hook -> Scorecard -> Humble Authority -> Status Inversions -> Save For Receipts

- Threat Hook: open with the three scariest conclusions, not the label. Loss aversion first.
- Scorecard: show prior dated predictions and their grades, with sources.
- Humble Authority: name the vantage point plainly. Recruiter, builder, operator, candidate. No inflated credential claim.
- Status Inversions: each prediction names an old status signal and the new one replacing it. Big team to lean output. Resume to public evidence. Manager title to working manager. Single employer to portfolio.
- Save For Receipts: end with a review date. Save this. Come back and grade it.

## Verification caveats

Stats in the source reel are directional, not clean proof.

- 82 percent of B2B buyers influenced by creator content is LinkedIn vendor research. Direction credible, exact number soft.
- Multiple roles up 26 percent since 2019 proves LinkedIn listing behavior, not that every role is paid, chosen, or sufficient.
- PwC skills changing more than twice as fast in AI exposed jobs is the strongest cited stat.
- 31 percent leaner drops a tech qualifier in the reel. Treat as directional.
- AI self grading is weak proof. A model grading your own predictions, with your prompt and your selected data, is a credibility prop. Gigsaw does not use AI self grade as proof. Grades need dated claims, named sources, and visible misses.

## Product design

Command:

```text
/gigsaw predict [year|company|role]
```

Examples:

```text
/gigsaw predict 2027
/gigsaw predict Culinary Backstreets
/gigsaw predict growth engineer
```

Each run produces a small set of dated, falsifiable predictions. No vague vibes. Every prediction must be gradeable by a stranger on the review date.

Required fields per prediction:

- Claim: one sentence, specific enough to be wrong.
- Confidence: percent, stated before the outcome.
- Evidence: sources available today, with dates.
- Falsifier: what observable fact would prove it wrong.
- Review date: when it gets graded.
- Status inversion: old status signal, new status signal.
- Career move: what the user should do differently if the claim is true.

## Grading rubric

Grade on the review date, with sources:

- Hit: claim came true as written, evidence cited.
- Partial: direction right, scope, timing, or mechanism wrong. Say which part failed.
- Miss: claim did not come true, or falsifier occurred.

Rules:

- Original wording never edits after publication. Corrections append below.
- Confidence gets scored too. A 90 percent miss costs more than a 55 percent miss.
- No AI self grade as proof. A model can gather evidence and draft the grade. A human or a cited primary source confirms it.
- Misses publish at the same size as hits. That is the trust mechanism.

## Annual ritual

December: publish next year predictions.
During the year: quarterly check ins, evidence updates only, no claim edits.
Next December: grade last year in public, then publish the new set.

The ritual is the retention loop. Save now, return in a year, congratulate or humble. Each cycle compounds reputation proof.

## How it feeds Gigsaw

- Arbitrage: predictions spot where status is moving before job posts reflect it. That gap is the arbitrage.
- Propose: a prediction about a company becomes the opening line of a proposal. Here is where your market is going, here is the small paid wedge.
- Build: each prediction can spawn a proof artifact. A page, a tool, a teardown, a scorecard.
- Story: graded predictions become story bank entries with dates and outcomes.
- Track: review dates, confidence, and grades live in tracking, so nothing expires quietly.

## Lenses to reuse

- Status inversion lens: ask what used to signal status, what signals it now, who is early, who is exposed.
- Human premium: where automation makes human contact scarce, human judgment becomes the product. Price it, do not hide it.
- Portfolio careers: multiple roles are the shape. Proof across roles beats a polished single resume.
- Corporate influencer: trusted humans inside or beside a company beat generic brand ads. Evidence of who actually does the work.
- Working manager: titles without output decay. Show the work, not the org chart.
- Reputation proof: public, dated, graded work is distribution. It reaches rooms a job application never enters.

## Data schema

```yaml
prediction:
  id: pred-2027-001
  claim: ""
  scope: year | company | role
  subject: ""
  published_at: 2026-12-20
  review_date: 2027-12-20
  confidence: 65
  evidence:
    - source: ""
      url: ""
      date: ""
      note: ""
  falsifier: ""
  status_inversion:
    old: ""
    new: ""
  career_move: ""
  grade: ungraded | hit | partial | miss
  grade_evidence:
    - source: ""
      url: ""
      date: ""
  graded_at: null
  notes: ""
```

## Output template

```markdown
# Predictions for [subject], [year]

Published [date]. Review date [date]. Grade me then.

## The three scariest ones first
1. [claim] Confidence [x] percent.
2. [claim] Confidence [x] percent.
3. [claim] Confidence [x] percent.

## Scorecard
Last cycle: [hits] hit, [partials] partial, [misses] miss. Sources linked.

## Predictions
### 1. [title]
Claim: [one falsifiable sentence]
Confidence: [x] percent
Evidence: [dated sources]
Falsifier: [what would prove this wrong]
Status inversion: [old] to [new]
Career move: [what to do if true]
Review date: [date]

## Save for receipts
Save this. On [review date] every claim above gets graded hit, partial, or miss, with sources. Misses stay up.
```

## Smallest test

Publish three predictions for 2027, not nine. One reputation over resume, one human premium, one portfolio career. Date them, set confidence, name falsifiers, set a Dec 2027 review date, and share the page once. If nobody saves, argues, or returns, the format needs a sharper hook, not more predictions.

## Unhinged Predictions Template

Permission frame: safe first, unhinged second. The safe set earns credibility. The unhinged set gets permission to swing. Low evidence is labeled up front, not hidden.

0 to 6s: I already shared what I actually think will happen.
6 to 13s: Now the unhinged ones. Low evidence, but plausible in the next year.

For each prediction:

1. Number plus bold claim as on-screen title.
2. Concrete scenario with a number.
3. Proof token: screenshot, headline, funding, or guest clip.
4. Consequence: This breaks [compensation / hiring / headcount / pricing].

Close:

I am less willing to stake my reputation on these.
Which ones do you think we will actually see?

Rules:

- A proof token is not proof. A screenshot, headline, funding announcement, or guest clip shows a signal exists. It does not prove the prediction will happen.
- Falsifier and review date are still required for every unhinged claim. Unhinged lowers the evidence bar for publishing. It does not lower the bar for grading.
- State confidence before the outcome, even when confidence is low.
- Grade unhinged claims hit, partial, or miss on the review date, same as safe claims. The label protects reputation only if the scorecard stays public.
