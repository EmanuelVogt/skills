# skills

Agent skills for people who build with AI.

| Skill | What it does |
|---|---|
| [`grill-my-idea`](grill-my-idea/SKILL.md) | Interrogate a business idea, then research it for real — TAM/SAM/SOM, competitors at home and abroad, cost to run, break-even, three scenarios — and issue a verdict: GO, VALIDATE-FIRST, PIVOT or KILL. Writes a full dossier to `ideas/<slug>/` — one self-contained `dossier.html` plus its markdown sources. |
| [`debt`](debt/SKILL.md) | Register technical or cognitive debt about AI-written code. Investigates definition, every call site and the design rationale, then writes a structured entry to a personal ledger. |
| [`crash-course`](crash-course/SKILL.md) | Write a study document — history, ELI5, how it works, how *your* project uses it, trade-offs, alternatives, references — about a registered debt or any topic. |
| [`ca-spec-driven`](ca-spec-driven/SKILL.md) | Spec-driven feature work in four auto-sized phases — Specify, Design, Tasks, Execute — with Execute delegated to parallel workers in waves and closed by an independent Verifier. Writes specs, decisions and self-improving lessons to `.specs/`. |
| [`ca-full-cycle`](ca-full-cycle/SKILL.md) | Autonomous feature pipeline with a single approval gate: shape a brief together, then it plans, implements in parallel worker waves and verifies its own work — a verifier between waves, an independent Reviewer, mutation-tested suites — before handing you a QA script. |

Each skill stands alone. Install only the one you want.

---

# grill-my-idea

A skeptical business analyst for an idea you are thinking about building.

The expensive failure is a false positive: an encouraging analysis of something that was never going to work. Optimism is the default failure mode of founders and language models alike, so this skill is built as the counterweight. Its default verdict is not "promising".

## Install

```sh
npx skills add EmanuelVogt/skills@grill-my-idea
```

## Use

```
# just describe the idea — the skill triggers on its own
/grill-my-idea a scheduling tool for small pet shops, R$ 149/month
/grill-my-idea                      # then paste the pitch; it grills you in rounds
```

Say *"don't ask me anything, assume what you need"* and it runs end to end on its own, listing every assumption it made on your behalf. Output goes to `ideas/<slug>/` in the working directory: a single `dossier.html` to open, share or print, with the markdown sources under `work/`.

## How it works

Seven phases. It asks you only what it cannot look up, and looks up everything else.

1. **Intake** — slug, folder, the pitch saved verbatim.
2. **Grill** — the idea becomes a tree of assumptions, worked in rounds of 2–4 questions, each with a recommended answer. Every claim is tagged `[fact]`, `[belief]`, `[assumption]` or `[unknown]`, so you can see which parts of your plan are load-bearing guesses.
3. **Research** — 25–40+ searches across ten dimensions, in parallel: market size, competitors home and abroad, demand evidence, pricing, regulation and tax, cost benchmarks, channels and CAC, and the graveyard of companies that tried this before. PT-BR queries for Brazilian sources, EN for international.
4. **Model** — cost to run, unit economics, break-even and three scenarios, computed by a script, not guessed.
5. **Judge** — tarpit patterns, five forces, red flags by severity, a pre-mortem, and a weighted scorecard with override rules that a fatal weakness cannot be averaged away from.
6. **Go-to-market** — positioning, beachhead, channels with CAC, and a 30/60/90 validation plan with kill criteria.
7. **Compile** — the dossier.

Every number carries `[data]`, `[benchmark]`, `[estimate]` or `[guess]` plus a source. "Not found" is a valid finding; inventing a number is not.

## The dossier

```
ideas/<slug>/
├── dossier.html              the deliverable: one self-contained page — open it, share it, print it
├── README.md                 verdict, the numbers, the likeliest killer, next 30 days
├── model.json                re-runnable model inputs
└── work/                     the markdown the page is compiled from
    ├── 00-intake.md              your pitch, verbatim
    ├── 01-interview.md           the assumption tree and what was settled vs. assumed
    ├── 02-market.md              TAM/SAM/SOM home + international, why-now, regulation
    ├── 03-competitors.md         landscape, positioning map, what reviews say is missing, the graveyard
    ├── 04-customer-and-demand.md ICP, jobs-to-be-done, evidence of pain, willingness to pay
    ├── 05-financial-model.md     cost to run, unit economics, break-even, three scenarios
    ├── 06-go-to-market.md        positioning, beachhead, channels & CAC, first 100 customers
    ├── 07-risks-and-verdict.md   red flags, five forces, pre-mortem, scorecard, the verdict
    ├── 08-validation-plan.md     30/60/90 experiments with go and kill criteria
    ├── model_output.json         every number the model produced, month by month
    ├── sources.md                every URL, with access date and a trust tier
    └── research/                 raw notes per dimension
```

`dossier.html` is built from those files by `scripts/build_dossier.py` — verdict banner, three scenario cards, customers-and-cash charts, the sensitivity tornado, re-costed pivots, every section, sources and research notes in a single file with no external dependencies. It renders in light and dark, prints to PDF, and every `[data]` / `[estimate]` / `[guess]` tag and `[S12]` citation becomes a chip or a link.

