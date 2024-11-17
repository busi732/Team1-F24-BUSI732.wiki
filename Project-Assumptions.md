Objective Function
* Optimize the timing and type of maintenance to minimize costs while ensuring operational reliability.
          
        Minimize Total Maintenance Cost (TMC): 
![image](https://github.com/user-attachments/assets/3bb396b0-5831-4291-bf3f-9a340c7f5fb6)

Where:

𝐶Maintenance(i): Includes in house maintenance (50,000 per fault type annually) or external maintenance costs (0,000/trip normal season, 50,000/trip high-demand season).
   Variables: 
Maintenance costs per fault type (status_data: FaultMsg, Main Status, Fault)
     * Variables: 
           * Maintenance costs per fault type (status_data: FaultMsg, Main Status, Fault)
           * Energy production loss during downtime (scada_data: WEC: Production kWh, WEC: Operating Hours)

𝐶Downtime(i): the opportunity cost due to turbine downtime during fault repairs or preventive actions.

     *Variables: 
           * Fault occurrence frequency (fault_data: Fault).
           * SCADA production metrics: WEC: Production kWh.



Decision Variables
1. Maintenance Timing: 
    * Decide on the best periods for maintenance, ideally during off-peak times, to reduce the impact on revenue.
2. Maintenance Type: 
    * Select between in-house and external maintenance based on cost-efficiency and fault severity.
    * In house maintenance may be more suited for routine tasks, whereas external maintenance might be prioritized for critical, high severity issues.
3. Predictive Triggers:
    * Establish thresholds for SCADA metrics (e.g., temperature, load) that predict faults, enabling proactive maintenance decisions.

Constraints
1. Operational Availability:
    * Equipment should be available during high-demand periods, so maintenance needs to be scheduled accordingly.
2. Preventive Effectiveness:
    * Preventive actions should only be taken if they are likely to significantly reduce fault probability.
3. Budget Limitations:
    * Maintenance expenditure must stay within allocated budget constraints, especially for unplanned maintenance triggered by predictive indicators.
4. Data Quality and Consistency:
    * Maintenance decisions will rely on historical SCADA data, assuming it accurately reflects typical performance and trends.

Risks/Assumptions
1. Data Consistency:
    * Assume SCADA data reflects consistent operating conditions and will be predictive moving forward.
2. Variability in Fault Occurrences: 
    * Fault occurrence patterns in historical data may differ from future patterns, impacting predictive accuracy.
3. External Factors:
    * Unexpected events like weather fluctuations might affect the equipment’s reliability, which may limit the model's predictive effectiveness.

![Alerts (Correlation Insights)](https://github.com/user-attachments/assets/1f6e70fd-8cd5-4c91-ad5f-5d12bd9c585f)
![Date Time Histogram](https://github.com/user-attachments/assets/d523ac2a-91aa-4124-86ba-fd63e70b30f5)
![Fault Variable Distribution](https://github.com/user-attachments/assets/897af690-40e6-485c-8ed4-ba36bac74468)

