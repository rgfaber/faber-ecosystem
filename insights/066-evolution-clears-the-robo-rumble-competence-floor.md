# 066 — Evolution CLEARS the Robo Rumble competence floor (median 0.9750 against a pre-registered 0.5748), and a linear map over THIS ENGINEERED ENCODING suffices

Phase 0's kill gate on the Robo Rumble front (`PLAN_ROBO_RUMBLE.md` sections 2 and 6). Single-population
evolution against the scripted gauntlet produces controllers that reliably beat `predictive_gun`, so the
competence floor is crossed and phase 1's cycling question becomes askable. Two qualifications travel with
the verdict from the first line rather than from a caveat list. The 0.9750 is a median over a **BIMODAL**
distribution: thirteen of twenty arm S seeds land in a kill mode at or above 0.9375 and six in a near-parity
mode between 0.4188 and 0.6062, with an empty 0.1938 gap and one seed in neither. And the linear-capacity
reading was **PRE-COMMITTED** in the pre-registration's own hypothesis, so it is CONFIRMED rather than
discovered, and what the run actually refuted is narrower and is stated as such.

## The primary finding

Arm S (`sep_cma_es`, `[17,12,5]`, 281 parameters, 20 seeds, 50,000 unique evaluations each) reaches a
**median held-out win rate of 0.9750** against the scripted `predictive_gun`, where a win requires the floor
bot DEAD and the champion ALIVE and draws count as not beating.

| quantity | value | pre-registered requirement |
|---|---|---|
| median `W_s` | **0.9750** | `>= B = 0.5748` |
| seeds at `R_line` (0.4968) | **19 / 20** | `>= 15 / 20` |
| seeds directional (`W_s - L_s >= 0.0780`) | **18 / 20** | `>= 15 / 20` |
| random-genome null `R` | 0.0125 | median must exceed it |
| scripted-ladder null `N` against the floor bot | `<= 0.0125` | reported |
| median held-out damage margin | +70.98 whole units | reported, not a threshold |

**VERDICT: CLEARED**, and not marginally: 0.9750 against a 0.5748 bar and a 0.0125 random-genome baseline.
The median champion's turn-cap share is 0.000 against a measured parity cap share of 0.1625, so the wins are
kills rather than turn-cap artifacts. The arm's draw rate is not zero even though the median champion's is:
four of twenty seeds carry held-out draws, 0.0063 to 0.0250.

**IF-12, the radar-starved modifier, is quiet, and it is now checkable.** The run COMPUTED the floor bot's
mean shots in the champion's won matches and the per-seed emit DROPPED the column, so the feed as run
asserted the flag's quiet state with its evidence in no record. A post-hoc addendum recovers it from the
archived champions through `if12/2`, the same predicate the run used: the median champion, seed 2008, faces
**10.36** opponent shots per won match against a threshold of `0.25 * S_par` = **4.6234** (S_par = 18.49,
recomputed), which is 2.24x the line, and 0 of 20 arm S seeds fall below it individually (min 5.92, median
10.91, max 16.35). Arms L and D are the same, 0 of 10 each. So the champion does suppress the floor bot's
fire to about 56% of its parity rate, which is real radar denial, and nowhere near the starvation line. The
verdict carries no modifier and a reader can now check that rather than take it.

**Two flags are quiet in ways that carry less than they look, so "every instrument-failure flag is quiet,
therefore no modifier" would claim more than the flags can support.** IF-8 (memorisation) reads `trainW >= B`
AND held-out below `B`, and `trainW` is
1.0000 for **40 of 40** champions across all three arms, so the left conjunct is vacuously true everywhere
and the flag collapses to the negation of half the CLEARED test. The train split is 6 starts times 2 seats =
12 matches, one step is 1/12, and the instrument sits at ceiling. IF-8 quiet is not "memorisation was tested
and ruled out"; it was not testable with this instrument. IF-10 (ladder inversion) is quiet on arms S and L
honestly, because no champion of either arm loses any lower rung at all (worst lower-rung cell anywhere in
those 30 champions: 0.74375). It is quiet on arm D for a bad reason, below.

## The median is a median over a BIMODAL distribution

Arm S splits **13 / 1 / 6**: thirteen seeds from 0.9375 to 1.0000, seed 2016 alone at 0.8000, six from
0.4188 to 0.6062. The largest internal gap in the twenty held-out rates is 0.1938 and it falls between
0.6062 and 0.8000, so the low group is not a tail of the high one. Reporting the median without the shape
would misdescribe the arm.

