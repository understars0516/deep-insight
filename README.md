# Deep Insight · 洞见 🔭

> **English** | [中文](README.zh-CN.md)

**Research-grade analysis of tabular data** — from "what is in this file" to a conclusion every
number of which traces to an artifact.

**A–F** analyse the data and produce APA tables plus audited publication figures. **G–K** turn the
findings into evidence-anchored ideas → an approved plan → ledgered execution → evidence-gated
conclusion → QA signoff.

Why the name: the deliverable is not a chart or a p-value, it is the moment the data stops being
opaque. (The repo began as *Ariadne* — the thread out of the labyrinth — and the thread is still
here.)

## ✨ What it does

| You ask | It answers with |
|---|---|
| What is in this file? | profile: grain, scales, missingness mechanism, sentinels, readiness verdict |
| What relates to what? | complete association scan, FDR-corrected, unconfirmed results kept visible |
| What predicts it, after adjustment? | modelling gated by diagnostics; robust SE when they demand it |
| Is it publishable? | APA tables + figures drawn at the journal's printed size, then audited |
| What should we ask next? | 13 generators → 3–7 anchored, feasibility-computed ideas |
| Can I trust the conclusion? | idea/plan approval + ledger + known-answer checks + machine evidence gate |

🚦 **Five gates** — environment · idea · plan · evidence · figure audit. Nothing is coded before an
idea is approved; nothing is concluded before the plan's gate passes.

## 📦 Install

```bash
# user level: every session
git clone https://github.com/understars0516/deep-insight.git "$DSH_HOME/skills/deep-insight"

# project level: sessions started in that project
git clone https://github.com/understars0516/deep-insight.git .dsh/skills/deep-insight

# no git? copy the folder
cp -r deep-insight "$DSH_HOME/skills/"

python -m venv .venv && . .venv/Scripts/activate   # Windows:  .venv\Scripts\activate
python -m pip install -r requirements.txt          # pandas + numpy: all the analysis needs
python -m pip install -r requirements-optional.txt # figures, .xlsx, cross-checks
python scripts/check_env.py                        # READY / DEGRADED / BLOCKED
```

Plain Markdown + Python, no build step. Python 3.9+ with `pandas` and `numpy`; everything else only
affects rendering or cross-checking. `check_env.py --fix` prints what is missing. **BLOCKED means
stop and fix it — never work around it.**

## ⚡ Quick start

```bash
# 0. environment gate
python scripts/check_env.py --json out/env.json --report out/env.md

# --- the analysis half ---
# 1. what is this data?
python scripts/profile_data.py --input data.csv --out out/run --mechanism

# 2. what is in it? (complete scan, FDR-controlled)
python scripts/info_scan.py --input data.csv --outcome post_score --group arm \
    --id-columns participant_id --out out/run

# 3. what predicts the outcome, with diagnostics?
python scripts/model_fit.py --input data.csv --outcome post_score \
    --predictors adherence --covariates age,baseline_score --out out/run

# 4. tables and text
python scripts/apa_tables.py --input data.csv --from-json out/run_model.json --out out/report
python scripts/report_builder.py --artifacts out --outcome post_score \
    --research-question "..." --hypothesis "..." --out out/final

# 5. publication figures, then audit them
python scripts/figures.py --input data.csv --group arm --outcome post_score \
    --model-json out/run_model.json --journal nature --out out/figs
python scripts/check_figure.py out/figs --journal nature \
    --spec out/figs/figures.json --strict      # PASS / WARN / FAIL

# --- the research loop ---
# 6. what should we ask next?
python scripts/get_ideas.py --input data.csv --artifacts out --outcome post_score \
    --goal explain --out out/ideas

# 7. turn the chosen idea into a plan the user can judge
python scripts/plan_analysis.py new --ideas out/ideas.json --select I1 \
    --data data.csv --out analyses/equivalence/plan.md

# 8. execute (analysis code, known-answer checks, ledger)

# 9. prove it ran, then conclude
python scripts/plan_analysis.py gate --plan analyses/equivalence/plan.md \
    --artifacts analyses/equivalence/outputs
python scripts/plan_analysis.py conclude --plan analyses/equivalence/plan.md \
    --artifacts analyses/equivalence/outputs --out analyses/equivalence/conclusion.md
```

Every script runs standalone and prints a Markdown report (`--help` for options). Inputs: CSV, TSV,
Parquet, Excel, JSON, Stata, SPSS.

## 📊 Publication figures

