# ADR: Power Law Curve Fitting for SCADA Data Analysis

**Goal:** Utilize power law curve fitting (using `scipy.optimize.curve_fit`) to establish a predictive relationship between wind speed and power output in SCADA data, supporting predictive maintenance and optimization strategies.

**Date:** December 22, 2024

**Status:** Proposed

---

## Context

The SCADA data analysis involves identifying relationships between operational metrics like wind speed and power output to enhance predictive maintenance strategies. A key relationship is the non-linear dependency of power output on wind speed, which can be modeled using a power law curve.

### Key Factors:
- **Wind Speed (WEC: ava. windspeed):** A critical predictor of turbine performance.
- **Power Output (WEC: ava. Power):** The target variable for optimization and prediction.

### Challenges:
- Ensuring the accuracy of the fitted model for various operational scenarios.
- Handling outliers and inconsistencies in SCADA data that may affect curve fitting.

---

## Decision

### Curve Fitting Methodology
Apply the power law function \( y = a \cdot x^b \), where:
- \( y \): Power output (WEC: ava. Power).
- \( x \): Wind speed (WEC: ava. windspeed).
- \( a, b \): Parameters to be fitted.

### Fitted Parameters
- **a:** A scaling factor representing system efficiency.
- **b:** An exponent capturing the non-linear response of power output to wind speed.

### Validation and Testing
- Evaluate model fit using residual analysis and visual inspection of fitted curves.
- Test the model on a subset of historical SCADA data to assess predictive accuracy.

---

## Consequences

### Benefits
- Provides a mathematical model to predict power output based on wind speed.
- Enhances the capability to identify anomalies or deviations indicative of potential faults.
- Supports integration into predictive maintenance strategies and optimization models.

### Trade-Offs
- Model accuracy is highly dependent on the quality of SCADA data.
- Assumes a power law relationship, which may not hold under all operational conditions.

---
## Alternatives Considered

Several alternative methods were considered for curve fitting and analysis of the relationship between wind speed and power output. Each alternative was evaluated for its advantages and drawbacks:

- **Polynomial Regression (e.g., `numpy.polyfit`):** Polynomial fitting could be used to model the relationship between wind speed and power output. However, polynomial models often lead to overfitting, especially if the data contains noise or if the degree of the polynomial is too high. Additionally, polynomial models can become difficult to interpret, especially when they do not match the underlying physical behavior of the system (e.g., power law behavior).

- **Exponential or Logarithmic Models:** These models could be useful for modeling certain types of growth or decay relationships. However, they do not accurately capture the power law behavior between wind speed and power output, which is inherently multiplicative and non-linear. The assumption of an exponential or logarithmic model might result in poor predictive accuracy when applied to this type of data.

- **Machine Learning Approaches (e.g., Random Forest, Neural Networks):** While machine learning models can capture complex relationships in data, they require large datasets and substantial computational resources. Moreover, they offer less interpretability compared to traditional regression methods like curve fitting. Given the simplicity of the relationship between wind speed and power output, machine learning techniques would add unnecessary complexity and overhead.

- **Log-Linear Models (using `statsmodels` or other regression techniques):** These models could fit the data well for certain cases but do not appropriately model the multiplicative effect that is inherent in the physical relationship between wind speed and power output. This can result in suboptimal fitting, especially at extremes of wind speed.

The decision to use **`scipy.optimize.curve_fit`** with a power law function was made because it balances simplicity, interpretability, and performance. It provides a direct fit for non-linear, multiplicative relationships and allows easy extraction of parameters like \( a \) and \( b \) that have meaningful physical interpretations.

---

## Implementation

### Data Preparation
- Clean and preprocess SCADA data to handle missing or inconsistent entries.
- Focus on relevant features: WEC: ava. windspeed and WEC: ava. Power.

### Curve Fitting
- Apply the power law function \( y = a \cdot x^b \) using `scipy.optimize.curve_fit`.
- Extract fitted parameters \( a \) and \( b \) for the final model.

### Validation
- Compare the model’s predictions against actual power output in a test dataset.
- Visualize the fitted curve alongside raw data for confirmation.

### Integration
- Use the fitted curve to detect anomalies by comparing observed and predicted power outputs.
- Incorporate the model into SCADA monitoring tools and predictive maintenance workflows.

### Finalization
The power law curve fitting approach has been implemented successfully and is currently in use for predicting power output based on wind speed. While no further updates are planned at this time, the methodology remains flexible and can be adapted in the future if necessary. If additional variables or alternative fitting techniques are required, adjustments can be made based on evolving project needs or data characteristics.

---

## References
- **SCADA Data:** Historical wind speed and power output metrics.
- **scipy.optimize.curve_fit:** Python library documentation.
- **Predictive Maintenance Framework:** Insights from previous ADRs and project assumptions.
