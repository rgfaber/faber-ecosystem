# PLAN — Robo Rumble: the tank-arena front

**Status: OPENING (2026-07-29).** The successor front to [Flatland](PLAN_FLATLAND.md), which
closed at insight 062 with the conclusion that further progress needs a **materially different
substrate**, not another rung on that world. This is a proposal for that substrate, plus the
distributed and public layers it could eventually carry.

Primary programme: **P7 (Coevolution)**. Later, and separately, **P5 (Scale / Substrate)**.

> **The front in one line:** a deterministic Erlang tank-battle engine, evolved neural
> controllers, and one question asked first: does this substrate produce the intransitive,
> cycling dynamics that the bare grid refused to produce? Everything mesh-facing is deferred
> behind a signed answer to that question.

**Where it stands, 2026-07-30 (revised twice the same day; the earlier version of this paragraph
was stale in three ways and is corrected below).** Phase 0 is CLOSED and the competence floor is
CLEARED (signed insight 066, with a dated correction appended to it in which a claim that insight
itself made is refuted).

**Phase 1 is PARKED, not merely unrun.** It was DESIGN-gated FOUR times, not twice:
BUILD_WITH_CHANGES with nine required changes, BUILD_WITH_CHANGES with six, **REDESIGN** with
seven, and **REDESIGN again**, unanswered. No runner exists and none may be written. The reason is
a diagnosis and not fatigue: phase 0 established that this strategy space is very nearly a single
transitive ladder whose small cyclic residue tracks BEHAVIOURAL REGIME rather than competence and
vanishes when two long-standoff outliers are dropped, so phase 1 asks whether coevolution exploits
cyclic pockets in a space our own measurements say has almost none. Section 6 carries the full
account.

**THE PHASE ORDERING IS REVERSED, and the previous version of this paragraph asserted the
opposite.** It said "nothing mesh-facing has started and nothing will until the cycling question is
signed". That is no longer the plan and no longer true. A space with real cyclic pockets needs many
INDEPENDENTLY TRAINED populations from different people under uncoordinated regimes, which twenty
champions from one arm of one optimiser cannot supply and measurably do not. So phase 4's ranked
mesh visits are the PRECONDITION for the cycling question being askable, not a reward for having
answered it. The game half now drives and the research half rides along.

**Mesh-facing work HAS started.** The controller was extracted into the engine library as
`robo_pilot` (section 5), because the library could simulate a match and could not drive one, and
the extraction is proven equivalent over 3,200 matches and 599,859 turns with zero divergences. Two
small pre-registrations follow it, `exp068` (cross-machine replay) and `exp069` (how narrow the
floor result is), both DESIGN-gated twice at BUILD_WITH_CHANGES and neither yet at BUILD.

---

## 1. Why this substrate, stated honestly

The closed programme established that a bare pursuit-evasion grid gives **monotone progress and
zero intransitive triples** across four speed brackets, measured with a master-tournament cycling
detector built and validated on a synthetic intransitive game where the answer was known.

The hypothesis here is that a Robocode-family tank arena differs on exactly that axis.

**The bet is OPEN, not reputed-true.** The DESIGN gate (below) corrected an overclaim and the
correction is load-bearing, so it is recorded plainly:

- The rock-paper-scissors reputation of Robocode belongs to the **human RoboRumble metagame**,
  where authors deliberately wrote counters to the reigning champion: guess-factor guns beat
  simple movement, wave surfing beats guess-factor guns, pattern matchers punish deterministic
  surfers. That is a memetic ecosystem, not a demonstrated property of the payoff structure.
- Even there the top of the ladder is fairly transitive; one champion held the throne for years.
  The cycling is a mid-tier, specialist-strategy phenomenon.
- For **evolved neural controllers** the evidence is roughly nil. Prior evolved-Robocode work
  produced controllers well below the counter-strategy regime.

So this front does not assume cycling. It tests for it, with the confound named in advance.

### The three material differences from the exhausted grid

1. **Partial observability.** Radar sweeps: you see only what you scan, and scanning costs turns
   you could spend aiming. The grid agents had permanent full relative-position sensing. This is
   the difference that makes prediction, targeting and evasion into real strategies.
