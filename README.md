# Uplift Modeling and Experimentation Engine

**Which customers should receive a campaign when the budget only covers a fraction of the audience?**

A customer who is likely to purchase may buy anyway. This project will compare targeting customers by purchase probability with targeting those whose purchase probability increases most when contacted.

**Status** — Design stage. No data has been analyzed and no performance claims have been made.

## Planned analysis

1. **Measure the campaign effect.** Define the comparison and primary outcome before analysis. Check assignment counts, reconcile SQL and Python summaries, and report absolute lift with uncertainty.
2. **Estimate how effects vary.** Compare uplift models with random selection and a purchase-probability model. Evaluate ranking with Qini and AUUC.
3. **Choose a policy.** Freeze a targeting rule and evaluate it on held-out data at the same budget as each baseline. Explore how costs and margins affect the decision.

## Data

| Experiment | Role | Limitation |
| --- | --- | --- |
| [Hillstrom email challenge](https://www.tensorflow.org/datasets/catalog/hillstrom) | Compare two email campaigns with a no-email group using visits, purchases and spending | Spending alone does not establish profit |
| [Criteo Uplift](https://huggingface.co/datasets/criteo/criteo-uplift) | Benchmark targeting on a larger advertising experiment | Anonymized features and nonuniform sampling limit business interpretation |

The analysis will use randomized assignment to define groups. Neither experiment directly tests discounts. Any simulated costs, margins and returns will be labeled separately from measured outcomes.

Raw data will stay outside this repository. Criteo lists its dataset under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). See Diemert et al., *A Large Scale Benchmark for Uplift Modeling* (2018), linked from the dataset card.

## First milestone

A one-page Hillstrom experiment report covering the decision, primary comparison, effect estimate, confidence interval and limitations. Reproduction instructions will accompany the first runnable analysis.
