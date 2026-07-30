# 066 NOTE [UNSIGNED, EXPLORATORY] — cross-play intransitivity among the EXP-066 arm S champions: the 6-start "100 triples" was granularity noise, and against the only properly conditioned null the matrix is FAR MORE transitive than chance

**THIS IS NOT A SIGNED INSIGHT. It signs nothing, it establishes nothing, and nothing in the corpus
may cite it as a result.** It is an exploratory, unregistered, self-calibrated probe, written down
here because a CLAIM gate returned DO-NOT-SIGN on a draft of insight 066 that carried this probe in
its headline. The probe does not belong in the headline of a signed insight, so it lives here
instead, with its defects attached.

- **Status:** exploratory, post-hoc, not pre-registered. Its counter convention, its bands and its
  nulls were all chosen by the same person who ran it, after seeing the arms' outcome.
- **What it does not touch:** EXP-066's primary result. Arm S CLEARED the competence floor at a
  median held-out win rate of 0.9750 against a pre-registered bar of 0.5748, and that verdict is
  earned, independently recomputed, and untouched by everything below. This note is about a probe
  bolted on afterwards, not about the gate.
- **Date of this note:** 2026-07-30. Engine pin `a5e8bcfc5646827e9be49a9629f8a6a9678c814b`; no arm
  was re-run and no genome was modified to produce any number here.

## What would have to happen for any of this to become signable

All four, and none of them is satisfied today.

1. **Pre-registration before the matrix is seen.** The counter, the bands, the cell size and the
   null must be fixed in a written document before the champions are played, because every one of
   them was chosen here with the answer already on screen. A band sweep chosen after the fact is not
   a robustness check, it is a search.
2. **A null argued rather than defaulted.** The count is meaningless except against a reference, and
   this probe carries three references, none of which is matched to the observed data. The section
   "The nulls, and why all three in the record are unusable" below is the whole problem. Whichever
   null a future rung registers, it has to be justified against the alternatives in advance.
3. **A population, not a by-product.** Twenty champions from twenty independent runs of one arm at
   one budget under one fitness in one encoding, which never met each other during training, is not
   a coevolutionary population. Nothing about coevolution can be read off it.
4. **A registered anchor that does not need this matrix at all.** EXP-066's own feed contains a
   candidate 3-cycle inside the pre-registered arms on the pre-registered 80 held-out starts (arm D
   seed 2004 beats `predictive_gun` at 0.9625 while going 0.0125 W against the sitting duck), and
   its third leg is missing only because `scripted_null/1` keeps `win_rate` and discards the `L`
   component of `rates/1`. Recovering that one discarded number would put a registered intransitive
   triple in the record beside this unregistered probe. That is the cheap, honest route to a signable
   intransitivity claim and it does not run through this note.

## The result

**The cyclic pockets did not evaporate at 80 starts, but they shrank by a factor of 3.6 on the
draft's own counter (100 ordered tuples down to 28, and 73 true cycles down to 18, at band 0.10), and
every comparative reading the draft built on them is dead.**

Two separate reversals, and they are independent of each other.

**First, the earlier 6-start number was noise.** The draft reported 100 intransitive triples at band
0.10 and decisiveness on 170 of 190 pairs. Replaying the archived champions at 6 held-out starts
reproduces exactly 100 and exactly 170, which is how the configuration was recovered (the first pass
persisted nothing, so it could not be recovered by reading). At 6 starts a cell holds 12 matches, a
margin moves in steps of 1/6, and **one flipped match moves a margin by 0.167, which jumps clean
across the 0.10 band the counter reads.** The same 20 champions at 80 starts give 28 ordered tuples
and 18 true cycles at that band. The band sweep was also vacuous at that cell size: no representable
margin lies between 0.10 and 0.15, so two of the three bands were literally the same test, and the
band sweep is the only thing that makes this counter robust to noise at all.