2. **An energy economy with a genuine decision.** Firing costs energy; hitting returns more than
   it cost. That is a real risk-reward tradeoff, unlike Flatland's restraint lever, where the only
   restraint available was declining to hunt, which was inseparable from starvation and therefore
   not a lever at all (insight 062, the squeeze).
3. **A high-dimensional action space** with independently steerable body, gun and radar, so
   strategies can differ in kind rather than only in degree.

### What this front does NOT answer

Stated up front so no write-up can drift into implying otherwise.

Battles are episodic and populations are maintained by the optimiser, so the open-population
failure modes that closed Flatland (boom-bust to mutual extinction, no eco-evolutionary
timescale) **cannot occur here**. That is not a solution to those results. It is a change of
subject, and a legitimate one, but the extinction and persistence questions remain exactly as
Flatland left them.

---

## 2. THE KILL GATE: the competence floor

This is the single most important item in the plan and it comes from the DESIGN gate.

> **Absence of cycling is uninterpretable unless the population has crossed a competence floor
> at which counter-strategies are possible at all.**

At low competence a tank arena is transitive: aim better, do not drive into walls, win. Counter-
strategies only exist once there is something worth countering. A no-cycling result below the
floor is a statement about the optimiser, not the substrate.

This is not hypothetical. It is the same **search under-convergence** confound recorded as the
live unresolved limitation of the closed programme (see [`SYNTHESIS_P7.md`](SYNTHESIS_P7.md),
Limitations), and Programme 2 attempted to settle it and signed zero insights. Running this
front without a floor would reproduce that confound in a new world.

**Pre-registered floor.** A scripted gauntlet, hand-written, no evolution:

| Bot | Purpose |
|-----|---------|
| sitting duck | engine smoke test; anything should beat it |
| spinner | trivial motion, tests basic tracking |
| rammer | punishes passivity and wall-hugging |
| circle-strafer | punishes non-predictive aim |
| simple predictive gun | **the floor**: requires non-trivial evasion |

**Cycling evidence counts only once evolved champions reliably beat the predictive gun.** Below
that line the front reports "evolution did not reach the regime where the question is askable",
which is a cheaper but still signable finding, and it stops there.

---

## 3. Determinism is a day-one design decision

Owning the engine converts verifiability from a blocker into a choice. Make the choice at the
start; retrofitting it is not possible.

**The hazard is the forward pass, not the physics.** Physics can trivially be integer or
fixed-point. But `math:tanh/1` and `math:exp/1` come from libm and are **not bit-identical across
libc versions**, so replay would break silently between two honest boxes, which is socially worse
than cheating.

**Rules for the match path:**

- Fixed-point or integer physics. No wall clock anywhere in the loop. No turn timeouts.
- No libm transcendentals, and no compiler-variable float contraction (FMA, SIMD reassociation).
  Activations are fixed-point, table-driven, or a specified polynomial with fixed rounding.
- **NIFs are not the hazard**; libm and float contraction are. A Rust NIF using fixed-point or a
  specified approximation is deterministic and fast, and the faber-tweann performance story
  survives intact. Do not ban NIFs; ban non-reproducible arithmetic.
- A match is then a pure function of `(seed, genomeA_hash, genomeB_hash, engine_hash)`.

**Deliverable, week one, non-negotiable:** a CI job that runs the same match on two different
machines and diffs a trace hash, plus golden replay vectors checked into the repo. This is the
load-bearing wall; if it is not green, nothing downstream is trustworthy.

---

## 4. Three tiers of battle

A single undifferentiated notion of "battle" leads either to a database write in the hot loop or
to discarding the scientific record. There are three tiers with three different storage answers.

| Tier | Volume | Storage | Why |
|------|--------|---------|-----|
| **Inner-loop fitness battles** | thousands per generation | none; aggregate statistics only | Intermediate steps of an optimiser. Event-sourcing these puts a database write inside the hot loop and gives back the throughput that motivated a local engine in the first place. |
| **Master-tournament cross-play** | low, deliberate, per checkpoint | **content-addressed results matrix**, flat append-only, beside the champion archive | This is the scientific instrument. It must be durable and re-analysable. The cycling detector consumes matrices, not event streams. |
| **Ranked mesh visits** (phase 4+) | rare | signed records; embedded ReckonDB earns its place here | Non-repudiation and provenance are the actual requirement, and this is where dogfooding the house stack has real value. |

---

## 5. Component shape

