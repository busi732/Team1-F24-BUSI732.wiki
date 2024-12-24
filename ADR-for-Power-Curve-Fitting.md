# ADR: Using Scipy's curve_fit to create a powercurve for our dataset

**Goal**: A wind turbine's power curve is a graph that depicts the relationship between wind speed and the turbine's electrical power output. Wind speed is shown on the x-axis, while power output is represented on the y-axis. This curve illustrates the turbine's performance across different wind conditions.

**Date**:[12/19/2024]

**Status**: [Accepted]

***

### Context
We need to model the relationship between two variables in our dataset, where one is expected to follow a power law. Specifically, we're looking to fit a power curve of the form:

y = a*x^b 

Where:
x is the independent variable (e.g., wind speed, time, sensor data, etc.),
y is the dependent variable (e.g., power output, response value),
a and b are the parameters to be estimated.
Our goal is to use SciPy's curve_fit function to fit this power law model to the data. We need to evaluate whether this method is appropriate for our needs and how it will integrate into our current workflow.

***

### Decision
The decision to use scipy.optimize.curve_fit is driven by the following factors:

1. Data Characteristics: Our dataset consists of numerical data, where a power law relationship is a reasonable assumption between the independent and dependent variables. This is common in areas like wind turbine power output vs. wind speed or other sensor data.
2. Existing Stack: We are already using SciPy for numerical optimization and analysis, and pandas for data manipulation. curve_fit integrates seamlessly into this stack and allows us to efficiently fit nonlinear models to our data.
3. Simplicity and Ease of Use: curve_fit is part of the standard SciPy library, is well-documented, and has a simple API, which makes it easy to implement and integrate into our existing processes.
4. Parameter Estimation: curve_fit provides both the estimated parameters and their covariance, allowing us to assess the quality of the fit and compute confidence intervals.
5. Robustness and Performance: For the dataset sizes we're working with (up to tens of thousands of data points), curve_fit offers good performance. It is also robust to many types of data (though sensitive to extreme outliers and noisy data).
***

### Other Options
1. Numpy - NumPy offers basic support for polynomial fitting using the np.polyfit function, which can be used to fit a power law model after applying the logarithmic transformation.
Pros:
Simple: Direct and easy to implement for situations where we are transforming data to fit a line.
Fast: NumPy operations are highly optimized for performance, particularly on larger datasets.
Cons:
Limited flexibility: Only useful for linearized power law models, which requires transforming the data. Doesn't support direct nonlinear curve fitting.
No built-in error handling: Requires additional steps to handle outliers or noisy data.

2. Statsmodels
Overview: Statsmodels is another Python package that provides more advanced statistical models and is widely used for econometrics and other statistical analyses. It includes functionality for regression, including the ability to fit power curves after applying a log transformation.
Pros:
Comprehensive statistical analysis: Provides detailed model diagnostics (e.g., R-squared, confidence intervals, p-values) and statistical tests that may be useful for understanding the goodness of fit.
Robust regression options: Statsmodels supports robust regression techniques, which can be useful in the presence of outliers.
Cons:
Complexity: Statsmodels is more heavyweight than SciPy or NumPy, which can make it more complicated to use for simple fitting tasks.
Performance: It's generally slower than SciPy or NumPy for simple curve fitting tasks due to the additional overhead of statistical analysis.

3. LMFit (from lmfit library)
Overview: lmfit is a Python library designed for nonlinear curve fitting, offering more advanced fitting options with built-in handling of uncertainty and model parameters. It's particularly useful when fitting more complex nonlinear models, such as power laws.
Pros:
Advanced fitting options: Offers many options for fitting nonlinear models with constraints, bounds, and error propagation.
Uncertainty estimation: Provides robust error analysis and parameter uncertainties out-of-the-box.
Cons:
More complex setup: lmfit requires more setup than simpler methods like SciPy's curve fitting.
Overkill for simple cases: If all you need is a basic power law fit, lmfit might be unnecessarily complex.


### Consequences
1. Parameter Confidence: We will use the covariance matrix returned by curve_fit to compute confidence intervals for the fitted parameters. This will allow us to assess the reliability of the estimated parameters.
2. Data Preparation: We will need to ensure the dataset is properly cleaned (e.g., handling missing values, scaling if necessary) before applying curve_fit. We will also consider removing outliers or implementing preprocessing techniques like robust fitting if necessary.
3. Visualization and Evaluation: The power curve fit will be plotted alongside the data points for visual evaluation. We will also calculate goodness-of-fit metrics (e.g., residuals, R²) to assess model performance.

***
### References

1. User Guide: https://scipy.org
2. https://numpy.org/
3. https://www.statsmodels.org/stable/index.html
4. https://lmfit.github.io/lmfit-py/



***
### Revision History
Added Other Options for considerations in our library and the pros and cons of each

***
---
