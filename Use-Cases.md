## Use-Cases: 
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
**Nice to haves**

| **Use Case ID:** | UC 2.0 |
| --- | --- |
| **Use Case Name:** | Heatmapping  |
| **Relates to:** ||
| **Actors:** | User |
| **Goal:** | To display where the metric data is being used in the world the most |
| **Trigger:** | Button press |
| **Preconditions:** | User knows what metric data to select  |
| **Postconditions:** | User is given a results page that returns the heatmap  |
| **Normal Flow:** | 1. User clicks on button located near the metric of interest &nbsp; <br> 2. User waits &nbsp; <br> 3. User is sent to a results page and is given a heatmap of metric &nbsp; <br> 
|**Alternative Flows:**||

---

| **Use Case ID:** | UC 2.1 |
| --- | --- |
| **Use Case Name:** | Load and Save Correlations |
| **Relates to:** ||
| **Actors:** | User |
| **Goal:** | For user to be able to load and save known correlations in the database |
| **Trigger:** | Button press |
| **Preconditions:** | User knows what metrics |
| **Postconditions:** | User is able to load or save correlations |
| **Normal Flow:** | 1. User clicks on button &nbsp; <br> 2. User given prompt to load or save data &nbsp; <br> 3. User clicks load <br> 4. User uploads data as a json or csv file is now usable by the database <br> 5. User is now able to use loaded file in the database &nbsp; <br> 
|**Alternative Flows:**|1. User clicks on button &nbsp; <br> 2. User given prompt to load or save data &nbsp; <br> 3. User clicks the save <br> 4. User is given json or csv file of correlations &nbsp; <br>|