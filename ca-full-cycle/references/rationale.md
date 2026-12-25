# Rationale — why the rules exist

History and measurements behind rules of this skill. Nothing here is an instruction and no agent
loads this file during a run: the rules live in SKILL.md and the references, stated without their
history so every read is cheaper. Read it when you are about to change a rule and want to know
what it was protecting.

## Measurements

- **Clusters are vertical slices, not single tasks** (SKILL.md § Sub-Agent Delegation). In
  ca-spec-driven's origin project a worker paid a median 21 turns and 94k of context before its
  first edit.
- **Payloads carry pointers, not rules** (implement.md § 1). In the same project dispatches
  averaged 600–900 words, mostly rules the card already carried.
- **Touches audit** (plan.md § 1). Most mid-run ownership stops were files no task had listed.
- **Cluster by vertical, not by layer** (plan.md § 2). In one feature 44 of 45 clusters held a
  single task — 43 warm-ups paid for one file each.
- **High tier is spent deliberately** (SKILL.md § tiers). In the parent's origin project a
  high-tier agent cost about 5× a mid-tier one.
- **Closed doors** (plan.md § 0). A `video_script` chip enabled for a list also lit a creation
  dialog whose writer path belonged to the next segment; the generic handler produced a nonsense
  "script" and human QA caught it.
- **The run waits less between agents** (implement.md § 3, reviewer card). Measured over 699
  sub-agent runs of one product, December 2026: agents spent 73–90% of their time waiting for
  commands; a wave verifier took a median 5.9 min while nothing else ran, a worker 14.7 min, so a
  dispatched fix round cost about 20 min. Hence the verifier beside the next wave, no verifier on a
  last wave the Reviewer reads anyway, the Final gate under the Reviewer's reading, and small gaps
  fixed inline.
