# Cybersecurity Risk Assessment and Quantitative Modeling

Kevin Somian | Information Governance and Risk Management

## Purpose

The purpose of this project was to look at cybersecurity from the risk management side instead of only looking at the technical side. I built an Excel risk register and model for a hypothetical university environment. I wanted to understand how an organization can decide which risks to address based on the probability of an incident and the amount of financial loss it could cause.

The numbers are estimates I made for coursework based on research and assumptions. They are not actual incident statistics or findings about a real university.

## Risk register

I identified five possible risks, the assets they could affect and controls that could reduce them. I estimated the probability of at least one incident in a year and a 90% range for the financial loss from an incident.

| Risk | Annual probability | Estimated loss range per incident | Recommended control |
| --- | ---: | ---: | --- |
| Ransomware affecting file storage | 13.93% | $150,000 to $1,500,000 | Least privilege and backups |
| Excess access to student records | 9.52% | $35,000 to $500,000 | Access reviews |
| Email account fraud | 7.23% | $25,000 to $250,000 | MFA and phishing awareness |
| Network equipment failure | 18.13% | $10,000 to $100,000 | Redundant equipment |
| Former employee account misuse | 13.06% | $15,000 to $400,000 | Timely account removal and access reviews |

## Probability model

I broke risks down into opportunities and conditional rates. I multiplied those inputs to estimate the expected number of incidents per year. I used a Poisson model to convert that expected number into the probability of at least one incident.

For the ransomware scenario my inputs were:

| Input | Assumption |
| --- | ---: |
| Opportunities per year | 10,000 |
| Conditional rate 1 | 5% |
| Conditional rate 2 | 3% |
| Conditional rate 3 | 10% |
| Conditional rate 4 | 10% |

10,000 × 0.05 × 0.03 × 0.10 × 0.10 = 0.15 expected incidents per year.

1 − exp(−0.15) = 13.93% annual probability.

I also used the equivalent bet method to review my estimated loss ranges and adjusted them where needed. I modeled the uncertain financial loss using a lognormal distribution and used simulation to compare estimated annual losses against a proposed risk tolerance. That tolerance was a coursework proposal, not an approved organizational policy.

## Risk treatment

I mapped my proposed treatments to NIST control identifiers such as AC-6 for least privilege, IA-2(2) for multifactor authentication, CP-8 for telecommunications services, PS-4 for personnel termination and AC-2 for account management. I documented risk ownership, policy coverage and review dates in my register.

## What I learned

I learned that a risk with a higher probability is not necessarily the risk that could cause the most financial damage. I also learned how important it is to explain where estimates come from instead of just putting numbers in a spreadsheet.

One improvement I would make is to put the numerical inputs directly on my decomposition trees and validate those assumptions using real measurements if they were available. I would also retest each loss range after making changes.

The original workbook is not included because it used a university-specific classroom scenario. The table and calculation above summarize my model without presenting hypothetical weaknesses as real findings.
