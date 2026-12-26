# MIZAN AI

**Procurement research · Simulation · Optimization**

When is a cheaper supplier more expensive? A low unit price can lose its advantage if late deliveries leave a project short of materials. MIZAN AI explores that trade-off with synthetic purchasing decisions.

## Compare three strategies

The experiment compares policies on the same simulated conditions. The table shows mean cost in AED per material pair over two months, the share of demand filled, and how frequently a shortage occurred.

| Purchasing strategy | Mean cost | Demand filled | Any shortage |
|---|---:|---:|---:|
| Lowest unit price | 508,477 | 79.80% | 94.0% |
| Moving average | 417,061 | 91.95% | 66.6% |
| Selected policy | 415,647 | 92.75% | 58.3% |

<details>
<summary><strong>Which option would you choose if shortages were the priority?</strong></summary>

Among these three, the selected policy has the lowest shortage frequency. The gap against the moving average is **8.3 percentage points**. A shortage still occurs in more than half the simulated cases, so a planner should investigate the remaining exposure.

</details>

<details>
<summary><strong>Does the lowest average cost always give the best service?</strong></summary>

No. A separate strategy that accounts for severe losses averaged AED 415,050, slightly less than the selected policy, but filled 92.50% of demand compared with 92.75%. A buyer has to decide how much service matters relative to cost.

</details>

<details>
<summary><strong>How was the comparison designed?</strong></summary>

The main benchmark covers 600 decisions across two environments, two material pairs, three stress settings, five random seeds and ten policies. Each policy faces the same evaluation draws within each case. A further 256 decisions examine sensitivity to modelling assumptions and planning sample sizes.

</details>

## What's behind the study

Python and Streamlit support a workflow that combines demand forecasts, supplier delays, budget constraints and scenario simulation. The planning model compares sourcing choices under a shared two-month budget.

These figures come from a synthetic benchmark. They do not represent measured commercial savings or guaranteed outcomes. This public research summary contains no application source or operational records.
