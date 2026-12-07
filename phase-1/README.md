# Phase 1 — Facility Location and Coverage

[English report](reports/phase-1-network-design-en.md) · [Excel workbooks](workbooks/)

The Phase 1 case models 30 Iranian demand cities over 45 days, from October 1 through November 14, 2026. Demand inputs vary by product and city and include periodic and historical demand. The analysis uses kilograms for flows and kilometers for distances.

## Methods

1. Set up the demand points and products in AnyLogistix, then compare a seven-center Greenfield Analysis (GFA) with roads against a separate GFA run with a 250 km service distance.
2. Compare the scenarios using the amount shipped multiplied by distance, at $0.004 per kg-km, plus $3 million per center.
3. Test whether a 250 km road-distance cap can serve exact demand with seven centers in Network Optimization (NO). Increase the facility limit and test feasibility again.
4. Extract facility coordinates and product allocations, then analyze regional-to-local flows and check which vehicle ranges cover those routes.

## Selected results

| Greenfield scenario | Flow-weighted distance (kg-km) | Transport cost | Total modeled cost |
| --- | ---: | ---: | ---: |
| Seven centers with roads | 256,320,030.6 | $1,025,280.12 | $22,025,280.12 |
| 250 km service distance | 312,217,185.8 | $1,248,868.74 | $22,248,868.74 |

The road-based scenario selected Bam, Mashhad, Tehran, Tabriz, Hamadan, Shiraz, and Abadan. The separate 250 km Greenfield run reported a maximum flow distance of about 249.96 km. The stricter road-network optimization was infeasible with exactly seven centers or a cap of eleven and found a feasible solution with twelve.

## Workbook guide

| Questions | AnyLogistix scenario inputs | Results and supporting analysis |
| --- | --- | --- |
| Q1–Q2, Q4–Q5 | [Master GFA scenario](workbooks/Q1_Q2_Q4_Q5_Master_GFA.xlsx) | [Coverage comparison](workbooks/Q2_Demand_Coverage.xlsx), [250 km flows](workbooks/Product%20Flows_250KM.xlsx), [seven-center flows](workbooks/Product%20Flows_7Centers.xlsx), [site coordinates](workbooks/Q4_Locations_7Centers.xlsx), [flow summary](workbooks/Q5_ProductFlows_7Centers.xlsx) |
| Q3 | [Radial GFA](workbooks/Q3_GFA_Radial.xlsx), [final Network Optimization scenario](workbooks/Q3_NO_Final.xlsx) | Feasibility checks and selected sites are described in the [report](reports/phase-1-network-design-en.md). |
| Q6–Q7 | [Regional model](workbooks/Q6_Q7_Regional_Model.xlsx) | [Regional locations](workbooks/Q6_Regional_Locations.xlsx), [regional flow export](workbooks/Q6_Q7_Regional_Flows.xlsx) |
