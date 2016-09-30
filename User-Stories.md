## Work in progress...

## User stories: 
=====
| **Use Case ID:** | UC 1.0 |
| --- | --- |
| **Use Case Name:** | Co-variance of metrics  |
| **Relates to:** ||
| **Actors:** | User |
| **Goal:** | To display metric data that positively and negatively co-varies with met selected by user |
| **Trigger:** | Button press |
| **Preconditions:** | User knows what metric data to select  |
| **Postconditions:** | User is given a results page that returns the correlated metrics  |
| **Normal Flow:** | 1. User clicks on button located near the metric graph of interest &nbsp; <br> 2. User waits &nbsp; <br> 3. User is sent to a results page and is given desired correlative data &nbsp; <br> 
|**Alternative Flows:**||
====
| **Use Case ID:** | UC 1.0.1 |
| --- | --- |
| **Use Case Name:** | Co-variance of metrics with co-variance sort |
| **Relates to:** | UC 1.0 |
| **Actors:** | User |
| **Goal:** | User to be able sort co-varying metric data in an ordered fashion|
| **Trigger:** | Button press |
| **Preconditions:** | User knows what metric data to select  |
| **Postconditions:** | User is given a results page that returns the correlated metrics from most to least or least to most correlated. |
| **Normal Flow:** | 1. User clicks on button located near the metric graph of interest &nbsp; <br> 2. User waits &nbsp; <br> 3. User is sent to a results page and is given desired correlative data with ability to organize it from most to least correlated &nbsp; <br> 
|**Alternative Flows:**| |
====
| **Use Case ID:** | UC 1.0.2 |
| --- | --- |
| **Use Case Name:** | Pair graphs representation of co-varying data metrics  |
| **Relates to:** | UC 1.0 |
| **Actors:** | User |
| **Goal:** | To display metric data that co-varies with data selected by user in a ordered fashion with pair graphs|
| **Trigger:** | Side bar option |
| **Preconditions:** | User knows what metric data to select  |
| **Postconditions:** | User is given a results page that returns paired graphs that have correlated metrics from most to least correlated. |
| **Normal Flow:** | 1. User clicks on sidebar option  &nbsp; <br> 2. User selects the button near the metric graph of interest &nbsp; <br> 3. User waits &nbsp; <br>  4. User is given results page and desired correlative data shown as pairs of graphs with ability to organize it from most to least correlated &nbsp; <br> 
|**Alternative Flows:**| |
![CMPUT401-RunWith-IT/story_start.png](/CMPUT401Group/CMPUT401-RunWith-IT/blob/master/story_start.png?raw=true)
![CMPUT401-RunWith-IT/story_wait.png](/CMPUT401Group/CMPUT401-RunWith-IT/blob/master/story_wait.png?raw=true )
![CMPUT401-RunWith-IT/story_results.png](/CMPUT401Group/CMPUT401-RunWith-IT/blob/master/story_results.png?raw=true )
****
====
| **Use Case ID:** | UC 1.1 |
| --- | --- |
| **Use Case Name:** | Metric Failure |
| **Relates to:** ||
| **Actors:** | User |
| **Goal:** | To show user correlation of defined prefailure with other metrics showing similar signs leading to this failure |
| **Trigger:** | Button press |
| **Preconditions:** | User selects metrics before prefailure |
| **Postconditions:** | User is given predictions for future failures in grafana or new window |
| **Normal Flow:** | 1. User selects option for identification of why metric failed &nbsp; <br> 2. metric data to be examined for failure is selected by user &nbsp; <br> 3. User is given display of possible/probable cause for future failure.  &nbsp; <br> |