**The engine is a LIBRARY, not a service.** `robo_engine`, pinned and content-addressed. Both the
training loop and any future arena depend on it. If training battles were to call an arena over
the mesh, the network would be back inside the inner loop, which is the precise mistake this
whole design exists to avoid.

Raf's four-component proposal is the right eventual shape, but phases 0 to 2 collapse it, because
a rumbler's only distinct job is accepting **foreign** genomes and in those phases there are no
foreigners.

| Component | Role | Phase |
|-----------|------|-------|
| `robo_engine` (library) | deterministic simulation, genome evaluation, gauntlet | 0 |
| `hecate-robo-stable` | population, training, champion archive, cross-play matrices, migration | 0-2 |
| `hecate-robo-rumbler` | accepts foreign genomes, signed visit ledger, verifier | 4 |
| `hecate-robo-spectator` | subscribes to integration facts, read models, soft-real-time views | 5 |
| macula.io LiveViews | public leaderboard | 5 |

House conventions apply when those apps are written: CMD apps named for the **process** in verb
form, never `manage_`; QRY apps as `query_{read_model}`; events as business verbs, never CRUD
(so `champion_dispatched`, `visit_settled`, `lineage_advanced`, never `battle_created`);
vertical slices only; and **domain events are not firehosed to the mesh**, a process manager
decides which integration facts get a stable public contract.

**THE LIBRARY COULD SIMULATE A MATCH AND COULD NOT DRIVE ONE, and that is why the mesh half never
started (found and part-fixed 2026-07-30).** The code turning arena state into a genome's 17 inputs,
and its 5 outputs back into engine intents, lived inside the phase 0 experiment runner in
faber-programmes. A host handed a foreign genome had no way to run it, so every rule of the game a
visitor must agree to was absent from the only component that needs it. The blocker was never the
wire format. Three rules were stranded:

| Rule | Where it was | State |
|------|--------------|-------|
| The controller: 17-channel encoder, perception boundary, dead-reckoning tracker, 5-output decode | exp066 runner | **LANDED** as `faber_tweann/src/robo_pilot.erl`, 13 tests, full suite 1063 green. Behaviour-identical by construction; the decisive equivalence replay against the archived champions is OWED and belongs in faber-programmes. |
| The 120-start generator, carrying the MEASURED heading-offset correction without which 70% of matches ended as censored stalemates | exp066 runner | **STILL STRANDED, and it is the divergence that matters most.** `robo_match:starts/0` in the library returns SIX hand-written starts, which the research superseded. Two hosts disagreeing on the start set produce results that cannot be compared, so a host building a match today would silently use the wrong set. |
| The train / held-out / calibration split convention | exp066 runner | **STILL STRANDED.** |

The pre-registration had named `robo_pilot` in advance. It was not created at the time because the
engine pin IS the provenance of every phase 0 number, so the runner recorded the deviation instead
of hiding it and noted the fix as a pin bump plus a file move. That is the correct call and it is
also how a library ends up shipping without its own game rules for a whole phase: **a deviation
recorded is not a deviation resolved.** Worth a standing check at every phase close.

---

## 6. The ladder

Each phase produces a signable finding, and each gates the next.

### Phase 0 — the instrument and the floor (target: 1 week)

Build `robo_engine` with fixed-point physics and deterministic activations; the scripted gauntlet;
the cross-box replay CI with golden vectors; a headless runner. Then single-population evolution
against the gauntlet on **one box**.

- **Kill gate 0a:** the engine behaves. Sitting duck loses to everything; the gauntlet bots rank
  in the intended order.
- **Kill gate 0b (representability):** a hand-constructed or hand-tuned controller beats the
  predictive gun, proving the network class can express the capability, so any later failure is
  dynamics rather than capacity. This mirrors the Flatland instrument rung, where representability
  was ultimately settled by explicit construction in weight space.
- **The finding:** does evolution reach the competence floor? If it does not, the front reports
  that and **stops**. No mesh work, no coevolution.

No ReckonDB. No evoq. No mesh. Those in phase 0 would eat the budget the phase exists to protect.