> **A NOTE ON CITING "THE DRAFT". The draft is not on disk and was never committed**, so its
> exact wording cannot be checked by a reader and is quoted here from the working session only.
> What IS verifiable is every NUMBER attributed to it, because the persisted record reproduces
> them: `exp066_crossplay.txt`'s as-run reproduction section returns ordered 100, cycles 73 and
> 170 decisive edges at 6 starts and 12 matches per cell, exactly the figures the draft carried,
> and the 452 falls inside the persisted sign-only range {341, 498}. Read the draft references
> below as pointing at that reproduction rather than at a document you can open. A record check
> flagged this and it is disclosed rather than quietly dropped.

**Second, and worse, all three of the draft's baselines were wrong.** The draft calibrated "100"
against "0 for the bare grid" and "452 for a random tournament". The 100 was a 6-start artifact. The
452 was a single draw from a null whose analytic mean is 427.5 and which is not band-matched to
anything. The 0 is a count at n=10 that this very matrix reproduces in 64 of 200 random ten-champion
draws. And the record's own match-level null, the one built to be band-matched, is mis-scaled by a
factor of two in a way that flips the sign of the comparison when corrected.

**What survives.** At band 0.15 there are 12 unordered cyclic triangles of 1,140, every edge of which
exceeds 0.15, meaning at least 12 flipped matches of separation on each of the three edges. Those are
not one-match artifacts. **Non-zero intransitivity exists in this substrate.** What does not survive
is every comparative claim attached to it, including "genuine cycles exist where the previous
substrate produced none" and "roughly a fifth of the coin-flip rate".

> **AMENDED 2026-07-30, and the surviving sentence is now conditional.** The within-tier recount
> below localises all 12: every one contains a champion from a long-standoff behavioural regime, and
> over the 11 champions that remain when the two long-standoff outliers are dropped the count is
> **zero at all three bands**. So "non-zero intransitivity exists in this substrate" holds as
> written, and the honest form of it is narrower: **intransitivity here appears only where two
> different behavioural regimes meet, and not among champions of one regime.** Two further
> qualifications from the same reads: half the band-0.15 residue clears the band by 0.00625, which
> is half of one flipped match out of 30,400, and the four cycles at bands 0.10 and 0.15 are not
> four independent structures but hang on two shared edges, (2001,2013) and (2003,2020).

## Full configuration

The earlier pass's configuration was unrecoverable, which was one of the gate's findings, so this is
stated completely.

| quantity | value |
|---|---|
| champions | 20, arm S, seeds 2001-2020, read from `exp066_champions_s.eterm` |
| topology / optimiser / budget | `[17,12,5]`, 281 parameters, `sep_cma_es`, 50,000 evaluations per seed |
| held-out starts | 80 (all of them; the pre-registered held-out set) |
| seats | both, every start, so seat advantage cancels |
| matches per cell | 160 |
| pairs scored | 190 (the `I<J` half) |
| total matches | 30,400 |
| ordered candidate tuples | 3,420 |
| unordered triples | 1,140 |
| cell definition | `Score(I,J)` = I's win rate against J over both seats at every start; diagonal 0.0; `margin(I,J) = W(I,J) - W(J,I)` |
| win definition | opponent tank DEAD and subject tank ALIVE at match end; draws count as not beating |

**The half-matrix is licensed, not assumed.** A seat-symmetry self-check runs first, on three pairs,
and errors out if it fails: `{sym,1,2,true}`, `{sym,1,3,true}`, `{sym,1,4,true}`. The engine is
deterministic, so the two games behind cell `{J,I}` are byte-identical to the two behind `{I,J}` and
differ only in which side reports; `W(J,I)` is therefore `L(I,J)` exactly. That halves 60,800 matches
to 30,400.

**As-run reproduction of the earlier pass**, now in the record: 6 starts, 12 matches per cell, 2,280
matches. Band 0.05 gives 120 ordered / 84 cycles / 174 decisive; bands 0.10 and 0.15 both give 100
ordered / 73 cycles / 170 decisive.