**The optimiser saw the difference.** Training fitness is bimodal with a clean 0.0507 gap: the six low-mode
seeds hold 5.5999 to 5.6272, the other fourteen 5.6779 to 5.7229. All twenty champions clear all five rungs on
the six training starts, so the only quantity the fitness reads is the frontier margin, and that is 39.97 to
50.89 whole units for the low mode, 71.17 for seed 2016, and 75.95 to 89.15 for the thirteen kill-mode seeds.
This is a plateau, not a collapse: the two modes are already perfectly separated at 10,000 evaluations, a
fifth of the budget (low max 0.60000, high min 0.68125), stay separated at 25k and 50k, and no seed crosses
from one mode to the other. Seed 2016 is a slow high-mode seed rather than a third attractor: 0.55625 to
0.68750 to 0.80000, still climbing when the budget ran out.

**It is a different policy, not a worse version of the same one.** The discriminator is closing distance. The
tenth percentile of the pilot's perceived range is 6.2 to 13.3 whole units for every low-mode seed and 143.7
to 258.2 for every high-mode seed. Ram contact is at 36 units, where the engine stops both tanks and bleeds
0.6 energy per turn from each and credits it to nobody, so the low mode spends 41.7 to 48.2 turns per match
interpenetrating the opponent while thirteen of the fourteen standoff seeds spend under one turn per match
there (seed 2016, the intermediate, spends 9.5). Mean standoff range separates all
twenty seeds with an empty 53-unit hole in it (129.3 to 182.7). Match shape follows: 124 turns against 200
(parity 540), 8.07 champion shots against 11.96 (parity 18.49), and damage dealt against taken of 59.5 / 63.3
for the low mode, a symmetric trade, against 107.0 / 35.1 for the high mode, a one-sided kill.

**The two seeds landing on exactly 0.58125 and the one on 0.41875 are a coincidence, not inheritance.**
`P = 67/160` is forced by the start generator: under identical-controller play 67 of the 80 held-out starts
are decisive and 13 are drawn, so `P = decisive/160` and `1 - P = (decisive + 2*drawn)/160`. Three tests kill
the structural reading. Seed 2007's 67 losses split 27 on the parity-favoured seat, 29 on the doomed seat and
11 on drawn starts, where inheritance predicts 0 / 67 / 0. Seeds 2007 and 2014 both score exactly 93 wins yet
disagree on 68 of the 160 matches, against 77.9 for independence and 0 for identity. And on the 30
CALIBRATION starts, which no champion was ever measured on, parity is 26 / 26 / 8, so the structural
prediction is exactly 34 of 60 wins and none of the six low-mode seeds hits it (24, 29, 30, 35, 35, 38).

**The split is a ladder-arm phenomenon, suggestively.** Arm S is 6 of 20 low, arm L is 2 of 10, and arm D,
the same optimiser and the same topology with the curriculum removed to rung 5 alone, is 0 of 10 with a
minimum W of 0.8625. Fisher exact one tailed, S against D, `p = 0.0653`; ladder arms pooled, 8 of 30 against
0 of 10, `p = 0.0761`. Suggestive, not established, and a pre-registered arm at 20 seeds would settle it.

## What the champions actually do, and what the floor actually measures

The plan calls rung 5 "requires non-trivial evasion" and the pre-registration's dropped-arm note warns that
`predictive_gun`'s lead solver assumes constant lateral velocity. Neither describes what the champions did.

For the standoff seeds the policy is a **range-locked orbit that wins a damage exchange**, and the
constant-velocity assumption is very nearly not what is being defeated. Each standoff champion pins the
separation into one 25-unit band and holds it for a third to two thirds of every match (seed 2005 spends
0.654 of all turns at 150 to 175 units, 2001 spends 0.522 there, 2017 spends 0.547 at 175 to 200, 2003 spends
0.687 across 275 to 325). Weaving is ruled out directly: the sign of lateral velocity relative to the line of
sight reverses 0.82 times per 100 turns for the group while a floor-bot bullet is in the air for 8.2 to 21.8
turns depending on the range held, so a bullet's whole flight sees between 0.07 and 0.18 of a reversal, an
order of magnitude short of what weaving would require (arm D champions run 5.4 to 13.5 reversals per 100
turns for comparison). A counterfactual agrees. Every floor-bot bullet
was re-walked against a ghost champion frozen at its fire-time velocity, and for the modal cluster the ghost
is hit at essentially the same rate as the champion (0.371 actual against 0.324 ghost for 2001, 0.378 against
0.376 for 2005, 0.353 against 0.365 for 2008); 0.80 of the bot's misses also miss the ghost, so they were
already off-target when the bullet left the barrel.

