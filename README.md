[![tests](https://github.com/luisesparza3347/ab-testing-experiments/actions/workflows/ci.yml/badge.svg)](https://github.com/luisesparza3347/ab-testing-experiments/actions/workflows/ci.yml)

# A/B testing experiments

This repo is an analysis of a public randomized experiment plus a simulation. It covers both halves of experimentation.

- **Part 1, analysis.** A full readout of the Hillstrom email experiment (MineThatData, 2008), ending in a ship and targeting decision with dollar impact.
- **Part 2, design.** A synthetic two-sided marketplace simulation showing how interference biases user-level randomization, and how cluster and switchback designs remove that bias.

The full setup and the reasoning behind every choice is in [docs/experiment_design.md](docs/experiment_design.md). The Part 1 plan was committed before any outcome was compared across arms, and the Part 2 design was committed before the simulation ran, so git history shows the choices came first.

## Part 1. Hillstrom email experiment

About 64,000 customers who bought in the last 12 months were randomly split into three equal groups, a Mens email, a Womens email, and no email, and tracked for two weeks.

**Decision. Send the Mens email to every customer in this population. Do not send the Womens email broadly.** The full reasoning is in the [decision memo](docs/decision_memo.md).

| | Mens vs No E-Mail | Womens vs No E-Mail | Mens vs Womens |
|---|---|---|---|
| Conversion | 1.25% vs 0.57% | 0.88% vs 0.57% | 1.25% vs 0.88% |
| Conversion lift | +0.68pp | +0.31pp | +0.37pp |
| Holm p, conversion | 4.4e-13 | 3.1e-04 | 3.1e-04 |
| Spend lift per customer | +\$0.77 (\$0.44 to \$1.13) | +\$0.42 (\$0.14 to \$0.72) | +\$0.35 (\$0.03 to \$0.66) |
| Holm p, spend | 3.5e-07 | 2.3e-03 | 3.0e-02 |

Spend intervals are BCa bootstrap intervals with 50,000 resamples, at the level Holm uses for each comparison (98.33%, 97.5%, 95%).

- Mens is the only email whose conversion lift is both significant after correction and above the 0.5 percentage point minimum set in advance. Womens is significant but below that minimum.
- Sending Mens to all 64,000 customers is worth about **\$49,269 (\$27,869 to \$72,101)** in incremental revenue over one two-week send. This is revenue, not profit, since the data has no margin or email cost.
- Mens lifted conversion significantly in 10 of the 11 pre-registered segments. The exception, Rural, was too small to tell.
- CUPED using each customer's past 12 month spend removed only 0.04% to 0.10% of the variance, so it changed nothing. The covariates in this dataset barely predict the outcome.
- Caveats. The Mens lift interval (0.46pp to 0.90pp) does not rule out a lift below the 0.5pp bar, no guardrail outcomes such as unsubscribes exist in the data, and the dataset is from 2008 and its rough results are widely known.

## Part 2. Interference in a marketplace

In a marketplace, buyers in the same region compete for the same limited supply. If a discount is tested by randomizing individual buyers, discounted buyers take units that control buyers would have bought. The control group is made worse off by the treatment itself, so the test overstates the effect.

The simulation has 50 regions of 38,426 buyers each, a fixed daily supply per region, and a 14-day test. The base rate and the discount's lift come from Part 1. Each scenario runs 10,000 times. Three designs are compared against the true effect of discounting everyone.

- **User-level.** Half the buyers in each region get the discount.
- **Cluster by region.** 25 of the 50 regions get the discount.
- **Switchback.** Each region gets the discount on 7 random days out of 14.

Supply is set at 7 levels per region, from a tight end where supply runs out almost every day, through a band of 5 levels between no-discount and everyone-discounted demand, to a loose end where it never runs out. Results below are with all regions equal. Effects are in conversions per 10,000 buyer-days. Coverage is the share of runs whose 95% interval contains the true effect.

| Supply | True effect | User-level bias | Cluster bias | Switchback bias | User-level coverage | Cluster coverage | Switchback coverage |
|---|---|---|---|---|---|---|---|
| Band 1 | 0.44 | 2.66 | 0.00 | 0.00 | 0.00% | 99.15% | 99.22% |
| Band 3 | 2.39 | 2.11 | 0.00 | 0.00 | 0.00% | 99.12% | 99.12% |
| Band 5 | 4.34 | 0.55 | 0.00 | 0.00 | 0.02% | 97.28% | 96.90% |
| Loose | 4.90 | 0.00 | 0.00 | 0.00 | 96.99% | 96.89% | 96.84% |

- When supply is limited, the user-level test overstates the effect and its 95% interval almost never contains the true effect. When supply never runs out it works fine.
- Cluster and switchback designs show no bias beyond simulation noise at any supply level.
- With no spread between regions, cluster and switchback coverage came out at 97% to 99%, higher than the "at or a little above 95%" expected before running.
- **The cost of each fix.** When regions differ in base rate (23.41% spread, estimated from Hillstrom zip codes), the cluster design's power drops to 0.3205 at band 1 and 0.9969 at band 2, while switchback, where each region is its own control, stays at 1.00. Switchback here is a best case, since no carryover between days is modeled.

![Bias by design](results/figures/sim_bias.png)
![Coverage by design](results/figures/sim_coverage.png)

Power by design is in [results/figures/sim_power.png](results/figures/sim_power.png).

## Method

- **Part 1.** Sample ratio mismatch check and covariate balance, then two-proportion z-tests for conversion and Welch t-tests plus BCa bootstrap intervals for spend, with Holm correction across the three comparisons. CUPED adjustment, then 11 pre-registered segments (22 tests, one per email per segment) with Benjamini-Hochberg correction.
- **Part 2.** A simulation engine in `src/sim.py` with nested demand and random rationing when demand exceeds supply. Bias, power, and coverage are each reported with their Monte Carlo SEs, across 7 supply levels and 2 region spread levels, plus sensitivity checks with a higher base rate and a smaller lift.
- All math is shown step by step in the notebooks. `src/` holds only the loader, check helpers, and the simulation engine, and is covered by pytest tests that run on every push.

| Notebook | What it does |
|---|---|
| 00_eda_pre_registration | Pooled EDA that checks design assumptions before they were locked |
| 00_power_and_design | Power and sample size for the primary metric |
| 00_segment_family_power | Power for the pre-registered segment cuts |
| 00_cuped_covariate_check | Which covariates are worth using for CUPED |
| 00_sim_design_check | Inputs and market size for the Part 2 simulation |
| 01_sanity_checks | SRM test and covariate balance |
| 02_primary_readout | Conversion and spend readout, Holm correction, dollar impact |
| 03_cuped_and_segments | CUPED and segment effects |
| 04_interference_sim | Part 2 simulation runs and charts |
| 05_readme_tables | Builds the tables in this README from saved results |

## How to run

Requires Python 3.13.

```
git clone https://github.com/luisesparza3347/ab-testing-experiments.git
cd ab-testing-experiments
python -m venv .venv
.venv\Scripts\activate          # Windows; on macOS or Linux, source .venv/bin/activate
pip install -r requirements.txt
pytest
jupyter notebook
```

Run the notebooks in numbered order. The loader downloads the Hillstrom data into `data/` on first use. On a Windows laptop the full set took about 19 minutes. Notebook 04 (the simulation) takes about 14 minutes and notebook 02 (the bootstrap) about 5, and the rest finish in seconds.

On Windows, clone into a short folder path. One JupyterLab file has a long name and can exceed the Windows path length limit if the folder path is very long.
