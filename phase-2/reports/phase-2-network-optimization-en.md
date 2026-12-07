# Phase 2 — Cross-Border Cold-Chain Network Optimization

**Supply Chain Management · Group 5 · English report**

## Executive summary

Phase 2 extends the 45-day pharmaceutical network to Iran and Türkiye. The baseline connects factories, regional warehouses, candidate local warehouses, and customers. The recorded solution opened two local warehouses and reported $259.61 million in total cost and $505.38 million in revenue. A separate experiment removed both refrigerated van types to test how the network would respond.

## 1. Network and model setup

The team used AnyLogistix Network Optimization to model production, warehouse opening, handling, storage, and transport. Factories and the three regional cold warehouses in Yazd, Qazvin, and Erzurum were included. The nine local warehouses started closed and were available for the solver to open at $500,000 per site. The model also incorporated product-specific flows, inventory rules, border tariffs, and penalties. Transport costs were distance-based. The results below come from the saved exports. [Baseline scenario](../workbooks/SCM_Phase2_Base.xlsx) · [Baseline results](../workbooks/Phase2_Base_Results.xlsx)

## 2. Baseline cost and demand penalties

Costs were reconstructed from the monetary components of the Named Expressions output. Transportation was counted once. Revenue was calculated separately from delivered quantities and unit selling prices. Carbon emissions were reported in physical units and had no monetary rate in the cost calculation.

| Cost component | USD |
| --- | ---: |
| Production | 201,035,437.14 |
| Warehouse openings | 1,000,000.00 |
| Other facility costs | 81,000.00 |
| Border tariffs | 1,581,837.58 |
| Inbound processing | 10,306,711.24 |
| Outbound processing | 12,435,052.06 |
| Transportation | 83,809.10 |
| Penalties | 33,081,873.81 |
| Total before penalties | 226,523,847.13 |
| Total including penalties | 259,605,720.94 |

Production represented 77.44% of total baseline cost. The Demand Fulfillment output traced the baseline penalties to injectable medicine shortages and excess deliveries at individual customers. Summing shortages and surpluses by customer gives approximately 103,188.33 vials short and 349,030.71 vials in excess. The case applied $50 per vial short and $80 per vial in excess. Aggregating the net quantity across all customers first would conceal shortages at individual locations.

## 3. Revenue and warehouse decisions

| Product | Delivered volume | Revenue (USD) |
| --- | ---: | ---: |
| Vaccine | 19,848,805.714 doses | 218,336,862.86 |
| Injectable medicine | 25,708,778.095 vials | 231,379,002.86 |
| Insulin | 3,975,878.571 cartridges | 55,662,300.00 |
| Total | — | 505,378,165.71 |

Revenue by product is rounded independently. The recorded solution opened Khorramshahr and Istanbul, for a combined $1 million in opening costs. The three regional warehouses remained open. Refrigerated Truck 1 carried the highest recorded volume for each of the three product categories. Transport flows can include multiple legs of the same shipment, so their totals serve a different purpose from delivered customer volumes. [Warehouse and vehicle analysis](../workbooks/SCM_Phase2_Q3_Q4.xlsx) · [Product flows](../workbooks/Phase2_Product_Flows.xlsx)

## 4. Longest active route

The longest active lane was **1,899.97 km**, from Qazvin Regional Cold DC to the local distribution center in Istanbul. Sorting the Product Flows export by distance identified the lane. The Vehicle Flows export supplied trip counts, loads, and modeled one-way travel times.

| Vehicle | Trips | Aggregate load (kg) | Capacity per trip (kg) | Time per trip (hours) |
| --- | ---: | ---: | ---: | ---: |
| Refrigerated Train 1 | 1 | 96,000.00 | 120,000 | 25.33 |
| Refrigerated Train 2 | 2 | 154,525.57 | 80,000 | 22.35 |

Train 1 carried vaccines and injectable medicine on its single trip. Train 2 carried injectable medicine and insulin across two trips. The export aggregates Train 2's flows, so it does not identify what was on each individual trip. [Longest-route analysis](../workbooks/Q5_Longest_Trip.xlsx)

## 5. No-van sensitivity

The team copied the baseline scenario and removed both van types, then compared the saved scenario outputs.

| Measure (USD) | Baseline | No vans |
| --- | ---: | ---: |
| Cost before penalties | 226,523,847.13 | 226,423,021.95 |
| Penalties | 33,081,873.81 | 600,033,081,873.81 |
| Total cost | 259,605,720.94 | 600,259,504,895.75 |
| Revenue | 505,378,165.71 | 505,378,165.71 |

Costs before penalties fell by $100,825.18, while the model recorded an additional $600 billion penalty associated with injectable medicine inventory at Erzurum. That value is a model penalty, so the two scenarios should be compared both before and after penalties. The change in pre-penalty cost alone does not capture the inventory impact. [No-van scenario](../workbooks/Q6_NoVan_Scenario.xlsx) · [No-van results](../workbooks/Q6_NoVan_Results.xlsx)

## Conclusion

Production dominated baseline cost, and the modeled shipment and inventory penalties materially changed the scenario comparisons. The workbook exports preserve the demand, vehicle, cost, and facility evidence used in this course analysis. The results reflect the case assumptions and the saved AnyLogistix runs.
