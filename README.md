# Jackknife bias correction: when does unbiased beat biased?

A small study in R on the jackknife, one of the oldest resampling methods. The question is simple: if we remove the bias of an estimator, does it always get better?

Short answer: **no**. It depends on the true parameter.

## The setup

We have $n$ independent coin flips $X_1, \dots, X_n \sim \text{Bernoulli}(\theta)$ and we want to estimate $\theta^2$ (the probability that two independent flips are both 1).

* The natural estimator is the MLE $\bar X^2$. It is **biased**: on average it is too high by exactly $\theta(1-\theta)/n$.
* The jackknife recomputes the estimator $n$ times, each time leaving out one observation, and uses this to remove the bias. For Bernoulli data it simplifies to $S(S-1)/(n(n-1))$, where $S$ is the number of ones, and it is **exactly unbiased**.

Both results are derived in the report and then checked with a Monte Carlo simulation ($M = 10{,}000$ replications for 12 combinations of $\theta$ and $n$) and with exact calculations from the Binomial distribution.

## Main results

| | MLE $\bar X^2$ | Jackknife |
|---|---|---|
| Bias | $\theta(1-\theta)/n$ (too high) | 0 |
| MSE, $\theta = 0.2$, $n = 5$ | 0.0113 | 0.0076 (33% lower) |
| MSE, $\theta = 0.8$, $n = 5$ | 0.0721 | 0.0836 (16% higher) |

The jackknife has zero bias but more variance. Because $\text{MSE} = \text{Bias}^2 + \text{Variance}$, it only wins when the bias is a big part of the total error, which happens for small $\theta$.

![Exact MSE for all values of theta](figures/exact_mse_all_theta.png)

The exact MSE curves cross at about $\theta = 0.51$ for $n = 5$ and $\theta = 0.53$ for $n = 10$. Below that point the jackknife is better, above it the biased MLE is better. For large $n$ the two are almost the same.

![Simulated MSE as a function of n](figures/mse_vs_n.png)

## Files

* `jackknife_bias_correction.Rmd`: the full report (theory, code, results, discussion)
* `jackknife_bias_correction.html`: the knitted report, readable in a browser
* `figures/`: the plots used in this README

## How to run

Open `jackknife_bias_correction.Rmd` in RStudio and click **Knit**. Only base R is used, plus `rmarkdown` and `knitr` for knitting. The seed is fixed (`set.seed(2026)`), so the numbers are reproducible. The simulation takes 1 to 3 minutes.

## References

* Casella, G. and Berger, R. L. (2002). *Statistical Inference*, 2nd edition. Exercise 7.66.
* Quenouille, M. H. (1956). Notes on bias in estimation. *Biometrika*, 43(3/4), pp. 353-360.

## Author

Akshat Dhingra