**STATUS: CLOSED 2026-07-30. The floor is CLEARED**, signed insight
[`066`](../insights/066-evolution-clears-the-robo-rumble-competence-floor.md): median held-out win
rate 0.9750 against the pre-registered bar of 0.5748, 19 of 20 seeds at the reliability line, and a
random-genome null of 0.0125. Kill gate 0a held. **Kill gate 0b did not gate**: the hand
construction scored 0.0000, and the rule that made it gate was removed before the run because it
reinstated the dependency the DESIGN gate had called fatal. Representability is settled a fortiori
by evolved champions that beat the predictive gun, so arm C is retired rather than repaired. A
90-parameter LINEAR map over the engineered encoding also clears (0.9406), which the phase 0
pre-registration had pre-committed as the likely reading, so it is confirmed rather than
discovered: the nonlinear work is in the encoder.

Three things landed against insight 066 after it was signed, all dated 2026-07-30, all recorded
rather than folded in, and none of them moving the floor verdict:

- The insight carries an appended dated section, "APPENDED CORRECTION AND POINTER", which
  **refutes a claim the insight itself made**. Its final section asked for a recovery on the
  grounds that it was the missing third leg of a candidate intransitive triple. The recovery was
  done and the candidate does not close: the sitting duck takes 1 win and 157 draws of 160 against
  arm D seed 2004, and draws count as not beating. The number the insight asked for is the number
  that refuted it.
- The unsigned cross-play note was **amended the same day**, and its own within-tier recount
  conclusion is refuted with it: the cyclic residue tracks **regime**, not tier. The note's band
  test was also a float comparison on margins that are all multiples of 1/160.
- Four persisted follow-up records now sit beside the phase 0 pre-registration in
  `faber-programmes/programmes/p7_coevolution/exp066_competence_floor/`:
  `exp066_recovered_rates_and_null_fix.txt`, `exp066_flag_fixes.txt`,
  `exp066_within_tier_recount.txt` with its independent verification, and
  `exp066_residue_and_inv0.txt`.

Phase 1 is unlocked by the FLOOR, not by the cross-play matrix, and the floor is cleared.

### Phase 1 — the cycling question (target: 2 weeks, P7)

Coevolution on **one island**. Champion archive every N generations, content-addressed with
lineage. Cross-play matrices per checkpoint. Run the **existing, validated** master-tournament
detector over the archive.

- **The question:** does this substrate produce intransitivity where the bare grid did not?
- **The mandatory control**, carried unchanged from insight 057: the live coevolving population
  against a **time-shuffled frozen archive** of the same champions. If live does not beat
  shuffled, the effect is curriculum diversity, not reciprocal coupling, which is exactly what
  the grid programme found and what both reviewers expect to find again.
- Both outcomes are signable. A confirmed cycle is the first positive open-endedness signal the
  corpus has produced. A confirmed no-cycle, **above the competence floor**, is a much stronger
  version of the grid's negative and closes the substrate-difference hypothesis honestly.

**STATUS: PRE-REGISTERED 2026-07-30, NOT RUN.** The three paragraphs above are the plan's version of
phase 1 and are kept as the record of what was planned. The live specification is the
pre-registration, which has outgrown them:

`faber-programmes/programmes/p7_coevolution/exp067_coevolution_cycling/exp067_coevolution_cycling.md`

is its root, and the body is **six** parts beside it. No arm has been run, no runner has been
written, no panel has been measured and no verdict exists; by this front's standing rule no
experiment code is written until the gate returns BUILD, and **it has not**.

**PARKED 2026-07-30, DELIBERATELY, AFTER FOUR GATE ROUNDS. Not cancelled, parked.**

The gate record, corrected: **four** rounds, not two. BUILD_WITH_CHANGES in round 1 with nine
required changes, BUILD_WITH_CHANGES in round 2 with six, **REDESIGN in round 3** with seven, and
**REDESIGN AGAIN in round 4**, unanswered. The first twenty-two changes are applied; round 4's three
directions are recorded in the pre-registration's PART 6 and are not.

**Why parked, and it is a diagnosis rather than fatigue.** Rounds 2, 3 and 4 each broke the
instrument that separates the two rival stories, and twice they broke a fix the gate itself had
prescribed. Read together the pattern is not sloppiness, it is that the question is malformed for
this substrate as it currently stands. Phase 0 established that the strategy space is very nearly a
single transitive ladder whose small cyclic residue tracks BEHAVIOURAL REGIME rather than competence
and vanishes when two long-standoff outliers are dropped. Phase 1 asks whether coevolution finds and
exploits cyclic pockets in a space our own measurements say has almost none. That is why every
instrument either fires on noise or fires on nothing: round 4's finding is that the rebuilt rule has
proven specificity and **measured-zero sensitivity**, failing to fire on the only real pocket
occupants the corpus contains.