## Granularity and draws, so a reader can judge whether an edge is a one-match artifact

| quantity | at 80 starts | at 6 starts (the earlier pass) |
|---|---|---|
| matches per cell | 160 | 12 |
| win-rate step | 0.00625 | 0.0833 |
| one flipped match moves a margin by | 0.0125 | 0.167 |
| flipped matches needed to cross the 0.10 band | 8 | 1 |
| draws, whole matrix | 472 of 30,400 = 0.01553 | 38 of 2,280 = 0.01667 |

**The draft's "zero draws" is false at both configurations.** That zero came from a 4-champion,
4-start corner of the matrix and was quoted as if it covered the matrix.

Edge margins over the whole matrix: minimum absolute margin 0.0, maximum 1.0, median 0.35625, signed
spread from -1.0 to +0.9875. Distribution of absolute margin: 21 edges in 0.000-0.050, 17 in
0.050-0.100, 11 in 0.100-0.150, and 141 in 0.150-1.000. So most edges are far from any band, and the
band is not swallowing the signal.

## The two counts, at all three bands

`ordered_exp057` is exp057's counter character for character, over ordered tuples `(A,X,C)` with
`A<X`. It is **not a cycle count**: one cyclic triangle `p<q<r` contributes twice when the cycle runs
`p→q→r→p` (both rotations `(p,q,r)` and `(q,r,p)` satisfy `A<X`) and once when it runs `p→r→q→p` (only
`(p,r,q)` does). So the true unordered cycle count lies between half and all of the ordered count,
and the draft's "100 triples" was somewhere between 50 and 100 cycles without saying so.

| band | ordered (exp057 counter) | true unordered cycles | forward | backward | decisive edges |
|---|---|---|---|---|---|
| 0.05 | 73 | **49** | 24 | 25 | 169 of 190 |
| 0.10 | 28 | **18** | 10 | 8 | 152 of 190 |
| 0.15 | 18 | **12** | 6 | 6 | 141 of 190 |

The bridging identity `ordered = 2 x forward + backward` is **checked** at every band in the record
rather than asserted: 2(24)+25 = 73, 2(10)+8 = 28, 2(6)+6 = 18.

**Independently re-derived.** `scripts/exp066_verify_crossplay.escript` re-parses the persisted term,
takes only the win-rate matrix out of it, and recounts with code sharing nothing with the runner:
`{cycles, ordered, decisive}` = `{49,73,169}` / `{18,28,152}` / `{12,18,141}`, agreeing at all three
bands. The record re-derives its own counts.

## The nulls, and why all three in the record are unusable

This is the part that kills the draft's reading, and it is a defect in the reference rather than in
the arithmetic. Audited by `scripts/exp066_crossplay_null_audit.escript`, output persisted at
`programmes/p7_coevolution/exp066_competence_floor/exp066_crossplay_null_audit.txt`.

**Null 1, analytic.** For a tournament whose every edge is decisive and independently oriented by a
fair coin, an unordered triple is cyclic with probability 2/8, so at n=20 the expectation is
`C(20,3)/4` = **285.0 cycles** and `3 x C(20,3)/8` = **427.5 ordered tuples**, exactly, at every band
the edges clear. The draft's "452" is one draw from this distribution.

**Null 2, sign-only, empirical, 200 draws.** The same model sampled: ordered median 425.0, range
{341,498}; cycles median 285.5, range {237,318}. Band-independent, because every edge is decisive by
construction. This confirms the analytic value and locates the draft's 452 inside its ordinary
spread. **It is not band-matched to anything**, so comparing a banded count against it is a category
error.

**Null 3, match-level, empirical, 200 draws, 160 matches per cell.** Built to be the honest banded
reference: coin-flip play over the real number of matches per cell, so a margin is `2K/M - 1` and
most edges are *not* decisive at a 0.10 band. As recorded:

| band | ordered median (range) | cycles median (range) |
|---|---|---|
| 0.05 | 175.0 {93,240} | 120.0 {77,158} |
| 0.10 | 84.0 {35,141} | 55.0 {26,93} |
| 0.15 | 12.0 {1,35} | 8.0 {1,24} |

Read against this, the observed 28 ordered at band 0.10 sits below the lowest of 200 coin-flip draws
(35), which is the reading the instrument phase reported: markedly more transitive than chance.

**That reading does not hold, because this null is mis-scaled by a factor of two.** The synthetic
nulls are built by `xp_from_pairs/2`, which stores a margin `V` at `{I,J}` and `-V` at `{J,I}`. They
are then counted with `xp_mg/1`, which is a *win-rate* differencing operator and returns
`V - (-V) = 2V`. The observed matrix holds win rates and is differenced correctly. So **every
synthetic margin is double its intended size and the band is effectively halved: the record's
match-level row at band 0.10 is a band-0.05 row.** Harmless for the sign-only null, where `±2` clears
every band either way; decisive for the match-level null, which exists precisely to make most edges
indecisive at the band. Reproducing the runner's construction and the corrected one on the same draws
confirms the exact halving, and the corrected column at band 0.10 gives ordered median 5.0 {0,15} and
cycles median 3.0 {0,10}. **Against the corrected version of its own null the observed 28 is far
ABOVE chance, not below.** Two readings, opposite signs, same model.

**Neither reading is usable, because that null is also not conditioned.** A fair-coin-per-match null
describes 20 *equally strong* players, so most of its edges are indecisive: 44 of 190 at band 0.10
once the scale is fixed, against **152 of 190 observed**. A cyclic triple needs three decisive edges,
so a null supplying under a third as many cannot bound the observed count in either direction. It
under-supplies exactly the ingredient the count consumes.

**Null 4, the orientation null, which is the one the record lacks.** Keep every observed absolute
margin exactly as measured, edge for edge, so the decisive/indecisive structure at every band is
preserved bit for bit, and randomise only the *signs*. That asks the one question worth asking: given
edges this separated, is the *ordering* more or less cyclic than chance? It has an exact closed form,
because for a triple with all three edges decisive the three signs are independent fair coins and 2
of 8 assignments are cyclic, so the expectation is (all-three-decisive triples)/4.

| band | all-three-decisive triples | expected cycles (exact) | orientation null, 200 draws, median (range) | **observed** |
|---|---|---|---|---|
| 0.05 | 802 of 1,140 | 200.50 | 202.0 {164,222} | **49** |
| 0.10 | 604 of 1,140 | 151.00 | 151.0 {115,172} | **18** |
| 0.15 | 487 of 1,140 | 121.75 | 122.0 {97,145} | **12** |

The simulation and the closed form agree to within sampling error at every band, and the null's
decisive-edge count equals the observed value exactly (169, 152, 141), which is what "matched" means
here. **The observed count is far below the lowest of 200 draws at every band.** Of the 604 triples
that *could* be cyclic at band 0.10, 18 are, which is 3.0% against the 25% a random ordering gives.

So the instrument phase's *direction* survives (this matrix is more transitive than chance) but for a
different reason than the one recorded, and its stated reference pointed the right way only because
two errors happened to compose. **The honest summary is that these 20 champions are very nearly
totally ordered by a single competence axis, with a small residue of genuine cyclic pockets.** That
axis is not their floor-bot competence: Spearman rho between held-out win rate against
`predictive_gun` and cross-play row mean is **-0.1451** (see
`exp066_two_attractors_probe.txt` section I, which reads the same persisted matrix).

## The n-matched subsample, which is the only number comparable to exp057's zero

exp057's zero was counted over 10 objects and 45 pairs. Drawing random 10-champion subsets of this
matrix and counting on 45 pairs is therefore the only like-for-like comparison available, 200 draws:

| band | ordered median (range) | draws with EXACTLY ZERO ordered | cycles median (range) |
|---|---|---|---|
| 0.05 | 6.0 {0,27} | **31 of 200** | 4.0 {0,18} |
| 0.10 | 2.0 {0,16} | **64 of 200** | 2.0 {0,9} |
| 0.15 | 1.0 {0,10} | **86 of 200** | 1.0 {0,6} |

**At exp057's own n, this matrix reproduces exp057's zero about a third of the time at band 0.10 and
43% of the time at band 0.15.** So the draft's sentence "genuine cycles exist where the previous
substrate produced none" is not supported by this probe at matched n. The two counts differ mostly
because one was taken over 9.5 times as many candidate tuples.

## The exp057 comparison, stated honestly

**The counter code is identical.** exp057's `Trip/1` and exp066's `xp_ordered/3` are the same
comprehension with the same `A < X, A =/= C, X =/= C` convention and the same strict `> B` band test.
That much of the draft's "scored with exp057's own arithmetic, so the reading is comparable" is true.

**The object sets are not comparable, in four separate ways.**

| | insight 057 | this probe |
|---|---|---|
| objects | 10 population checkpoints saved every 3 generations of **ONE coevolutionary run** | 20 **independent equal-budget champions**, one per 50,000-evaluation run |
| pairs | 45 | 190 |
| ordered candidates | **360** | **3,420** (9.5x) |
| unordered triples | 120 | 1,140 (9.5x) |
| the reported number | a **median** of per-run counts over 40 runs (two-bracket pass) or 60 runs (four-bracket pass) | a **single** count |
| cell | `Score(i,j)` = pursuer from gen i against evader from gen j, **cross-role**, 3 sampled individuals per side | symmetric same-role duel, the whole champion |
| decisive edges at band 0.10 | median 31 to 35 of 45 | 152 of 190 |

1. **exp057's object set is transitivity-biased by construction.** Ten checkpoints along one
   monotone trajectory are pre-ordered by generation. Insight 057's own headline finding is that
   later generations dominate earlier ones 24-29 to 0-1, so its objects were *already known* to lie
   on a near-total order before the triple counter was pointed at them. Twenty independent peers have
   no such ordering imposed on them. **A zero from the first set and a non-zero from the second is
   not a substrate difference; it is largely an object-set difference.**
2. **The count scale differs by 9.5x.** Comparing a raw count over 360 candidates with a raw count
   over 3,420 is not a comparison. The subsample table above is what a comparison looks like.
3. **exp057's zero is a median over runs**, so it is compatible with a non-zero mean: many runs at 0
   and a few at 1 or 2 give a median of 0. It is not a claim that no run cycled.
4. **The cells measure different things.** exp057's matrix is cross-role (a pursuer against an
   evader), so "generation i beats generation j" mixes two populations, which is legitimate as a
   CIAO-style dominance construction but is not the same object as a symmetric duel matrix.

Two things worth noting so a future citation does not inherit an error:

- **Decisiveness was comparable**, so the difference is not that one set had its edges swallowed by
  the band: exp057 reports 31 to 35 decisive of 45 at band 0.10 (0.69 to 0.78), this probe 152 of 190
  (0.80).
- **Insight 057's bracket count is internally inconsistent in the corpus.** Its signed title says
  "three speed brackets (m=14/13/12)"; its body reports a four-bracket n=60 pass at m=18/14/13/12 and
  says "no cycling at any of the four brackets"; `PLAN_ROBO_RUMBLE.md` says four. The draft of 066
  said four. One of these is wrong and it is not this note's job to decide which, but a citation
  should not silently pick a side.

## Honest scope

Everything below is a limit on this probe, not a caveat on EXP-066's gate.

- **20 champions, one arm, one budget, one fitness, one encoding.** Arm S only, `sep_cma_es` only,
  `[17,12,5]` only, 50,000 evaluations only, the five-rung ladder fitness only, the 17-channel
  pre-rotated encoder only.
