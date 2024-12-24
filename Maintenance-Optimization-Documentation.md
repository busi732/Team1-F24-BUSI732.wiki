# Maintenance Optimization Documentation
_This page is part of the functional documentation for the project._

**Goal:** Use fault severity to decide between in-house and external maintenance to optimize maintenance costs and minimize downtime.  

**Date:** December 21, 2024  

**Status:** Accepted

---

### Context
The project aims to optimize maintenance timing and type to minimize costs while maintaining operational reliability. Fault severity classification plays a crucial role in determining the most cost-effective and time-efficient maintenance strategy:

- **In-House Maintenance**: Ideal for routine, low-severity faults with minimal costs.
- **External Maintenance**: Prioritized for high-severity faults requiring specialized expertise but associated with higher costs.

#### Challenges
- Balancing cost efficiency with minimizing downtime for critical faults.
- Scheduling maintenance in alignment with operational availability, especially during high-demand periods.
- Maintaining accurate fault severity classifications based on SCADA and fault data.

---

### Decision

#### Fault Severity-Based Maintenance Type
- **In-House Maintenance**: Applied for routine and low-severity faults to reduce costs.
- **External Maintenance**: Reserved for high-severity faults where efficiency and expertise are critical despite higher expenses.

#### Integration of Fault Severity into Optimization Model
- **Metrics**: Fault types (e.g., Routine, Critical) and high-demand status will drive maintenance cost decisions.
- **Cost Definition**: Fault severity will determine:
  - Routine faults → $750,000 annually for in-house maintenance.
  - Critical faults → $50,000/trip for external maintenance in normal seasons and $150,000/trip in high-demand seasons.

#### Downtime and Maintenance Costs:
- **Total Maintenance Cost (TMC)** will incorporate:
  - Maintenance costs per fault type.
  - Downtime costs, calculated based on production loss per kWh during fault downtime.

#### Constraints:
- Downtime per observation will be capped at 24 hours.

---

### Consequences

#### Benefits
- **Cost Efficiency**: Reduces overall maintenance expenses by allocating the appropriate maintenance type for each fault.
- **Improved Uptime**: External maintenance is prioritized for critical faults, minimizing system downtime.
- **Proactive Maintenance**: Supports integration with SCADA-based predictive triggers for early fault detection and response.

#### Trade-Offs
- **Accuracy Dependence**: Requires high accuracy in fault severity classification to avoid misclassification.
- **Higher Costs for External Maintenance**: Particularly in high-demand seasons, external maintenance may incur increased costs.

---

### Implementation

#### Data Preparation:
- **Classification**: Classify fault severity using data metrics:
  - Fault: Type and frequency of occurrence.
  - Is_High_Demand: Indicator of high-demand periods.
  - WEC: Production kWh for downtime calculations.

#### Model Integration:
- Develop the optimization model using the PuLP package.
- Define the objective function to minimize Total Maintenance Cost (TMC), which includes:
  - Maintenance costs based on fault type and demand.
  - Downtime costs calculated using WEC: Production kWh data.

#### Decision Logic:
- Automate maintenance type selection based on:
  - Routine faults → In-House Maintenance.
  - Critical faults → External Maintenance.
- Add constraints to cap downtime per observation (e.g., 24 hours).

#### Testing and Refinement:
- Simulate the optimization model using historical fault data.
- Validate output and refine fault thresholds or cost parameters based on test results.

---

### References
- **Project Assumptions**: Total Maintenance Cost (TMC) Optimization Equation.
- **SCADA Fault Data Analysis**: Data insights to classify faults and establish thresholds.
- **Optimization Code**: Implementation using PuLP for solving the TMC equation.
