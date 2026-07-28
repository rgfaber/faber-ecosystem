# Programme 7 (Coevolution / Self-play) — Synthesis of EXP-053 to EXP-062

A programme-level account of what the coevolution track established, why, and where it
stops being true. Charter: [`CHARTER_P7_COEVOLUTION.md`](CHARTER_P7_COEVOLUTION.md).
Convergence front: [`PLAN_FLATLAND.md`](PLAN_FLATLAND.md). Every claim below traces to a
signed insight (053-062) with persisted raw feeds and archived runners.

**Status: CLOSED @062 (2026-07-24).** Closed on a negative, with the programme's second
central question unrun. Both facts are load-bearing and are stated plainly below.

## Abstract

Programme 7 removes the fixed objective: fitness stops being a function and becomes a
moving target created by other agents. The programme ran in two movements.

The first movement (053-056) built a **ruler**. Coevolution's defining hazard is that the
obvious measurement lies, so before betting anything on a hard game the track validated
four measurement rules on numbers games where the truth was directly readable. That
toolkit is the programme's durable, transferable contribution and it survives every later
negative intact.

The second movement (057-062) pointed the trusted ruler at real evolved networks in
progressively richer worlds, adding one ALife ingredient at a time: a bare pursuit-evasion
grid, then an energy economy, then a many-agent open population with birth and death. At
every rung the escalating, self-sustaining dynamics the literature associates with
open-endedness failed to appear, and they failed for a different reason each time.

**The unifying result: every configuration tested was either too decoupled to escalate or
too coupled to survive, and no lever was found that moves between those two failure
modes.** On the pairwise game a co-adapting opponent buys no more progress than a diverse
static one, so there is nothing to escalate. In the open population the coupling is real
and immediately lethal, killing both sides within roughly one predator generation. The one
mechanism available for softening it, declining to hunt, is inseparable from starvation.
There is no dial between the two regimes in this substrate, and the intermediate band where
an arms race would live was never reached.

That is the same squeeze that insight 062 found at the level of one rung, appearing again at
the level of the whole arc.

## The instrument

Everything runs on one reproducible substrate in `faber-tweann` (engine pinned per rung;
runners archived in `faber-programmes` from insight 047 onward).

- **Numbers games (053-056).** Pure Erlang, no network and no NIF. A 1D stochastic
  transitive game (a player is one real number, win probability logistic in the gap), a 2D
  conjunctive game whose true quality is `min(x1,x2)`, and an intransitive cyclic-dominance
  game where strategy is an angle. Truth is directly readable in all three, which is the
  whole point: the ruler is checked where the answer is already known.
- **The bare grid (057).** 9x9 torus, `[2,6,4]` feedforward nets, sensors are the
  opponent's shortest wrap-around relative position, argmax over four outputs gives a
  cardinal move, simultaneous moves, capture at Chebyshev distance 1, episode length 40.
  The evader skips one move every `m` steps, which sets the speed balance.
- **Flatland (058-062).** `flatland_sim.erl`, a pure 2D world engine. Geometry and sensing
  held **identical** to the bare grid on purpose, so that any later difference is
  attributable to the ecology and not to a change of perception. The only addition is an
  energy economy: regrowing plants, eating, a per-step cost, and death at zero energy.
  Sensors widen to five floats (opponent delta, nearest-plant delta, energy fraction) and
  nets to `[5,6,4]`. Rungs 061-062 open the population: many agents living, reproducing and
  dying in one shared world, on a 40x40 map.
- **Optimiser.** `mu+lambda` evolutionary search throughout, evaluated process-free via
  `network_evaluator`. This is a named limitation, discussed under **Limitations** below.

## Movement one: a ruler you can trust (053-056)

Four rules, each validated on a game where the truth was visible, each one a correction to
the rule before it.

**Co-fitness is blind to progress (053).** On the 1D transitive game the champion trait
escalates without bound, from 50.6 to 85.7 over 150 generations with a per-run Spearman
correlation of exactly 1.000. Meanwhile co-fitness, the mean win probability of one
population against the other, sits at 0.494 with no generational trend (CI spanning zero).
Watching only co-fitness you would conclude nothing was happening while a textbook arms
race ran in front of you. The sharper statement the run forced: co-fitness measures the
momentary balance of power, never absolute progress. Use a fixed, non-coevolving benchmark.