```sh
python3 grill-my-idea/scripts/build_dossier.py ideas/<slug>             # → ideas/<slug>/dossier.html
python3 grill-my-idea/scripts/build_dossier.py ideas/<slug> --lang pt   # Portuguese labels
```

The README opens with the answer, not a build-up:

```markdown
# Pet-shop grooming SaaS — Verdict: PIVOT
2026-08-22 · Game: indie / lifestyle business · Home market: Brazil

> Not a bad idea — a commodity one. The incumbent already ships your
> differentiator at your price.

| | Pessimistic | Realistic | Optimistic |
|---|---:|---:|---:|
| **When each founder earns R$ 20k/month** | never | month 41 | month 30 |
| Users to break even (sustainable) | 642 | 248 | 185 |
| First profitable month | never | 11 | 6 |
| Cash needed to get there | R$ 680k | R$ 162k | R$ 103k |
```

Two rules make the difference between a report and a decision. Whatever you actually asked — "can I live off this?", "is it worth quitting?" — becomes a row with a number in all three scenarios. And any verdict below GO must name 2–4 escape routes with the model re-run for each, so "no" arrives with the version that does work: *charge 1% of the payments flowing through instead of a flat fee — 830 customers needed drops to ~180.*

## The financial model

`scripts/financial_model.py` — standard library only, so it runs anywhere. You give it a `model.json`; it gives you three scenarios month by month.

```sh
python3 grill-my-idea/scripts/financial_model.py --example > model.json
python3 grill-my-idea/scripts/financial_model.py model.json --md work/05-financial-model-tables.md --out work/model_output.json
```

It reports break-even four ways, because "how many users do I need" has four different honest answers:

| | Meaning |
|---|---|
| Simple | Users to cover fixed costs, if acquisition were free |
| At planned spend | What the monthly result actually needs, marketing included |
| Sustainable | Fixed costs ÷ (contribution − CAC × churn) — pays to replace churned users too |
| Steady-state ceiling | Where the user count plateaus with the budgeted engine |

It refuses to flatter you. When the ceiling sits below the break-even, or the sustainable break-even exceeds the year-3 SOM, it says so:

```
- [Realistic] sustainable break-even (248) exceeds SOM year 3 (240): the model does not
  close inside the obtainable market.
- [Pessimistic] the acquisition engine as budgeted plateaus at ~250 users, below the 423
  needed to break even at planned spend: raise the budget, cut CAC or churn — and say
  which is believable.
```

## Locale

The default home market is Brazil, so the cost, tax and channel guidance is concrete — CLT vs PJ, Simples Nacional Anexo III vs V and Fator R, Pix/boleto/card fees, WhatsApp Business Platform pricing, IBGE and Receita Federal CNPJ counts, Reclame Aqui as a research source. Name another country and it swaps to that country's registries and rails. The dossier is written in English regardless of the language you write in.

---

# debt · crash-course

Two skills for staying in control of code an AI wrote. They work together: `debt` catalogues, `crash-course` pays.

## Why

AI writes code faster than you can understand it. Two things pile up:

- **Tech debt** — shortcuts you know about: no tests, magic numbers, a hack that works today.
- **Cognitive debt** — code that may be fine, but you couldn't explain it. Paying it means *understanding*, not rewriting.

`debt` catalogues both. `crash-course` pays the cognitive kind.

## Install

```sh
npx skills add EmanuelVogt/skills@debt
npx skills add EmanuelVogt/skills@crash-course
```

## Use

```
/debt src/billing/retry.ts          # register — the skill investigates, you confirm
/debt list                          # open entries
/debt pay DEBT-007                  # mark as paid, keeps history
/crash-course DEBT-007              # study material from a registered debt
/crash-course event sourcing        # or any topic
```

Everything is written to `.learning/` at the project root — personal, added to `.gitignore` automatically.

## Ledger entry

```markdown
## DEBT-007 · cog · open · 2026-08-21

**Concept:** exponential backoff with jitter
**Where:** src/billing/retry.ts:40-88
**Usages:**
- src/billing/charge.ts:112 — retry around Stripe charge
- src/jobs/invoice.ts:58 — retry around email send (questionable usage: not idempotent)

**What the AI did:** wraps a call in up to 5 retries, waiting base × 2^n with random jitter.
**Why it was done this way:** Stripe returns 429 under end-of-month load _(source: commit 3f2a1c)_
**Why it is debt:** nobody on the team can justify base=200ms / max=5 or predict behaviour under load.
**To pay:** read crash course, answer self-test, then either document the limits or tune them.
**Paid when:** rationale lives next to the constants, or limits changed with a load test.
**Crash course:** —
```

## Crash course structure

Ten fixed sections, ordered by depth — a non-technical reader stops at 3, a junior dev at 6, a senior reads to the end:

1. In one sentence · 2. Real-world analogy · 3. Why this exists in YOUR project · 4. History · 5. How it works, step by step · 6. Reading the project code · 7. Trade-offs · 8. Alternatives not used · 9. Self-test questions · 10. References