- **They never met during training.** Each was evolved independently against scripted bots. **No
  coevolution has occurred anywhere in this probe.**
- **At most this speaks to whether the strategy space ADMITS intransitivity.** It says nothing
  whatsoever about whether coevolution produces cycling, which is phase 1's actual question.
- **The matrix mixes two competence tiers.** The 20 champions are not one population: 13 sit at
  held-out 0.9375 to 1.0000 against the floor bot, one (seed 2016) at 0.8000, and 6 at 0.4188 to
  0.6062, with an empty gap of 0.1938 between 0.6062 and 0.8000. The two tiers are behaviourally
  distinct, not differently-scored versions of one policy: the low tier closes to ram contact (tenth
  percentile of perceived range 6.2 to 13.3 whole units) and the high tier never does (143.7 to
  258.2). **A matrix containing two tiers can manufacture cycles at the tier boundary, which would be
  a training-outcome artifact rather than a fact about the strategy space.**
  **DONE 2026-07-30, and the answer goes further than this bullet expected.** See the new section
  "The within-tier recount, and why it moves the axis" below.
- **Determinism.** The engine, the opponents and the starts are all deterministic, so every cell is a
  fixed game. Nothing anywhere tests robustness to opponent-side perturbation.
- **Unregistered and self-calibrated throughout.** Bands, counter, cell size and nulls were all
  chosen after the arms ran, by the person who ran them.

## What phase 1 should take from this

1. **Do not cite any number in this note as a precondition having been established.** The plan makes
   phase 1 conditional on the competence floor, not on this matrix, and the floor is cleared. Phase 1
   is unlocked either way. Nothing here should be used to argue that phase 1 is *more likely* to find
   cycling.
2. **Register the null before the matrix exists.** This is the single largest lesson available.
   Reading the same 20 champions against three different nulls gave "a fifth of the coin-flip rate",
   "below the lowest of 200 draws", and "above the highest of 200 draws". The count was never the
   problem. **Whatever phase 1 measures, its null must be decisiveness-matched (the orientation null
   above, or something argued to be better) and it must be written down first.**
3. **Recount within a single competence tier.** The highest-value cheap check available. If the count
   over the 13 high-tier champions alone collapses toward zero, the reported intransitivity was
   between-tier and says nothing about the strategy space. If it survives, the claim is considerably
   stronger than it currently reads. Either way phase 1 should record which tier each seeded champion
   came from, using perceived closing range or margin against `circle_strafer` as the classifier,
   because held-out `trainW` cannot tell them apart (it reads 1.0000 for all 40 champions in all
   three arms and identifies nobody).
4. **Tabulate cross-play cells by policy regime, not only by seed.** Within the high tier there are
   at least three standoff regimes (tight orbit at 182.7-198.3 units, mid orbit at 205.6-214.6, long standoff
   at 294-308) and the low tier brawls at 114-129. A duel between two range-locked orbiters is a
   different game from a brawler against an orbiter, so **if a cycle exists at all it is most likely
   to be found between regimes rather than within one.** That is a prediction this note makes and
   cannot test.
5. **The design problem, which the plan's three paragraphs do not cover.** With the space almost
   entirely transitive and a small cyclic residue, phase 1 must distinguish **coevolution FINDING AND
   EXPLOITING the cyclic pockets** from **coevolution climbing the transitive backbone while the
   pockets sit there incidentally.** Those two produce very similar champion trajectories and very
   different conclusions. Distinguishing them is the experiment, and it needs a DESIGN gate before
   any runner is written. Concretely, the instruments that would separate them are: whether the
   population's occupied region of the matrix is *inside* the all-three-decisive cyclic triangles or
   outside them, and whether a champion that lost the throne ever regains it against a *later*
   opponent (a return, which the transitive-backbone story forbids and the pocket-exploitation story
   predicts).