**A fixed benchmark must be graded (054).** Fixed is necessary and not sufficient. A
benchmark whose reference opponents cluster near the starting point is cleared almost
immediately, saturates after about 13% of the run, and reads dead flat thereafter (late
window range 0.0000) while the trait climbs a further 30.8 units of a total escalation of
about 35. It is blind to roughly seven eighths of the run. A benchmark differing only in the
range of its references resolves progress throughout (range 0.130, disjoint CIs). This rule
went on to bite twice more in the embodied rungs, which is why it is stated first.

**A misaligned selection proxy is conditionally harmful (055).** When true quality is
conjunctive (be good at both dimensions) and the proxy you select on is compensatory (the
sum, which one strong dimension props up), the damage depends entirely on cost symmetry.
Under symmetric mutation costs the proxy is benign and if anything marginally better (74.9
against the aligned 73.7), because pushing the sum also pushes the minimum. Under
asymmetric costs it bites: true quality 50.6 against the aligned 53.5, disjoint, with
grotesquely lopsided champions (dimension gap 34.5 against 1.5). The proxy pumps the cheap
dimension and abandons the expensive one, which is exactly the bottleneck. Reward
misspecification is not a constant hazard, it is a hazard that switches on when sub-goals
stop being equally easy, which is the regime real problems live in. And it is silent: the
proxy's own reading looks like progress, and only a graded aligned benchmark exposes the
stall.

**Under cycling the benchmark is honest but blind (056).** On an intransitive game where
the population centroid rotates about eight full turns, the master-tournament finds 1055
intransitive triples against the transitive control's zero. The fixed benchmark does not
report false progress (end minus start is -0.017, CI including zero), so it is not fooled,
but it visibly oscillates (range 0.557) and cannot distinguish cycling from being stuck. A
progress meter is not a cycling detector. Detecting cycling needs a champion-versus-champion
master tournament in the Cliff-Miller dominance tradition.

**Why this movement matters more than its results.** These four rules are the reason every
negative in the second movement can be trusted. Three of the four failure modes they
describe (saturation, misalignment, cycling) were actively caught in the embodied rungs.
Absent the toolkit, insight 057's headline would have been the opposite of what it is.

## Movement two: the bare grid refuses to couple (057)

The first application to real evolved networks, at four speed brackets straddling the
competent-play crossover (m = 18, 14, 13, 12) at n=60, plus a coupling study reproduced to
n=80.

**What was found.** Progress is monotone and directional. The master tournament finds zero
intransitive triples at every noise band tested and at every bracket, with later generations
dominating earlier ones 24-29 to 0-1. Measured against a frozen graded benchmark, the
pursuer sustains net progress everywhere (roughly 0.14 to 0.23), the evader only weakly
(roughly 0.06 to 0.10). An apparent contingency on the speed balance, visible in a smaller
run, did not survive larger n and a wider bracket span, and is refuted as low-n noise; so is
an apparent monotone pursuer trend with the speed edge.

**What was refused.** The decisive result is the decoupled control: each side evolved
against a **frozen** opponent, scored on the same benchmark. Against a diverse frozen-random
opponent, coevolution's net progress does not reliably exceed the control on either side at
any bracket. A pursuer hint at n=60 evaporated on reproduction at n=80. Coevolution does
reproducibly beat a **narrow** frozen-strong opponent for the pursuer, but a diverse random
static opponent shares that advantage, so the effect is curriculum diversity avoiding
overfitting to a narrow target, not reciprocal escalation.

So there is clear, non-cyclic, two-sided progress under coevolution, and it is **not an arms
race**. Each side is adapting to whatever opponent gradient exists. A co-adapting opponent
buys nothing a diverse fixed one does not.

**On the prior art.** This does not replicate the Nolfi and Floreano cycling signature. It
finds the opposite: monotone dominance, no cycling. Report it that way.

## Movement three: the ecology refuses in four more ways (058-062)

