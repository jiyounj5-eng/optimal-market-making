# Stochastic Optimal Control for Market Making Under Adverse Selection

### Numerical HJB Optimisation, Signal-Adaptive Quoting and Monte Carlo Robustness Analysis

**Author:** Daniel Jang

## Executive Summary

This project investigates optimal market-making
strategies under inventory risk, stochastic price
movements and information-dependent order flow.

A numerical Hamilton-Jacobi-Bellman (HJB) solver
is developed and validated against Monte Carlo
simulations. A signal-adaptive extension is then
evaluated under informational risk and across
multiple market regimes.

The experiments comprise
678,000
strategy-path evaluations.

## Key Results

| Metric | Result |
|---|---:|
| HJB theoretical-simulation discrepancy | 0.227% |
| Adaptive mean P&L improvement | 44.03% |
| Certainty equivalent improvement | 71.84% |
| P&L volatility reduction | 14.57% |
| Significant improvements across regimes | 12/14 |
| Paired bootstrap replications | 2,000 |

Adaptive improvements are measured relative
to the non-adaptive numerical HJB benchmark
under the reference informational market.

All results are obtained from synthetic market
simulations, not historical trading data.

## 1. Research Question

How should a market maker dynamically adjust
bid and ask quotes to balance execution revenue,
inventory exposure and informational risk?

## 2. Mathematical Framework

The baseline model incorporates:

- Arithmetic Brownian motion for asset prices.
- Poisson processes for order arrivals.
- Exponential price-dependent execution intensities.
- Exponential utility and inventory risk.
- Transaction and terminal liquidation costs.
- Finite-horizon stochastic optimal control.

The informational extension incorporates:

- An Ornstein-Uhlenbeck market signal.
- Signal-dependent price drift.
- Directional execution intensities.
- Adaptive bid and ask quote adjustments.

## 3. Numerical HJB Optimisation

The reduced HJB equation is solved numerically
over a finite inventory state space using
adaptive Runge-Kutta integration.

The solution contains
61 inventory states
and 1001 time points.

The theoretical initial certainty equivalent is
£2.368413, compared with a
Monte Carlo estimate of £2.363039.

![HJB optimal quoting policy](figures/hjb_optimal_policy.png)

![HJB value function](figures/hjb_value_function.png)

## 4. Signal-Adaptive Market Making

The numerical HJB policy is extended using
directional price forecasts and asymmetric
order-flow adjustments.

Sixteen parameter combinations are evaluated
on 3,000 tuning paths. The selected parameters
are subsequently evaluated on 10,000 separate
market paths.

Selected weights:

- Directional drift: 0.5
- Order-flow adjustment: 0.5

![Parameter tuning](figures/adaptive_parameter_heatmap.png)

![Adaptive strategy comparison](figures/adaptive_risk_return.png)

## 5. Ablation Analysis

The adaptive strategy is decomposed into its
directional forecasting and order-flow components.

The results indicate that directional forecasting
accounts for most of the improvement, with
additional benefit from order-flow adjustment
in the reference informational environment.

![Ablation study](figures/adaptive_ablation.png)

## 6. Robustness and Failure Conditions

The strategy is evaluated across
14 hypothetical market regimes.

Adaptive weights and informational assumptions
remain fixed during stress testing.

The base HJB policy is recalculated for known
changes in volatility, liquidity and costs.

Statistically significant improvements over
the non-adaptive HJB benchmark are observed in
12 regimes
after Holm multiple-comparison correction.

Performance deteriorates when:

- The market signal contains no useful information.
- The assumed relationship between the signal
  and future prices is reversed.

These results demonstrate the importance of
signal reliability and model specification.

![Stress testing](figures/stress_robustness_heatmap.png)

![Paired confidence intervals](figures/stress_confidence_intervals.png)

## 7. Statistical and Numerical Validation

Validation procedures include:

- Theoretical distribution checks.
- Analytical versus numerical quote optimisation.
- P&L accounting reconciliation.
- Inventory boundary sensitivity.
- HJB symmetry and terminal condition checks.
- Independent parameter evaluation.
- Paired confidence intervals.
- Holm multiple-comparison correction.
- Paired bootstrap resampling.
- Time-step sensitivity analysis.

![Bootstrap validation](figures/bootstrap_ce_distribution.png)

![Time-step sensitivity](figures/time_step_convergence.png)

## 8. Repository Structure

```text
optimal-market-making/
    Optimal_Market_Making.ipynb
    figures/
    models/
    results/
    reports/
    requirements.txt
    README.md
```

## 9. Reproducibility

The notebook was developed in Google Colab.

Software dependencies are recorded in
requirements.txt. Experimental parameters,
random seeds and numerical outputs are included
in the repository.

To reproduce the experiments, open the notebook
in Google Colab, configure the project directory
and execute the cells sequentially.

Following a Colab session restart and full notebook execution, all 13 selected reference output files matched the original results.

Independent reproduction on another machine has not yet been tested.

Large simulation output files may be stored in compressed GZIP (.gz) format to accommodate GitHub's file-size restrictions. Compressed CSV files can be read directly using pandas.read_csv() or decompressed to recover the original files without data loss.

The notebook's reference-comparison and packaging cells are specific to the original Google Colab workflow. New users should generate their own reference outputs before repeating the reproducibility test and may skip the interactive publication cells.
## 10. Limitations

- All market environments are simulated.
- Model parameters are hypothetical rather than
  empirically calibrated.
- The informational signal is assumed observable.
- The adaptive policy is a heuristic extension,
  not an exact solution of the expanded HJB.
- Execution modelling omits realistic queue
  priority, latency and market impact.
- Stress tests assume knowledge of certain
  changing market parameters.
- Time-step sensitivity does not establish
  formal numerical convergence.
- Statistical intervals are conditional on
  the simulated data-generating process.
- Simulation performance does not establish
  live trading profitability.

## 11. References

1. Avellaneda, M. and Stoikov, S. (2008).
   High-frequency trading in a limit order book.
   Quantitative Finance, 8(3), 217-224.

2. Guéant, O., Lehalle, C.-A. and
   Fernandez-Tapia, J. (2013).
   Dealing with the inventory risk:
   A solution to the market making problem.
   Mathematics and Financial Economics,
   7, 477-507.

3. Cartea, A., Jaimungal, S. and
   Penalva, J. (2015).
   Algorithmic and High-Frequency Trading.
   Cambridge University Press.


## Development Disclosure

AI assistance was used in developing the
mathematical framework, Python implementation,
statistical experiments and documentation.

The results were generated by executing the
notebook in Google Colab. This is an independent
learning and portfolio project, not a production
trading system or peer-reviewed publication.
