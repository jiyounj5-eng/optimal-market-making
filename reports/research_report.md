# Stochastic Optimal Control for Market Making Under Adverse Selection

**Daniel Jang**

## Abstract

This study examines finite-horizon market making
under stochastic asset prices, inventory risk
and information-dependent order flow.

A reduced Hamilton-Jacobi-Bellman equation
is solved numerically under exponential utility.
The resulting policy is validated against
Monte Carlo estimates and extended through
signal-dependent quote adjustments.

The adaptive strategy is evaluated using
separate tuning and evaluation simulations,
paired statistical comparisons, ablation
analysis and market-regime stress testing.

## 1. Baseline Market Dynamics

The asset mid-price follows arithmetic
Brownian motion:

$$dS_t = \sigma dW_t.$$

Execution intensities are modelled as:

$$\lambda^b = Ae^{-k\delta^b},$$

$$\lambda^a = Ae^{-k\delta^a}.$$

Here, A determines baseline execution intensity,
k controls price sensitivity, and delta denotes
the distance between a quote and the mid-price.

## 2. Risk-Neutral Quote Optimisation

Expected gross execution revenue per unit time
under symmetric quoting is:

$$G(\delta)=2A\delta e^{-k\delta}.$$

Differentiating gives:

$$G'(\delta)=2Ae^{-k\delta}(1-k\delta).$$

The optimal gross-edge quote distance is:

$$\delta^*=\frac{1}{k}.$$

This benchmark excludes inventory risk and
transaction costs from its optimisation.

## 3. Inventory Risk

For fixed inventory q over horizon T:

$$\mathrm{Var}(q(S_T-S_0))
=q^2\sigma^2T.$$

Inventory risk therefore increases quadratically
with the magnitude of inventory.

## 4. Stochastic Optimal Control

Terminal marked-to-market wealth is:

$$V_T=X_T+q_TS_T-c|q_T|.$$

The objective is:

$$\max_{\delta^b,\delta^a}
\mathbb{E}[-e^{-\gamma V_T}].$$

Using the exponential utility ansatz:

$$u(t,x,s,q)
=-e^{-\gamma(x+qs+h_q(T-t))},$$

the control problem reduces to a system
of coupled nonlinear differential equations.

Writing remaining time as tau:

$$
\frac{\partial h_q}{\partial \tau}
=-\frac{\gamma\sigma^2q^2}{2}
+H(h_{q+1}-h_q)
+H(h_{q-1}-h_q).
$$

The Hamiltonian is:

$$
H(D)=\max_{\delta\geq0}
\frac{Ae^{-k\delta}}{\gamma}
[1-e^{-\gamma(\delta-f+D)}].
$$

The optimal quote distance is:

$$
\delta^*(D)=
\max\left(
0,
\frac{\log(1+\gamma/k)}{\gamma}
+f-D
\right).
$$

The terminal condition is:

$$h_q(0)=-c|q|.$$

At inventory boundaries, executions that
would increase absolute inventory beyond
the permitted state space are disabled.

## 5. Informational Market Extension

The underlying dynamics of the market signal
are represented by an Ornstein-Uhlenbeck process:

$$dZ_t=-\theta Z_tdt+\eta dB_t.$$

The simulated market uses a clipped version
of this signal, denoted by Z-bar.

Price dynamics become:

$$dS_t=\beta\bar Z_tdt+\sigma dW_t.$$

Execution intensities become:

$$\lambda^b_t
=Ae^{-k\delta^b_t-\alpha\bar Z_t},$$

$$\lambda^a_t
=Ae^{-k\delta^a_t+\alpha\bar Z_t}.$$

Ignoring clipping in the forecasting formula,
the conditional expected cumulative price drift
over remaining horizon tau is approximated by:

$$
F_t=
\frac{\beta \bar Z_t}{\theta}
(1-e^{-\theta\tau}).
$$

The adaptive strategy shifts the numerical
HJB quotes using this forecast and widens
the side exposed to directional order flow.

This is a heuristic approximation rather than
an exact solution of the augmented stochastic
control problem.

## 6. Experimental Design

The research uses shared market paths across
strategies within each experiment.

Adaptive parameters are selected on 3,000
simulation paths and evaluated on 10,000
separate paths.

Robustness testing uses 5,000 market paths
per scenario across fourteen scenarios.

Certainty equivalent is defined as:

$$
CE=-\frac{1}{\gamma}
\log\mathbb{E}[e^{-\gamma V_T}].
$$

The empirical estimate is:

$$
\widehat{CE}=
-\frac{1}{\gamma}
\log\left(
\frac{1}{n}\sum_{i=1}^{n}
e^{-\gamma V_i}
\right).
$$

Paired statistical inference uses common
market paths to account for dependence
between competing strategy outcomes.

## 7. Results


The theoretical HJB certainty equivalent is
£2.368413, compared with
£2.363039 in simulation.

The relative discrepancy is
0.227%.

Under the reference informational environment,
the adaptive policy improves mean net P&L
from £1.9621 to
£2.8259.

Certainty equivalent increases from
£1.4394 to
£2.4735.

This represents a
71.84%
improvement in certainty equivalent and a
14.57%
reduction in P&L volatility.

The adaptive strategy achieves statistically
significant utility improvements relative to
the non-adaptive HJB benchmark in
12 of
14 simulated regimes
after Holm adjustment.

## 8. Discussion

The numerical HJB strategy demonstrates
the importance of incorporating inventory
risk directly into the optimisation objective.

The informational experiments suggest that
a market maker can benefit from incorporating
predictive signals into dynamic quote placement
when those signals are reliable.

However, adaptation introduces model risk.
Performance deteriorates when information is
uninformative or its assumed directional
relationship is incorrect.

The results therefore support conditional
rather than universal benefits from adaptation.

## 9. Limitations

The study uses hypothetical synthetic markets.
It does not establish empirical profitability.

The adaptive strategy is heuristic and
assumes access to an observable signal.

Execution intensities omit queue position,
latency and endogenous market impact.

The base HJB policy is recalculated for known
market parameter changes during stress testing.

The numerical and statistical validation
procedures provide evidence of internal
consistency but do not prove real-market
generalisability.

## 10. Conclusion

This research integrates stochastic price
modelling, execution processes, numerical
optimal control and statistical validation
within a market-making framework.

Signal-adaptive quoting improves estimated
utility across most of the simulated regimes,
but its effectiveness depends on the quality
and specification of the informational signal.

Future work could investigate empirical
calibration, partially observed signals,
robust stochastic control and an exact
multi-state HJB formulation.


## References

- Avellaneda and Stoikov (2008).
  High-frequency trading in a limit order book.
- Guéant, Lehalle and Fernandez-Tapia (2013).
  Dealing with the inventory risk:
  A solution to the market making problem.
- Cartea, Jaimungal and Penalva (2015).
  Algorithmic and High-Frequency Trading.