**What unparks it, and this is the substantive reason to build the mesh half first.** A space with
real pockets needs many INDEPENDENTLY TRAINED populations, from different people, on different
hardware, under training regimes nobody coordinated. Twenty champions from one arm of one optimiser
at one budget cannot produce non-transitivity, and phase 0 measured that they very nearly do not.
The ranked mesh visits of phase 4 are therefore not a distraction from the science, they are the
precondition for the question being askable at all. The front's phase ordering had the research half
driving and the game half riding along; that is reversed as of this decision.

**Two things carry forward unchanged and must not be re-derived.** The pre-registration's counting
half survived every round the gate threw at it, and round 4 credits the
calibration-before-runner discipline plus the honest withdrawal of the family-wise level. And the
gate's own redirection stands as the best available design note: the paired
coupled-against-decoupled contrast at shared random-number streams, currently demoted to a reported
number, is replicated, shape-matched, level-bearing and directly on the causal question. Its
phrasing was that the experiment worth running is already in that document and is not the one the
decision rule decides.

**The question as stated above is not the question the pre-registration asks, and the difference is
load-bearing.** Phase 0's cross-play probe suggests a landscape that is very nearly a single
transitive competence ladder carrying a small residue of cyclic pockets. In such a landscape "does
this substrate produce intransitivity" is too coarse, because coevolution can (a) find and exploit
the cyclic pockets or (b) climb the transitive backbone while the pockets sit unvisited, and the
two produce nearly identical champion trajectories with opposite conclusions. Separating (a) from
(b) is the experiment. The probe is not a precondition and does not decide whether phase 1 runs.

**The mandatory control survives**, as arm A3: the live population against the frozen
time-shuffled archive, paired with its coupled arm on a shared optimiser random-number stream so
generation 1 is bit-identical across arms and the seed-level confound is removed by construction.

**Two calibration records are INPUTS to the pre-registration rather than results of it**, because
the round-2 gate required Null A to be run on phase 0's persisted matrix before any runner existed:
`exp067_null_a_calibration.txt` and an independent `exp067_null_a_verification.txt` (139 tested
comparisons, 0 disagreements, plus a closed form with no RNG). Running it changed the design and
half of what had been claimed for Null A is falsified in the pre-registration's own text: the fit
gate width survived on its own measurement and was kept, the per-run rate did not, and the
family-wise level of 3.39e-5 claimed for the 3-of-13 threshold is **withdrawn with no level
replacing it**, with 3-of-13 retained and re-labelled a within-arm replication requirement.

### Phase 2 — islands (P5, and a SEPARATE question)

Islands across the four beam nodes, mesh as migration transport only.

**Phases 1 and 2 must not be merged.** Cycling is a P7 question, answerable on one island.
Whether distribution and migration change the outcome is a P5 question. Introduce islands at the
same moment as the cycling question and neither result can be attributed. This is the front's
main self-inflicted-confound risk.

### Phases 3+ — DEFERRED BY DESIGN

Visiting protocol, signed results, matchmaking, verifier, rumbler, spectator, leaderboard.

These are community surface with no audience acquisition plan. They are deferred not because
they are wrong, but because they assume the substrate is already interesting.

