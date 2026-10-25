# Computational Statistics & Statistical Inference

**Monte Carlo experiments · Confidence intervals · Resampling · Sequential tests · Robust estimation**

Twelve coursework notebooks exploring how statistical procedures behave under finite samples, distributional assumptions and measurement error. The emphasis is on connecting mathematical formulas with numerical experiments: empirical coverage, interval width, estimator variability, hypothesis-test behaviour and uncertainty propagation.

## Start here

| Question | Notebook |
| --- | --- |
| Do nominal 95% intervals achieve their stated coverage? | [Confidence intervals, jackknife and bootstrap](09.29.2025/29.09.2025.ipynb) |
| How much data do extreme quantiles need? | [Exact and asymptotic quantile intervals](10.13.2025/13.10.2025.ipynb) |
| How can evidence accumulate sequentially? | [Sequential probability ratio tests](11.24.2025/24.11.2025.ipynb) |
| How do estimation criteria respond to noise and outliers? | [L2, L1 and minimax regression](12.01.2025/01.12.2025.ipynb) |
| How do noise and a signal affect estimated dependence? | [Autocorrelation experiments](12.08.2025/08.12.2025.ipynb) |

These are numerical studies of statistical methods, with assumptions and simulation settings defined inside each notebook. They provide the statistical foundations for my work on [forecasting](https://github.com/jeck5iv/highload-context-ensemble-forecasting) and [FX signal evaluation](https://github.com/jeck5iv/fx-signal-research).

## Notebook map

| Date | Topics |
| --- | --- |
| [08 Sep 2025](09.08.2025/08.09.2025.ipynb) | Random-variable generators, empirical characteristic functions and a subset of randomness tests |
| [15 Sep 2025](09.15.2025/09.15.2025.ipynb) | Estimator variance and second moments under uniform sampling |
| [22 Sep 2025](09.22.2025/22.09.2025.ipynb) | Finite differences, complex-step derivatives and propagated error |
| [29 Sep 2025](09.29.2025/29.09.2025.ipynb) | Mean intervals, empirical coverage, width, jackknife and bootstrap |
| [06 Oct 2025](10.06.2025/06.10.2025.ipynb) | Order statistics, quantile resampling and irreducible measurement error |
| [13 Oct 2025](10.13.2025/13.10.2025.ipynb) | Exact and asymptotic intervals for medians and tail quantiles |
| [20 Oct 2025](10.20.2025/20.10.2025.ipynb) | Variance, median absolute deviation, sample size and interval sensitivity |
| [17 Nov 2025](11.17.2025/17.11.2025.ipynb) | Hypothesis tests based on confidence intervals and boundary cases |
| [24 Nov 2025](11.24.2025/24.11.2025.ipynb) | Sequential tests for medians, variance, quantiles and interquantile ranges |
| [01 Dec 2025](12.01.2025/01.12.2025.ipynb) | Regression criteria, parameter variability and outlier rejection |
| [08 Dec 2025](12.08.2025/08.12.2025.ipynb) | Autocorrelation, ensemble confidence intervals and correlation-time estimates |
| [15 Dec 2025](12.15.2025/15.12.2025.ipynb) | Monte Carlo uncertainty propagation, root finding and interval bounds |

## Working with the notebooks

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Run the selected notebook from its first cell. Simulation counts can be substantial; start by inspecting its settings. Saved outputs are the original coursework records and have not all been regenerated for this documentation update. The dependency file lists the libraries used by the notebooks; it is not a reconstruction of the original exact environment.

Original Russian assignment statements are retained alongside the notebooks. Directory names use `MM.DD.YYYY`; notebook filenames generally use `DD.MM.YYYY`.