6. **Do not seed phase 1 from arm D.** Not a cross-play finding, but it lands on the same decision:
   8 of 10 arm D champions fail EXP-066's own relevance line on a rung *below* the one they were
   trained against, and 8 of 10 occupy a `circle_strafer` band that is empty across all 30
   full-ladder champions. Cycling observed in a mixed population would be unattributable between
   substrate and curriculum.

## Reproduce

Run from the `faber-programmes` repository root. None of these loads or modifies a genome except
where stated, and no arm is re-run anywhere.

- **The matrix and all counts:** `experiments/exp066_single_population_floor_tests.erl`, function
  `crossplay/0`, amended 2026-07-30 after the CLAIM gate. `experiments/` is not built by
  `rebar3 compile`; use `rebar3 as test compile` and put
  `_build/test/lib/faber_programmes/experiments` on `-pa`. Random-driven parts (both empirical nulls,
  the subsampling) are seeded from `XP_SEED = 660`.
- **The persisted record:**
  `programmes/p7_coevolution/exp066_competence_floor/exp066_crossplay.txt`, 191 lines (190 human-readable plus the term),
  human-readable, tuples and lists only, with one machine-readable Erlang term at the foot.
- **Independent recount of the counts:** `scripts/exp066_verify_crossplay.escript`. Reads the
  persisted term, takes only the matrix, recounts with code sharing nothing with the runner.
- **The null audit in this note:** `scripts/exp066_crossplay_null_audit.escript`, output persisted at
  `programmes/p7_coevolution/exp066_competence_floor/exp066_crossplay_null_audit.txt`, seeded from
  661. Reads only the persisted matrix; loads no genome and replays no match.
- **The scaling defect on its own:** `scripts/exp066_verify_null_scaling.escript`, which runs the
  runner's own construction and the corrected one on the same draws and shows the exact band halving.
- **Tier and policy structure quoted above:**
  `programmes/p7_coevolution/exp066_competence_floor/exp066_two_attractors_probe.txt` (section I for
  the cross-play inversion and rho) and `exp066_policy_probe.txt` (closing range, regimes). Both are
  themselves exploratory and unregistered.

## Defects in this probe, listed so they are not rediscovered

1. **The first pass persisted nothing.** `crossplay/1` returned a map to a shell and wrote no file,
   so the numbers a draft insight quoted existed on no disk anywhere. Fixed: everything is written to
   `xp_out`.
2. **The run configuration was unrecoverable.** The default was 12 held-out starts, the draft said 6,
   nothing on disk said which. Recovered by reproduction (6 starts returns exactly 100 and exactly
   170), and the count is now written into the report.
3. **The edges were one flipped match wide**, and two of the three bands were the same test.
4. **"100 triples" was not 100 cycles.** Ordered and unordered counts are now both reported with the
   bridging identity checked.
5. **The random null was one synthetic draw** where an exact number exists.
6. **The exp057 comparison was not like for like**, and was presented as if it were.
7. **"Zero draws" was measured on a 4-champion, 4-start corner** and quoted as covering the matrix.
   The true share is 472 of 30,400.
8. **The match-level null is mis-scaled by a factor of two** (`xp_from_pairs/2` stores margins,
   `xp_mg/1` differences them again), so the record's band-0.10 null row is a band-0.05 row, and
   correcting it reverses the sign of the comparison. **FIXED IN THE RUNNER 2026-07-30**, at the
   source and in the units: `xp_from_wins/2` stores the two win rates of a synthetic cell, which is
   what the observed matrix stores, so one differencing operator is now correct for both. No
   compensating factor at any call site; the as-run construction is kept verbatim so both columns
   come off the same draws and the halving prints as an identity. Record:
   `programmes/p7_coevolution/exp066_competence_floor/exp066_recovered_rates_and_null_fix.txt`.
   Two things did NOT change. `exp066_crossplay.txt` still carries the mis-scaled block, on purpose,
   because rewriting it would destroy the evidence of the defect this list documents. And **the
   corrected null is still not conditioned on observed edge decisiveness, so it remains unusable as
   the reference** and defect 9 stands: fixing the arithmetic did not make it the right null.