What decides it is the exchange, and the floor bot's own budget rule decides that. Grouped, from the policy
probe's own rows:

| | standoff (14 seeds) | brawl (6 seeds) |
|---|---|---|
| mean standoff range, units | 196.82 | 122.98 |
| ram-contact turns per match | 0.30 | 45.03 |
| floor bot HIT RATE | 0.3533 | 0.7140 |
| same shots against a CONSTANT-VELOCITY ghost | 0.3620 | 0.7077 |
| floor bot mean shot power, tenths | 17.75 | 23.36 |
| champion HIT RATE | 0.5740 | 0.4803 |
| champion mean shot power, tenths | 29.22 | 29.96 |
| damage dealt per match, units | 107.03 | 60.69 |
| damage taken per match, units | 37.24 | 63.43 |

Every standoff seed holds a mean range above 150 units, which is exactly where `robo_gauntlet:range_power/1`
drops the bot from power 30 to power 20 and its damage per hit from 16 to 10, for the whole match, while the
champion fires at 29.2 tenths throughout. So the champion out-shoots (0.574 against 0.353) and out-guns at a
range it chooses. The brawlers instead close to ram range, where the bot's gun works normally (0.714, approaching but still below
the scripted band that runs 0.836 against the rammer and 0.872 against the strafer), and pay a ram tax the
engine credits to nobody.

Two consequences for how the verdict should be read. First, the arms differ in mechanism, so the arm choice
is not free: seven of ten arm D champions and three of ten arm L champions have their ghost hit at least twice
as often as they are themselves, which IS the constant-velocity assumption being defeated, through steady
curvature rather than reversal (arm D 2007: ghost 0.587 against its own 0.148), and arm S standoff champions
do not do this. Second, the floor is not a prediction test. The **spinner**, a rung-two bot with no gun, holds
`predictive_gun` to a 0.1917 hit rate over 52.41 shots per match, lower than most champions manage. Beating
the lead solver is not what clearing this floor demonstrates; landing damage while holding a range is.

## The second finding, rescoped: a linear map over THIS ENGINEERED ENCODING suffices

**Arm L, with no hidden layer at all, also cleared**: `[17,5]`, 90 parameters, median 0.9406, 10 of 10 seeds
at the line. Arm D (curriculum control, `[17,12,5]`, rung 5 only) reached 0.9438.

What is linear is a 90-parameter map over an encoding the pre-registration itself describes as "built to make
the floor nearly linearly representable". The 17 channels carry the contact pre-rotated into **three
redundant frames** (body, gun, radar) precisely because "a rotation is a product of activations and a
fixed-topology MLP cannot form products", a dead-reckoned tracker that reports the contact's estimated
position NOW, and channels 16 and 17 holding the cross and dot products of the line of sight with the
contact's absolute velocity, precomputed. The document's own words are that aiming, orbiting and radar
tracking "each collapse to a single weight". **The nonlinear work is IN THE ENCODER**, so the honest statement
is that a linear map over this engineered encoding suffices, not that the task is linearly solvable.

And the reading was pre-committed. The hypothesis section says, in advance: "If S clears, L clears too, and
the honest report is the linear-capacity one", and the falsifier list says the linear-capacity reading is
falsified by L failing while S clears. L did not fail. So this is CONFIRMED, not discovered, and it does not
"contradict this experiment's own hypothesis": that reading was available in advance and the document took it.

**What the run actually refuted is narrower.** The hypothesis predicted arm C would clear the precondition,
"probably on `[17,12,5]` rather than `[17,5]`, because the trigger's `cos >= 0.9` linear threshold is roughly
plus or minus 25 degrees against the floor bot's plus or minus 2.8, and a hidden layer sharpens the
conjunction". As run that is UNTESTABLE: arm C made one attempt on `[17,5]` and the fallback topology was
never taken. And it predicted arm S would reach PARTIAL, median short of `B` with a minority of seeds over
it, with IF-7 (cap-dominated) as the modal failure. That is what the run refuted: the median is 0.9750, 19 of
20 seeds are over the line, and IF-7 is quiet.

## The third finding: the hand construction failed, it did not matter, and here is the whole of what it was

Arm C, the hand-constructed weight vector driven through `robo_pilot`, scored **W_0b = 0.0000**, losing every
held-out match (margin -53.64, 4.03 shots per match).

