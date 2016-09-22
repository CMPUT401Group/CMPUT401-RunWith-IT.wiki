Welcome to the CMPUT401-RunWith-IT wiki!

## Glossary:

## Metrics: these are collected signal data from the simulation or production system


## User stories: 

1. A user opens Grafana and begins looking at their favorite graph
2. They want to search for correlated patterns in other graphs for the same timeframe so they press the search button located near the graph
3. a search results page is returned ranking the other recorded metrics from most to least correlated (ensuring that inversely correlated is also counted)
4. there is a more general option for this on the sidebar which allows the correlation search to be completed showing pairs of graphs ranked most to least correlated rather than searching with a particular metric

====

1. a user marks failure times on a metric graph
2. taking several (or all) metrics into consideration for a set timeframe before the failure, correlate that set of patters to other times where a set of metrics display the same failure pattern.
3. these resulting times of probable failure are displayed to the user.

====

1. a user wants to see indications of system backlogging (which might indicate failure)
2. there is an option to display metrics where the mean value is significantly deviating from the mean value of that signal for that time of day. ***we don't know if time of day is relevant to the data, just that there should be a pattern to the usage***