**Re-raise triggers** (from the adversary's standing kill case). If any of these occur, stop and
re-open the question of whether to continue at all:

1. More than two days go into spectator or LiveView before the cycling question has a signed answer.
2. ReckonDB or evoq appear inside the training loop.
3. The population never clears the competence floor and mesh-facing work continues anyway.
4. Engine scope creeps toward Robocode fidelity (full rule set, melee, wall physics) beyond what
   the question needs.

---

## 7. Leaderboard integrity (recorded now, built later)

Recorded at phase 0 so it is not reinvented badly at phase 4. Assume determinism, replay and
realm-issued identity all work; these are the attacks that survive all three.

- **Commit-reveal seeds.** The challenge fixes both genome hashes and both parties' nonces;
  `seed = hash(nonceA, nonceB, genomeA_hash, genomeB_hash, engine_hash)`. Neither side picks the
  seed, and once nonces are revealed anyone can derive the result, so refusing to countersign a
  loss achieves nothing.
- **Pairings from a deterministic scheduler** (Swiss or rating-proximity), seeded from a hash
  chain of prior published results. A result counts for rank **only if the scheduler proposed the
  pairing before either side saw it**. This kills opponent farming and win-selective publication
  in one move.
- **No Elo.** Elo assumes a scalar skill, and this front's scientific hypothesis is precisely that
  no scalar exists. Use a per-season round-robin of the top K. The full cross-table is what the
  cycling detector wants anyway, so **the rating system and the scientific instrument become the
  same object**.
- **Private pre-training against a published champion is the metagame, not cheating.** Make it an
  observable: time from publication to first defeat is a cycling-adjacent metric worth recording.
- Per-identity daily ranked-match quota; engine hash in every signed result; **seasons keyed by
  engine hash** (a physics change voids all prior results); a verifier that recomputes a random
  sample plus every match that moves the top ten.
- **Say "verifiable results without a trusted match server", never "trustless".** Replay does
  nothing about Sybil identities farming rank against sock puppets; only accountable realm
  identity does. Claim the weaker true thing.

---

## 8. Open design items (undecided, needed before the phase they belong to)

- **Activation function representation**: fixed-point, table, or specified polynomial. Phase 0.
- **Genome schema limits**: node and connection caps, weight ranges, serialized size cap,
  per-battle tick and compute budget. Without these a visitor denial-of-services a host with a
  pathological topology. Needed before phase 4, decided at phase 0 since it constrains the format.
- **Island topology and migration policy**: ring, fully-connected, random; migration rate and
  selection. This is the actual P5 experimental variable and it is currently unwritten.
- **Cross-play matrix format** and the ingestion path from champion archive into the existing
  detector. Phase 1.
- **Host-side compute quotas** per visitor identity. Phase 4.
- **Engine rule scope**: how much of Robocode to implement. Default to the minimum the question
  needs; see re-raise trigger 4.

---

## 9. The DESIGN gate (2026-07-29)

Passed. Three rounds with the adversary during design, before any code. What it changed:

1. **Refused the intransitivity claim as stated.** "Robocode is rock-paper-scissors" is a property
   of the human metagame, not a demonstrated property of the game, and is unevidenced for evolved
   controllers. Section 1 is the corrected version.
2. **Added the competence floor as a kill gate.** Without it a no-cycling result is uninterpretable
   and reproduces the closed programme's own unresolved optimiser confound. This is the single most
   valuable intervention of the three rounds.
3. **Relocated the determinism hazard** from physics to the forward pass, and named libm rather
   than NIFs as the thing to exclude.
4. **Split battles into three tiers**, rescuing the master-tournament matrices that an earlier
   "the domain event is the visit, not the battle" framing would have discarded.
5. **Collapsed the four components for phases 0 to 2**, and deferred the mesh-facing apparatus
   behind a signed answer with explicit re-raise triggers.
6. **Designed the leaderboard integrity model** (commit-reveal, scheduler-proposed pairings, no
   Elo), which had not been designed at all.

Earlier rounds also established the two properties that make the front viable: what travels is
**data, not code**, so a host evaluates foreign parameters in its own trusted engine and the
mobile-code security problem collapses to schema validation; and the front is **self-populating**,
so it is justified with zero external users, which was the adversary's original kill argument.

---

## 10. Prior art (report as replication, not discovery)

- Eisenstein 2003, *Evolving Robocode Tank Fighters* (MIT AI Memo) — the direct predecessor;
  evolved controllers, and evidence for the low-competence regime warned about in section 2.
- Sher, *Handbook of Neuroevolution Through Erlang* — the BEAM neuroevolution heritage.
- Cliff & Miller 1995 — CIAO / dominance tournaments; the cycling detector's origin.
- Watson & Pollack 2001, De Jong 2004 — intransitive coevolution and numbers games.
- Nolfi & Floreano 1998 — embodied competitive coevolution; note the closed programme found the
  **opposite** of their cycling signature, so cite carefully.
- Hillis 1990, Sims 1994 — coevolution with parasites; coevolved competing virtual creatures.

## 11. Related

- [`../insights/066-evolution-clears-the-robo-rumble-competence-floor.md`](../insights/066-evolution-clears-the-robo-rumble-competence-floor.md)
  — phase 0's signed insight, with its own appended dated correction
- `faber-programmes/programmes/p7_coevolution/exp066_competence_floor/` — phase 0's
  pre-registration, runner, feed and the four follow-up records
- `faber-programmes/programmes/p7_coevolution/exp067_coevolution_cycling/` — phase 1's
  pre-registration (root plus five parts), the two Null A calibration records, and the
  losslessness record for the split
- [`SYNTHESIS_P7.md`](SYNTHESIS_P7.md) — what the closed programme established and its limitations
- [`PLAN_FLATLAND.md`](PLAN_FLATLAND.md) — the front this succeeds, and why it closed
- [`CHARTER_P7_COEVOLUTION.md`](CHARTER_P7_COEVOLUTION.md) — the primary programme
- [`CHARTER_P5_SCALE_SUBSTRATE.md`](CHARTER_P5_SCALE_SUBSTRATE.md) — phase 2 onward
- [`CHARTER_P2_SEARCH_STRATEGIES.md`](CHARTER_P2_SEARCH_STRATEGIES.md) — where the optimiser
  question is parked, and the reason the competence floor exists
- [`PLAN_PROGRAMMES_ROOT.md`](PLAN_PROGRAMMES_ROOT.md) — the programme map

---

## 12. Update 2026-07-30: the extraction is proved, two more pre-registrations sit behind their gate

Appended, nothing above rewritten. None of this moves the phase 0 verdict in section 6 or the
signed floor result in insight 066.

### 12.1 The controller extraction is measured, not taken on trust

Phase 0's controller was written inside the experiment runner in `faber-programmes`, because the
module the pre-registration named did not exist at the pinned engine commit and the pin is the
provenance of every phase 0 number. That controller has since been moved into the engine as
`faber-tweann/src/robo_pilot.erl`, and the move called itself "behaviour-identical by
construction", which is a claim about how carefully somebody copied rather than a measurement.
**The replay that turns it into a measurement has now been run, and it passed.**

| | |
|---|---|
| Verdict | EQUIVALENT |
| Scale | 20 archived arm S champions, all 80 pre-registered held-out starts, both seats, **3,200 matches** |
| Turn-by-turn | **599,859 turns compared, 0 intent divergences, 0 pilot-state mismatches**, no first divergence |
| Held-out endpoint | all **20 of 20** seeds agree exactly on W, L and D across three columns (archived feed, the runner's own `heldout/3`, `robo_pilot`), **0 match-level mismatches** per column, median held-out W **0.9750** in all three |
| Engine unchanged | exp066's `gates/0` passes **7 of 7** at the bumped pin; golden match vector `DFCD8106EDC9AE214F6AE99BB5F4988FE441243284A6D3769634D778B3895E88` unchanged |
| Can it go red | yes, shown: three corruptions of a COPY of the module diverge in **240, 240 and 190** of 240 matches |
| Pin | bumped deliberately, replay only, `a5e8bcfc` to `8556d7fd`; the delta is 2 commits and 3 files, none in the match path |
| Record | `faber-programmes/programmes/p7_coevolution/exp066_competence_floor/exp066_pilot_extraction_equivalence.txt` |

Two properties of this replay are worth carrying forward, because they are why it is evidence.
The two pilot memories were threaded independently from the same observations and compared as
terms, so agreeing intents cannot be an accident of the states these matches happen to visit. And
outcomes were compared match by match as `{alive, opp_alive, dealt, taken, turns}`, not as rates,
so two defects cannot cancel inside 160 matches and pass.

**Scope, from the record's own section 5.** Equivalence holds on the states those 3,200 matches
visit, against the `predictive_gun` floor bot, for arm S genomes of topology 17-12-5. It is not a
proof over all inputs. And it does **not** unblock the mesh half on its own: the 120-start
generator with its measured heading-offset correction, and the train/held-out/calibration split,
are still stranded in the research runner, while `robo_match:starts/0` in the engine returns six
hand-written starts this research superseded. Two hosts that disagree about the start set produce
results that cannot be compared.

**Two corrections to that record, made the same day and left visible rather than swapped.** Both
are in its red-check section and both are misattributions to `faber-tweann/test/robo_pilot_tests.erl`
of things that file does not say.

- It called the p3 perturbation, TANK_R 4608 to 4068, the transposition `robo_pilot_tests`
  documents as having passed everything. That transposition is 4608 to **4680**, a different typo
  (4680 raises the radius by 72, 4068 lowers it by 540). The red check's own reading survives,
  since 4068 is the same class of open-ground-silent constant and does diverge in 190 of 240
  matches, but the record now says which typo it ran and which it did not.
- It said `robo_pilot_tests` records a first red check left green because a one-unit move in a
  constant was absorbed by integer division. It records no such thing. What it records is a red
  check that found the suite BLIND: swapping the channel blocks failed 5 tests and mistyping the
  own_speed shift failed 1, while 4608 to 4680 passed everything, because the fixture stood in
  open ground where `wall_danger` saturates to a silent zero and the radius cancels out.

Both corrections were made in the harness's own format strings as well as in the persisted text,
because a record that no longer matches the code that writes it is a record that has drifted. The
two corrected blocks were compared string by string against
`faber-programmes/experiments/exp066_pilot_extraction_equivalence_tests.erl` and agree exactly. The
record was **not** regenerated end to end, and this note does not claim it was: regenerating it
re-runs 3,200 replayed matches and three red checks to reproduce prose that was checked directly.

Consequence for the two pre-registrations below: exp069 named this proof as OWED and as a
precondition of its own IF-4. That precondition is discharged.

### 12.2 exp068 and exp069: pre-registered, gated twice each, NOT RUN

Two small experiments were pre-registered on 2026-07-30, one endpoint each, deliberately narrow
after phase 1's pre-registration needed four gate rounds carrying a compound question.

| | **exp068** | **exp069** |
|---|---|---|
| Question | do the four frozen golden vectors reproduce exactly on platforms other than the author's? | does the phase 0 floor result survive a mirrored opponent orbit (arm P) and a flattened range-power rule (arm G)? |
| Endpoint | golden-vector mismatches on the match path across a five-cell CI matrix; bar **zero** | median held-out win rate of the 20 arm S champions against the perturbed bot over the same 80 held-out starts, each arm read independently |
| Bears on | section 3's determinism assumption and section 7's commit-reveal scheme, both of which are worthless if two honest hosts disagree | how far insight 066's 0.9750 generalises; it re-opens nothing about the unperturbed floor verdict |
| DESIGN gate round 1 | BUILD_WITH_CHANGES, six changes, all applied and each landing site recorded | BUILD_WITH_CHANGES, seven changes, all applied and each landing site recorded |
| DESIGN gate round 2 | BUILD_WITH_CHANGES | BUILD_WITH_CHANGES |
| Round-2 changes | **NOT applied.** The change list is not in any persisted file and is not reconstructed from memory; both documents say so in their verdict sections. | **NOT applied**, same reason, same place |
| State | NOT RUN. No workflow file. | NOT RUN. No runner. |

**Both are blocked, and the block is the standing rule rather than a judgement about the designs.**
No experiment code before the gate returns BUILD, and BUILD_WITH_CHANGES with the changes unapplied
is not BUILD. What is owed for each is the round-2 change list, recovered from the gate rather than
re-derived, applied, and recorded in a table like round 1's.

Two findings from applying round 1 are worth surfacing here because they correct facts this plan's
readers would otherwise carry:

- **The golden vectors have only ever run under one OTP release.** The author's box is OTP 29.0.2,
  erts 17.0.2; the repository moved to OTP 29 on 2026-07-21 and every golden vector was committed
  on 2026-07-29 or later. There is no CI in `faber-tweann`, so there has never been a second
  observer. Section 3 calls determinism a day-one design decision, and it is, but off this one box
  it is an argument and not a measurement.
- **A full `rebar3 eunit` is not a usable CI instrument for those vectors.** Measured, not assumed:
  it did not finish within 1200 seconds on the author's box
  (`faber-programmes/programmes/p7_coevolution/exp068_cross_machine_replay/suite_runtime_probe.txt`,
  produced by `faber-programmes/scripts/exp068_suite_runtime_probe.sh`). exp068's instrument is
  narrowed to the four modules that carry the endpoint.

Pre-registrations: `faber-programmes/programmes/p7_coevolution/exp068_cross_machine_replay/` and
`faber-programmes/programmes/p7_coevolution/exp069_floor_result_breadth/`.