Figure problems are rarely about plotting calls — they are the mean bar that hides five points, the
dual y-axis that invents a relationship, the JPEG of line art, the figure drawn 7 in wide and shrunk
into a 3.5 in column until 8 pt labels are 4 pt. So this step is a gate:

- **Exact printed size** — `figure_size(journal, span)`: 3.50 / 4.72 / 7.20 in for Nature
- **Vector first** — PDF + SVG + PNG; JPEG refused with an explanation; `pdf.fonttype = 42`
- **Colour-blind safe** — Okabe-Ito palette **plus** dash/marker redundancy, grayscale copy
- **Distribution visible** — raincloud with n printed; caption must state n and the error type
- **Audited** — `check_figure.py` fails on Type 3 fonts, missing DPI, wrong width, absent caption

Presets: nature · science · ieee · elsevier · pnas · chinese · general. Chinese typesetting:
`--lang zh --serif-zh`. Without matplotlib the step still runs, writing a precise figure spec.

## 🗂 Project layout

| Path | What |
|---|---|
| `SKILL.md` | the router: principles, entry points, phases A–K, method table |
| `references/` | 18 deep references, loaded on demand |
| `scripts/` | 13 runnable tools + a self-contained numpy statistics engine |
| `assets/` | 12 templates: ideas, plan, ledger, conclusion, report, dictionary, QA, manuscript |
| `tests/` | scipy/statsmodels cross-checks, 17-stage smoke test, demo-data generator |
| `examples/` | real outputs from the demo dataset |
| `evals/` | 14 prompts with assertions, for with-skill vs without-skill comparison |

## 📚 References

- **Before analysis:** `environment-setup.md` · `profiling-and-quality.md` ·
  `information-extraction-ladder.md` (nine rungs)
- **Choosing and fitting:** `methods-index.md` · `modeling-and-diagnostics.md` ·
  `study-design-and-power.md`
- **Because the design matters:** `causal-inference.md` · `longitudinal-multilevel-survival.md` ·
  `psychometrics.md` · `multivariate-and-segmentation.md`
- **Business questions:** `business-analytics.md` (metrics, cohorts, funnels, A/B, RCA)
- **Reporting:** `statistical-reporting-apa.md` · `publication-figures.md` (18 pitfalls, caption
  contract) · `visualization-and-narrative.md` · `documentation-and-qa.md`
- **The loop:** `ideation-get-ideas.md` (13 generators) · `plan-and-execute.md` (plans, the ledger,
  rulings, conclusions) · `software-recipes.md` (Python + R)

## 🧪 Verification

```bash
python tests/validate_against_scipy.py   # ~120 checks, needs scipy + statsmodels
python tests/smoke_test.py               # 17 stages, needs only pandas + numpy
```

`check_env.py` first proves the engine on **12 analytically known values** (`norm_cdf(0) = .5`, OLS
recovering `y = 2 + 3x`, G*Power n = 64/group at d = .5), so a silently wrong engine cannot pass
preflight.

The smoke test plants sentinels, MCAR/MAR missingness, duplicates, a constant column, case-inconsistent
categories, a derived variable, nested clusters and a skewed outcome — then asserts the profiler finds
them, clean columns are *not* flagged, FDR survivors never exceed raw significants, the model switches
to robust SE, sample sizes match G*Power, no derived score is proposed as its own predictor, the gate
blocks an unexecuted plan, and every conclusion claim cites an artifact. It also checks figure width,
JPEG/no-DPI rejection, caption warnings, degradation without matplotlib, and `BLOCKED` on a broken
interpreter.

## 🧠 Design principles

- **Method follows data, not preference** — the request says what to answer, never how.
- **Search is declared and corrected** — every pair tested is reported; the raw-vs-FDR gap is the
  price of searching, so it is reported too.
- **Diagnostics change the output** — if Breusch-Pagan or RESET fails, the reported SE changes.
- **Null results carry information** — always with the interval and the minimum detectable effect.
- **Nothing is claimed beyond what was verified** — approved idea, approved plan, passed gate.

## 🎨 Topics

`insight` `data-analysis` `statistical-analysis` `statistics` `research` `research-tools` `skill`
`agent-skill` · `deepseek` `deepseek-harness` `python` · `causal-inference` `data-science`
`data-visualization` `reproducibility` `reproducible-research` · `apa` `psychometrics`
`multilevel-models` `survival-analysis`

## ⚖️ Licence

MIT — see [LICENSE](LICENSE). Prose, scripts, templates and examples were written for this skill;
where a technique has a canonical source the reference names the procedure rather than reproducing
its text.