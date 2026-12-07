# Phase 1 — Pharmaceutical Cold-Chain Network Design

**Supply Chain Management · Group 5 · English report**

## Executive summary

This phase designs a cold-distribution network for vaccines, injectable medicines, and insulin across 30 demand cities in Iran. It compares two greenfield location strategies, tests whether the resulting service constraint is feasible on the road network, and designs an upstream tier to supply the selected local distribution centers. The road-based seven-center greenfield solution had the lower modeled cost. When the 250 km cap was applied to road lanes in the exact-demand optimization, the smallest feasible facility limit tested was 12.

## 1. Demand and modeling assumptions

The AnyLogistix scenarios cover October 1 to November 14, 2026, a 45-day horizon. Demand was entered by city and product. The inputs include periodic demand and historical demand. For insulin, the case uses a seven-day cycle and 0.012 cartridges per resident per cycle. Product flows are compared in kilograms and lane distances in kilometers. The scenario exports preserve the demand inputs and units. [Master scenario](../workbooks/Q1_Q2_Q4_Q5_Master_GFA.xlsx)

## 2. Greenfield analysis and economic comparison

The first Greenfield Analysis (GFA) fixed the number of centers at seven and used roads. The second specified a service distance of 250 km. For each run, the team multiplied each lane's flow by its distance and summed those products. The cost comparison applied $0.004 per kg-km plus $3 million for each center.

| Measure | Seven centers with roads | 250 km GFA |
| --- | ---: | ---: |
| Centers | 7 | 7 |
| Flow-weighted distance (kg-km) | 256,320,030.6 | 312,217,185.8 |
| Transport cost (USD) | 1,025,280.12 | 1,248,868.74 |
| Facility cost (USD) | 21,000,000.00 | 21,000,000.00 |
| Total modeled cost (USD) | 22,025,280.12 | 22,248,868.74 |

The road-based scenario cost about $223,589 less, entirely due to lower modeled transport cost. The 250 km greenfield output had a maximum recorded flow distance of about 249.96 km. [Coverage comparison](../workbooks/Q2_Demand_Coverage.xlsx)

## 3. Road-distance feasibility

The team next used Network Optimization to test exact demand fulfillment over road lanes limited to 250 km. Candidate sites were eligible to open, and straight-route alternatives were excluded. The initial seven-center case was infeasible. A cap of 11 centers was also infeasible, and raising the cap to 12 gave a feasible solution with 12 open centers. The distance setting, route rules, and demand constraints determine what that feasibility result means. [Radial GFA](../workbooks/Q3_GFA_Radial.xlsx) · [Final road-network scenario](../workbooks/Q3_NO_Final.xlsx)

## 4. Local center locations and flows

The team used the lower-cost seven-center road GFA to select local sites for the next part of the exercise. Tehran handled roughly 888,452 kg across eight demand points, the largest outbound flow among the selected local centers.

| Local center | Latitude | Longitude |
| --- | ---: | ---: |
| Bam | 29.10600 | 58.35700 |
| Mashhad | 36.31559 | 59.56796 |
| Tehran | 35.69439 | 51.42151 |
| Tabriz | 38.08000 | 46.29190 |
| Hamadan | 34.79922 | 48.51456 |
| Shiraz | 29.61031 | 52.53113 |
| Abadan | 30.33920 | 48.30430 |

[Site coordinates](../workbooks/Q4_Locations_7Centers.xlsx) · [Local flow summary](../workbooks/Q5_ProductFlows_7Centers.xlsx)

## 5. Regional distribution and vehicle range

The two-tier design placed regional centers in Kerman and Tehran. Kerman supplied Bam, Mashhad, and Shiraz. Tehran supplied the local centers in Tehran, Hamadan, Tabriz, and Abadan.

| Regional center | Local center | Road distance (km) | Flow (kg) |
| --- | --- | ---: | ---: |
| Kerman | Bam | 189.94 | 134,321.08 |
| Kerman | Mashhad | 913.87 | 149,685.17 |
| Kerman | Shiraz | 569.48 | 149,915.38 |
| Tehran | Tehran | 0.00 | 888,451.84 |
| Tehran | Hamadan | 320.66 | 451,860.62 |
| Tehran | Tabriz | 627.02 | 144,860.38 |
| Tehran | Abadan | 905.25 | 137,806.97 |

A 700 km vehicle covered five of seven modeled one-way lanes. The 1,000 km option was the shortest of the tested ranges that covered all seven. This screen uses one-way road distances. Round trips, refrigeration capacity, and dispatch schedules would require further checks. [Regional model](../workbooks/Q6_Q7_Regional_Model.xlsx) · [Regional flows](../workbooks/Q6_Q7_Regional_Flows.xlsx)

## Conclusion

The greenfield cost ranking, the exact-demand feasibility check, and the vehicle range screen answer different planning questions. The seven-center road GFA gives a lower-cost starting layout under the classroom cost assumptions. Enforcing the 250 km cap on the road network requires more sites under the tested constraints, while the two-tier design identifies the vehicle range needed to supply the chosen local centers.
