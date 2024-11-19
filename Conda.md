# Architecture Decision Record (ADR) Template

**Goal**: Use Conda for Environment Management and Dependency Resolution

**Date**: November 14, 2024

**Status**: Accepted

***

### Context
Given the diverse needs of data analysis, optimization, and machine learning workflows, the project requires a robust and reliable tool for managing dependencies and Python environments. Ensuring consistency across development, testing, and production environments is crucial.
- Version conflicts between Python libraries and their dependencies.
- Multiple team members need to work with consistent environments across different operating systems (Windows/macOS).
- The project requires work with Jupyter Notebooks for interactive analysis and visualization.


***

### Decision
The team will use **Conda** for:
1. Creating and managing isolated Python environments for development.
2. Resolving dependencies efficiently.
3. Sharing environment configurations using an `environment.yml` file for reproducibility.
4. Gurobi is required for optimization tasks and can be seamlessly integrated into the Conda environment.
5. Conda integrates well with Jupyter notebooks.

***

### Consequences
**Benefits:**
- Simplifies dependency management for complex projects, including optimization and scientific computation.
- Ensures consistency across team members' environments.
- Easy setup using the `environment.yml` file.

**Trade-offs:**
- Resolving dependencies may take longer for complex setups.


***
### Implementation
- Team members will follow the detailed setup instructions provided in the **README.md** for creating and activating the Conda environment.
- The project environment is defined in the `environment.yml` file, which includes all required dependencies. 

**Necessary Packages**
The `environment.yml` file includes all required packages. Key packages for this project include:
- Python Core Libraries: `python`, `ipykernel`
- Data Analysis: `numpy`, `pandas`
- Scientific Computing: `scipy`
- Visualization: `matplotlib`, `seaborn`
- Machine Learning: `scikit-learn`
- Optimization: `gurobi`
- Jupyter Notebooks: `jupyter`, `notebook`

***
### References
- [conda documentation](https://docs.conda.io/en/latest/)
- Project `README.md`

***
### Revision History
2024-11-18: Initial ADR created and accepted.

***
---
