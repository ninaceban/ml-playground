# Will the Customer Accept the Coupon?

## Project overview

This exploratory analysis investigates which customer characteristics and driving scenarios are associated with coupon acceptance. It includes the assignment's bar-coupon comparisons and an independent investigation of coffee-house coupons.

The analysis follows the early stages of **CRISP-DM**: understand the question, explore the data, and prepare it for descriptive comparisons. The code and visualizations are available in [`prompt.ipynb`](prompt.ipynb).

### Key findings

- **56.84%** of all coupon offers were accepted.
- Bar coupons had a **41.00%** acceptance rate. Acceptance was much higher among observations reporting more than three monthly bar visits: **76.88%**, compared with **37.06%** for three or fewer visits.
- Coffee-house coupons had a **49.92%** acceptance rate. Acceptance was higher among regular coffee-house visitors and peaked at **68.59%** for those reporting 4–8 monthly visits.
- Coffee coupon acceptance was highest at **10 AM (64.07%)**.
- Overall coffee acceptance differed by only **1.40 percentage points** between men and women. The direction of the difference varied by time of day.

These are descriptive associations, not evidence that a particular characteristic causes coupon acceptance.

## Dataset and method

The dataset comes from the UCI Machine Learning Repository and was collected through an Amazon Mechanical Turk survey, as described in the assignment. Respondents considered hypothetical driving scenarios and indicated whether they would accept a coupon.

- **Source file:** [`data/coupons.csv`](data/coupons.csv)
- **Original size:** 12,684 observations and 26 columns
- **Outcome:** `Y`, renamed to `accepted_coupon`
  - `1`: would accept the coupon for immediate use or use before expiration
  - `0`: would reject the coupon

Acceptance rates are calculated as the mean of this binary outcome: accepted offers divided by offers with a known outcome. There are no missing outcome values in this dataset. Counts represent survey observations, not necessarily unique customers, and acceptance does not establish an actual purchase or redemption.

## Data quality and preparation

The original dataset is preserved; cleaning is applied to a separate `cleaned_dataset` DataFrame.

| Original column | Missing observations | Missing percentage | Decision |
|---|---:|---:|---|
| `car` | 12,576 | 99.15% | Remove: almost entirely missing |
| `Bar` | 107 | 0.84% | Retain; exclude missing values when grouping by bar visits |
| `CoffeeHouse` | 217 | 1.71% | Retain; exclude missing values when grouping by coffee visits |
| `CarryAway` | 151 | 1.19% | Retain |
| `RestaurantLessThan20` | 130 | 1.02% | Retain |
| `Restaurant20To50` | 189 | 1.49% | Retain |

Additional decisions:

- Remove `toCoupon_GEQ5min`, which has the same value in every row and cannot distinguish between groups.
- Standardize column names to snake_case, correct `passanger` to `passenger`, and use the clearer outcome name `accepted_coupon`.
- Retain the **74 duplicate rows** because there is no observation identifier that establishes whether they are recording errors or separate survey observations.
- Do not impute missing visit frequencies. Keep those rows for analyses that do not require the missing field.

The working dataset retains all 12,684 rows and contains 24 columns.

## Overall statistical summary

Across all offers, **7,210 were accepted** and **5,474 were rejected**.

| Coupon type | Observations | Accepted | Acceptance rate |
|---|---:|---:|---:|
| Carry out & Take away | 2,393 | 1,760 | 73.55% |
| Restaurant under $20 | 2,786 | 1,970 | 70.71% |
| Coffee House | 3,996 | 1,995 | 49.92% |
| Restaurant $20–$50 | 1,492 | 658 | 44.10% |
| Bar | 2,017 | 827 | 41.00% |
| **All coupons** | **12,684** | **7,210** | **56.84%** |

The notebook also visualizes coupon-type counts and temperature distributions. The recorded temperatures are 30°F (2,316 observations), 55°F (3,840), and 80°F (6,528). Distribution plots describe the available observations; they do not measure acceptance rates by themselves.