**The instrument works, and carries the refusal with it (058).** A hand-coded greedy forager
eats 34.4 plants and survives all twelve layouts where a random agent eats about 2.4 and
starves. The `[5,6,4]` net class expresses both competent foraging and competent hunting
(capture rate 1.000, matching greedy). The benchmark decomposes foraging from fleeing
orthogonally: an evolved pure forager scores 27.6 forage against 0.31 flee, a pure fleer 3.5
against 0.69, so each out-performs the other on its own axis. Critically, re-running the bare
grid's decoupled control inside the new engine, with plants off and the continuous graded
metric, **reproduces the refusal** (predator -0.023, prey -0.069, both CIs including zero).
The no-coupling result was therefore not an artifact of binary capture saturation.

An amendment (2026-07-24) withdrew the typicality reading of the foraging figure: 33.7 was a
best-of-run maximum from a single execution, and the typical run reaches 32.33, which is
93.9% of greedy. The **kill gate stands and is strengthened**, because a later experiment
constructed the greedy policy exactly in weight space and verified it on all 243 states. So
foraging competence is representable by construction, not merely by search.

**Ecological fitness never teaches fleeing (059).** Under a survival fitness (plants eaten
before death), the fleeing axis is never engaged at all: every condition sits at 0.28 to
0.31, barely above the gen-0 random-network floor of 0.254 and far below a dedicated fleer.
The prey trained under no predator at all and the prey trained under a strong predator are
indistinguishable. There is therefore no forage-versus-flee frontier to observe, and the
honest reading is a double negative: not a trade declined, but a second axis never climbed.

Predator **presence** does lower realized foraging sharply (24.5 collapsing to 3.4-4.5), but
the graded response to predator **type** is unresolved and the mechanism is not identified.
It could be weaker selection on foraging because a predator truncates episodes, adaptive
avoidance that this benchmark cannot see, or search underpower on a harder landscape. The
claim gate stripped the word "disrupts" for exactly that reason.

**A real anti-predator behaviour exists, and explains nothing yet (060).** An interventional
probe places a predator at an assigned distance and reads the frozen prey's single-step
policy move. Pressured prey step away from a near predator at 0.500 against an analytic
chance of 0.250, reproduced across two independent runs. A proximity control that sees the
predator sensor channel but has capture disabled sits exactly at chance, so the effect
requires the capture gradient and is not sensor exposure.

What is not earned is any link from this repulsion to the foraging collapse. The two were
measured separately, no mediation was estimated, and the in-episode foraging readout was
invalidated when its pre-registered sanity gate tripped. The result also reconciles with the
previous rung rather than contradicting it: single-step static repulsion is a different
measurement from episode-level evasion, which is precisely why no reactive fleeing was seen.

**Open populations with fixed behaviours have no coexistence regime (061).** Prey and
predators live, reproduce and die in one shared 40x40 world, with three classic
Lotka-Volterra stabilisers built into the predator (satiation and handling time, a speed
disadvantage, limited perception giving a spatial refuge). Coexistence fraction is 0.00
across a twelve-cell grid of plant density against initial predator count, and 0.00 again in
the strong-stabiliser corner that Lotka-Volterra theory most implicates, and 0.00 across
eight hand-explored configurations before the grids. The median time to first extinction is
39 steps against a 300-step burn-in, so the cycle detector was never exercised at all. The
collapse mode is the classic overshoot: a near-optimal hard-coded predator over-consumes
prey to extinction and then starves.

**There is no eco-evolutionary timescale, so selection cannot act (062).** The natural next
question, whether evolved predators discover self-limiting predation, was ruled dead on
arrival: collapse inside roughly one predator generation leaves no time for selection. The
precondition was tested instead, and the answer is a squeeze rather than a null. The only
restraint available is declining to hunt, which means eating nothing. Greedy predators
collapse by over-consumption; restrained predators accelerate extinction by starvation.
Persistence, defined as coexisting for at least twenty predator generations, is 0.00 across
a restraint-threshold by plant-density grid (0 of 90), a predator energetics sweep (0 of 54),
and the strong-stabiliser corner (0 of 6). The maximum reached anywhere is about 1.4
generations against the 20 required, an order of magnitude short and therefore insensitive
to a large error in the turnover proxy.

**No costless restraint lever exists in this substrate, and that coupling is the finding.**

## What the programme is entitled to claim

Scoped to this engine, these worlds, these behaviours and these search budgets:

1. **The measurement toolkit is validated.** Four rules, each checked where the truth was
   knowable: co-fitness is blind, a fixed benchmark must be graded, a misaligned selection
   proxy decouples under asymmetric costs, and cycling needs a master tournament. This
   transfers to any coevolutionary study and is the programme's most reusable output.
2. **No reciprocal coupling on the pairwise game**, established against two static baselines
   and reproduced to n=80, then reproduced again on a re-implemented engine.
3. **No cycling**, at four speed brackets across both catch-rate plateaus, robust to the
   noise band.
4. **Reactive fleeing is not learned under ecological survival fitness**, with the flee axis
   sitting at the do-nothing floor in every condition including the one with no predator.
5. **A capture-gradient-driven near-predator repulsion does exist**, reproduced, and is not
   explained by sensor exposure.
6. **No coexistence with fixed competent behaviours** in the open population, including the
   corner theory most favours.
7. **No eco-evolutionary timescale**, with the restraint-starvation squeeze as the mechanism.
8. **The failures are not representational.** Kill gates passed at every embodied rung, and
   for foraging the capability is proven by explicit construction in weight space rather
   than by search.

## What the programme is NOT entitled to claim

Stated as flatly as the claims, because the recurring failure mode in this corpus has been
claims outrunning the record.

- **Not that neuroevolution cannot produce open-endedness.** One engine, one family of small
  discrete worlds, one operator family.
- **Not that open populations cannot coexist or evolve in general.** A large literature says
  they can, given the right functional responses and spatial structure. This simple substrate
  does not realise it.
- **Not that a materially different substrate would succeed.** Insight 062 offers the
  substrate change as a **hypothesis for why coexistence fails**, explicitly not as a
  demonstrated necessity. Nothing in the arc tests it.
- **Not that search strength is irrelevant.** See Limitations.
- **Not that the near-predator repulsion drives the foraging collapse.** Untested, with no
  mediation estimate, and the in-episode readout invalid.
- **Not a replication of the Nolfi and Floreano cycling result.** The opposite was found.

## Limitations

**Search under-convergence is the live confound and it was never resolved.** The Flatland
rungs ran on modest budgets (roughly 50 generations at population 14) and show it: the
no-predator forager reaches 24.5 against a greedy 34.4, and the single-step foraging sanity
gate tripped outright at rung 2b, invalidating a planned readout. Representability is
settled, so the nets *can* express the capability; whether the *search* found what was there
is a separate question, and "dynamics not capacity" does not answer "dynamics not budget".
Programme 2 attempted to settle exactly this and **signed zero insights** across three rungs,
so the question stands open. Every ecological negative in this arc should be read with that
caveat attached.

**One operating point per rung.** The ecological rungs run at a single calibrated balance.
World size, perception radius, prey reproduction rate and plant energy content were held
fixed throughout the open-population work.

**Deterministic layouts.** The foraging world uses deterministic layouts and deterministic
regrowth, so it is memorizable and those figures are in-sample.

**Small worlds.** Everything is 9x9 or 40x40. Whether the refusals are a property of the
dynamics or of the world's size is exactly what the arc cannot separate.

## The programme's second question was never run

The charter posed two central questions. The first, whether competitive coevolution on a
pursuit-evasion scape produces an arms race rather than cycling or collapse, is answered:
neither an arms race nor cycling, and in the open population, collapse.

The second was never attempted. Chartered as P7-b: *can a minimal open-ended setup, agents
plus a parameterised coevolving environment, keep generating new solved challenges, or does
it stagnate?* That is the POET shape, where the environment distribution itself is a moving
target rather than a fixed world with moving agents. Every rung in this arc held the
environment fixed and moved only the agents.

The programme is closed at 062 on the first question. The second is unrun, and closing the
programme does not answer it.

## The open design problem

The honest next step is not another rung on this world. It is a design problem, and it has
two candidate shapes, neither of which this arc adjudicates:

1. **A materially different world.** Larger and spatially structured enough to give real
   refugia and therefore persistence, or carrying a restraint mechanism that is not
   "decline to hunt" and so is not welded to starvation.
2. **A materially different source of pressure.** An environment distribution that is itself
   non-stationary and externally generated, which is the unrun P7-b question above.

