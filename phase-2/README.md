# Phase 2 — Network Optimization and Transport Scenarios

[English report](reports/phase-2-network-optimization-en.md) · [Excel workbooks](workbooks/)

Phase 2 extends the 45-day cold-chain case to Iran and Türkiye. The AnyLogistix Network Optimization model connects factories, regional warehouses, local warehouses, and customers. The model includes production and transport costs, warehouse opening and handling costs, tariffs, inventory rules, and penalties. Factories and the three regional warehouses were included in the baseline, and local warehouses were candidates for opening.

## Selected results

| Baseline measure | Reported value |
| --- | ---: |
| Total cost, including penalties | $259,605,720.94 |
| Total cost before penalties | $226,523,847.13 |
| Production cost | $201,035,437.14 |
| Penalties | $33,081,873.81 |
| Revenue | $505,378,165.71 |

Production accounted for 77.44% of baseline cost. The course report traces the baseline penalties to injectable medicine shortages and oversupply at individual customers. Revenue was calculated from the delivered quantities and product prices. The longest active lane was **1,899.97 km**, from Qazvin Regional Cold DC to Istanbul, with refrigerated rail carrying vaccines, injectable medicines, and insulin.

The no-van experiment reduced cost before penalties by **$100,825.18**. The report attributes a **$600 billion** increase in modeled penalties to the injectable medicine inventory condition at Erzurum. That modeled penalty dominates the comparison, so the cost before penalties and the penalized objective are reported separately.

## Workbook guide

| Focus | Files |
| --- | --- |
| Baseline model and saved results | [Importable baseline scenario](workbooks/SCM_Phase2_Base.xlsx) · [Baseline result export](workbooks/Phase2_Base_Results.xlsx) |
| Baseline flows and questions 3–4 | [Product flows](workbooks/Phase2_Product_Flows.xlsx) · [Warehouse and vehicle analyses](workbooks/SCM_Phase2_Q3_Q4.xlsx) |
| Question 5 — longest active route | [Route and vehicle check](workbooks/Q5_Longest_Trip.xlsx) |
| Question 6 — no-van sensitivity | [Importable no-van scenario](workbooks/Q6_NoVan_Scenario.xlsx) · [No-van result export](workbooks/Q6_NoVan_Results.xlsx) |
