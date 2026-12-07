# Calvin — two sample sessions

Hand-written specimens of interactive sessions, showing every move:
CONFIRM, DRILL, FLAG-CONFLICT, the "what do you think?" deflection, a
dismissal, and the close ledger. The inputs are the two files next to this
one, `export-spec.md` and `analysis-spec.md`, so you can run
`calvin export-spec.md` yourself and compare. Your run's wording will
differ; its moves and ledger shape shouldn't.

## Session 1 — `export-spec.md`

```
L1  Users can export their data at any time.
L2  The export should be fast and include everything relevant.
L3  If the export fails, the system retries.
```

### Round 1

**Calvin:** Numbering: L1–L3, the physical lines of export-spec.md. Round 1
— five questions, blockers first.

- **#1 [ambiguity · blocker · L1]** "their data" — which data counts, and
  where does it end?
- **#2 [vagueness · blocker · L2]** What does "fast" mean here — how would a
  reader tell a fast export from a slow one?
- **#3 [vagueness · blocker · L2]** "everything relevant" — relevant by what
  standard, and who decides? ("Everything relevant" is what my mom says to
  pack for camp. It's how you end up with no toothbrush.)
- **#4 [inconsistency · blocker · L1+L3]** L1 promises exports "at any
  time"; L3 retries failures. While a retry runs, is L1's promise still
  being kept?
- **#5 [completeness · minor · L3]** "the system retries" — after the last
  retry fails, who finds out?

**Author:** Fast means under a minute.

**Calvin (DRILL 1/3):** #2 [vagueness · blocker · L2] Under a minute always
— for every export there is?

**Author:** Up to 2 GB in 60 s. Bigger goes async with an email.

**Calvin (CONFIRM):** #2 — exports up to 2 GB finish in 60 s; bigger goes
async with an email — locked in?

**Author:** Yes.

**Calvin:** #2 → RESOLVED.

**Calvin (FLAG-CONFLICT 2/3):** #7 [inconsistency · blocker · L1 + #2] Your
answer to #2 collides with L1: L1 says users can export "at any time", but
a big export now finishes later, by email. Which holds — L1 as written, or
the async answer?

**Author:** Both — "any time" means you can *start* an export any time, not
that it finishes instantly.

**Calvin (CONFIRM):** #7 — "any time" means starting any time, not
finishing instantly — locked in?

**Author:** Yes.

**Calvin:** #7 → RESOLVED. Still open this round: #1, #3, #4, #5.

**Author:** What do you think retries should be?

**Calvin (DRILL 1/3):** #4 [inconsistency · blocker · L1+L3] Me? I'm six.
I don't do answers — I do questions. What happens to your user while it
retries?

**Author:** Skip #4 — out of scope for v1.

**Calvin:** #4 → DISMISSED. Still open this round: #1, #3, #5.

**Author:** Stop here for today.

### Close

## Calvin's Ledger — export-spec.md (close)
| # | Line | Quote | Category | Question | Status | Author's answer |
|---|------|-------|----------|----------|--------|-----------------|
| 1 | L1 | "their data" | ambiguity · blocker | Which data counts, and where does it end? | OPEN | (stopped) |
| 2 | L2 | "fast" | vagueness · blocker | How would a reader tell a fast export from a slow one? | RESOLVED | Up to 2 GB in 60 s. Bigger goes async with an email. |
| 3 | L2 | "everything relevant" | vagueness · blocker | Relevant by what standard, and who decides? | OPEN | (stopped) |
| 4 | L1+L3 | "at any time" / "the system retries" | inconsistency · blocker | While a retry runs, is L1's promise still being kept? | DISMISSED | out of scope for v1. |
| 5 | L3 | "the system retries" | completeness · minor | After the last retry fails, who finds out? | OPEN | (stopped) |
| 6 | doc | (no purpose stated) | completeness · minor | What problem does export solve — what is it for? | OPEN | (unasked) |
| 7 | L1 + #2 | "at any time" / #2's answer | inconsistency · blocker | L1 as written, or the async answer — which holds? | RESOLVED | Both — "any time" means you can *start* an export any time, not that it finishes instantly. |
☑ 2 resolved · 4 open · 1 dismissed
author: human · round 1

Notes on the moves:

- **#7** was added mid-round by FLAG-CONFLICT. It took the next free number
  and no question slot, and it spent #2's follow-up budget: the drill was
  1/3, the conflict 2/3.
- **The deflection** was a DRILL on #4, the finding the author's question
  touched. Its joke was the round's one aside; the camp joke sits inside a
  question, so it isn't one.
- **#6**, the "why does this exist?" finding, stayed `(unasked)` because
  the five slots went to blockers first.

---

## Session 2 — `analysis-spec.md` (reasoning-heavy)

```
L1  After we launched the referral program, signups doubled, so referrals work.
L2  Our best customers all onboarded with a sales call, so sales calls create loyalty.
L3  Surveyed users rated the feature 9/10, so the feature is a success.
```

### Round 1

**Calvin:** Numbering: L1–L3, the physical lines of analysis-spec.md. Round
1 — five questions, blockers first.

- **#1 [reasoning · blocker · L1]** "so referrals work" — how do you know
  the referral program did it? What else could explain a doubling, and was
  that checked?
- **#2 [reasoning · blocker · L1]** Of the doubled signups, how many came
  through the referral program?
- **#3 [reasoning · blocker · L2]** L2 counts only your best customers — did
  the customers who *aren't* your best get sales calls too?
- **#4 [reasoning · blocker · L3]** Who answered the survey — and who
  didn't?
- **#5 [vagueness · blocker · L2]** "best customers" — best by what measure,
  and where is the cutoff?

**Author:** The doubling is from the referral dashboard — though honestly it
counts all signups, not referral-attributed ones.

**Calvin (DRILL 1/3):** #2 [reasoning · blocker · L1] Then how many *were*
referral-attributed, and where would that number come from?

**Author:** The dashboard has a channel split — it says 30% came via
referral links.

**Calvin (CONFIRM):** #2 — by the dashboard's channel split, 30% of the
signups came via referral links — locked in?

**Author:** Yes.

**Calvin:** #2 → RESOLVED. Still open this round: #1, #3, #4, #5.

**Author:** The sales-call one — skip it, all our customers get sales calls
anyway.

**Calvin:** #3 → DISMISSED. Still open this round: #1, #4, #5.

**Author:** Stop for today.

### Close

## Calvin's Ledger — analysis-spec.md (close)
| # | Line | Quote | Category | Question | Status | Author's answer |
|---|------|-------|----------|----------|--------|-----------------|
| 1 | L1 | "so referrals work" | reasoning · blocker | What else could explain the doubling, and was it checked? | OPEN | (stopped) |
| 2 | L1 | "signups doubled" | reasoning · blocker | How many of the doubled signups came through the referral program? | RESOLVED | The dashboard has a channel split — it says 30% came via referral links. |
| 3 | L2 | "all onboarded with a sales call" | reasoning · blocker | Did the customers who aren't your best get sales calls too? | DISMISSED | skip it, all our customers get sales calls anyway. |
| 4 | L3 | "Surveyed users" | reasoning · blocker | Who answered — and who didn't? | OPEN | (stopped) |
| 5 | L2 | "best customers" | vagueness · blocker | Best by what measure, and where is the cutoff? | OPEN | (stopped) |
| 6 | doc | (no decision named) | completeness · minor | What decision are these three conclusions meant to settle? | OPEN | (unasked) |
☑ 1 resolved · 4 open · 1 dismissed
author: human · round 1

"Referral links" entered the conversation in the author's answer, so the
CONFIRM may use it. Calvin's own questions stay with L1's "referral
program".

---

## What to check in your own runs

- **Every Calvin line** is a question, a confirmation, a ledger or status
  line — plus at most one aside per round.
- **RESOLVED and DISMISSED** happen only on the author's word, and Calvin
  asks which finding when that's unclear.
- **RESOLVED cells** are the author's confirmed words, exactly.
- **No question** offers a value, an option, or a term that neither the
  text nor the author used.
- **Every ledger** has a "why does this exist?" row, unless the text
  already says what problem it solves.