The arc's own evidence points at the second more than the first, because the pairwise
failure was never about the world being too small: it was that a co-adapting opponent
supplied no gradient a diverse static one did not. But that is a reading, not a result, and
it must be pre-registered and tested like anything else.

## Method: the gate

Every rung in this programme passed an adversarial DESIGN gate before its runner was written
and an adversarial CLAIM gate before signing. The interventions were not cosmetic:

- 053: a deterministic win rule made the Red Queen signal true by construction. Redesigned.
- 054: the original alignment design was fatally circular. Redesigned into benchmark strength,
  and a late-window rank statistic was caught reading 1.0 on a dead-flat benchmark.
- 055: a static-panel alignment test was a desk-computable tautology with no coevolution
  content. Redesigned into proxy-driven selection. An overlap-based verdict was caught being
  direction-blind.
- 056: an incoherent verdict rule, plus a spurious rank correlation reading float noise on a
  constant benchmark.
- 057: two claim gates. The first caught a discarded master tournament and a post-hoc
  criterion presented as pre-registered. The second demoted "sustained two-sided arms race,
  replicating Nolfi and Floreano" to what the data supported, and named the decoupled control
  that ultimately produced the refusal.
- 058: split instrument from claim, and refused the original arms-race question as confounded
  by foraging drift.
- 059: redesigned a confounded coupling question, then refused the "no frontier" headline
  because a dead axis is not a declined trade.
- 060: replaced an observational near/far reading (a collider) with an interventional probe,
  then returned DO-NOT-SIGN-AS-IS and required a reproduction plus the dropping of every
  invalidated readout.
- 061: refused the arms-race question as foregone and demography-confounded, then caught the
  grid being pinned at the weakest stabilisers and required the strong corner.
- 062: ruled the evolved-restraint experiment dead on arrival and split out the precondition,
  then required the squeeze framing over a bare null.

**Every single rung was redesigned or signed with changes.** Two apparent positives (a
coupling effect at n=60, an evader balance contingency) dissolved on reproduction at larger
n. That reproduction discipline is what separates this arc's negatives from a plateau.

## Pointers

| Rung | Insight | Raw feed |
|---|---|---|
| 053 | Red Queen: co-fitness is blind | `053-raw-1d-transitive.txt` |
| 054 | A fixed benchmark goes blind if too weak | `054-raw-benchmark-strength.txt` |
| 055 | A misaligned proxy bites under asymmetric costs | `055-raw-benchmark-alignment.txt` |
| 056 | Under cycling the benchmark is honest but blind | `056-raw-cycling.txt` |
| 057 | Embodied: monotone progress, no cycling, no coupling | `057-raw-embodied.txt`, `057-raw-coupling.txt`, `057-raw-brackets.txt` |
| 058 | Flatland instrument; the refusal reproduces | `058-raw-instrument.txt` |
| 059 | Ecological fitness never learns fleeing | `059-raw-frontier.txt` |
| 060 | Near-predator repulsion, unlinked | `060-raw-avoidance.txt` |
| 061 | No coexistence with fixed behaviours | `061-raw-open-population.txt` |
| 062 | No eco-evolutionary timescale; the squeeze | `062-raw-persistence.txt` |

Runners are archived in `faber-programmes/experiments/` with pinned engine refs
(`9bb43e6b` for the numbers games and the bare grid, `eaf1081` for Flatland).

## Related

- [`CHARTER_P7_COEVOLUTION.md`](CHARTER_P7_COEVOLUTION.md) — the mandate
- [`PLAN_FLATLAND.md`](PLAN_FLATLAND.md) — the convergence front's charter and ladder
- [`PLAN_PROGRAMMES_ROOT.md`](PLAN_PROGRAMMES_ROOT.md) — the map
- [`SYNTHESIS_P3.md`](SYNTHESIS_P3.md) — the meta-learning programme's synthesis
- [`CHARTER_P2_SEARCH_STRATEGIES.md`](CHARTER_P2_SEARCH_STRATEGIES.md) — where the
  under-convergence question is parked
- [`../docs/RESEARCH_PRIOR_ART.md`](../docs/RESEARCH_PRIOR_ART.md)
