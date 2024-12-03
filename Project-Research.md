# EDA Research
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

# Feature Engineering Research
* feature engineering - transforming raw data into relevant information for machine learning models, selecting the most pertinent aspects of raw training data
* feature - a variable that is important for predicting a specified target

_Feature Engineering Techniques_
* feature transformation - converting one feature type into another; binning, one-hot encoding
* feature extraction - creating a new dimensional space for a model by combining variables into new variables to reduce the dimensions of a model's feature space (dimensionality reduction); pca, lda
* feature selection - selecting a subset of the most relevant features to represent a model (dimensionality reduction)
* feature scaling - rescales features and limits the impace of large scales on models; min-max scaling, z-score scaling

# Fault Type Research
* GF - Generator Heating Fault
* MF - Mains Failure Fault
* FF - Feeding Fault
* AF - Air Cooling Fault
* EF - Excitation Fault

# kWh price of wind power in Texas
* "According to the US EIA, the average wholesale price of wind power in Texas is $26 per megawatt-hour (equivalent to 2.6 cents/kWh)." (Pressler, quickelectricity.com)

# Sources
https://towardsdatascience.com/comparing-five-most-popular-eda-tools-dccdef05aa4c
https://www.ibm.com/topics/feature-engineering
https://towardsdatascience.com/what-is-feature-engineering-bfd25b2b26b2
https://www.sciencedirect.com/science/article/pii/S2667305324000486
https://quickelectricity.com/wind-turbines-in-texas/#:~:text=The%20following%20example%20is%20very,to%202.6%20cents%2FkWh).