9. **No null in the record is conditioned on the observed edge decisiveness.** The orientation null
   in this note is, and it is the reference a future rung should register. It is computed by a script
   in `scripts/`, not by the runner.
10. **The two-tier composition of the matrix is unaddressed.** ~~The within-tier recount is owed.~~
    **DONE 2026-07-30**, and it found that the tier axis was the wrong axis. See the section below.
11. **The band test was a FLOAT comparison** (added 2026-07-30). Every margin is a multiple of
    1/160 and the band 0.10 is exactly 16/160, so one edge sits exactly on the band and a strict `>`
    against a float band can admit it. The within-tier recount's band-0.10 decisive-edge and
    cyclable-triple counts are one edge high for this reason; its cycle counts are unaffected, and
    bands 0.05 and 0.15 are unaffected because no edge sits on either. The next rung counts
    integers: `2K - M > B*M`, where `B*M` is 8, 16 and 24 out of 160, is exact.

## The within-tier recount, and why it moves the axis

Added 2026-07-30. Records:
`programmes/p7_coevolution/exp066_competence_floor/exp066_within_tier_recount.txt` (independently
reproduced number for number in `exp066_within_tier_verify.txt`) and
`exp066_residue_and_inv0.txt` section B. Still exploratory, still unregistered, still signs nothing.

Inside the 13-champion kill mode tier alone, at bands 0.05 / 0.10 / 0.15, the cycle count is
**8 / 4 / 4** against 49 / 18 / 12 over the full 20-champion matrix, and 41 of 49, 14 of 18 and 8 of
12 of the full matrix's cycles span the tier boundary. Not one cycle at any band has all three
members in the near-parity tier, and no cycle anywhere contains seed 2016, the seed in neither tier.
Tier assignment used the insight's own bimodality definition over held-out win rate against the floor
bot and was cross-checked against two independent classifiers that agree seed for seed.

So the literal answer is that the count does not collapse. **The reading that goes with it does.**

Every all-kill cycle at every band contains seed 2003 or seed 2013, and those two are the kill
tier's **long-standoff** outliers: mean standoff range 294.0 and 308.3 units against 182.7 to 214.6
for the other eleven. Drop them and the 11 remaining champions give **zero cycles at all three
bands**, against roughly 7.9 / 3.6 / 2.4 expected at the full-matrix rate. Partitioning on
**competence** was therefore not sufficient. The residue is the same regime-boundary mechanism one
level down, on the **behavioural** axis.

That is what item 4 of "What phase 1 should take from this" predicted without being able to test it:
if a cycle exists at all it is most likely to be found between regimes rather than within one. The
prediction held, and it kills the recount's own claim to have found cycles "among peers".

Two corrections to how the boundary result should be read, both from adversarial passes:

- **The spanning share has no baseline as stated.** 84 / 78 / 67 percent spanning sounds decisive,
  but uniform allocation over cyclable triples already gives 67.7 / 63.1 / 61.6 percent. At band
  0.15 the effect is close to nothing.
- **The orientation null cannot carry a per-triple conclusion.** It preserves each observed absolute
  margin and randomises signs, so it preserves no strength structure and any matrix with a dominance
  ordering falls far below it. It speaks to the global ordering, not to whether particular triples
  are cyclic. The recount used it as a test after introducing it as a reference; that step is
  withdrawn in the record.

**What this means for phase 1's seeding**, which is the only decision it touches: a population drawn
across behavioural regimes and a population drawn from one regime are different experiments, and
which one is being run has to be a recorded pre-committed choice rather than a by-product of which
champions happened to clear the floor.

Defects 1 through 7 were found by a CLAIM gate on the draft. Defects 8 through 10 were found while
writing this note, by checking the null the gate had accepted.
