**Goal**: Define criteria for deciding when to use the default Conda channel versus alternative channels.

**Date**: 2024-12-23

**Status**: Accepted

***

### Context
Conda channels are the locations where packages are stored. Packages (used for data preparation, exploration, etc.) are downloaded from remote channels like a URL and live in certain Conda channels. By default, packages are automatically downloaded and updated from the 'default channel' maintained by Anaconda. This channel may require a paid license but is usually the most stable channel. Other channels like Conda-Forge, Bioconda, and Intel Channel offer a wider array of packages but can introduce conflicting versions or dependencies.

***

### Decision
**Default Channel:** 
The **default channel** is the official repository maintained by Anaconda. It is stable, compatible, and suitable for production environments that require well-tested packages. Usually, the most used packages like Numpy, Scipy, and Pandas are installed using this channel. **We used this channel for most package installations.** 

__Advantages__
* High reliability
* High stability
* Ideal for standard packages

__Disadvantages__
* Slower updates: New packages are often delayed compared to other channels
* Limited Selection of packages

**Conda-Forge:** 
**Conda-Forge** is a community-maintained channel that offers a broad selection of packages and faster updates. It is the go-to channel for new tools that are not available in the default channel. **We used this channel for the PuLP package installation.** 

__Advantages__
* Large package library includes specialized packages
* Frequent updates
* Open community contributors

__Disadvantages__
* Potential dependency conflicts
* Slightly larger package sizes

**Bioconda:** 
**Bioconda** is a specialized channel for bioinformatics software and tools. It is built on top of Conda-Forge.

__Advantages__
* Tailored for bioinformatics
* Open community contributors

__Disadvantages__
* Limited to bioinformatics

**Intel Channel:** 
**Intel Channel** offers high-performance versions of popular packages, optimized for Intel hardware.

__Advantages__
* Packages like numpy and scipy are optimized with Intel's Math Kernel Library
* Ideal for computational workloads

__Disadvantages__
* Hardware specific
* Smaller package library

***

### Consequences
**Benefits:**
* Stability and Reliability: Using the default channel for the most packages ensures that the environment remains stable, especially for differing machines.
* Reduced Risk of Conflicts: Limiting the use of other channels to only when we need them minimized the likely of dependency conflicts across the environment.
* Wide Accessibility: Using Conda-Forge for specialized packages like PuLP gives the team access to a wider range of tools.

**Trade-Offs**
* Complexity in Environment Management: Mixing channels requires careful dependency resolution to avoid conflicts
* Potential for Inconsistency: Some packages might behave differently depending on their source channel, which could lead to unexpected issues.

***
### Implementation
* Use the default channel by default

"conda install numpy pandas scipy"

* Use Conda-Forge for specialized packages

"conda install -c conda-forge pulp"

***
### References
* (https://docs.conda.io/projects/conda/en/24.9.x/user-guide/concepts/channels.html)
* https://repo.anaconda.com/pkgs/

***
### Revision History
* Initial decision recorded on 2024-12-23

***
---