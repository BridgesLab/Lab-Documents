---
title: "Learning about backdoor adjustments for causal inference"
author: "Dave Bridges"
date: "2026-07-27"
editor: source
format: 
  html:
    toc: true
    toc-location: right
    keep-md: true
    code-fold: true
    code-summary: "Show the code"
    fig-path: "figures-causal/"
  gfm:
    html-math-method: webtex
theme: journal
execute:
  echo: true
  warning: false
---

For a particular model with an exposure (*e.g.* red meat - X) an outcome (*e.g.* heart disease - Y) and a confoudner (*e.g.* smoking - Z):


::: {.cell}

```{.r .cell-code}
library(ggdag)
library(ggplot2)

dag <- dagify(
  y ~ x + z,
  x ~ z,
  exposure = "x",
  outcome = "y",
  labels = c(
    x = "Red meat",
    y = "Heart disease",
    z = "Smoking"
  ),
  coords = list(
    x = c(x = 0, y = 2, z = 1),
    y = c(x = 0, y = 0, z = 1)
  )
)

ggdag(dag, use_labels = "label", text = FALSE) +
  theme_dag() 

smoking.frac <- 0.4
meat.smoking.frac <- 0.8
meat.nonsmoking.frac <- 0.3
```

::: {.cell-output-display}
![Back-door path from red meat to heart disease through smoking](backdoor-adjustments_files/figure-html/fig-backdoor-dag-1.png){#fig-backdoor-dag width=672}
:::
:::


For a model like this

$$P(Y=y|\text{do}(X=x)) = \sum_z(P(Y=y|X=x,Z=z)\cdot P(Z=z)$$
or in this case
$$
\begin{aligned}
P(\text{CVD} \mid do(\text{Red Meat})) 
&= \sum_z P(\text{CVD} \mid X=\text{Red Meat},\, Z=z)\cdot P(Z=z)\\
&= P(\text{CVD} \mid \text{Red Meat, Non-Smoker})\cdot P(\text{Non-Smoker})\\
&\quad + P(\text{CVD} \mid \text{Red Meat, Smoker})\cdot P(\text{Smoker})
\end{aligned}
$$

The probability of heart disease if everyone ate red meat equals: the disease rate among meat-eating smokers , weighted by the fraction of smokers in the whole population, plus the disease rate among meat-eating non-smokers , weighted by the fraction of non-smokers.

A practical example is shown below where the rate of smoking is 0.4, the rate of eating meat is 0.8 among smokers and 0.3 among non-smokers.  Disease rates are simulated as:

* x = 0, z = 0 (non-smoker, no red meat): 0.10
* x = 1, z = 0 (non-smoker, meat eater): 0.15
* x = 0, z = 1 (smoker, no red meat): 0.25
* x = 1, z = 1 (smoker, meat eater): 0.30


::: {.cell}

```{.r .cell-code}
library(dplyr)

set.seed(42)
n <- 1e6

d <- tibble(
  z = rbinom(n, 1, 0.40),                          # smoking, the odds of which are 40% from a binomial distribution
  x = rbinom(n, 1, ifelse(z == 1, meat.smoking.frac, 0.30)),    # red meat
  y = rbinom(n, 1, 0.10 + 0.05 * x + 0.15 * z)     # heart disease
)

# Naive (confounded) contrast
naive <- d |>
  group_by(x) |>
  summarise(p_y = mean(y)) |>
  summarise(effect = diff(p_y))

# Back-door adjustment: stratum-specific P(Y | X, Z), weighted by marginal P(Z)
adjusted <- d |>
  group_by(z, x) |>
  summarise(p_y = mean(y), .groups = "drop") |>
  left_join(d |> count(z) |> mutate(w = n / sum(n)), by = "z") |>
  group_by(x) |>
  summarise(p_do = sum(p_y * w)) |>
  summarise(effect = diff(p_do))
```
:::


This simulation shows a naive effect of red meat consumption on cardiovascular disease of 0.1216619 and a smoking-adjusted effect of 0.0498173
