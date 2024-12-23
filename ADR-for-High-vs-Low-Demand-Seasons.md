**Goal**: Logic for determining high and low demand months based on energy production data to determine the optimal period to perform fault maintenance.

**Date**: 2024-12-05

**Status**: Accepted

***

### Context
Energy production varies seasonally, with high and low demand periods critical for capacity planning. Identifying these periods allows for better maintenance forecasting at the lowest cost. The ideal period to perform wind turbine fault maintenance is during low production periods to avoid high costs. This feature identifies the 6 months out of the year with the highest and lowest production amounts, respectively. 

***

### Decision
* **High-Demand Season:** Identifies the six months with the highest production rates as the high-demand season. Fault maintenance during this period should be avoided, as it is more expensive. 
* **Low-Demand Season:** Identifies the six months with the lowest production rates as the low-demand season. This period is optimal for fault maintenance. 

***

### Consequences
**Benefits:**
* Provides insight into seasonal patterns of turbine performance.
* Supports targeted planning for fault maintenance at the lowest optimal cost.

**Trade-Offs**
* Relies heavily on historical data
* Assumes consistent seasonal trends year-over-year.

***
### Implementation
* Extract monthly production totals from SCADA date.
* Sort production data to identify top and bottom production months.
* Visualize monthly production to identify consecutive months of high and low production to determine 6 month season.
* Use results for seasonal tagging for optimal maintenance strategy. 
![image](https://github.com/user-attachments/assets/e4b2051e-4927-4cae-8c99-3503f8b39123)

High demand months (Oct-Mar): [3, 2, 1, 12, 11, 10] **October-March**

Low demand months (Apr-Sep): [9, 8, 4, 7, 6, 5] **April-September**

***
### References
* SCADA data

***
### Revision History
* Initial decision recorded on 2024-12-05

***
---