Under the pre-registration as originally written this would have ended the front: `W_0b < B` fired IF-1
UNGRADEABLE, the evolution arms were NOT run, and the finding was recorded against the **encoding**. Evolution
then reached 0.9750 on that same encoding.

The blocking rule was removed before any arm ran, and the amendment records **two** grounds, both of which
belong in the account. The principled one: it reinstated as a precondition the exact dependency the DESIGN
gate had called fatal and removed from the bar, the experimenter's own construction skill deciding the
outcome, and moving a dependency from the threshold to the gate does not remove it. The outcome one: a pilot
had already measured **arm S at 0.4875 held-out after 3,000 evaluations, with a positive damage margin, while
the construction scored 0.0000**. That second ground means the redefined IF-1 conjunction (the construction
failed AND no arm beat its own random null) was KNOWN to be quiet at the moment it was redefined. Both grounds
are in the pre-registration's dated amendment and in the runner's D9 note, and giving only the principled one
would flatter the amendment.

**The accounting the pre-registration required, in full, because it is thin.** An attempt was defined as one
edit to the gains or one topology change followed by one full evaluation on the 30 calibration starts, with
the attempt count and the full calibration trajectory to go into the raw feed:

- **attempts made: 1**, the single fixed gains map labelled ATTEMPT 1. `arm_c/1` holds no attempt loop, so a
  second attempt would have been a source edit.
- **calibration trajectory: ONE POINT**, 0.0000. There is no trajectory, and none was invented.
- **topologies tried: 1 of the 2 the rule allows**, `[17,5]` only. After defect fix D1, `arm_c_weights/1`
  REFUSES `[17,12,5]` rather than silently zero-filling it, so taking the pre-registered fallback would
  itself have needed a source edit.
- **stop rule exercised: NO**, and neither branch was reachable: the calibration rate never reached `B`, and
  1 attempt is not 40. Construction stopped because the experimenter stopped.
- **further attempts run for the record: 0**, deliberately. Arm C now gates nothing, and iterating a
  construction against an already-known CLEARED outcome is calibration after the fact.

So the requirement is met in the only honest way still available, by recording that the count is 1 and that
no trajectory exists. Expressibility is a property of the network class and an evolved champion beating the
floor bot establishes it a fortiori. What is LOST is any claim about how hard this encoding is to hand-build,
and that claim is made nowhere.

## Two observables that are quiet but real

**The train-side instrument is at ceiling, and there is a real generalisation failure behind it.** `trainW` is
1.0000 for all 40 champions, so it identifies nobody and IF-8 has no resolution. Applied per seed instead of
to the median champion, IF-8's own conjunction fires on 3 of 40 (arm S 2011 and 2015, arm L 2007), and arm S
2009 clears `B` by a single match of 160 (92 wins against a bar of 91.968). In the fitness's own floored
units, gun rung, train against held out, the gap is 52.80 to 67.61 for the six low-mode arm S seeds against
5.28 to 18.41 for the thirteen kill-mode seeds, and the low mode's held-out floored margin is NEGATIVE, -3.62
to -27.63, against a training margin of +39.97 to +50.89. The secondary endpoint has the same shape: five of
twenty arm S champions have a negative held-out damage margin (-1.49, -3.08, -5.50, -1.47, -15.89) while the
arm's median is +70.98, so "the champion out-damages the floor bot" is true of the median and false of a
quarter of the seeds.

**Ladder inversion is an arm D phenomenon, and `inverted/1` does not check the rammer.** Seven of forty
champions beat `predictive_gun` while LOSING a lower rung, and **all seven are arm D** (2001, 2003, 2004,
2006, 2007, 2008, 2009). Under the run's own per-seed relevance reading (W below `R_line` on a lower rung) it
is eight of forty, adding 2010, still all arm D; arms S and L are 0 of 30 under every reading. IF-10 is quiet
on arm D for a bad reason: it reads one median champion, and the predicate is
`lists:member(K, [sitting_duck, spinner]) andalso L > W`, so it never looks at the rammer, and arm D's median
champion, seed 2007, loses the RAMMER 0.36875 to 0.63125. Widening that member list to the four lower rungs
flips IF-10 loud on arm D with no change of criterion, no new threshold and no re-run, which makes the
narrowness a **defect** rather than a scoping note. Two further grounds: five of ten arm D champions satisfy
even the duck-or-spinner predicate while the median draw lands on one that does not; and `L > W` is
draw-blind, so arm D seed 2004 goes 0.0125 W / 0.00625 L / 0.98125 D against the SITTING DUCK, a champion
that cannot kill a stationary target inside the turn cap, and passes on a technicality. Four of ten arm D
champions have a lower rung on which draws are the majority outcome.

