## Component Model
The system we are building involves analyzing the data (called a metric) that will hopefully be used for predictive purposes later. The component responsible for taking in and storing the metric is [Graphite](https://graphite.readthedocs.io/en/latest/), thus it is the _model_ of the system. Graphite have it's own front-end, but we are utilizing [Grafana](http://docs.grafana.org/) since it utilizes modern front-end development tools (es6 and angular to mention a few). The application logic, that thing that we will be building, is the **Analytic Engine** component. It will take request from Grafana and acquires data from Graphite. Since we anticipated the possibility of statistical analysis, we added **Statistical Engine** as a component. This could easily the [R-Project](https://www.r-project.org/).

![Component Diagram](https://raw.githubusercontent.com/CMPUT401Group/CMPUT401-RunWith-IT/software-design-documents/Component-Diagram.png)

## Logical Model
This logical model is for the front end, meaning it will reside on the browser. It resides under the _Grafana_ component, see component model above. **AnalyticApp** will be a [Grafana App plugin](http://docs.grafana.org/plugins/apps/). It will house everything that we will try to do in the front-end. MarkableGraphCtrl will be a [Grafana panel plugin](http://docs.grafana.org/plugins/panels/). It is made in anticipation of some use cases (e.g. UC 1.1) where the graph needs to take input (for marking failures), not just display data (existing **GraphCtrl**). **AnalyticRouter** is the class responsible for talking to the **AnalyticEngine** (see logical model below). Since angular updates the view when the model changes thus making the view almost strictly a markup issue, the view is omitted from the logical model.

![Logical Diagram - Client(Browser)](https://raw.githubusercontent.com/CMPUT401Group/CMPUT401-RunWith-IT/software-design-documents/Logical-Diagram-Front-End.png)

***

The logical model below represents the **AnalyticEngine** component in the _Component Diagram_ above. **AnalyticEngine** class represents the logic of the whole application. It takes request from **AnalyticRouter**. **AnalyticRouter** is the module responsible for talking to the client (note client also have it's own **AnalyticRouter**, which is different). As discussed in _Component Diagram_ above, **StatisticsEngine** is a place holder for the anticipated statistic module that will be integrated later.

![Logical Diagram - Analytic Server](https://raw.githubusercontent.com/CMPUT401Group/CMPUT401-RunWith-IT/software-design-documents/Logical-Diagram-Analytic-Server.png)

## Core Dynamic Behavior
The sequence diagrams below represents system level behavior of [use cases](https://github.com/CMPUT401Group/CMPUT401-RunWith-IT/wiki/User-Stories). The sequence diagram for Use Case 1.2 and Use Case 1.3 are omitted since they are of very similar workflow to Use Case 1.1, but is too low level for current stage of the project. They involve breaking up some _object life line_ in which we just don't want to anticipate yet. 

### [Use Case 1.0](https://github.com/CMPUT401Group/CMPUT401-RunWith-IT/wiki/User-Stories) - System Level
![Use Case 1.0 - System Level](https://raw.githubusercontent.com/CMPUT401Group/CMPUT401-RunWith-IT/software-design-documents/uc-1.0-sys-lvl.png)
### [Use Case 1.1](https://github.com/CMPUT401Group/CMPUT401-RunWith-IT/wiki/User-Stories) - System Level
![Use Case 1.1 - System Level](https://raw.githubusercontent.com/CMPUT401Group/CMPUT401-RunWith-IT/software-design-documents/uc-1.1-sys-lvl.png)
### [Use Case 4.0](https://github.com/CMPUT401Group/CMPUT401-RunWith-IT/wiki/User-Stories) - System Level
![Use Case 1.4 - System Level](https://raw.githubusercontent.com/CMPUT401Group/CMPUT401-RunWith-IT/software-design-documents/uc-1.4-sys-lvl.png)