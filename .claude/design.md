---
last_modified: 2026-12-15
scope: agreed empirical design for one question, with RQ1–RQ4 as its parts: question, shared building blocks, per-RQ design, estimands, model building, open decisions
---

# Design

Read this before touching `index.qmd`'s argument, planning an analysis, or choosing an
estimand. Data mechanics and coverage live in `data.md`. The argument, step by step, lives in
`argument.qmd` (root).

**Status.** Tristan and Claude agreed this design in a consult on 2026-10-20 and reorganized it
around the four studies on 2026-11-12. **It states no finding.** RQ1 and RQ2 are designed;
RQ3 and RQ4 are deliberately open until results come in. The model-building ladder is a
guide, not a fixed sequence. On 2026-12-14 the paper was narrowed to one question with affect
as the headline facet (argument in `argument.qmd`); the four RQs are now parts of that
question with different roles, not co-equal studies.

## Question and contributions

**How much does partisan attachment, net of the vote it usually comes with, add to each form
of polarization?** "Attachment" means reporting an attachment to a party. It is compared with
respondents of the same party who deny one. Lelkes (2016) is the point of departure: the forms
of mass polarization need not move together. **The outcome is polarization, with affective
polarization as the headline**; the quantity of interest is the **attachment gap in each
facet**, estimated by within-party comparison. The step-by-step argument is in `argument.qmd`.

Framing (narrowed 2026-12-14; earlier versions 2026-11-09 and 2026-11-16 in `index.qmd` §Introduction, not yet revised). Three readings of partisanship:

- **redundancy**: attachment restates the vote (renamed from "functional" on 2026-11-16, because Shively's functional model is a heuristic account);
- **evaluative**: a standing judgment of policy and performance;
- **identity**: a group identity, with an in-group and an out-group variant.

The US party-vs-policy debate is the evaluative vs. identity contrast. Both readings predict an affect gap, so the affect gap is read against the gaps in **positions and perceptions**. The one link between facets the debate needs is the affect gap at equal distance to the rated party.

The measurement argument is the **payoff, not the topic**. Polarization implies a population, and partisan-only measures mix composition with polarization. The gap, together with the partisan shares, therefore tells where, when and for which facet restricting the sample to partisans changes conclusions. Dealignment in the 21st century is an open question, answered by the composition analysis, not assumed.

The four RQs are parts of the one question, each with its own role:

| RQ | Role | Question | Status |
|---|---|---|---|
| **RQ2 What** | the core: the debate | the attachment gap per facet, with affect as the headline; in-group vs. out-group locus | designed |
| **RQ4 So what** | the payoff | composition vs. polarization within types as sources of change; when the partisan restriction matters | open |
| **RQ1 Who** | the weights of the decomposition | partisan composition and its change since 2000 | designed |
| **RQ3 Where** | comparative extension, depending on results | how the gap varies across countries, parties and time | open |

Contributions:

- the identity-vs-ideology debate, from a European angle: the vote held fixed, several out-parties at different distances (RQ2);
- a comparative payoff: where, when and for which facet partisan-only measures mislead (Garzia et al. 2023) (RQ4, with RQ1 and RQ3).

Bayesian modelling is a **means, not a contribution**. It provides partial pooling over sparse party × country × wave cells and carries uncertainty into the decomposition.

Open (framing): the opening hook (the concrete contrast "two voters of the same party…" vs. the US debate exported), and whether composition beyond what the decomposition needs is split off as a companion paper. Ideas set aside by the narrowing are parked in `CLAUDE.md`.

Europe offers leverage the US lacks. Attachment and vote come apart, and every respondent faces
several out-parties at varying policy distances.

Prose conventions: types are explicit partisans, deniers, leaners, mismatched partisans,
non-partisans; facets always in ladder order (extremity, sorting, perceived polarization,
perceived sorting, vertical attitudinal AP, horizontal behavioral AP), with affect named as the
headline; "within-party comparison" or "conditioning on the vote", never "identification";
sources EES, CSES, ESS, EU25; American spelling; first person singular.

## Shared building blocks

### Partisan types

They come from the attachment × vote tree, with "same party" decided by `pf_match()` (see
`data.md`). All types are used from the start; leaners where a probe exists.

| Type | Definition | What it adds | Main comparison |
|---|---|---|---|
| **Explicit** | attached, voted for the same party | the reference partisan | — |
| **Denier** (vote-anchored) | denies an attachment, reports a vote | same party, no attachment: the core contrast | vs. explicit, within the vote party |
| **Leaner** (CSES, EES 2009) | no attachment, but leans towards a party when probed, voted for it | a weaker attachment between explicit and denier: grades the attachment instead of treating it as on/off | vs. explicit and vs. denier, within the vote party |
| **Mismatched** | attached to A, voted for B | separates attachment from vote: shares the attachment with explicit partisans of A and the vote with deniers of B. In AP, rating A vs. B is a **within-person** comparison | vs. explicit within A; vs. deniers within B |
| **Attached non-voter** | attached, no vote | attachment surviving the loss of the vote; matters for dealignment (RQ1) | composition only, for now |
| **Non-partisan** | no attachment, no vote | baseline for composition and for how parties are rated in general. **Diagnostic**: if deniers resemble non-partisans on pre-treatment traits but explicit partisans on the outcome, the vote is selecting them on the outcome | country-level reference, not within party |

- The attached non-voter is already a common type in `tree_ctype()` and r1.02. Whether it is an official type in RQ2 is **open**.
- **Leaners exist only where a probe was fielded**: CSES and EES 2009. Where there is no probe, leaners sit among the deniers (if they voted) or the non-partisans, so a denier in ESS or EU25 is not the same category as a probed CSES denier. A leaner who voted for another party is kept apart from the mismatched type and reported only if the cell allows.
- **Mismatched respondents belong to two parties.** Respondent-level models give them both an attachment-party and a vote-party membership (cross-classified). The group mixes strategic or coalition voting, multiple PID, recall error and match artefacts; splitting within-bloc from cross-bloc mismatches, and auditing `pf_match()` for successor parties and alliances, come before interpretation.
- Further complications: multiple PID, and wording that asks about attachment, closeness or identity (the ESS "closer to" item already takes in some leaners).

### Sources and their roles

Decided 2026-11-12. Coverage counts are in `data.md` (*Composition coverage*).

- **EES** is the backbone: the source of most RQ2 outcomes, five waves (2004–2024), nearly balanced across the 25 countries.
- **CSES** adds the leaner probe (every module) and like/dislike ratings; irregular and uneven by country.
- **EU25** (2019) adds the games and thermometers; it uses the EES attachment wording, so its 2019 point sits on the EES scale.
- **ESS** validates the partisanship side only: densest for attachment (11 rounds), almost no polarization outcomes (LR, EU in some rounds, no party placements or ratings).
- Weights: socio-demographic only (see `data.md`).

### General estimand rules

The quantities of interest are contrasts of marginal means, not coefficient arithmetic:

- $AP_t = E(Y \mid Co, t) - E(Y \mid Out, t)$
- $\Delta AP = AP_{\text{explicit}} - AP_{\text{denier}}$, and the analogous contrasts for the other types
- **g-computation** from the fitted model: set type and relation counterfactually, predict with all varying effects, and average with respondent weights over parties in common support (`ap_draws()` in notebook r2.02).
- **Group-level quantities** (dispersion, bimodality, alignment) are computed on a type's predicted distribution mixed with **common party weights**. Otherwise "deniers are more dispersed" could only mean "deniers vote for more varied parties".
- **Two estimands from one model.** A gap **standardized to a common party mix**, for the debate (RQ2), and **type means at the actual party mix**, for the decomposition (RQ4). Explicit partisans and the rest also differ in which parties they vote for, so the decomposition cannot use the standardized gap.
- **The restriction contrast** for the payoff is explicit partisans against everyone else (deniers and non-partisans together), not explicit partisans against deniers.
- **For AP, restricting to partisans changes the statistic.** Non-partisans have no in-party, so an electorate-wide AP measure (e.g. Wagner's spread) is a different statistic, not the same one over more people. For the ideological facets the restriction concerns only who is in the sample.
- The **same estimand at every model step**, so that the steps can be compared.
- **Cross-outcome comparisons** in SD units, reported as posterior probabilities. The attitudinal vs. behavioral comparison is made on EU25 only (same respondents).
- The posterior reflects sampling uncertainty and the pooling assumptions. It does not reflect selection or the composition of a group.

## RQ1 Who: composition as the weights of the decomposition

Agreed 2026-11-12; role narrowed 2026-12-14. Composition supplies the shares $s_t$ in
$P = \sum_t s_t P_t$ and their change, and is studied as far as the decomposition needs that.
Subquestions 3 (realignment) and 4 (measurement) go beyond those needs; a full dealignment and
realignment analysis is parked in `CLAUDE.md` as a possible companion paper. Subquestions (the `index.qmd` notes block was removed on 2026-11-16; RQ1 theory is in §Who Is Partisan?):

1. **Levels.** How electorates split into the types, pooled and by country.
2. **Dealignment.** Whether the attached share has fallen since 2002, and where; and if so by **detachment** (explicit → denier: still voting, no tie) or **disengagement** (→ non-partisan: neither).
3. **Realignment.** Whether attachment follows the vote to new-cleavage families.
4. **Measurement.** How much of level differences between countries and sources is item wording; what share of unprobed "deniers" are leaners.
5. **Who the deniers are.** Whether deniers resemble explicit partisans or non-partisans on pre-treatment traits (age, education, interest). Feeds the RQ2 bracketing diagnostic and the RQ4 concentration vs. alienation scenarios.
6. **Support for RQ2.** Which party × country cells hold both explicit partisans and deniers in usable numbers; size and bloc structure of the mismatched group.

**Logic.**

- Dealignment (*how many* attach) and realignment (*to what*) answer different questions. They are not alternatives and can hold together. A stable attached share is not evidence for realignment.
- The distribution of partisans over party families mirrors vote shares. Realignment of *attachment* therefore needs **conversion**, P(attached | voted for family f), or equivalently a family's share among partisans against its share among voters. New parties start with low conversion because they are young, so a closing gap is the signal.
- Attached share = Σ_f vote share_f × conversion_f. Aggregate dealignment can therefore come from votes moving to low-conversion parties alone. Decompose the change into **vote mix** and **within-family conversion** (the RQ4 logic one level down).

**Figure 1 (dealignment).** Left: pooled panel with all types as separate lines. Right: 25 country small multiples showing the **attached share** only, sorted by a robust change measure (a per-country slope over the common window, or first vs. last waves; not t1 vs. t_max). EES as solid line with points; ESS as a thin light line; CSES and EU25 as unconnected points with their own shapes. The main figure uses the common types (leaners folded into deniers or non-partisans).

**Figure 2 (realignment).** Same layout. Per panel: the new-cleavage share among partisans against the same share among voters (or conversion by family).

**Leaner exhibit.** From CSES and EES 2009: the share of would-be deniers who lean when probed, and how much of the explicit vs. denier gap they carry.

**Pooling rule.** The pooled panel averages **country shares with fixed weights** over the countries observed in a wave, never raw respondents; mark changes in the country set (late accession, Brexit).

**The composition model (r1.02).** Multinomial with source offsets, a European spline, linear country deviations and a cell effect. Known limits: linear country slopes cannot show a kink (a halt in dealignment); one constant offset per source assumes wording effects equal across countries and years; vote recall depends on time since the election, so the denier and mismatched shares may carry an election-cycle artefact. RQ1 is descriptive: no causal reading is needed, but trends partly reflect switches between studies or wordings, so levels are not compared across studies without wording effects.

**Open (RQ1).**

- Party classification for realignment: family via ParlGov (Party Facts link) collapsed into old mass vs. new-cleavage families as default; GAL–TAN (CHES) and mainstream/challenger as checks. Not fixed.
- Country trend shape in the model (factor smooths where the data allow) and a time-since-election term.
- Whether the attached non-voter is reported as its own type.

## RQ2 What: the attachment gap, with affect as the headline

Inferential goals:

- the **pooled European affect gap** (vertical and behavioral AP): the main result;
- the gaps in **positions and perceptions**, as the contrasts that tell the evaluative and identity readings apart (the redundancy reading predicts zero everywhere);
- the **distance test**: the affect gap at equal distance to the rated party (ladder step 9), the one link between facets the debate needs. Not a model of how all facets connect.

### Outcomes

| Outcome | Data, time | Unit | Polarization quantity | Type estimand | Multilevel structure | Specialities |
|---|---|---|---|---|---|---|
| **1 Ideological polarization** (LR, EU) | EES, CSES (mostly LR), ESS (EU in some rounds), EU25; over time | respondent | extremity (individual); dispersion and bimodality (group) | Δ extremity within party; group quantities on each type's distribution under a **common party mix** | respondents in party × country × survey; surveys in countries; trend | the centre of extremity is open (report alternatives); EU coverage is thinner |
| **2 Ideological sorting** (LR × EU) | where both items exist (EES, ESS rounds, EU25); over time | respondent (joint distribution) | strength of the LR–EU association, whatever its shape | alignment within each type, common party mix | as 1 | a group quantity; nonlinear (inverted U, Hooghe, Marks & Wilson 2002); the sign differs between countries, so measure within country and pool magnitudes |
| **3 Perceived party polarization** (LR, EU) | EES, CSES (LR), EU25; over time | respondent × placed party | spread of a respondent's placements over a fixed party set; scale-use-corrected stretch (Bayesian Aldrich–McKelvey) as an extension | Δ spread within party; Δ excess over a benchmark of actual positions | placements in respondents in party × country × survey; time | everyone in a country-survey faces the same real party system |
| **4 Perceived party sorting** | EES, EU25; over time | respondent × placed party | how aligned a respondent's own LR and EU placements are across parties | Δ perceived alignment; Δ excess over actual alignment | as 3 | few parties per respondent, so pool across respondents rather than computing a per-person correlation |
| **5 Vertical attitudinal AP** (+ EES 2024 horizontal attitudinal) | EES (PTV), CSES (like/dislike), EU25 thermometer; EES 2024 ratings of party supporters | respondent × rated party | in vs. out rating | $AP_t$, $\Delta AP$; two in-relations for mismatched; gradient in distance to the target | ratings in respondents and target parties; respondents in party × country × survey; time | relation coded per target; PTV is not pure affect, so it is a separate operationalization; EES 2024 fills the horizontal-attitudinal cell |
| **6 Horizontal behavioral AP** | EU25 games, 2019 only | respondent × round | tokens to a co- vs. out-partner | $AP_t$, $\Delta AP$, split into **in-group favoritism** (co vs. control) and **out-group derogation** (control vs. out) | rounds in respondents in party × country | see *Games specifics* |

**Facet × contribution.** Not every facet carries every contribution (`argument.qmd` A16).
"Thin" is provisional until the coverage table exists. Comparison needs both types in usable
numbers within the same parties.

| Facet | Debate (RQ2) | Decomposition (RQ4) | Comparison (RQ3) |
|---|---|---|---|
| Extremity | ✓ | ✓ (EES, CSES) | ✓ |
| Sorting | ✓ | thin | ✓ |
| Perceived polarization | ✓ | ✓ (EES, CSES) | ✓ |
| Perceived sorting | ✓ | thin | ✓ |
| **Vertical AP** (headline) | ✓ | ✓ (EES, CSES) | ✓ |
| Horizontal behavioral AP | ✓ | ✗ (one year) | ✓ |

Sorting means the two dimensions becoming more strongly correlated (the HMS deck's
*Sortierung*). Sorting of respondents relative to their party's position is **out of scope**.
Distance to one's own party is not an outcome either. Distance to the *target* party enters
AP as the party-vs.-policy test. **In AP the relation is coded per target party**: attached and
voted / attached only / voted only / neither, so which in-party yields more polarization for
mismatched respondents is a contrast inside one model.

### Bracketing: no contrast identifies the attachment effect alone

Each contrast is selected by the vote in its own way. Whether it acts as a floor or a ceiling
depends on the direction of that selection, which the design does not fix in advance:

- *Explicit vs. denier* (within the vote party): a **floor** if deniers vote for the party partly because they dislike the alternatives (selection on the outcome). A **ceiling** if deniers are less engaged voters who vote for it out of habit, so the contrast also carries engagement.
- *Explicit vs. non-partisan* (country level): a **ceiling** if not voting and not being attached both go with low engagement, so the contrast adds the vote and engagement to attachment. Not a ceiling if non-partisans hold strong views but reject parties. In AP, non-partisans have no in-party, so this compares only how the same targets are rated.
- *Explicit vs. mismatched* (within the attachment party A): holds attachment fixed and varies the vote. It bounds nothing alone. If attachment and vote add up, it splits explicit vs. non-partisan together with the denier contrast.
- *Mismatched vs. denier* (within the vote party B): same vote, attachment elsewhere. It shows whether an attachment pulls against the party voted for, not the effect of being attached to it.
- Read together: if the floor and ceiling candidates fall in the order their conditions imply, the effect lies between them. If they cross, at least one condition fails. The non-partisan diagnostic and the step-9 adjustments show which.
- The probed studies show how much of the explicit vs. denier gap leaners carry (outcomes 1, 3 and 5; CSES has no EU items and no games).

### Scope and limits of the within-party contrast

**What holds for every outcome:**

- **Absorbed**: everything shared within party × country: platform, status, the set of out-parties, elite cues, national norms about admitting an attachment.
- **Not absorbed**: individual-level confounders of attachment (age and socialization, parental partisanship, political interest, ideological intensity).
- **The vote can be a collider.** Deniers are selected on their reasons to vote for the party: proximity, candidates, dislike of the alternatives.
- **Measurement**: self-labelling and wording, plus recall error in the vote. Triangulating across studies and wordings addresses measurement, but not confounding that all studies share: a robust pattern can be robustly biased.
- **A causal reading needs**: conditional ignorability of attachment given party × country and pre-treatment covariates, no selection on the outcome through the vote, and a type that means the same across wordings.

| Outcome family | What the contrast buys | Boundaries | Causal reading also needs | Where it likely fails |
|---|---|---|---|---|
| **Ideology and sorting** | rules out "attached partisans are in more extreme parties"; with the common party mix, group quantities are not driven by party choice | **reverse causation**: extreme or coherent people may attach *because* their views fit a party. Selection on proximity makes deniers look less extreme at centrist parties and more extreme at flank parties. Sorting within one party has restricted range | attachment prior to positions; no proximity selection | the strongest threat: ideology → attachment is at least as plausible as the reverse. Read as association net of party sorting. Type × party position tests the selection |
| **Perceived polarization and sorting** | the real party system is fixed within a country-survey, so perceived differences are not system differences; a benchmark separates perception from reality | **sophistication** raises attachment and may make perceived spread *more accurate*, not more biased; scale use differs; the set of placed parties differs by type | ignorability given sophistication; comparable scale use | the sophistication confound is likely substantial. Benchmark and scale-use correction narrow it; they do not remove it |
| **Vertical AP** (+ 2024 horizontal attitudinal) | within party plus **within person** across targets; target effects absorb how well liked a party is in general; the mismatched A-vs-B rating is the best-identified quantity in the design | the vote as collider (deniers vote for P partly because they dislike the others) plausibly **pulls ΔAP toward zero**; out-party sets differ by type; adjusting for distance gives a *controlled direct effect*, because distance is partly a consequence of attachment; PTV mixes liking with viability | no selection on the outcome through the vote; no path from dislike of others to attachment (negative partisanship) | selection by the vote; its plausible direction is attenuation. The mismatched group is itself selected on voting against its attachment |
| **Horizontal behavioral AP** | the partner's party is **randomized**, so $AP_t$ is a causal effect of the partner label for each type; the control splits favoritism from derogation; the same respondents rate the thermometer, so attitudinal vs. behavioral is within person | $\Delta AP$ is how a causal effect *varies by a non-randomized moderator*, so it is descriptive; few co-partners for deniers and few vote-only partners for mismatched respondents; the party label also carries inferred policy; one election year | the same ignorability of type | ΔAP inherits every confounding problem of type; only the effect of the partner label is experimental |

### Model building

The ladder is a **guide, not a fixed sequence**. Steps are merged, reordered or added as fits
come in. At each step, track how the estimand moves, not only LOO. Stability across steps is a
result; the step that moves it is informative.

| Step | Layer added | What it contributes | What to compare |
|---|---|---|---|
| 1 | **Likelihood**, on one survey | a family that reproduces the outcome's shape and cell means | posterior predictive checks by cell |
| 2 | **Party within country** (plus respondent and target layers for repeated outcomes) | the within-party contrast, assuming one common gap. **The benchmark** | against raw within-party cell means |
| 3 | **Contrast varying by country** | comparative inference with partial pooling: the comparative figure (RQ3) | how much countries differ, relative to the prior |
| 4 | **Contrast varying by party** | heterogeneity across parties; the estimand uses the stated weights instead of implicit precision weights | a shift from step 2 means the gap varies with party composition |
| 5 | **Dual party membership** for mismatched respondents | separates attachment from vote in one model | against fits that code only one in-party |
| 6 | **Study and wording layer** (pooling sources) | one European scale across operationalizations | separate per-study fits as triangulation |
| 7 | **Time**: surveys within countries, type-specific smooth trends varying by country | dynamic inference (RQ3) and the decomposition (RQ4) | stability when single studies are dropped; trends vs. switching between studies |
| 8 | **Distributional layer** (dispersion by cell) | calibrated uncertainty by cell | predictive checks and calibration by cell |
| 9 | **Diagnostics and adjustments**: distance to the target (party vs. policy), the perception benchmark, type × party position, pre-treatment covariates | the party-vs.-policy tests; robustness of identification | adjusted vs. unadjusted; sensitivity to an unobserved confounder |

- **Time** enters as an ordered trend. Year intercepts would absorb the trend instead of estimating it, and time is not nested in party or country. Few elections per country make country-specific trends lean on the prior.
- **Alongside every step:** prior sensitivity (small groups' variance components lean on the prior), uncorrelated varying effects as a check, and fake-data recovery of known contrasts at the real cell sizes from step 4 on.
- **The games** use steps 1–5, 8 and 9 (one study, one time point).
- **Figures need not come from one model.** The comparative figure can come from a cross-section at step 4, the over-time figure from step 7. Only the decomposition needs both at once.
- The dynamics are not read causally. Age, period and cohort are not separated, but are kept in mind when interpreting.

### Games specifics

- **Randomization is stratified by type.** Attached respondents were more likely to see a co-partisan partner; the round is random. Co vs. out is random within type and party, so $AP_t$ is identified. The cost is precision for deniers. The drawn relationship is recorded in every round (`der_cj_partisan_relationship_drawn`), so P(drawn co | type, anchor party) can be tabulated. Check whether it depends on anything outside the model, and how thin the vote-only cell of mismatched respondents is.
- **Control** = a co-national partner with no party shown. The conditions with an EU or a drawn nationality are not the control.
- **The EU attribute is an identity cue** ("sees themselves as an EU citizen"), not a policy position. It offers no randomized party-vs.-policy test.
- **Beta-binomial is ruled out**: it is unimodal or U-shaped, misses the spikes at 0, 5 and 10, and recovers the cell means poorly. Current line: a mean model with cell-specific dispersion (the Gaussian on cell means, the main estimate in notebooks r2.03 and r2.05), with an ordinal model as a check of the shape.

### Open (RQ2)

- The **centre for extremity**: scale midpoint, country mean or median. Report alternatives.
- The **sorting measure**: a flexible association (e.g. variance in EU explained by a smooth function of LR), within country, pooling magnitudes, never raw correlations.
- The **likelihood per outcome**, chosen by predictive checks.
- The **predictions of the three readings** per facet (`tbl-predictions` in `index.qmd`). Refine them before fitting, especially for the two sorting outcomes.

### PTV as a measure of vertical AP: justification and check

Added 2026-12-17. EES is the backbone because its attachment item (choice of party or explicit
denial) matches EU25. Its only party rating before 2024 is the PTV, so the case for using PTV
as vertical attitudinal AP has to be made explicitly.

**Justification.**

- **Primary:** PTVs were designed as electoral utilities *prior to* strategic choice (van der Eijk,
  Franklin and colleagues; van der Eijk et al. 2006). The vote is the step that turns these
  preferences into one choice, so coalition, wasted-vote and viability considerations enter
  mainly at the vote, not the PTV.
- **Secondary:** EES follows a second-order, low-stakes election (Reif & Schmitt), so the vote
  I condition on is also less strategic.
- **Not the argument:** "EP elections, therefore no strategy" applies to the vote, not the
  PTV. The item asks about voting for a party *ever*, not in the EP election.

**What PTV still carries besides affect.**

- **Eligibility:** regional parties cannot be voted for outside their region (SNP, Plaid
  Cymru, CSU, Belgian parties across the language border). A 0 there means "cannot," not
  "dislike." Drop or flag out-of-region ratings.
- **"Ever" as a long-run filter:** a 0 bundles hostility with irrelevance. Many 0s; use an
  ordinal likelihood with its own thresholds, not a Gaussian.
- **Policy distance:** not a contaminant here; step 9 handles it explicitly.

**Empirical check (before fitting outcome 5).**

1. **Viability:** within respondents (respondent fixed effects), regress PTV on the rated
   party's national vote share and government status, controlling for LR and EU distance to
   the party. A near-zero size effect supports the claim; a clear one adds a viability term to
   the PTV equation.
2. **Convergence (EES 2024 only):** for parties on both list C (PTV) and list D (supporter
   like/dislike), matched via `pf_match()`, check that PTV and supporter liking track each other
   across parties within respondents.
3. **Attachment beyond support (EES 2024):** model supporter liking on PTV for the same party
   plus type × relation. An attachment gap at equal PTV means the gap is more than party
   support (identity reading). If the gap disappears, horizontal attitudinal AP is largely
   party support. This is a controlled direct effect, like distance in step 9.

**Related decisions.**

- Fix one vote anchor for the types (EP or national vote) and use the other as a check. EU25
  uses the same anchor; its wave 1 is an EP vote *intention*.
- EES mode shifts from interviewer-administered (2004–2014) to online panels (2019, 2024).
  Admitting no attachment is easier without an interviewer, so mode can move the denier share
  over time.
- Scale harmonization: EES 2004 PTV is 1–10; EES 2014 codes 0–10 as 1–11.
- Party PTV and party like/dislike are never asked of the same respondents (EES vs. CSES), so
  the step-6 common scale rests on an assumed shared evaluative core. State this as an
  assumption.

**Proposed wording for the paper.** "PTVs were designed as utilities prior to strategic
choice; in EP election studies, fielded after a low-stakes election, the remaining viability
component should be small. I check this by showing that party size does not predict PTV
within respondents, and I exclude ratings of parties respondents cannot vote for."

## RQ3 Where: across countries, parties and time (open)

A comparative extension; its scope depends on the RQ2 results. Deliberately open until RQ2
results exist. What is fixed: the comparative figure comes from
ladder steps 3–4 (contrast varying by country and party), the over-time figure from step 7.
Context expectations (cleavage parties, party-system polarization, new-cleavage parties;
`index.qmd` §Where and When Does Attachment Matter More?) guide interpretation; with 25 countries and noisy context measures they
are not tested as hypotheses. Variation across countries is described, not explained.

## RQ4 So what: composition vs. polarization within types (open)

Deliberately open until RQ1 and RQ2 results exist. What is fixed: change over time and
differences between countries are split, on the posterior draws, into the **mix of types**
(composition, from RQ1) and **polarization within types** (from RQ2). The composition
trajectories map to scenarios (`index.qmd` §Composition or Change Within Types?): dealignment with
concentration, dealignment with alienation, stabilization, realignment.

- It uses **type means at the actual party mix**, not the standardized gap (see *General estimand rules*).
- It covers only the facets with a time series (see *Facet × contribution*).
- For vertical AP it reports that restricting to partisans changes the statistic, not only the sample.
- This is the payoff: where, when and for which facet partisan-only measures mislead.

## Cross-cutting design facts

- **Target and measurement mode are perfectly confounded** in the EU25 data. The thermometer is vertical-attitudinal and the games are horizontal-behavioral, so a contrast across the two is **attitudinal vs. behavioral**, never vertical vs. horizontal. The EES 2024 ratings of party supporters (horizontal-attitudinal) partly fill the gap, but descriptively only: different respondents and a different year.
- **Attachment is not randomly assigned.** Candidate controls come from the DAG and from the literature on the determinants of partisanship, and must be pre-treatment.
- A **coverage table**, item × study × round × country (LR and EU self-placement, LR and EU placements, PTV and like/dislike, attachment wording), checked against the codebooks, is still to be built. The composition coverage is in `data.md`.

## Prior framing (superseded)

The old argument was deleted in commit `4651e2c` (backup) and the cleanup that followed.
Retrieve specific pieces when they are wanted. Do not restore them wholesale.

```bash
git show 4651e2c:notes.qmd
git show 4651e2c:DECISIONS.md
git show 4651e2c:PAPER-DESIGN.md
git show 4651e2c --stat      # everything in the backup
```
