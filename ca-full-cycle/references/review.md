# Review + QA — independent close, human judgement

Two closes, in order: the **Reviewer** (AI, fresh, independent — the last machine check) and
**QA** (the human — the first human contact since the brief). Neither is optional; the Reviewer is
never prompted, QA is never skipped on the pipeline's own judgement.

## 1. The Reviewer — always, fresh, author ≠ reviewer

After the last wave closes, set `Status: Review` in `plan.md` and dispatch ONE fresh
Reviewer. Tier: **high/high by default** (high/xhigh for P0) — with
no human plan gate upstream, this is the only deep independent read before a person sees the work;
mid/medium only for a light (≤3-task) non-P0 run. It runs alone, nothing in flight.

```
Review feature <slug> — checkout <abs path>, branch <branch>. Card first, whole:
<skill dir>/references/cards/reviewer.md. research.md (ACs + proofs) is the truth; plan.md
"## Wave Plan" for the task map. Commit range <first>..HEAD. Final gate (<scoped|full>): `<final cmd>`;
pre-run test count <n>. P0: <yes|no>. Light: <yes|no>. Report: .ca-plans/<slug>/review[-NN].md.
[Known flaky: <file:line list from worker summaries — evidence from these counts as zero>.]
[Already probed: <per wave: T<n> file:line, killed> — aim the sensor where no verifier looked.]
[Last wave: T<n>… — no verifier read it.] [Inline fixes to re-check: <hash — gap>.]
Tier: <high|mid>/<effort> — <reason>. Return: compact verdict per the card, ≤1.5 kB.
```

The card holds the process (AC evidence check, self-run Final gate, discrimination sensor,
single write of `review.md`, scope containment). The orchestrator only routes the outcome:

- **PASS with no commit after the Final gate** → *Segment close* below.
- **PASS reached after fix rounds** → one closing gate first (the orchestrator, directly,
  log-on-disk): the Final gate's scope over the fix range — the whole suite again only when the
  plan chose a full Final gate. Green → *Segment close*; red → the failures are new gaps and the
  loop continues (they count toward the 3). Without this, everything committed after the Final
  gate ships to the human on a stale green.
- **FAIL** → a small gap is fixed inline (implement.md § *Small gap*); the other ranked gaps become fix
  tasks, clustered and dispatched like any wave (wave verifier included, every fix cluster a new `running` row in the Wave Plan), then **resume the same
  Reviewer** with the fix range — it re-checks gap rows only; the closing gate above replaces its
  Final-gate re-run. Bounded to 3 fix→re-review rounds, then escalate with the verdict.
- **Every fix round names its cause — one tag on the fix cluster's Wave Plan row**, written when
  the round is dispatched, for wave-verifier rounds and QA fixes alike: `brief` (the AC was
  imprecise or wrong) · `plan` (wrong decomposition, a missing `Touches`, the wrong proof) ·
  `worker` (the task was clear and the code is wrong) · `test` (a weak or flaky test) · `review`
  (the gap was not real — a verifier or the Reviewer over-reached). The tally goes into the run
  report: it says where the next run should spend its care.
- **Run budget: 5 fix rounds, counted across every wave and the Review.** The bounds of 3 per
  wave and per Review still hold; the run's fifth round is a Rule-1 escalation whatever its
  source. Present the cause tally and the open gaps, and the user picks: continue, re-plan what
  is left, or amend the brief. A run that keeps failing is usually wrong upstream, and one more
  fix dispatch will not find that. QA rounds are outside this budget — the human owns that loop.
- **`Trim:` lines in a verdict are never a FAIL.** They name tests the Reviewer judged redundant
  (SKILL.md § *What to test, when to gate*). A fix round is already happening → remove them in
  it. Otherwise list them in the QA handoff, one line each, and the user decides — never spend a
  dispatch on a trim alone.
- **A verdict ending in `HANDOFF:` is not final** — dispatch a continuation Reviewer with the
  evidence-file path (card § *Turn budget*); never route a partial verdict to QA.

**Segment close.** A single plan, or the last segment of a segmented run → on a P0 run § 1b
first; then `Status: QA` in the plan, go to § 2. A segment with more segments to come → `Status: Reviewed`, mark its line in
`research.md` § Segments, one chat line ("segment k reviewed — planning segment k+1"), then author
the next segment's plan (plan.md § 0) and run it. No QA, no question, no pause: the brief is the
standing authorization, and the human's next contact is the one QA after the last segment.

## 1b. P0 second review — cross-model, read-only