![](/CMPUT401Group/CMPUT401-RunWith-IT/blob/master/story_2.png?raw=true )
![](/CMPUT401Group/CMPUT401-RunWith-IT/blob/master/story_2_results.png?raw=true )
====
****
====
| **Use Case ID:** | UC 1.2 |
| --- | --- |
| **Use Case Name:** | Metric Backlogging |
| **Relates to:** |Use Case 1.1.0|
| **Actors:** | User |
| **Goal:** | Find metrics that deviate from a mean |
| **Trigger:** | Button press |
| **Preconditions:** | User must select metrics for backlog analysis |
| **Postconditions:** | User is given estimations of when backlogging will cause or when failure will occur |
| **Normal Flow:** | 1. User presses button next to metric to be analyized  &nbsp; <br> 2. User waits  &nbsp; <br> 3. User is given results indicating points of potential failure &nbsp; <br> |
|**Alternative Flows:**| |
![](/CMPUT401Group/CMPUT401-RunWith-IT/blob/master/story_3.png?raw=true )
![](/CMPUT401Group/CMPUT401-RunWith-IT/blob/master/story_3_reults.png?raw=true )
====
****
====
| **Use Case ID:** | UC 1.3 |
| --- | --- |
| **Use Case Name:** | Resource Usage Analysis |
| **Relates to:** ||
| **Actors:** | User |
| **Goal:** | To find areas or times in which resources are in peak periods for an extended amount of time |
| **Trigger:** | User sidebar option |
| **Preconditions:** | User selects which resource to analyze  |
| **Postconditions:** | User is given graphs of times when resource use is most frequent |
| **Normal Flow:** | 1. User selects resource to analyze  &nbsp; <br> 2. User waits &nbsp; <br> 3. Graphs of peak utilization of selected resource is shown in results  &nbsp; <br> 
|**Alternative Flows:**| 1a. User selects another resource  <br>1. User waits &nbsp; <br> 2. User is given graphs of the alternative resources selected  &nbsp;|

![](/CMPUT401Group/CMPUT401-RunWith-IT/blob/master/story_4.png?raw=true )
![](/CMPUT401Group/CMPUT401-RunWith-IT/blob/master/story_4_results.png?raw=true )
====

| **Use Case ID:** | UC 1.3.1 |
| --- | --- |
| **Use Case Name:** | Resource Usage Analysis Intersections |
| **Relates to:** | UC 1.2, UC 1.3|
| **Actors:** | User |
| **Goal:** | To find areas or times in which peak periods for resources intersect with failures or backlogging events|
| **Trigger:** | User sidebar option |
| **Preconditions:** | User selects which resource to analyze  |
| **Postconditions:** | User is given side by side graphs of times when high resource use intersects with previously recorded failure or backlog events|
| **Normal Flow:** | 1. User selects resource to analyze  &nbsp; <br> 2. User waits &nbsp; <br> 3. Graphs of peak utilization of selected resource and failure intersections are shown  &nbsp; <br> 
|**Alternative Flows:**| 1a. User selects another resource  <br>1. User waits &nbsp; <br> 2. User is given graphs of the alternative resources selected along with its intersections &nbsp;|
====
****
====
| **Use Case ID:** | UC 1.4 |
| --- | --- |
| **Use Case Name:** | Deviation Metrics |
| **Relates to:** ||
| **Actors:** | User |
| **Goal:** | To find metrics in which current value(s) deviate from a default historical average for a given set of data  |
| **Trigger:** | Sidebar option |
| **Preconditions:** | User must select sidebar option and set of metrics to analyze |
| **Postconditions:** | User is given graph that indicates times where points in the metrics deviated from average |
| **Normal Flow:** | 1. User selects sidebar option  &nbsp; <br> 2. User selects data to be analyzed from grafana graphs  &nbsp; <br> 3. User waits  &nbsp; <br> 4. User is given back a graph of points that deviated from the historical norm &nbsp; <br> 
|**Alternative Flows:**| |

![](/CMPUT401Group/CMPUT401-RunWith-IT/blob/master/story_5_start.png?raw=true )
![](/CMPUT401Group/CMPUT401-RunWith-IT/blob/master/story_5_results.png?raw=true )
====

| **Use Case ID:** | UC 1.4.1 |
| --- | --- |
| **Use Case Name:** | Customizable Deviation Metrics |
| **Relates to:** |UC 1.4|
| **Actors:** | User |
| **Goal:** | To find metrics in which current value(s) deviate from a customized time frame average for a given set of data  |
| **Trigger:** | Sidebar option |
| **Preconditions:** | User must select sidebar option, set of metrics to analyze and length of past data |
| **Postconditions:** | User is given graph that indicates times where points in the metrics deviated from average |
| **Normal Flow:** | 1. User selects sidebar option  &nbsp; <br> 2. User selects data to be analyzed from grafana graphs  &nbsp; <br> 3. User chooses historical time frame  &nbsp; <br> 4. User waits &nbsp; <br>  5. User is given back a graph of points that deviated from customized historical norm &nbsp; <br> 
|**Alternative Flows:**| |

====
****
*User Story 1.0 -> 1.0.2*

1. A user opens Grafana and begins looking at their favorite graph
2. They want to search for correlated patterns in other graphs for the same time frame so they press the search button located near the graph
3. A Search results page is returned ranking the other recorded metrics from most to least correlated (ensuring that inversely correlated is also counted)
4. There is a more general option for this on the sidebar which allows the correlation search to be completed showing pairs of graphs ranked most to least correlated rather than searching with a particular metric.

====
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