Read positively, this is the trade arm D was run to expose. It is MORE reliable on the graded rung than arm S
(10 of 10 in the kill mode against 13 of 20, minimum W 0.8625) and has lost general competence to get there;
eight of its ten champions sit in a `circle_strafer` band, strictly between 0.875 and 0.98125, that is empty
across all thirty full-ladder champions. Removing the curriculum moves the search into a region ladder-trained
evolution never visits.

## Champion-versus-champion is out of scope, and the probe that looked signs nothing

Everything above scores champions against SCRIPTED opponents. An exploratory cross-play probe played the 20
arm S champions against one another (80 held-out starts, 190 pairs, 160 matches per cell, 30,400 matches). It
is unregistered, self-calibrated, and it lives OUTSIDE this insight, in
**`066-note-crossplay-intransitivity-UNSIGNED.md`**, over its records
`exp066_crossplay.txt` and `exp066_crossplay_null_audit.txt`. **It signs nothing and no claim here rests on
it.** In one sentence: it supports only that non-zero intransitivity EXISTS in that matrix (12 unordered
cyclic triangles of 1,140 at band 0.15 in which every edge exceeds 0.15, so at least 12 flipped matches of
separation on each edge), and it supports no comparison whatever with insight 057's zero or with a coin-flip
tournament, because at 057's own n this matrix reproduces exactly zero in 64 of 200 ten-champion subsamples,
and against the only null matched to the observed edge structure the matrix is FAR MORE transitive than
chance (18 observed cycles at band 0.10 against a null median of 151).

The note also carries the three corrections a CLAIM gate forced on the pre-gate reading of this probe, which
matter because that reading was briefly in a headline. The "100 triples" was a 6-start artifact, reproduced
exactly at 6 starts and 12 matches per cell, where one flipped match crossed the band and the 0.10 and 0.15
bands were literally the same test; at 80 starts the count is 28 ordered candidates and 18 true cycles. The
"zero draws" came from a 4-champion corner: over the matrix it is 472 of 30,400. And all three baselines were
wrong, including the record's own band-matched null, which doubles its synthetic margins and therefore reads a
band-0.05 row at band 0.10; correcting that flips the naive comparison's sign, which is why the conditioned
orientation null is the one that answers the question.

**Verdict:** confirmed (floor CLEARED at 0.9750, no modifier, IF-12 recomputed and quiet) + confirmed, and
PRE-COMMITTED (a 90-parameter linear map over this engineered encoding suffices) + refuted (this document's
own hypothesis that arm S would reach PARTIAL with IF-7 cap-dominated) + method (arm C demoted from gate to
diagnostic BEFORE the run, on two recorded grounds; a CLAIM gate then forced the dropped IF-12 column and the
arm C attempt accounting into the record) · **Date:** 2026-07-30 (arms run 2026-07-29)
**Programme:** 7 (Coevolution) x the Robo Rumble front, phase 0, the kill gate 0a/0b sequence and the unnumbered finding that follows them. Report as a competence-floor
existence result for THIS engine, THIS encoding and THIS scripted opponent, and as the removal of the search
under-convergence confound that closed the Flatland front. Engine pin
`a5e8bcfc5646827e9be49a9629f8a6a9678c814b`.

## Caveats (pre-committed and honest scope)

- **Scripted opponents only.** Every threshold reads against `predictive_gun`, a deterministic scripted bot.
  Nothing here bears on champion-versus-champion competence.
- **One optimiser for the positive.** `sep_cma_es` only, which is correct for an existence claim and would
  not be for a negative. Arm M was correctly not run.
- **The floor is bot-specific by construction**, and narrower than "non-trivial evasion": the win is a damage
  exchange at a range where the opponent halves its own gun power. "Cleared the floor" is not "generalises to
  unseen opponents", which is deferred with its hazard named.
- **The engine is deterministic and the starts are fixed**, so train and test come from one generator and
  nothing here tests robustness to opponent-side perturbation. The pre-registered next rung if memorisation
  is suspected is the stochastic-start variant, not more budget, and IF-8 as built cannot raise that
  suspicion.
- **The controller cannot see bullets and does not predict.** Channels 9 to 14 report the contact's estimated
  position NOW. Any claim that the champion "learned to track" or "learned to handle intermittent
  observation" is unavailable to this front, by pre-registration.
