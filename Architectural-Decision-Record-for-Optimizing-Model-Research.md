## Use of SciPy for Data Visualization in Wind Turbine Optimization Research
**Date:**
11/15/24

**Status:**
Proposed

**Context:**
In the process of optimizing wind turbine designs, operations, and maintenance strategies, we are planning on using the Python Library SciPy for mathematical optimization tasks, such as:
*Blade Design Optimization
*Tower Design Optimization
*Wind Farm Layout Optimization
*Predictive Maintenance and Scheduling Optimization
The SciPy library is also built on top of the NumPy library, which allows us to use its functions as well, making it a type of two for one deal. With a large generation of numerical data, we need a Python library that can handle that data and communicate it back to us in a clear and concise manner.
SciPy is a widely-used library in the scientific computing domain that includes a lot of support for numerical methods, which are very useful for tasks like curve fitting, performance optimization and other operational optimization problems using formulations such as Mixed-Integer Programming or Quadratic Programming.
**Problem Scope:**
The areas that will benefit the most from our usage of SciPy are:
*Power Curve fitting and Performance Optimization
*Operational Optimization
*Predicative Maintenance Scheduling
Due to it's computational advantages and lightweight and flexible nature, it is a good choice to use for these small to medium scale optimization problems and usage for experiments that can help us make sure the wind turbines are running efficiently after our optimization.
**Decision:**
We propose the usage of SciPy as the primary library for solving our optimization problems alongside Plotly for Data Visualization.
1. Power Curve Fitting: With scipy.optimize.curve_fit, we can use it to fit experimental data to power curves to adjust the wind turbine settings for optimal performance.
2. Predictive Maintenance Optimization: We will use scipy.optimize.minimize to create predictive maintenance models to optimize our scheduling while minimizing wind turbine downtime.
3. Operational Optimization: Application of SciPy's optimization methods to fine-tune operational parameters like blade pitch and rotor speed will help us ensure our wind turbines produce the maximum amount of power while minimizing risks of failure.
4. Interactive Plots: Plotly's interactivity allows us to engage with data in a more direct, visual manner letting us zoom into areas of interest while manipulating parameters.
5. 3D Visualization: With Plotly's we can use it to create and manipulate 3D plots what allow us to visually represent complex spatial data.
**Rationale**
1. Simplicity and Flexibility: SciPy is a lightweight library that integrates well with other Python libraries (ex. Plotly) and helps us with different optimization problems we encounter in wind turbine operations like nonlinear fitting and constraint-based optimization. We will need to train our team on the usage of both the Plotly and SciPy libraries in order to make sure our usage of it is effective.
2. Performance Optimization: SciPy's optimization functions are ideal for small scale, non-linear, continuous optimization problems like power curve fitting and performance simulations that require an understanding of our operational parameters.
3. Compatibility: SciPy is build on top of the NumPy library making it compatibly with other research libraries like Plotly for Data Visualization and Pyomo/Gurobi for large scale optimization problems.
**Alternatives Considered**
1. Gurobi: SciPy offers more straightforward and efficient tools for the problems at hand, even though it is a powerful optimization solver. The team has more experience working with SciPy as well.
2. Pyomo: Pyomo introduces more overhead than necessary for our continuous optimization problems, meaning SciPy is a better choice for us. Also, we have more experience with SciPy as well.
**Consequences**
1. Increased Efficiency: Using SciPy for our smaller scale optimization tasks, we can quickly and more efficiently build our way up from operational changes by optimizing performance before we upscale to larger and more complex optimization tasks.
2. Integration with other Tools: With SciPy as a base, it smoothly integrates into our other libraries like Plotly for when we start visualizing our data and Pyomo/Gurobi for when we want to move towards large-scale data optimization, ensuring a comprehensive and flexible framework for data optimization.
3. Scalability Consideration: While SciPy is good for our small to medium scale optimization, for larger scale optimization, we may need to use the Pyomo or Gurobi libraries as well.
4. Visualization: Plotly is very useful for collaboration with EnergyCo stakeholders due to its interactive data models.
**Next Steps:**
1. Implementation: Start by implementing power curve fitting and predictive maintenance scheduling models with SciPy's optimization functions. Also, integrate Plotly with our existing Python workflows with initial visualization prototypes for optimization results like wind turbine layouts and performance curves.
2. Evaluation: Evaluate the performance of SciPy in the simulation of turbine operations with various parameters. Assess the performance of Plotly's data visualizations with sample data to ensure it will work with our actual data.
3. Deployment: Integrate the results of these optimizations into our models with help from Pyomo/Gurobi when necessary.

By focusing on SciPy for core optimization tasks and Plotly for Data Visualization, we can ensure that the optimization process is effective and efficient while remaining flexible for more complex problems that may require more specialized tools.

References:
* https://plotly.com/python/
* https://docs.scipy.org/doc/scipy/
