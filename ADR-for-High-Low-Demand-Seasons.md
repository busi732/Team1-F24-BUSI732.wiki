**Goal**: Logic for determining high and low-demand months based on energy production data.

**Date**: 2024-12-05

**Status**: Accepted

***

### Context
Energy production varies seasonally, with high and low demand periods used for capacity planning. Identifying these periods enables better resource allocation and forecasting. 
***

### Decision
We used monthly energy production data to identify the six months with the highest production as the __high-demand__ season, and the six months with the lowest production as the __low-demand__ season.

***

### Consequences
**Benefits:** 
* Provides insight into seasonal patterns of turbine performance
* Supports targeted planning to provide optimal fault maintenance at the cheapest costs

**Trade-Offs:** 
* Dependent on historical data
* Assumes consistent seasonal trends year-over-year

***
### Implementation
* Extract monthly production totals from SCADA data
* Sort production data to identify high vs. low periods
* Use results for optimal fault maintenance planning 

***
### References
* SCADA csv file

***
### Revision History

***
---