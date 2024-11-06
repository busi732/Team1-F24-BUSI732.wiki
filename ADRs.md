# EDA tool ADR
**Goal**
[Selecting an EDA tool for our data]

**Date**
[11/06/24]

**Status**
[Proposed]

**Context**
[EDA is a crucial step in a data science project for the team to digest and understand the data. I conducted research on multiple eda tools to find the one that best fit our data.]

**Decision**
[The decision is to use ydata-profiling for eda on our datasets. 

The alternatives considered for this tool selection were 
1. _DataPrep_ - this tool was seriously considered, but ultimately decided against it because of lack of automatic data quality alerts
2. _Lux_ - less efficient in generating summaries
3. _SweetViz_ - renders analysis as HTML
4. _AutoViz_ - limitations in handling complex data structures
5. _D-Tale_ - requires manual intervention for deeper insights]


**Consequences**
[Benefits: 
* Automatic data quality alerts
* Data privacy
* minimized features to report relevant attributes
* dataset comparison side-by-side

Tradeoffs: 
* Less efficient for large datasets compared to PySpark or Dask
* Non-interactive visualizations]

**Implementation**
[ydata-profiling will be implemented through Python code
1. Install the package

pip install ydata-profiling

2. Import the package and run the analysis with two lines of code: 

from ydata_profiling import ProfileReport

profile = ProfileReport(df, title="EDA Report")
profile.to_notebook_iframe()
]

**References**
[https://towardsdatascience.com/awesome-data-science-tools-to-master-in-2023-data-profiling-edition-29d29310f779, https://towardsdatascience.com/comparing-five-most-popular-eda-tools-dccdef05aa4c]

Revision History
[Keep a log of changes and updates to the ADR]