- **Arm C's 0.0000 is a fact about ONE construction**, with no trajectory and an unexercised stop rule, not a
  measured bound on hand construction.
- **The bimodality, the policy characterisation and the cross-play matrix are all POST HOC and unregistered.**
  They are persisted and reproducible; they are not pre-committed measurements and they sign nothing.

## Two defects found by running

Both would have produced a wrong signed result, and neither is a method contribution: the first is a standing
rule complied with late.

1. **The pre-registered self-check was unimplementable, and the code as written checked nothing.** It required
   the 50,000 checkpoint to equal the ES-returned best GENOME; asserting that raised on the first seed of the
   first arm. The collector keeps the first genome reaching the maximum across every evaluation,
   `sep_cma_es` keeps the first across generation tops only, the ladder fitness is a coarse count over six
   training starts, and on a tie the two legitimately hold different genomes of equal fitness. The check is
   now equality of FITNESS, strict in both directions. Before the fix the code compared a collector field
   with itself, so the stated check was true by construction and would have reported success forever.
2. **Arm C blocked the experiment**, covered above. Under the original rule this front would have signed
   UNGRADEABLE against a working encoding.

Two further defects were in the RECORD rather than the arithmetic and were found by a CLAIM gate on the draft
of this insight: the `won_opp_shots` column that IF-12 reads was computed and then dropped by the per-seed
emit (fixed as D10, values recovered in the addendum), and the first cross-play pass persisted nothing at all,
so the numbers it produced existed on no disk. In this corpus the signed insight plus the persisted feed IS the
record, which is what made those two unsignable however true they were.

## Reproduce

Runner: `faber-programmes/experiments/exp066_single_population_floor_tests.erl`, engine pin
`a5e8bcfc5646827e9be49a9629f8a6a9678c814b`. `gates()` runs the seven instrument checks,
including a recomputation of `robo_match_tests`' golden match vector `DFCD8106…B3895E88`, which proves
`robo_sim`, `robo_net`, `robo_gauntlet` and `robo_match` are untouched. `constants()` measures and freezes the
thresholds; `run()` enforces the gates and runs the arms; `addendum()` recomputes the recovered columns from
the champion archive; `crossplay()` runs the exploratory probe and now writes a file. The archived as-run copy
of the runner does NOT contain `addendum/1` or the persisting `crossplay/1`; the amended copy in
`experiments/` does, and no arm was re-run. `experiments/` builds under `rebar3 as test compile` only.

Archive: `faber-programmes/programmes/p7_coevolution/exp066_competence_floor/` (pre-registration, as-run
runner, feed, three champion sets, four probe records). Every number in this insight comes from one of:

| file | what it carries |
|---|---|
| `insights/066-raw-competence-floor.txt` (= archived `exp066_floor_feed.txt`, byte-identical) | all thresholds and constants, arm C, every per-seed line, rung profiles, checkpoints, flags and verdicts (lines 1 to 483, as run, unchanged); the append-only 2026-07-30 addendum with the recovered `won_opp_shots` column and the arm C attempt accounting (lines 486 to 573) |
| `exp066_single_population_floor.md` | the 17 channels and the three-frame rationale, the arm C stop rule, the dated pre-run amendment recording BOTH grounds and the pilot's 0.4875, and the hypothesis that pre-commits the linear-capacity reading |
| `exp066_two_attractors_probe.txt` | the 13/1/6 split and gaps, the parity structure of the start set, the outcome cross-tabulation and Hamming distances, match shape by mode, closing distance, frontier margins and floored generalisation gaps, self-destruction counts, checkpoint separation, the arm counts with Fisher p, and the calibration-start test |
| `exp066_policy_probe.txt` | the bullet-walk self-check against engine damage credits, the constant-velocity counterfactual, reversal rates, shot powers and hit rates, the standoff/brawl table, and the range histograms |
| `exp066_crossplay.txt` and `exp066_crossplay_null_audit.txt`, read through `insights/066-note-crossplay-intransitivity-UNSIGNED.md` | the unsigned cross-play matrix, its granularity and draw share, the as-run 6-start reproduction, the n-matched subsample, and the null audit that inverts the naive null comparison. Cited here only to say what is NOT claimed |

