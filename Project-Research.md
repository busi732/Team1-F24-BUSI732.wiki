**EDA Research**
* data profiling - summarizing a dataset through descriptive statistics, associated with automated reporting

_ydata-Profiling_
* one disadvantage of _ydata-Profiling_ is it is less efficient for large-scale data analysis
* interprets each dataset attribute, but matplotlib visualizations are not interactive
* minimized features to report only the relevant attributes
* employs data privacy
* better for smaller datasets
* supports automatic data quality alerts
* supports time-series data and the comparison of datasets side-by-side

_DataPrep_
* _DataPrep_ offers insight notes as well as interactive visualizations
* uses Dask under the hood to offer data analysis by scaling on a distributed cluster to handle larger datasets
* ideal go-to tool for users analyzing more than two dataframes
* most suitable for large big data
* explores feature interactions deeper than ydata-profiling

_SweetViz_
* renders analysis in as HTML
* _SweetViz_ visualizes target values and compares datasets

_AutoViz_
* automatic data cleaning recommendations
* can perform 'supervised' visualizations 

_Lux_
* ease in exporting static visualizations 
*_Lux_ offers simple and fast data exploration

_D-Tale_
* interactive GUI makes data formatting easier than other libraries
*_D-Tale_ is favored for beginners due to its similarity to Excel

**Feature Engineering Research**
...