# Model Inputs

All inputs are classroom estimates and not observed institutional statistics.

| Risk | Opportunities/year | Rate 1 | Rate 2 | Rate 3 | Rate 4 | Expected incidents/year |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Ransomware | 10000 | 5% | 3% | 10% | 10% | 0.15 |
| Excess access | 200 | 5% | 1% | 100% | 100% | 0.10 |
| Email fraud | 10000 | 5% | 3% | 10% | 5% | 0.075 |
| Network failure | 20 | 5% | 20% | 100% | 100% | 0.20 |
| Stale accounts | 140 | 8% | 10% | 50% | 25% | 0.14 |

I multiplied the opportunity count by the conditional rates and used 1 − exp(−expected incidents) to estimate annual probability. The loss model used a lognormal distribution with the estimated 90% bounds.
