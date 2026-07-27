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

For a particular model with an exposure (*e.g.* red meat - X) an outcome (*e.g.* heart disease - Y) and a confounder (*e.g.* smoking - Z):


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

smoking.frac <- 0.12
meat.smoking.frac <- 0.8
meat.nonsmoking.frac <- 0.3
```

::: {.cell-output-display}
![Back-door path from red meat to heart disease through smoking](backdoor-adjustments_files/figure-html/fig-backdoor-dag-1.png){#fig-backdoor-dag width=672}
:::
:::


## Simple Model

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

A practical example is shown below where the rate of smoking is 0.12, the rate of eating meat is 0.8 among smokers and 0.3 among non-smokers.  Disease rates are simulated as:

* x = 0, z = 0 (non-smoker, no red meat): 0.050
* x = 1, z = 0 (non-smoker, meat eater): 0.056
* x = 0, z = 1 (smoker, no red meat): 0.100
* x = 1, z = 1 (smoker, meat eater): 0.111


::: {.cell}

```{.r .cell-code}
library(dplyr)
library(knitr)

set.seed(42)
n <- 1e6

d <- tibble(
  z = rbinom(n, 1, 0.40),                          # smoking, the odds of which are 40% from a binomial distribution
  x = rbinom(n, 1, ifelse(z == 1, meat.smoking.frac, 0.30)),    # red meat
  y = rbinom(n, 1, 0.05 + 0.006 * x + 0.05 * z)  # Outcome model: baseline 5%, meat adds ~0.6pp, smoking adds ~5pp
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

estimate_sd <- 0.1
```
:::


This simulation shows a naive effect of red meat consumption on cardiovascular disease of 0.0304303 and a smoking-adjusted effect of 0.0060488

## Propagation of Error In Effect Estimates

This presumes a standard deviation in each of the disease estimates of 0.1


::: {.cell}

```{.r .cell-code}
library(dplyr)
library(purrr)

set.seed(42)

logit     <- function(p) log(p / (1 - p))
inv_logit <- function(x) 1 / (1 + exp(-x))

# Central values and uncertainty (SD on the logit scale)
cells <- tribble(
  ~x, ~z, ~p_center,
   0,  0, 0.050,   # non-smoker, low meat  -> baseline
   1,  0, 0.056,   # non-smoker, high meat -> 0.05 * 1.11
   0,  1, 0.100,   # smoker, low meat      -> 0.05 * 2.0
   1,  1, 0.111    # smoker, high meat     -> 0.05 * 1.11 * 2.0
)

sd_logit <- estimate_sd   # ~ +/- 1.5pp on a 5% risk; roughly matches a Beta(50, 950) baseline
p_smoke  <- 0.116  # CDC/NHIS 2022 adult smoking prevalence

one_draw <- function(i) {
  probs <- cells |>
    mutate(p = inv_logit(rnorm(n(), logit(p_center), sd_logit)))
  
  # Back-door adjustment computed analytically from the drawn parameters
  p_do1 <- probs$p[probs$x == 1 & probs$z == 0] * (1 - p_smoke) +
           probs$p[probs$x == 1 & probs$z == 1] * p_smoke
  p_do0 <- probs$p[probs$x == 0 & probs$z == 0] * (1 - p_smoke) +
           probs$p[probs$x == 0 & probs$z == 1] * p_smoke
  
  tibble(draw = i, effect = p_do1 - p_do0)
}

draws <- map_dfr(1:5000, one_draw)

draws |>
  summarise(
    mean   = mean(effect),
    median = median(effect),
    lo95ci = quantile(effect, 0.025),
    hi95ci = quantile(effect, 0.975)
  ) |>
  kable(caption = "Summary of effect estimates", digits = 4)
```

::: {.cell-output-display}


Table: Summary of effect estimates

|   mean| median|  lo95ci| hi95ci|
|------:|------:|-------:|------:|
| 0.0067| 0.0067| -0.0064| 0.0191|


:::

```{.r .cell-code}
library(ggplot2)

ggplot(draws, aes(effect)) +
  geom_histogram(bins = 60) +
  geom_vline(xintercept = 0.0067, linetype = "dashed") +
  geom_vline(xintercept = 0, linetype = "dashed", color="yellow") +
  labs(x = "Adjusted risk difference, P(Y|do(X=1)) - P(Y|do(X=0))") +
  theme_classic(base_size=16)
```

::: {.cell-output-display}
![](backdoor-adjustments_files/figure-html/error-propagation-1.png){width=672}
:::
:::

