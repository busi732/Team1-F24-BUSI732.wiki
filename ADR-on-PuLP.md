# Architecture Decision Record (ADR)

**Goal**: Choosing PuLP for Maintenance Cost Optimization

**Date**: December 20, 2024

**Status**: Accepted

***

### Context
Our project requires an optimization framework to solve a maintenance cost minimization problem for wind turbines. The solution must:
- Handle mixed-integer programming efficiently.
- Allow straightforward model formulation and integration with our data pipeline.
- The project requires work with Jupyter Notebooks for interactive analysis and visualization.

**Notes:** Several frameworks were considered: PuLP, SciPy, Pyomo, and Gurobi.


***

### Decision
We decided to use PuLP as our optimization library for the following reasons:
- Python has the PuLP package, which provides a simple and intuitive syntax for defining optimization problems. 
- The model creation process is straightforward.
- PuLP works well with pandas DataFrames, which are heavily used in our project for preprocessing and feature engineering.
- PuLP supports various solvers, allowing flexibility in choosing solvers based on performance needs without changing anything else.
- PuLP is an open-source library with no costs.

**Comparison with Alternatives:**

SciPy:
- Strengths: SciPy is a general-purpose scientific computing library with optimization capabilities.
- Limitations: Our problem involves continuous and integer decision variables, which makes our problem a natural fit for mixed-integer programming. Scipy lacks built-in support for mixed-integer programming. SciPy does not natively support advanced features like solver independence.

Pyomo:
- Strengths: Pyomo is a powerful modeling framework that supports complex optimization problems and integrates with multiple solvers.
- Limitations: Pyomo’s syntax is less intuitive than PuLP’s for simple problems. It is also more difficult than PuLP, which increases the time required for team members to become proficient.

Gurobi:
- Strengths: Gurobi is one of the fastest and most powerful solvers available, with excellent support for large-scale optimization.
- Limitations: It has high licensing costs, which may not be feasible for all team members.


***

### Consequences
**Benefits:**
- The simplicity of PuLP allows team members to focus on problem logic rather than implementation details.
- Ability to switch solvers as needed without changing anything else.
- Avoids licensing fees while remaining suitable for our project and team.

**Trade-offs:**
- For a large problem, PuLP's default solver may be slower than premium solvers like Gurobi.


***
### Implementation
- Use PuLP to define the optimization model for maintenance cost minimization.
- Use default solver to solve.

***
### References
- [PuLP documentation](https://coin-or.github.io/pulp/)
- [PuLP documentation](https://pyomo.readthedocs.io/en/stable/)
- [SciPy Optimization](https://docs.scipy.org/doc/scipy/reference/optimize.html)
- [Gurobi](https://www.gurobi.com/)

***
### Revision History
2024-12-21: Initial ADR created and accepted.

***
---
