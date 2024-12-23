**Goal**: Logic for determining high and low demand months based on energy production data.

**Date**: 2024-12-05
**Status**: Accepted

***

### Context
Energy production varies seasonally, with high and low demand periods critical for capacity planning. Identifying these periods allows for better maintenance forecasting at the lowest cost. 

***

### Decision
We used monthly energy production data to identify the six months with the highest production as the __high-demand__ season, and the six months with the lowest production as the __low-demand__ season.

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
* Use results for seasonal tagging for optimal maintenance strategy. 

***
### References
* SCADA data

***
### Revision History

***
---