## Bar-coupon findings

### Monthly bar visits

| Visit frequency | Observations | Acceptance rate |
|---|---:|---:|
| Three or fewer: `never`, `less1`, `1~3` | 1,797 | 37.06% |
| More than three: `4~8`, `gt8` | 199 | 76.88% |

The difference is **39.82 percentage points**. The 21 bar-coupon observations with missing bar-visit frequency are excluded from this comparison but retained in the overall bar acceptance rate.

### Additional subgroup comparisons

The following results reproduce the groups actually implemented in the notebook, rather than assuming the labels identify exact monthly visit counts.

| Selected subgroup | Observations | Acceptance rate |
|---|---:|---:|
| Age over 25 and bar frequency `4~8` or `gt8` | 136 | 77.21% |
| Bar frequency `4~8` or `gt8`, no child passenger, and occupation other than farming, fishing, or forestry | 191 | 77.49% |
| Bar frequency `4~8` or `gt8`, no child passenger, and not widowed | 191 | 77.49% |
| Bar frequency `4~8` or `gt8` and age under 30 (`below21`, `21`, `26`) | 136 | 80.88% |
| Restaurant-under-$20 frequency `gt8` and income below $50,000 | 96 | 59.38% |
| Meets at least one of the final three conditions | 272 | 70.96% |

For the over-25 comparison, the other classified observations have a **33.42%** acceptance rate (n = 1,577), with 304 observations excluded. For the passenger-and-occupation comparison, the other classified observations have a **29.49%** rate (n = 1,448), with 378 observations excluded.

**Grouping limitations:** For the assignment's “more than once” questions, the notebook conservatively selects only `4~8` and `gt8`, labeling these implemented groups as **more than three visits per month**. The `1~3` category remains unclassified when other conditions do not determine membership. These comparisons therefore do not include everyone who visits more than once. The under-30 selection includes `below21`, `21`, and `26`; 213 observations remain unclassified in that comparison. The restaurant selection uses only `gt8` (**more than eight visits**), because `4~8` cannot establish strictly more than four visits. Exclusions reflect these grouping choices as well as missing data; the comparison groups are not always all remaining bar observations. The final three subgroups overlap, so their counts should not be added together.

Overall, the bar results support the hypothesis that existing bar-visiting habits are associated with willingness to accept a bar coupon.

## Independent investigation: coffee-house coupons

There are **3,996 coffee-coupon observations**, of which **1,995 were accepted (49.92%)**.

### Investigation summary

- **Visit frequency:** Acceptance is highest among those reporting 4–8 monthly coffee-house visits (68.59%), compared with 18.88% among those who never visit.
- **Time of day:** Acceptance peaks at 10 AM (64.07%), followed by 2 PM (54.79%).
- **Gender:** Overall rates are similar: 49.24% for women and 50.64% for men.
- **Gender and time:** Women have higher observed rates at 10 AM and 2 PM; men have higher rates at 7 AM, 6 PM, and 10 PM. Both groups peak at 10 AM.

Visit frequency and time of day show clearer descriptive differences than overall gender. The charts below reproduce the notebook's results; they show acceptance percentages within each group, not counts or confirmed purchase rates.

### Monthly coffee-house visits

![Coffee coupon acceptance rate by monthly coffee-house visit frequency](images/coffee_acceptance_by_visits.png)

| Visit frequency | Observations | Acceptance rate |
|---|---:|---:|
| Never | 927 | 18.88% |
| Less than once | 1,075 | 48.19% |
| 1–3 visits | 1,042 | 64.78% |
| 4–8 visits | 538 | 68.59% |
| More than 8 visits | 342 | 65.79% |

Regular visitors have higher observed acceptance rates than those who never visit. Acceptance peaks at 4–8 monthly visits and then decreases by **2.80 percentage points** for the most frequent visitors. The association is therefore not strictly increasing.