Provenance of the probes: each reads the runner's own compiled beam through `debug_info`, renames the module
and loads it from memory, so the pilot encoder, the start generator and the match loop are the archived code
and not a reimplementation. Each probe recomputes feed columns for a subset of seeds and prints both values
side by side; all agree to the digit. Probe scripts: `faber-programmes/scripts/exp066_probe_two_attractors.escript`,
`exp066_policy_probe.sh`, `exp066_probe_inversions_and_gaps.escript`, `exp066_verify_crossplay.escript`,
`exp066_verify_null_scaling.escript`, `exp066_crossplay_null_audit.escript`.

## What this buys (and the next rung)

Per the plan, only CLEARED unlocks phase 1. The cycling question is now askable, and an absence of cycling
from here is a statement about the SUBSTRATE rather than about the optimiser: that is the search
under-convergence confound that closed the Flatland front, and it is now closed for this front rather than
assumed away.

Phase 1's design problem is sharper than the plan's three paragraphs allow, and the post-hoc probes, which
sign nothing, hand it four concrete design notes rather than a result:

1. **The seed pool is bimodal and the mode is invisible in the column that looks like it should show it.**
   `trainW` is 1.0000 for every champion. Frontier margin, shots per match, turns per match and the tenth
   percentile of closing distance all separate the modes, and the last is disjoint between them. Whichever
   mode phase 1 draws from should be a recorded decision.
2. **Do not reuse the floor gate's ordering as a seeding filter.** The gate certifies competence against ONE
   opponent. In the unsigned cross-play matrix its ordering of these same champions is roughly orthogonal to
   the ordering they impose on each other (Spearman rho -0.1451), so "take the best floor performers" is not
   a neutral choice. This is a warning about a selection rule, not a finding about the substrate.
3. **Champion aim is fitted to one trajectory family.** A 0.574 hit rate with no lead solver, against an
   opponent whose movement is identical in every start, has no support against an opponent that moves
   differently. That is the largest risk to reading any phase 1 matrix as a fact about the substrate.
4. **Two flag fixes and one free recovery before the next runner**, all emit-and-predicate changes of the
   same kind as D10 and none of them a re-run. Widen `inverted/1` to the four lower rungs, add a draw-parked
   clause, and report IF-10 per seed with a count rather than only on the median champion. Replace or rebuild
   IF-8, which cannot function while `trainW` saturates on 12 matches. And keep the `L` component that
   `scripted_null/1` currently discards: it is the missing third leg of a candidate intransitive triple that
   already sits inside the pre-registered arms (arm D seed 2004 beats `predictive_gun` at 0.9625 while going
   0.0125 W / 0.98125 D against the sitting duck), which would put a REGISTERED intransitivity anchor in the
   feed beside the exploratory probe.

## APPENDED CORRECTION AND POINTER, 2026-07-30

Everything above is unchanged. The primary verdict is untouched: the floor is CLEARED at a median
held-out 0.9750 against a pre-registered 0.5748, `verdict/2` was not modified, and `gates/0` still
passes all seven instrument checks with `B` unchanged. What follows is the outcome of the four
flag-and-record fixes the section above calls for, plus one **refutation of a claim made in this
document**, which is the reason this section exists rather than a pointer alone.

### A claim in this document is REFUTED

This document's final section says: keep the `L` component `scripted_null/1` discards, because "it
is the missing third leg of a candidate intransitive triple that already sits inside the
pre-registered arms (arm D seed 2004 beats `predictive_gun` at 0.9625 while going 0.0125 W /
0.98125 D against the sitting duck)."

The recovery was done and **that candidate does not close.** Against arm D seed 2004 the sitting
duck wins 1 of 160 and draws 157, so under this experiment's own convention, draws count as not
beating, the duck does NOT beat 2004 and the leg fails. The number this document asked for is the
number that refuted the triple it was asked for.

What the recovery DID settle is the leg that was genuinely invisible. A rung win rate of 0.0 is
consistent with 160 losses and with 160 draws, so the as-run feed could not say whether the floor
bot beats a lower rung or merely never loses to it. Recovered, the floor bot beats all four:
sitting duck 160 of 160, spinner 121 wins and 39 draws, rammer 158, circle strafer 160.

### Cyclic triples do exist inside the pre-registered arms, and three of five are not contests

Searching all 14,190 triples over the 45 objects under one stated relation (A beats B iff
`W(A,B) > 0.5`, draws not beating), 13 are cyclic, 5 of them over pairs the pre-registered run
already measured. All 13 run through an arm D champion; arms S and L contribute none.