A P0 run gets a **second independent read by a different model family** between the last
Reviewer's PASS and QA — the first Reviewer is fresh but shares the workers' family, and
correlated blind spots survive fresh context. Any harness whose model is not the authors' family
qualifies (another vendor's coding CLI, or a sub-agent the harness can run on another provider).
It reads and probes, never fixes, never mutates the tree, never owns the fix loop — the fix loop
stays here, with the same Reviewer. One pass per run, over the whole commit range.

1. **Dispatch it yourself when you can** — a CLI you can call non-interactively takes the payload
   below from a file. No such harness on this machine → one line in the report,
   `Second review: skipped — no other model family available`, and go to QA; never block on it.
   A harness only the user can drive → tell them, in their language, and hand over the payload as
   ONE paste-ready block; the triage below waits for their word that it ran.

```
Second review (P0, cross-model) of feature <slug> — checkout <abs path>, branch <branch>.
Card first, whole: <skill dir>/references/cards/second-reviewer.md.
Truth: .ca-plans/<slug>/research.md (ACs + proofs). First Reviewer's report:
.ca-plans/<slug>/review[-NN].md — re-derive, do not trust. Commit range <first>..HEAD.
Riskiest ACs per the brief: <AC-nn, AC-mm>. Already killed by the sensor: <file:line list>.
You are read-only: append ONE "## Second Review" section to the report, nothing else on disk,
then stop.
```

2. Read `## Second Review` and triage every finding — one route each, logged as one line next
   to it in the report:
   - **Confirmed defect vs an AC** → gap: fix tasks, wave verifier, **the same first Reviewer
     resumed** on the affected rows (§ 1 FAIL route; counts toward its 3 rounds). The second
     reviewer never re-checks — the closing gate and the resumed Reviewer do.
   - **The brief never promised it** → the § 3 "new or changed behavior" route, or one line in
     `research.md` Out of Scope; never absorbed silently as a fix.
   - **Rejected** → one line with the evidence that refutes it (`file:line`). A rejection with no
     evidence is a confirmation.
3. Then `Status: QA`. The run report (§ 4) carries it: `Second review: <harness> — <n> findings /
   <k> confirmed | skipped — <reason>`. When every cluster was authored by another family than
   the Reviewer's, the Reviewer already is the cross-model read: log `skipped — Reviewer is
   cross-model`.

## 2. QA handoff — the human returns, once per run

**Agent QA first.** Every QA step the orchestrator can execute itself, it executes before the
handoff — a real browser over the running app, API calls, database queries, screenshots it reads
back — and records the evidence in the report's `## QA Log`. The human script keeps ONLY what
strictly needs a person: a step no agent can perform (a real device, a third-party account, the
physical world, credentials the agent lacks) or a subjective acceptance where the user's opinion
IS the verdict (look and feel, copy tone, "is this what I wanted"). Everything the agent proved
is shown as one evidence line per AC, never re-asked. Nothing left for a person → no script: the
evidence summary, and ask for "qa ok".

**The human judges the running app.** Before the handoff the orchestrator leaves the feature working
on the local dev host, from the run's checkout: migrations applied, every service up and answering,
every config the feature needs in place — what only the user can supply is asked for and confirmed
before the script. One step per screen, with the exact URL alone on its line and what to judge in it.
Stories, canvases and screenshots stay agent-side evidence. A feature that cannot run locally is the
exception: say why, then show its story or a screenshot. A project rule on how QA is shown wins.

Write `QA handoff: <ISO datetime>` in the plan header — it closes the autonomous stretch the run
report measures. Announce completion in ONE compact block (user's language): what shipped (per AC, one line), the
Reviewer's verdict line, then the **QA script** — generated from the ACs, not from the
implementation. An AC whose declared proof is `qa` has no other evidence — the Reviewer left its
row `qa — pending` — so it is always covered here, by the agent's own evidence or by a step of
the script, and its row is closed in the QA Log:

```
QA — [feature]
Setup: [commands/state needed once, if any]
1. [user action] → expected: [observable outcome]        (AC-01)
2. …
Not in this run: [Out of Scope, one line — resets expectations before they become findings]
Reply "qa ok" to close, or the item numbers that failed + what you saw.
```

Rules: segmented run → ONE script covering every segment, steps grouped under a heading per
`plan-NN` (evidence in that segment's `review-NN.md`). Only human-observable ACs become steps (machine-proved ones — `gate`, internal `test` — are
already evidenced in `review.md`; do not ask a human to re-prove them). All ACs machine-proved,
nothing observable → there is no script: present the per-AC evidence summary instead and ask for
the explicit close — "qa ok" still closes. Steps are concrete actions
with concrete expected outcomes; a step the user cannot execute from the script alone is a bad
step. ≤10 steps — past that, group by flow.

UI run (`Design:` line in the brief): one step per screen the run added or changed, opened in the
running app.

## 3. Correction loop — triage every finding, one route each

| Finding | Route |
| --- | --- |
| **Broken vs. an AC** (the brief promised it, it fails) | Fix task(s) → worker (resume the owning one) or inline if trivial, every fresh fix cluster a new Wave Plan `running` row → wave verifier on the fix → resumed Reviewer re-checks the affected AC rows → re-issue only the affected QA steps. |
| **New or changed behavior** (the brief never promised it) | Delta research: 1 round of grill questions max → append D-nn / AC-nn to `research.md` → mini-plan (usually ≤3 tasks, light path) → implement → Reviewer resumed on the new ACs. Never absorb it silently as a "fix" — it is scope, and it gets the same machinery scope gets. |
| **Works as specified but the user dislikes it** | Show the AC + `review.md` evidence in one line; the user chooses: keep, or route as a change (row above). Never relitigate silently, never defend the code. |

Fix machinery inherits every Implement rule (bounded 3 attempts per fix, tier escalation, git
protocol). QA rounds themselves are unbounded — the human closes the loop, not a counter. Log each
round in `review.md` under `## QA Log` — one line per finding, in the § 3.5 marker format,
orchestrator writes it.

## 3.5. QA retro — every escaped bug leaves a guard

A finding from § 3's first row (broken vs. an AC) that shipped through Implement and Review is an
**escaped bug**: the pipeline had two machine checks and missed it. Its fix is not closed until
the retro closes — three outputs, written with the fix, never deferred:

1. **Root cause, one line** — the pattern, not the instance ("silent-drop filter on enum-keyed
   grouping", not "briefs missing from sidebar").
2. **A guard, on the highest layer the pattern admits** — `type` (the compiler forbids it) >
   `test` (regression in the fix commit) > `static-guard` (a check-script rule) > `tripwire` (a
   one-line rule re-read every session) > `lesson` (nothing automatable — the entry says why).
   The guard lands in the same fix cluster as the fix itself.
3. **A ledger line** in `.ca-plans/LESSONS.md` (created on first use, format in SKILL.md
   § *.ca-plans Structure*). A recurring pattern is never a new line — increment its `hits` and
   escalate per SKILL.md: the recurrence just proved the current layer insufficient.

Findings routed as scope (§ 3 row 2) or preference (row 3) take no retro. Every QA Log finding
line carries a closing marker:
`- F<n> · round <k> · <finding> · route: <broken-vs-AC | new-behavior | preference> · <fix commits> · → <L-nn | brief-error | preference>`.
A `Status: Done` with an unmarked finding line is an unfinished retro — the retro-ledger hook
blocks it where installed; where it is not, the rule binds all the same.

## 4. Closeout — on "qa ok"

1. Any fix commit since the Final gate → ONE closing gate, at the Final gate's scope over the fix
   range (log-on-disk); red →
   back to § 3, the finding is real.
   UI run whose project has a UI kit: then run the design-system build and publish exactly as the
   project's `design-loop` skill says; a failed publish is degraded mode — say so, never block
   the closeout. No UI kit, or no `Design:` line → skip.
2. `plan.md` header → `Status: Done` (segmented: every `plan-NN.md`); the QA Log — in
   `review.md`, or the last segment's `review-NN.md` — closed with the final round, every finding
   line carrying its § 3.5 marker.
3. **Run report** — append one entry to `.ca-plans/RUNS.md` from what the run already recorded
   (wave-row metrics, cause tags, QA Log routes and the header's three datetimes); a number the
   harness never surfaced is `n/a`, never invented. The `Sub-agents` line is never `n/a` on a run
   that dispatched — every dispatch's tokens arrive in its completion notification and were
   written at wave close — and `Autonomous` is the number to watch: the time the pipeline took
   with nobody waiting on a person.

   ```
   ## <slug>[ · plan-NN] — Done <date>
   Autonomous: <Confirmed> → <QA handoff> (<duration>) · Wall: <Started> → <end> (human waits included)
   Size: waves <n> · clusters <n> · tasks <n> · tests written <n> · Final gate <scoped | full>
   Fix rounds: <n> (wave <a> · review <b> · QA <c>) — causes: brief <n> · plan <n> · worker <n> · test <n> · review <n>
   QA: rounds <n> · findings <n> — broken-vs-AC <n> · new-behavior <n> · preference <n>
   Sub-agents: <k> dispatches — low <n> (~<tok>) · mid <n> (~<tok>) · high <n> (~<tok>)
   Main window: <tok | n/a> · Est. cost: ~$<x> [est — from current public prices] | n/a
   [P0: Second review: <harness> — <n> findings / <k> confirmed | skipped — <reason>]
   ```

4. Segmented run (`research.md` § Segments): mark every segment line Done; `RUNS.md` gets one
   entry per segment from each `plan-NN.md`'s metrics (QA rounds on the last one). The
   `review-NN.md` files stay — they are the QA evidence.
5. One closing line: commit range, AC count delivered, anything consciously left in Assumptions or
   Out of Scope that the user may want as a next run.

Nothing moves, nothing renames. Merging/pushing stays the user's call — finished work is not
permission to push (offer only if the project's own flow says so).
