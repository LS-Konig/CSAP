# CLAUDE.md

Last modified: 2026-12-15

This is the entry point. It holds only what every task needs. The detail lives in the
context files indexed below, and you should open those only when a task needs them.

## Project

A comparative study of **partisanship and affective polarization (AP) across 25 European
democracies**. It uses the thermometer ratings and the conjoint trust/dictator games from Hahm,
Hilpert & König (2024), together with EES, CSES and ESS for the over-time side. The authors are Tristan
Muno and Thomas König, University of Mannheim. The paper is targeted at APSR or another general-interest journal.

## Status (as of 2026-12-15)

**The framing is being restarted.** On 2026-09-08 the repo was stripped back to a manuscript
stub, the deck, the data and a notebook template, so that a new argument can be built without
an older one arguing back. On 2026-10-20 the empirical design was agreed: question, partisan
types, outcomes, estimands, limits of the contrast and model building. It lives in
`design.md`, and the `index.qmd` notes were trimmed to match. The design states no finding,
and nothing reconstructed from git history is settled.

Built so far: the Party Facts coding of the ESS, CSES and EES party items, the attachment-vote
match rule, and the partisan composition trees. The first model set-up (notebook r2.02) is built but not yet fully fitted. The near-term aim in the
notes is first results and a presentation by 7 October 2026.

On 2026-11-12 the project was reorganized around **four studies, RQ1–RQ4** (who, what, where,
so what): `design.md` is structured by RQ, `code/` has one folder per RQ, and the argument is
pinned down step by step in `argument.qmd` (root). RQ1 and RQ2 are designed; RQ3 and RQ4 stay
open until results exist.

On 2026-12-14 the paper was **narrowed to one question**: how much partisan attachment, net of
the vote, adds to each form of polarization, with **affect as the headline facet**. The RQs are
now parts with different roles: RQ2 the core (the identity-vs-ideology debate), RQ4 the payoff
(when partisan-only measures mislead), RQ1 the weights of the decomposition, RQ3 a comparative
extension depending on results. `index.qmd` has not yet been revised to match.

## Parked ideas

On 2026-12-14 the paper was narrowed: affect is the headline facet, the measurement argument
is the payoff, and composition only supplies the weights of the decomposition (`argument.qmd`).
The ideas below are left out on purpose but could carry contributions of their own:

- **Dealignment vs. realignment in Europe since 2000** (conversion, vote mix vs. within-family conversion, detachment vs. disengagement): a companion paper, "Who is partisan in Europe, and what does that do to comparisons of polarization?"
- **The population of inference as a measurement paper**: partisan-only vs. electorate-wide polarization measures (POQ-type).
- **A full Lelkes-style ladder for Europe**: all six facets as equal outcomes, including sorting and perceived sorting.
- **Causal structure between facets**: how positions, perceptions and affect drive each other.
- **Explaining cross-country variation**: context hypotheses (cleavage parties, party-system polarization, new-cleavage parties) tested rather than described.
- **Leaners and wording effects across studies**: how much of the level differences in partisanship comes from the items.

## No claim is settled

Nothing in the repo currently states a claim. Do not write toward one until Tristan fixes it.
If a task presupposes a finding or a direction of effect that is not written down in these
files, ask. New analyses are exploratory by default. Report estimates with their uncertainty,
not verdicts.

## Working rules

- **Ask before reading reading material**: anything under `literature/`, and the codebook and
  methodology PDFs that ship with the raw data. Name the file and say why it's needed. The
  two designated variable references are exempt: the eu25games upstream codebook HTML and the ESS codebook
  HTML (see `data.md`). The rule also does not apply to the project's own code, data or config.
- **`literature/summaries/` is exempt** and is the first stop for any literature question:
  `INDEX.md` → `THEMES.md` → one summary. Ask before opening a full text in `md/` or `pdf/`,
  naming the line range the summary points to (see `workflow.md`).
- **`.claude/context/` is Tristan's own folder** for material he collects for specific
  prompts: the dissertation proposal (`proposal.qmd`) and his prompt scratchpad
  (`prompt-canvas.qmd`). Read a file there only when he points to it. Do not edit it.

## Stack and commands

- **R 4.6.1** at `C:\Program Files\R\R-4.6.1\bin\Rscript.exe`, **not on `PATH`**. Packages
  come from the user library (`C:/Users/Tris/AppData/Local/R/win-library/4.6`). There are two traps:
  - `C:\Program Files\R\R-4.5.2` is a broken partial install (DLLs only, no `Rscript.exe`).
  - The 421-package `win-library/4.5` **cannot be loaded by 4.6**: compiled packages fail at `rlang.dll`. Install into 4.6 instead.
  - **rstan compiles no model in 4.6** (rstan 2.32.7 with StanHeaders 2.39.1). Fit brms with `backend = "cmdstanr"` (cmdstanr from the Stan r-universe, CmdStan 2.39.0 in `~/.cmdstan`).
- There is deliberately **no renv** until the directory is frozen for replication, when `renv::init()` will bring it back. Until then, do not add `.Rprofile`, `renv/` or `renv.lock`.
- **Quarto 1.9.36**, **brms** (Bayesian multilevel), **ggplot2 / ggpubr / ggrepel / ggdag**, **Git LFS** for files >100 MB.

Because R is not on `PATH`, bare `quarto render` fails with "Unable to locate an installed
version of R". Point Quarto at R first. `QUARTO_R` takes the **bin directory**, not the
executable, and it must be a real shell variable, because a Quarto `_environment` file ignores it:

```powershell
$env:PATH = "C:\Program Files\R\R-4.6.1\bin;" + $env:PATH
$env:QUARTO_R = "C:\Program Files\R\R-4.6.1\bin"

quarto render index.qmd         # manuscript
quarto render presentation_uottawa.qmd  # RevealJS deck (uOttawa)
quarto render presentation_hms.qmd      # RevealJS deck (HMS, German)
```

## Context index

| File | Read when… | Last modified |
|------|-----------|---------------|
| `.claude/design.md` | the task concerns the question or any of its four RQ parts, the partisan types and their contrasts, sources, outcomes, the limits of the contrast, estimands, model building, or `index.qmd`'s draft | 2026-12-15 |
| `.claude/data.md` | editing any `code/` notebook, joining sources, matching parties, or reasoning about coverage, item codings or variable names | 2026-11-12 |
| `.claude/workflow.md` | adding files or notebooks (naming scheme), rendering, committing data, or working with the literature submodule, its books/volumes, summaries or lit tools (repo layout, pipeline order, Quarto quirks, LFS, bib↔pdf/md conventions, summary workflow, `lit_status`/`lit_index`/`lit_search`) | 2026-11-26 |
| `argument.qmd` (root) | the task concerns the logic of the argument; Tristan's ledger of premises ⇒ conclusions. Add a step only once it is agreed, never as a draft | 2026-12-15 |

## Maintaining this system

- Every context file starts with `last_modified: YYYY-MM-DD` frontmatter. On any content edit, update it
  and the index row above.
- Each fact lives in one file. CLAUDE.md points to it and doesn't repeat it.
- Split a file when it passes ~300 lines, or when a topic becomes its own work stream (e.g.
  `theory.md` once the argument is fixed, or `models.md` once estimation starts).
- Claude proposes new files or splits, and Tristan approves them. New files go directly in `.claude/`
  and are added to the index above.
