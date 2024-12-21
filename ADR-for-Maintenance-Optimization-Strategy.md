## ADR: Optimization of Maintenance Strategy Based on Fault Severity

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
- **Metrics**: Fault Severity Classification, FaultMsg, Main Status, and Maintenance Costs will drive decisions.
- Fault severity will be incorporated as part of the **Total Maintenance Cost (TMC)** optimization equation.

#### Thresholds and Triggers
- Establish thresholds for fault severity levels to automate maintenance type selection.
- Align thresholds with SCADA metrics to proactively identify high-severity faults.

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

#### Data Preparation
Classify fault severity using SCADA data metrics, including:
- **Fault**: Type and frequency of occurrence.
- **FaultMsg**: Descriptive fault messages.
- **Main Status/Sub Status**: Operational condition during fault.

#### Model Integration
- Embed fault severity classifications into the **TMC optimization model**.
- Define cost parameters for in-house and external maintenance within the model:
  - **Low-Severity Faults**: $750,000 annually for in-house maintenance.
  - **High-Severity Faults**: $50,000/trip for external maintenance in normal seasons and $150,000/trip in high-demand seasons.

#### Decision Logic
- Incorporate fault severity-based thresholds to automate maintenance type selection:
  - **Routine Faults → In-House Maintenance**.
  - **Critical Faults → External Maintenance**.

#### Testing and Refinement
- Simulate the optimization model with historical fault data to validate accuracy.
- Adjust severity thresholds and cost parameters based on test outcomes.

---

### References
- **Project Assumptions**: Total Maintenance Cost (TMC) Optimization Equation.
- **SCADA Fault Data Analysis**: Data insights to classify faults and establish thresholds.
- **Predictive Triggers**: SCADA metrics integration for proactive fault detection.
