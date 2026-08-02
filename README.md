# Age and Content Creation: An NBD Analysis of Weekly Posting Behavior on Instagram

Modeling weekly Instagram posting counts with the Negative Binomial Distribution (NBD) to test whether age shapes not just *how much* people post, but the entire **distributional structure** of content creation.

Most analyses of social platforms compare averages: who posts more, and by how much. Averages hide the thing that actually drives a platform. Two demographic groups can post at the same mean rate while differing enormously in how that activity is spread across individuals — one group of consistent contributors, another where a small minority produces nearly everything. This project models the full count distribution instead of the mean, and finds that age reorganizes the shape of posting behavior, not only its level.

---

## Headline findings

**Teens post the most and behave the most alike.** Teens average 10.29 posts/week with a shape parameter of **r = 26.79** — roughly six times higher than any other group. A high `r` means individual posting propensities cluster tightly, so "the average teenager" is a genuinely meaningful description rather than an abstraction hiding a wide spread.

**Young Adults post less on average but vary the most.** At 7.60 posts/week and **r = 4.49**, the 20–29 cohort has the lowest `r` and the highest variance-to-mean ratio (2.39) of any age group. Some are prolific creators, many post rarely — a demographic split between casual users and active micro-creators.

**Segmenting by age is a structural improvement, not a cosmetic one.** A Likelihood Ratio Test against a single pooled NBD gives **LRT = 34,184 on 6 degrees of freedom** — an enormous improvement bought with only six extra parameters. The age groups are not slightly different versions of one population; they are different count processes.

**Posting inequality rises with age.** Among teens, it takes **67.2%** of users to account for 80% of all posts — a relatively even distribution. Among the 50+ group, only **55.5%** of users do, and the top 10% produce 23.2% of posts. The classic power-law concentration everyone assumes about social media is real, but it emerges with age rather than being uniform across the platform.

The mechanism is coherent: high-`r` groups produce flatter Lorenz curves because individual rates cluster, while low-`r` groups concentrate activity in a small set of high-propensity users. Connecting the NBD shape parameter to observed inequality is what makes the model more useful than comparing histograms.

---

## Results

### Descriptive statistics

| Segment | N | Mean | Variance | Var/Mean | % Zeros |
|---|---|---|---|---|---|
| Full sample | 100,000 | 5.98 | 15.29 | 2.56 | 2.22% |
| Teens (13–19) | 13,308 | 10.29 | 14.13 | 1.37 | 0.02% |
| Young Adults (20–29) | 19,116 | 7.60 | 18.20 | 2.39 | 1.16% |
| Midlife (30–49) | 37,666 | 4.82 | 8.70 | 1.81 | 2.72% |
| 50+ (50–65) | 29,910 | 4.49 | 8.35 | 1.86 | 3.25% |

A full-sample variance-to-mean ratio of 2.56 rules out Poisson and motivates the NBD.

### NBD parameter estimates

| Age group | N | r | α | E[x] | Var[x] | Log-likelihood | χ² | p |
|---|---|---|---|---|---|---|---|---|
| Full sample | 100,000 | 3.70 | 0.62 | 5.98 | 15.65 | −267,798 | 1,075 | ≈0 |
| Teens (13–19) | 13,308 | 26.79 | 2.60 | 10.30 | 14.25 | −36,051 | 15.5 | 0.62 |
| Young Adults (20–29) | 19,116 | 4.49 | 0.585 | 7.68 | 20.82 | −51,690 | 261.2 | ≈0 |
| Midlife (30–49) | 37,666 | 5.68 | 1.179 | 4.82 | 8.90 | −91,498 | 409.8 | ≈0 |
| 50+ (50–65) | 29,910 | 5.13 | 1.144 | 4.49 | 8.41 | −71,468 | 338.7 | ≈0 |

A note on the chi-square values: with 19,000–37,000 observations per group, the test has enough power to flag trivially small deviations, so significance here is not evidence of model failure. The visual histogram overlays are the appropriate diagnostic, and they show the NBD tracking the data closely. The teen fit (p = 0.62) is near-textbook, which follows directly from that group's tight homogeneity.

### Concentration

