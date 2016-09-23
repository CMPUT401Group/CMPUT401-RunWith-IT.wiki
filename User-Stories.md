## User stories: 


| **Use Case ID:** | UC 1.0 |
| --- | --- |
| **Use Case Name:** | Co-variance of metrics  |
| **Relates to:** ||
| **Actors:** | User |
| **Goal:** | To display metric data that covaries with data selected by user |
| **Trigger:** | Button press |
| **Preconditions:** | User knows what metric data to select  |
| **Postconditions:** | User is given a results page that returns the correlated metrics from most to least correlated. Also included are inversely correlated metrics. |
| **Normal Flow:** | 1. User clicks on button located near the metric graph of interest &nbsp; <br> 2. User waits &nbsp; <br> 3. User is sent to a results page and is given desired correlative data &nbsp; <br> 
|**Alternative Flows:**| 1a. User can select a more general option on sidebar  <br>1. allows the correlation to be shown as pairs of graphs with similar ranking but with no particular metric &nbsp;|


1. A user opens Grafana and begins looking at their favorite graph
2. They want to search for correlated patterns in other graphs for the same time frame so they press the search button located near the graph
3. A Search results page is returned ranking the other recorded metrics from most to least correlated (ensuring that inversely correlated is also counted)
4. There is a more general option for this on the sidebar which allows the correlation search to be completed showing pairs of graphs ranked most to least correlated rather than searching with a particular metric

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

1. A user marks failure times on a metric graph in Grafana
2. Take all user defined metrics into consideration for a set time frame before the failure, correlate that set of patterns to other times where a set of metrics display the same failure pattern.
3. Resulting times of probable failure are displayed to the user on Grafana.

====
| **Use Case ID:** | UC 1.2 |
| --- | --- |
| **Use Case Name:** |   |
| **Relates to:** ||
| **Actors:** | User |
| **Goal:** |  |
| **Trigger:** | Button press |
| **Preconditions:** |  |
| **Postconditions:** |  |
| **Normal Flow:** | 1.  &nbsp; <br> 2.  &nbsp; <br> 3.  &nbsp; <br> 
|**Alternative Flows:**| 1a.   <br>1.  &nbsp;|

1. User wants to see indications of system backlogging (which might indicate failure)
2. There is an option to display metrics where the mean value is significantly deviating from the mean value of that signal for that time of day. ***We don't know if time of day is relevant to the data, just that there should be a pattern to the usage.***

====
| **Use Case ID:** | UC 1.3 |
| --- | --- |
| **Use Case Name:** |   |
| **Relates to:** ||
| **Actors:** | User |
| **Goal:** |  |
| **Trigger:** | Button press |
| **Preconditions:** |  |
| **Postconditions:** |  |
| **Normal Flow:** | 1.  &nbsp; <br> 2.  &nbsp; <br> 3.  &nbsp; <br> 
|**Alternative Flows:**| 1a.   <br>1.  &nbsp;|

1. User wants to find a point of failure in hardware and other resource exhaustion sources (Where CPU, RAM, network, etc. are running at maximal levels for an extended period).
2. User selects option to find these points of failure
3. User is shown results in grafana that display probable causes of resource exhaustion by comparing intersections from system backlog, and failure metrics.

====
| **Use Case ID:** | UC 1.4 |
| --- | --- |
| **Use Case Name:** |   |
| **Relates to:** ||
| **Actors:** | User |
| **Goal:** |  |
| **Trigger:** | Button press |
| **Preconditions:** |  |
| **Postconditions:** |  |
| **Normal Flow:** | 1.  &nbsp; <br> 2.  &nbsp; <br> 3.  &nbsp; <br> 
|**Alternative Flows:**| 1a.   <br>1.  &nbsp;|

1. User wants to find deviations from a set of metrics or a single metric
2. User selects option to be able to look up historical data that deviates from the norm with past data of up to however long the data is stored, which is then displayed as a graph in grafana. ***Deviations will likely need to have more correlative data than one month to likely be statistically significant*** 

====