The **72 coffee-coupon observations with missing coffee-house visit frequency** are excluded from this table but retained in time-of-day and gender comparisons.

### Time of day

![Coffee coupon acceptance rate by time of day](images/coffee_acceptance_by_time.png)

| Time | Observations | Acceptance rate |
|---|---:|---:|
| 7 AM | 913 | 44.58% |
| 10 AM | 899 | 64.07% |
| 2 PM | 794 | 54.79% |
| 6 PM | 1,093 | 41.26% |
| 10 PM | 297 | 42.42% |

Mid-morning has the highest acceptance rate, followed by 2 PM. However, 7 AM does not show similarly high acceptance, and the rate increases slightly from 6 PM to 10 PM. The results suggest a time-specific pattern rather than a uniform morning advantage or a continuous decline throughout the day.

### Gender

![Coffee coupon acceptance rate by gender](images/coffee_acceptance_by_gender.png)

| Gender | Observations | Accepted | Acceptance rate |
|---|---:|---:|---:|
| Female | 2,051 | 1,010 | 49.24% |
| Male | 1,945 | 985 | 50.64% |

The overall difference is **1.40 percentage points**, with men having the higher observed rate. Without an assessment of statistical uncertainty, this small difference alone does not establish a meaningful gender-based preference.

### Gender and time of day

![Coffee coupon acceptance rate by gender and time of day](images/coffee_acceptance_by_gender_and_time.png)

Each entry below reports the acceptance rate and group size.

| Time | Female | Male |
|---|---:|---:|
| 7 AM | 42.77% (n = 484) | 46.62% (n = 429) |
| 10 AM | 64.91% (n = 456) | 63.21% (n = 443) |
| 2 PM | 56.59% (n = 410) | 52.86% (n = 384) |
| 6 PM | 39.49% (n = 552) | 43.07% (n = 541) |
| 10 PM | 38.26% (n = 149) | 46.62% (n = 148) |

Women have higher observed acceptance at **10 AM and 2 PM**, while men have higher acceptance at **7 AM, 6 PM, and 10 PM**. The data therefore do not support a general statement that women accept more in the morning and men accept more in the afternoon. Both genders have their highest acceptance at 10 AM, and the late-night groups are smaller than the other time groups.

## Conclusions and limitations

Visit frequency shows a larger descriptive difference in acceptance than overall gender in the coffee subset. Mid-morning offers and regular coffee-house visitors are promising areas for further investigation, rather than confirmed targeting recommendations.

- The observations describe hypothetical survey responses, not measured purchases or coupon redemptions.
- No hypothesis tests or confidence intervals were calculated. Differences should not be described as statistically significant.
- Missing values and restrictive subgroup definitions can affect comparisons.
- Repeated observations may not be independent; retaining duplicates does not establish that every row represents a different person.
- Other factors, such as destination, expiration, weather, and travel distance, may explain part of the observed patterns.
- The notebook visualizes the temperature distribution but does not yet compare coffee acceptance by temperature.

Useful next steps include clarifying the bar subgroup definitions, comparing coffee acceptance across temperatures, and assessing uncertainty while accounting for the survey's sampling structure where possible.

## Run the analysis

For detailed setup instructions, VS Code kernel selection, and troubleshooting, see [`DEVELOPMENT.md`](DEVELOPMENT.md).

The project requires Python 3.11+ and uses pandas, NumPy, Matplotlib, and Seaborn. JupyterLab and ipykernel are included for notebook execution.

From this project directory, install the environment with [uv](https://docs.astral.sh/uv/):

```bash
uv sync
```

Open `prompt.ipynb` in VS Code and select `.venv/bin/python` as the notebook kernel, or launch JupyterLab:

```bash
uv run jupyter lab
```

Execute the analysis cells in order, or restart the kernel and use **Run All** to reproduce the analysis from the beginning.
