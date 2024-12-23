# Architecture Decision Record (ADR)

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
- Creating and managing isolated Python environments for development.
- Resolving dependencies efficiently.
- Sharing environment configurations using an `environment.yml` file for reproducibility.
- Gurobi is required for optimization tasks and can be seamlessly integrated into the Conda environment.
- Conda integrates well with Jupyter notebooks.

**Comparison with Alternatives:**

pip-tools：
- A tool to manage Python dependencies by generating requirements.txt from setup.py or requirements.in file.
- Strengths: Lightweight and simple to use. Works well with pip and the existing Python ecosystem.
- Limitation: Does not handle non-Python dependencies (e.g., gurobi).

pyenv:
- A Python version management tool that allows switching between Python versions.
- Strengths: Excellent for managing multiple Python versions on the same system. Works well with pip and venv.
- Limitation: It has Platform Restriction(Mac/Windows) and does not provide dependency or environment management capabilities.

poetry:
- A Python dependency and packaging tool that manages dependencies via pyproject.toml.
- Strengths: Modern tool with a streamlined workflow for dependency management and packaging. It also supports virtual environments.
- Limitation: Need more time to familiarize with pyproject.toml and the poetry ecosystem. And its lack of support for non-Python dependencies 

***

### Reason for why use Conda

**Dependency Management**
- Automatically resolves complex dependency trees, including non-Python dependencies.
- Works across multiple platforms, making it suitable for a cross-platform team.
- It includes a large repository (conda-forge) with precompiled binaries, reducing the need to build packages from the source.
- Use it when dealing with complex projects that involve scientific computing, machine learning, or optimization tasks requiring non-Python dependencies.

**Environment Management**
- Provides fully isolated environments to prevent dependency conflicts between projects.
- Supports exporting and sharing environments through environment.yml.
- Works seamlessly with Jupyter Notebooks.
- Use it when reproducibility and consistency across systems are critical.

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

2024-12-10: Revised to address why Conda was chosen and alternatives considered.

***
---
