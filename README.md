# A/B Test Analysis: Old vs New Landing Page

VirtualWorks Data Science internship – Task 3

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/littlepasluv/landing-page-ab-test/blob/main/AB_Test_Landing_Page.ipynb)

## The experiment
A fictional online shop tested a new landing page (shorter form, bigger product photos) against the old one from 1–21 September 2026. Visitors were randomly assigned to `control` (old page) or `treatment` (new page). The metric is conversion: did the visitor place an order in the same session. The business says the new page is worth its cost only if it lifts conversion by **at least 1 percentage point**.

**Data:** `landing_page_ab_test.csv` (120,995 visits) and `experiment_brief.pdf`, from the VirtualWorks Task 3 project files. Synthetic data made by VirtualWorks for practice; allowed for this task and in a portfolio.

## Data checks and cleaning
| Step | Rows before | Rows after | Removed | Why |
|---|---:|---:|---:|---|
| 1. Drop exact duplicate rows | 120,995 | 120,920 | 75 | Same visit logged twice |
| 2. Drop group/page mismatches | 120,920 | 119,740 | 1,180 | Tracking bug: we can't tell which page the user saw |
| 3. Drop users who appear in both groups | 119,740 | 118,636 | 1,104 | 560 users saw both pages, so their result can't be credited to one page |
| 4. Keep first visit per user | 118,636 | 118,636 | 0 | Each user counts once (independence) |

The final split is 59,285 / 59,351 (sample-ratio check p = 0.85, balanced).

## Hypotheses
- **H0:** the conversion rates of the two pages are equal.
- **H1:** they differ (two-sided).
- **Significance level:** α = 0.05

## Results
| Metric | Value |
|---|---|
| Users, old page | 59,285 |
| Users, new page | 59,351 |
| Conversion rate, old page | 11.97% |
| Conversion rate, new page | 12.56% |
| Difference (new − old) | +0.59 percentage points (+4.9% relative) |
| Two-proportion z-test | z = 3.10, **p = 0.0020** |
| Chi-square test | χ² = 9.59, p = 0.0020 |
| 95% CI of the difference | **+0.22 to +0.96 percentage points** |
| Business threshold | +1.00 percentage point |

**What the p-value means:** if the new page truly made no difference, a gap this big would show up only about 2 times in 1,000 just from random assignment. That is rare, so we reject H0. It is *not* the probability that a hypothesis is true.

**Is it big enough to matter?** No. The lift is probably real, but the whole 95% interval is below the 1-point threshold, so even the most optimistic estimate falls short of what the business needs.

## Recommendation for the manager
**Keep the old page for now.** The new page brings about 0.6 extra orders per 100 visitors, and that gain is very likely real. But you need at least 1 extra order per 100 visitors to cover its cost, and even our best-case estimate (0.96) doesn't reach that. Next, test the cheaper part on its own (shorter form *or* bigger photos), or cut the new page's running cost and re-check the break-even point.

## Files
- `AB_Test_Landing_Page.ipynb` – the full analysis, with outputs
- `landing_page_ab_test.csv` – the data
- `experiment_brief.pdf` – the experiment brief
- `requirements.txt` – Python packages

## How to run
Click the Colab badge and choose **Runtime → Run all**; the notebook downloads the CSV itself. Locally: `pip install -r requirements.txt` then `jupyter notebook`.
