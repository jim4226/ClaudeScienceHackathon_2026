# HumanVector: From Clocks to Coordinates

[![CI](https://github.com/jim4226/ClaudeScienceHackathon_2026/actions/workflows/ci.yml/badge.svg)](https://github.com/jim4226/ClaudeScienceHackathon_2026/actions/workflows/ci.yml)
[![Paper: 54 pages](https://img.shields.io/badge/paper-54%20pages-8b1e3f)](electrical-body-clock/paper/from_clocks_to_coordinates_full.pdf)
[![License: MIT](https://img.shields.io/badge/code-MIT-2f6f66)](LICENSE)

HumanVector trains four separate ECG age clocks, one for each phase of the
heartbeat (P, AV, QRS, ST-T), and reads their outputs as a point in a small state
space instead of a single "heart age". This repository holds the paper, the code,
the frozen model checkpoints, the aggregate results, and scripts that verify the
released evidence from a fresh clone.

**[Paper (PDF, 54 pages)](electrical-body-clock/paper/from_clocks_to_coordinates_full.pdf)** ·
**[Interactive Atlas](https://jim4226.github.io/)** ·
**[Presentation mode](https://jim4226.github.io/?present=1)** ·
**[Claim-to-artifact ledger](electrical-body-clock/CLAIM_TO_ARTIFACT_LEDGER.md)**

![Perturbation compass: bootstrap direction spread for the IKr-blocker and ischemia perturbations, and treatment-arm projections on the frozen IKr direction](electrical-body-clock/demo/hf_space/figures/fig_perturbation_compass.png)

*Left: the frozen IKr direction (blue) is stable under bootstrap; acute ischemia
(orange) is diffuse. Top right: drug-arm projections on that frozen direction.
Bottom right: the unsigned radius keeps magnitude, the signed projection keeps one direction.*

Made by Jaron Mohammed for the Built with Claude: Life Sciences 2026 hackathon (Researcher track).
Research demonstration only; not a clinical device.

## Quickstart

Needs Python 3.11 or newer (CI uses 3.11; the steps below were also run on 3.13) and GNU Make.
No restricted data and no GPU are needed.

```bash
git clone https://github.com/jim4226/ClaudeScienceHackathon_2026.git
cd ClaudeScienceHackathon_2026
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip

# 1. Verify the released evidence (frozen scorer, ledger files, SHA-256 manifests)
python -m pip install "numpy>=1.26,<3" "scipy>=1.11"
make verify            # last line: VERIFY RESULT: ALL PASS

# 2. Run the frozen ECG clocks on the three bundled PTB-XL example records (CPU)
python -m pip install torch --index-url https://download.pytorch.org/whl/cpu
python -m pip install -r electrical-body-clock/demo/hf_space/requirements.txt
make demo-smoke        # last line: DEMO SMOKE: ALL PASS
```

On a fresh Linux machine both steps together took about one minute, most of it
package downloads.

To open the demo in a browser:

```bash
python electrical-body-clock/demo/hf_space/app.py   # then open http://127.0.0.1:7860
```

The app scores one of the three bundled PTB-XL ECGs, a synthetic trace, or a
12-lead file you upload. The five clock checkpoints and every standardization
constant are frozen; nothing is refit at runtime.

## Tests

| Command | What it checks | Result on a fresh clone |
|---|---|---|
| `make verify` | Frozen IKr scorer against its fixture, protocol-lock hash, every file the ledger cites, both SHA-256 manifests | `VERIFY RESULT: ALL PASS` (root manifest: 27 files) |
| `make demo-smoke` | Scores the 3 bundled ECGs, synthetic path, upload validation, Gradio app build | `DEMO SMOKE: ALL PASS` (11 checks) |
| `cd skeletome/claude_science_package && python -m pytest -q tests` (after `pip install pandas pytest`) | Genomic-screen positive controls survive the mock pipeline, no downloads | 11 passed |
| `make paper` | Recompiles the three manuscripts with [Tectonic](https://tectonic-typesetting.github.io/) | Needs Tectonic installed |

CI (`.github/workflows/ci.yml`) runs `make verify` and `make demo-smoke` on pushes to
`main`, pull requests into `main`, and manual dispatch.

## What needs data that is not in this repo

Everything above runs on committed files. Retraining the clocks or re-running
the cohort analyses needs the original datasets under their own access terms:
PTB-XL, CODE-15%, Chapman-Shaoxing/Ningbo, ECGRDVQ and STAFF III (open, on
PhysioNet or Zenodo), NHANES (public use), and AABC/HCP-Aging and EchoNext
(controlled access; no participant-level data from these are included). The
retraining steps are in [electrical-body-clock/README.md](electrical-body-clock/README.md),
and the source-by-source map is in [DATA_LICENSES.md](DATA_LICENSES.md).

## The result in brief

The four phase clocks give a standardized vector `z = [P, AV, QRS, ST-T]`, read
three ways: **A**, how much the clocks move together; **D**, how much they
disagree (an unsigned radius); and **S**, a signed direction learned from a
controlled drug perturbation.

| Test | Result | Role |
|---|---|---|
| CODE-15 mortality, n = 74,715, 2,583 deaths | D null: HR 1.010 per SD, 95% CI 0.983 to 1.039, LRT p = 0.48 | Single prespecified confirmatory test |
| Dofetilide vs placebo, randomized crossover | Stable IKr-aligned direction; Holm-adjusted permutation p = 0.069 | Exploratory direction derivation |
| Quinidine | Positive projection on the frozen direction, mean +0.84 | Within-cohort support |
| Chapman-Shaoxing/Ningbo, n = 44,550 | Fully adjusted OR 1.225 per SD, 95% CI 1.10 to 1.364; marginal OR 1.00 | External test; association appears only after adjustment |

The prespecified mortality test was null. The project's claim is narrower: an
unsigned disagreement radius can discard direction, and a controlled
perturbation can recover a frozen direction that carries information.

Supporting analyses at other scales (each a separate cohort, not confirmation of
the ECG result):

| Scale | Dataset | Finding | Status |
|---|---|---|---|
| Blood systems | NHANES, six organ-system clocks | Shared and disagreement summaries mortality-associated | Secondary |
| Brain, multimodal | AABC/HCP-Aging | Four held-out age clocks viable; prespecified disagreement-to-walk-change test null | Controlled-access boundary test |
| Brain, open T1 | MPI LEMON, 220 scans | Older group had greater cross-view dispersion; positive in all 5,000 balanced resamples | Open-data sensitivity |
| Anatomy | TotalSegmentator CT, n = 1,227 | Cross-validated MAE 8.56 years | Exploratory |
| Structure-function | NHANES DXA and accelerometry | Prespecified test not significant | Exploratory |
| Genomics | 1,955 substitutions in 312 human accelerated regions | No enrichment near skeletal GWAS loci, p = 0.24 | Hypothesis screen |

Every number above is mapped to a committed file in the
[claim-to-artifact ledger](electrical-body-clock/CLAIM_TO_ARTIFACT_LEDGER.md).

## Repository layout

```text
.
|-- README.md                    # this file
|-- REPRODUCE.md                 # verification details, Windows note, manifest rules
|-- DATA_LICENSES.md             # what each dataset allows and what is redistributed
|-- SUBMISSION.md                # hackathon submission links
|-- HACKATHON_PROVENANCE.md      # canonical artifacts and integrity mechanisms
|-- CLAUDE_SCIENCE_METHODS.md    # how Claude was used in the research workflow
|-- Makefile                     # verify, demo-smoke, paper, manifest
|-- scripts/                     # root SHA-256 manifest tools
|-- electrical-body-clock/       # the ECG study
|   |-- paper/                   # canonical PDF, TeX sources, figures
|   |-- src/                     # extraction, training, analysis code
|   |-- results/                 # released aggregate results
|   |-- scripts/                 # release verifier and manifest tools
|   `-- demo/hf_space/           # Gradio CPU demo, frozen checkpoints, 3 example ECGs
`-- skeletome/                   # exploratory genomic screen and its tests
```

## Status

- Hackathon submission, released 2026-07-13. The canonical paper is
  `electrical-body-clock/paper/from_clocks_to_coordinates_full.pdf`
  (SHA-256 `c1cb1807f852be288d89966abba1676179622403559cf094482206f1edc77bc0`).
  The other PDFs in `paper/` are a condensed brief and an earlier manuscript.
- The confirmatory mortality test is null; the direction result is exploratory;
  the external transport result is conditional on adjustment.
- After changing any released file, run `make manifest` then `make verify`.

## More

- [REPRODUCE.md](REPRODUCE.md): environment details and expected outputs
- [electrical-body-clock/README.md](electrical-body-clock/README.md): the ECG study and full retraining
- [CLAUDE_SCIENCE_METHODS.md](CLAUDE_SCIENCE_METHODS.md): how Claude was used
- [CITATION.cff](CITATION.cff): citation metadata

Code is under the [MIT License](LICENSE). Data and third-party assets keep their
original terms; see [NOTICE.md](NOTICE.md) and [DATA_LICENSES.md](DATA_LICENSES.md).