| Segment | % users for 80% of posts | % posts from top 20% | % posts from top 10% |
|---|---|---|---|
| Full sample | 55.0% | 40.5% | 23.5% |
| Teens (13–19) | 67.2% | 30.8% | 16.9% |
| Young Adults (20–29) | 58.3% | 37.0% | 20.8% |
| Midlife (30–49) | 56.7% | 39.0% | 22.2% |
| 50+ (50–65) | 55.5% | 40.3% | 23.2% |

![Lorenz curves by age group](figures/sampled_lorenz_age_groups.png)

![Observed vs. expected fits by age group](figures/sampled_hist_age_groups.png)

---

## Method

1. **Sampling.** Draw a reproducible random sample of 100,000 users (seed = 42) from ~1.55M records. The full dataset is unwieldy for spreadsheet-based diagnostics, and at that size goodness-of-fit statistics are dominated by noise from sample size alone.
2. **Overdispersion check.** Compare variance to mean against the Poisson benchmark (var = mean). The observed ratio of 2.56 justifies the NBD.
3. **Segmentation.** Split into Teens (13–19), Young Adults (20–29), Midlife (30–49), and 50+ (50–65).
4. **Estimation.** Fit NBD parameters `r` and `α` by maximum likelihood, per segment and pooled.
5. **Model comparison.** Likelihood Ratio Test of four segment-specific models against the single pooled model.
6. **Concentration analysis.** Build empirical Lorenz curves and concentration metrics per segment to connect the estimated `r` to observed posting inequality.

## Repository layout

```
notebooks/
  nbd_age_group_analysis.ipynb   Main analysis: sampling, segmentation, fits, Lorenz curves
  nbd_analysis_sampled.ipynb     Earlier exploratory pass on the pooled sample
paper/
  age-and-content-creation-nbd-analysis.pdf    Full write-up (typeset)
  age-and-content-creation-nbd-analysis.docx   Same paper, editable source
  notebook-export.pdf                          Notebook with outputs rendered
figures/
  sampled_hist_full_sample.png     Full-sample distribution of weekly posts
  sampled_hist_age_groups.png      Observed vs. expected, per age group
  sampled_hist_age_overlay.png     Age groups overlaid on one axis
  sampled_lorenz_age_groups.png    Lorenz curves by age group
results/
  summary_stats_age_groups.csv     Mean, variance, var/mean, % zeros per segment
  concentration_age_groups.csv     Concentration metrics per segment
  combined_age_group_histograms.csv
  histogram_*.csv / .xlsx          Observed vs. expected frequencies per segment
  intagram_models.xlsx             Excel workbook with the fitted NBD models
```

## Reproducing

The raw dataset is **not committed** — it is a 439 MB CSV, well beyond what belongs in a Git repository. Download it directly:

**Source:** [Social Media User Activity Dataset](https://www.kaggle.com/datasets/sadiajavedd/social-media-user-activity-dataset) (Kaggle)

```bash
git clone git@github.com:ROYBRUNO81/Instagram-Posting-Behavior.git
cd Instagram-Posting-Behavior

python -m venv .venv && source .venv/bin/activate
pip install pandas numpy matplotlib scipy jupyter

# place instagram_usage_lifestyle.csv in the repo root, then:
jupyter notebook notebooks/nbd_age_group_analysis.ipynb
```

The notebook reads `posts_created_per_week` and samples with a fixed seed, so the figures and tables above regenerate exactly.

## Limitations

- **The dataset is synthetic.** It simulates Instagram usage rather than recording it. The distributional properties look realistic and the modeling is sound, but no claim is made about actual Instagram user behavior.
- **The analysis is cross-sectional.** The NBD assumes each user's propensity is stationary over the observation window. Real posting behavior evolves with life stage and platform changes.
- **Age is one source of heterogeneity among many.** Geography, income, gender, and content niche likely explain additional within-group variation. The residual chi-square deviations for the non-teen groups suggest unmodeled subpopulation structure — a mixture of NBDs or a covariate-based model would likely reduce them.

## Context

Written for MKTG 4760 (Applied Probability Models in Marketing) at the University of Pennsylvania.

Bruno Ndiba Mbwaye Roy — [GitHub](https://github.com/ROYBRUNO81) · [brunombw.com](https://brunombw.com)
