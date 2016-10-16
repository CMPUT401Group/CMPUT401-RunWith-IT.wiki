****
*User Story 1.0 -> 1.0.2*

1. A user opens Grafana and begins looking at their favorite graph
2. They want to search for correlated patterns in other graphs for the same time frame so they press the search button located near the graph
3. A Search results page is returned ranking the other recorded metrics from most to least correlated (ensuring that inversely correlated is also counted)
4. There is a more general option for this on the sidebar which allows the correlation search to be completed showing pairs of graphs ranked most to least correlated rather than searching with a particular metric.


*User Story 1.1*

1. A user marks failure times on a metric graph in Grafana
2. Take all user defined metrics into consideration for a set time frame before the failure, correlate that set of patterns to other times where a set of metrics display the same failure pattern.
3. Resulting times of probable failure are displayed to the user on Grafana.

*User Story 1.2*

1. User wants to see indications of system backlogging (which might indicate failure)
2. There is an option to display metrics where the mean value is significantly deviating from the mean value of that signal from the last couple hours (have to work on timing) and rules metric for that particular dataset are being broken. ***We don't know if time of day is relevant to the data, just that there should be a pattern to the usage.*** 
3. but otherwise indicate to user that if backlogging is from a heavy load or actual potential failure
4. can also look for slight deviations or major deviations as well, like being able to choose the standard deviation level as well with respect to the time of metrics (Unsure of time thus far) (Potential split into two stories?)

*User Story 1.3 -> 1.3.1*

1. User wants to find a point of failure in hardware and other resource exhaustion sources (Where CPU, RAM, network, etc. are running at maximal levels for an extended period).
2. User selects option to find these points of failure
3. User is shown results in grafana that display probable causes of resource exhaustion by comparing intersections from system backlog, and failure metrics.

*User Story 1.4 -> 1.4.1*

1. User wants to find deviations from a set of metrics or a single metric
2. User selects option to be able to look up historical data that deviates from the norm with past data of up to however long the data is stored, which is then displayed as a graph in grafana. ***Deviations will likely need to have more correlative data than one month to likely be statistically significant*** 


**Added as of Sept 27th, post meeting**

USER STORY IDEA: GEO-data, lat and long heat maps.
1. User requests a heatmap for their data
2. User is shown a pop-up window with a heatmap of their data


*User Story 1.5 rule sets*

1. users can enter relationships between correlation of metrics (Data base is able to differentiate different correlations)
2. User can store or load these rules from a predefined file *WIP*