**Three of the five have a middle leg that cannot deal damage.** The sitting duck "does nothing at
all" and the spinner has NO GUN (`robo_gauntlet` lines 14 and 232), so "sitting duck beats d2008 at
0.66875" and "spinner beats d2001 at 0.78125" are the champion **killing itself**, not losing a
fight. Those three are self-destruction artifacts and must not be read as strategic
non-transitivity. The two that survive the objection both run through the **rammer**, which can
deal damage: `predictive_gun` beats rammer 158 of 160, rammer beats d2003 at 0.70625 and d2007 at
0.63125, and both champions beat `predictive_gun`.

Two scope corrections travel with that. The feed addendum's headline wording, "A PREREGISTERED
CYCLIC TRIPLE EXISTS", is tighter than the analysis supports and is now in an append-only file: the
**pairs** are pre-registered measurements, while the relation, the 45-object enumeration and the
notion of a cycle were all chosen post hoc with the numbers on screen. And because arm D trained on
the floor rung alone, it never saw the rung that beats it, so this is a statement about the
**curriculum**, not about the arena. It is the observable IF-10 was written to catch.

### The four fixes, and where each is recorded

| fix | outcome | record |
|---|---|---|
| `inverted/1` widened to four lower rungs, draw-parked clause, per-seed count | arm D goes 5 of 10 to **8 of 10**; the median champion, seed 2007, now FIRES on the rammer where it was quiet. Arms S and L stay 0 of 30 under both predicates, so the widening manufactures nothing. **This document's advance prediction that widening flips IF-10 loud on arm D HELD.** Seed 2010 fires only on the new draw-parked clause. | `exp066_flag_fixes.txt` |
| IF-8's function replaced | **IF-8 itself remains UNTESTABLE as pre-registered** and that stands permanently; `train_w` is 1.0000 for 40 of 40 on a 12-match split. The replacement is a **NEW POST-HOC** diagnostic over the honest three-way split, train 12 / calibration 60 / held out 160, the calibration starts never having been used to measure any champion. Evaluating archived champions on them is match replay, not an arm re-run. | `exp066_flag_fixes.txt` |
| `scripted_null/1` returns `{Kind, W, L, D}` | above | `exp066_recovered_rates_and_null_fix.txt` |
| the mis-scaled synthetic null | fixed at the source, in the units: `xp_from_wins/2` stores the two win rates of a synthetic cell, which is what the observed matrix stores, so one differencing operator is correct for both. No compensating factor at any call site. The as-run construction is kept verbatim so both columns come off the same draws, and the factor-of-two band halving is printed as an identity rather than asserted. **The corrected null is still NOT conditioned on observed edge decisiveness, so it remains unusable as the reference**; fixing the arithmetic did not make it the right null. | `exp066_recovered_rates_and_null_fix.txt` |

Two disclosures about this work package's own instructions, recorded because they were caught by
the agents rather than by the author. The acceptance figures quoted for the null fix were
misattributed to `exp066_verify_null_scaling.escript`; they are in fact the band-0.10 corrected row
of `exp066_crossplay_null_audit.txt`, drawn at a different seed. Nothing was adjusted to match them.
And `exp066_crossplay.txt` still carries its mis-scaled null block, deliberately: rewriting it would
destroy the evidence of the defect the audit quotes.

### The within-tier recount, and its own conclusion refuted

The unsigned cross-play note's first owed computation is done: `exp066_within_tier_recount.txt`,
independently reproduced number for number in `exp066_within_tier_verify.txt`. Inside the
13-champion kill mode tier alone the cycle count is 8 / 4 / 4 against 49 / 18 / 12 over the full
matrix, and most of the full matrix's cycles span the tier boundary.

**The recount's reading of its own result is refuted**, and by something more interesting. Every
all-kill cycle at every band contains seed 2003 or seed 2013, the kill tier's long-standoff
behavioural outliers. Remove those two and the count is **zero at all three bands**
(`exp066_residue_and_inv0.txt` section B). So partitioning on competence was not sufficient: the
residue tracks **regime** boundaries, not competence boundaries, which is what the unsigned note
predicted in advance and what the recount claimed to have excluded. Both corrections are stated in
the recount record itself.

One counting rule falls out of it and is now binding on the next rung. The recount's band-0.10
decisive-edge and cyclable-triple counts are one edge high because a float band test can admit an
edge whose margin is exactly the band, and 0.10 is exactly 16/160. **Count integers.** The cycle
counts are unaffected.

Nothing in this section is signed. It records implemented fixes, one refuted claim of this
document's own, and pointers. The probes it draws on remain exploratory and unregistered.
