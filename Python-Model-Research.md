# Optimizing Model Research
* There are several Python libraries that can be helpful for the optimization of wind turbines that cover various aspects of the art such as aerodynamic modeling, control systems, data analysis and optimization to name a few.

_Gurobi_
* Gurobi is a powerful optimization solver in Python that is used to solve a large range of optimization problems. It has a lot of tools we can use to solve certain equations such as Linear Programming, Mixed-Integer Programming, Quadratic Programming and other advanced techniques to solve optimization problems.
* For Blade Design Optimization, we can optimize the shape and dimensions of the wind turbine to minimize drag while maximizing lift. Also with Tower Design Optimization, we can optimize structural design along side cost-efficacy. With Gurobi we can use Mixed-Integer Linear Programming or Quadratic Programming build into Gurobi's Solvers to solve this problem. Same with tower design
* For Wind Farm Layout and Spacing Optimization, we can arrange the turbines in a wind farm to minimize wake loss, loss of energy generation of downstream turbines, to maximize overall energy generation. With Gurobi, we can solve this with multi-objective optimization problem to model wind farm layout with decisions variables as well as operational settings (pitch and yaw). With Gurobi's solver, we can use it to find the optimal configuration to maximize total energy output to minimize wake loss.
* For Predictive Maintenance Scheduling which then leads to Operation and Dispatch Optimization, ensuring maintenance is an essential part of ensuring optimal performance which then leads to the wind farms to operate in the electricity market with fluctuating electricity cost. Using Gurobi, we can use it to optimize maintenance scheduling to reduce downtime and operational cost to ensure that the turbines are in good condition then using it to optimize dispatches to multiple turbines to ensure lower downtimes and operational cost in order to maximize revenue under system constrains. We would be using Mixed-Integer Linear Programming and Mixed-Integer Quadratic Programming to solve these issues via the creation of a scheduling problem to minimize total downtime and maintenance cost with the constraint variables such as turbine availability and maintenance team schedules which then leads to us to use the Gurobi libraries to solve for optimal output schedule to maximize profits with minimizing operational cost.

_SciPy_
* SciPy is a powerful python library in data science that provides us with numerical and scientific computing functionalities. Having being built on top of the NumPy library, we can use those tools in order to help us optimize problems in wind turbine design and performance enhancement.
* We can use SciPy for Power Curve Fitting and Performance Optimization to relate to the wind speed to power output. The power curve is obtained via experimentation for maximum energy production. One function we can use is scipy.optimize.curve_fit to fit curves to our measured data points to allow us to optimize turbine settings for better performance.
* We can also se this to optimize the operation of our wind turbines to simulate energy production in various conditions with different parameters (ex. blade pitch, rotor speed) for energy output maximization to avoid structural damage and inefficiencies.
* Also, just like Gurobi, we can use it for Predictive Maintenance and Operational Optimization to optimize maintenance activity scheduling via predictive models to ensure turbines are maintained properly to prevent failure. We can use scipy.optimize.minimize for this.

_Pyomo_
* Pyomo is a Python library used for formulating and solving optimization problems, specifically with Linear Programming, Mixed-Integer Programming and non Linear Programming. It has a lot of tools that can be useful for wind turbine optimization tasks like design, operational and performance optimizations. It is also uniquely scalable to work with both small and large scale optimization.
* In wind farm layout, we can use Pyomo to place the turbines in a way that maximizes energy production while minimizing losses due to wake effects while keeping to the spacing requirements.
* Also, we can use it for Predictive Maintenance Optimization to model turbine health and maintenance schedules to time maintenance activities to minimize downtimes and repairs.

_Plotly_
* Plotly is used for creating dynamic visualizations of data structures in order to communicate insights with EnergyCo. We can use this to showcase all the data obtained to visualize the output of our optimization algorithms and performance curves.
* The key features we can use for Plotly are their interactive plots, 3D visualizations and Data Exploration with Plot Customization.
* We would be using functions such as go.Figure(), go.Figure().add_trace(), go.Figure().update_layout() and go.Figure().show().


# Sources
https://docs.gurobi.com/current/
https://docs.scipy.org/doc/scipy/
http://www.pyomo.org
https://plotly.com/python/