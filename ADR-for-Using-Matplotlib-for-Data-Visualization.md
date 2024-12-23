# ADR: Using Matplotlib for Data Visualization

**Goal:** Use **Matplotlib** for creating static visualizations to analyze and present insights from the SCADA, fault, and status data. This will help in visualizing trends, seasonality, and relationships between key variables.

**Date:** December 23, 2024

**Status:** Proposed

---

## Context
The project involves working with large datasets, such as SCADA data, fault logs, and status data. Visualizing these datasets effectively is critical for identifying trends, anomalies, and relationships, which are key to understanding turbine performance and guiding decision-making for predictive maintenance.

Matplotlib is a widely-used Python library for creating static, animated, and interactive visualizations. It integrates well with other libraries like Pandas, making it easy to visualize data directly from dataframes.

---

## Decision
We will use **Matplotlib** for the following tasks:
- **Trend Analysis:** Plotting wind speed and power output trends.
- **Seasonal Analysis:** Visualizing monthly and weekly variations in key metrics like wind speed and power output.
- **Data Exploration:** Providing insights into the relationships between different variables, such as power output and wind speed.

Given its flexibility and ease of integration with Pandas, Matplotlib is chosen for our visualization tasks.

---

## Consequences

### Benefits:
- **Customizability**: Enables the team to tailor plots according to specific needs (e.g., adding labels, titles, legends).
- **Flexibility**: Suitable for a variety of visualizations such as time series, scatter plots, and trend lines.
- **Integration**: Works seamlessly with Pandas DataFrames, which is heavily used in the project.
- **Widely Supported**: It is a widely recognized tool in data science and scientific computing, making it a standard choice for visualizing data.

### Trade-offs:
- **Less Interactivity**: While it provides high-quality static plots, it lacks the interactive features of tools like Plotly or Bokeh.
- **Customization Complexity**: Although Matplotlib is highly customizable, it might require more code to achieve advanced visualizations compared to other libraries.

---

## Implementation

### **1. Install Matplotlib:**
To get started, ensure that Matplotlib is installed in the project's environment using the following:

```bash
pip install matplotlib
```

### 2. Plotting Monthly Trends:
To visualize monthly trends in wind speed and power output, use the following code:

```python
import matplotlib.pyplot as plt
import pandas as pd

# Assuming 'merged_df' is already created as per your code
monthly_trends = merged_df.groupby('Month').agg({
    'WEC: ava. windspeed': 'mean',
    'WEC: ava. Power': 'mean'
}).reset_index()

# Plotting the monthly trends
plt.figure(figsize=(12, 6))
plt.plot(monthly_trends['Month'], monthly_trends['WEC: ava. windspeed'], label='Average Wind Speed')
plt.plot(monthly_trends['Month'], monthly_trends['WEC: ava. Power'], label='Average Power Output')
plt.xlabel('Month')
plt.ylabel('Value')
plt.title('Monthly Trends in Wind Speed and Power Output')
plt.legend()
plt.show()
```
### 3. Plotting Weekly Trends:
For weekly trend analysis of wind speed and power output, use the following:
```python
weekly_trends = merged_df.groupby('DayOfWeek').agg({
    'WEC: ava. windspeed': 'mean',
    'WEC: ava. Power': 'mean'
}).reset_index()

# Plotting the weekly trends
plt.figure(figsize=(12, 6))
plt.plot(weekly_trends['DayOfWeek'], weekly_trends['WEC: ava. windspeed'], label='Average Wind Speed')
plt.plot(weekly_trends['DayOfWeek'], weekly_trends['WEC: ava. Power'], label='Average Power Output')
plt.xlabel('Day of the Week')
plt.ylabel('Value')
plt.title('Weekly Trends in Wind Speed and Power Output')
plt.legend()
plt.show()
```

### 4. Correlation Matrix:
A correlation matrix helps identify relationships between different numerical variables. The following example visualizes the correlation matrix for SCADA data:
```python
import seaborn as sns

# Generate a correlation matrix
scada_corr = df_scada.corr()

# Plot the correlation matrix
plt.figure(figsize=(10, 8))
sns.heatmap(scada_corr, annot=False, cmap="coolwarm", cbar=True)
plt.title("Correlation Matrix for SCADA Data")
plt.show()
```
---
### References:
Matplotlib Documentation: https://matplotlib.org/stable/contents.html
Examples and Tutorials: https://matplotlib.org/stable/gallery/index.html
