# ADR: Using Anaconda within GitHub Actions for  Integration

**Goal**: The primary goal of using Anaconda within GitHub Actions for Continuous Integration is to create reproducible, stable, and cross-platform Python environments that reliably manage complex dependencies across multiple Python versions and operating systems. This approach ensures that builds, tests, and validations run smoothly and consistently, reducing environment-related failures and improving overall development workflow efficiency.
**Date**:[12/17/2024]

**Status**: [Accepted]

***

### Context
Our team’s Python-based project relies on several scientific and data analysis libraries that often require complex native dependencies and build tools. While GitHub Actions offers robust CI/CD capabilities for testing Python code using pip and virtual environments, we frequently encounter challenges with reproducibility, dependency conflicts, and build time overheads. The libraries we use (e.g., Pulp, SciPy, Pandas, etc.) are readily available through Anaconda/conda channels with binary distributions, which simplifies installation and ensures more consistent, cross-platform environments.

Additionally, we want to run our CI pipeline against multiple Python versions and potentially different operating systems. Using conda environments in GitHub Actions would allow us to:

1. Ensure reproducible, isolated environments through well-defined environment.yml files.

2. Leverage conda-forge and other channels for pre-compiled packages, speeding up installations and reducing build failures.
3. Easily manage multiple Python versions and dependency sets within the same workflow, improving test coverage and reliability.

***

### Decision
We will use Anaconda (via Miniconda) within GitHub Actions to create and manage Python environments for building, testing, and validating our Python package. Specifically, we will:

- Utilize the conda-incubator/setup-miniconda GitHub Action to install and configure Miniconda.

- Define a matrix strategy in our GitHub Actions workflow to test against multiple Python versions.

- Use conda environments specified by environment.yml files to ensure consistent dependency management across platforms.

- Run our test suite (pytest) and build steps (e.g., python setup.py sdist bdist_wheel) within these conda environments.

- Cache conda dependencies where possible to reduce build times.


***

### Consequences
Positive:

- Reproducibility: We get stable, reproducible environments with exact dependency versions managed by conda.

- Simplicity: Conda channels (especially conda-forge) provide pre-compiled binaries, reducing the complexity of building libraries from source.

- Consistency: Uniform testing across Linux, macOS, and Windows using the same environment specification.

Negative:

- Initial Overhead: Setting up and configuring Miniconda adds an additional step to the workflow.

- Conda Environment Creation Time: Although caching will mitigate this, the initial environment creation might still be slower than a simple pip install in some cases.

- Learning Curve: Team members may need to become familiar with conda’s environment management and channel priorities.

***
### Implementation

1. Checkout the repository.

2. Set up Miniconda using the conda-incubator/setup-miniconda action.

3. Create and activate a conda environment from an environment.yml file or install dependencies directly.

4. Run build and test steps using the conda environment.



***
### References

1. How to Use Conda With Github Actions: https://autobencoder.com/2020-08-24-conda-actions/

2. User Guide: https://www.diagrams.net/doc/


***
### Revision History
[None]

***
---