---

# ca-spec-driven

Spec-driven development for agents that ship features, not prose. Four phases — Specify, Design, Tasks, Execute — sized to the feature's real complexity: a three-file change gets a one-liner spec and runs inline; a multi-component feature gets requirement IDs, an architecture pass and a task breakdown. The pipeline decides its own depth; you never fill in ceremony.

The distinctive part is Execute. From four tasks up, the window that planned the feature never implements — it becomes an orchestrator that dispatches cheap workers over vertical clusters, waves of them in parallel, one atomic commit per task, a build gate per wave. After the last wave a fresh, independent Verifier (author ≠ verifier, always on, never prompted) checks outcomes against the spec's acceptance criteria with evidence-or-zero and writes the validation report. Tests derive from the spec, never from the implementation.

Derived from **TLC Spec-Driven 3.2.0** by [Felipe Rodrigues](https://github.com/felipfr) (CC-BY-4.0); this fork adds the delegation model — worker waves, cluster parallelism over vertical slices, tier-per-dispatch model selection, English-only artifacts — hardened in production use.

## Install

```sh
npx skills add EmanuelVogt/skills@ca-spec-driven
```

The delegation model works best with the four role templates in [`ca-spec-driven/agents/`](ca-spec-driven/agents/) — worker, verifier, scout, runner — copied into your project's `.claude/agents/` (restart the session; Claude Code loads agents at start). Without them the skill says so and runs the same protocol inline, degraded but honest.

## Use

```
# it triggers on its own phrases — just talk
specify a cancellation-fee feature
design it
break it into tasks
implement
validate
pause work            # snapshot to .specs/STATE.md
resume work           # picks up from the handoff
```

## What it leaves behind

```
.specs/
├── STATE.md            project memory: decisions log + handoff snapshot
├── LESSONS.md          self-improving playbook, distilled from verified failures
└── features/<slug>/    spec.md · context.md · design.md · tasks.md · validation.md
```

Everything under `.specs/` is written in English regardless of the language you chat in — agents are the only readers, and English artifacts cost ~30–40% fewer tokens per re-read.

---

# ca-full-cycle

One command from problem to QA-ready feature. You approve a brief; the pipeline does the rest.

**Research is the only phase that needs you.** The skill interrogates the problem in short rounds
— each question grounded in what its code scouts just found in your repo, each with a recommended
answer. A vague concept gets stress-tested before anything converges: evidence the problem exists,
the do-nothing baseline, the simpler alternative — and it will recommend *not building* when that
is the honest call. The output is a brief: acceptance criteria, each with a declared proof.
Confirm it, and the autonomous stretch begins.

**Implementation is parallel — and verified as it lands.** A top-tier plan cuts the work into
vertical clusters dispatched as waves of parallel workers, each on the cheapest model that can
carry its risk. One atomic commit per task. A test is written where it would catch a plausible wrong
implementation that nothing cheaper catches — the plan picks each criterion's proof, so a copy
change does not grow a test suite — and every test that is written derives from the acceptance
criteria, never from the implementation. A fresh verifier closes each wave another one builds on:
checks the delivery against the plan, injects a mutant into the riskiest tested task and runs the
gate, in a worktree of its own while the next wave already runs — weak tests die early, and nobody
waits for the check. The last wave goes straight to the Reviewer.

**Nothing ships on trust.** An independent Reviewer (author ≠ reviewer) closes the feature: every
acceptance criterion traced to its evidence — or it doesn't count — one final gate scoped to
what the change can break (the full suite when the risk asks for it), mutation testing scaled to
the size of the change, flaky tests treated as findings, scope
drift caught by diffing the delivery against the plan. Then you get a QA script mapped to the
acceptance criteria; your findings loop back as fix waves until you close the run.

Oversized briefs segment into sequential plans, each shipped and QA'd on its own. Every run is
resumable from disk state and closes with a ledger entry — wall time, tokens by tier, estimated
cost — in `.ca-plans/RUNS.md`.

## Install

```sh
npx skills add EmanuelVogt/skills@ca-full-cycle
```

No further setup — roles run as generic sub-agents driven by role cards.

## Use

```
/ca-full-cycle the export button generates a broken CSV when filters are active
research this and implement it end to end
resume full-cycle
qa: item 2 failed, the date column is still ISO
```

## What it leaves behind

```
.ca-plans/
├── DECISIONS.md        cross-run project decisions — lean AD log
├── RUNS.md             one entry per run: size, wall time, tokens by tier, estimated cost
└── <slug>/
    ├── research.md     the brief: problem, context map, decisions, ACs with proofs
    ├── plan.md         tasks, wave plan, gate commands, live statuses (the resume point)
    └── review.md       Reviewer report: per-AC evidence, sensor result + the QA log
```

---

## License

MIT — except [`ca-spec-driven/`](ca-spec-driven/) and [`ca-full-cycle/`](ca-full-cycle/), which are CC-BY-4.0 as derivatives of TLC Spec-Driven by Felipe Rodrigues.
