## Component Model
The system we are building involves analyzing the data (called a metric) that will hopefully be used for predictive purposes later. The component responsible for taking in and storing the metric is [Graphite](https://graphite.readthedocs.io/en/latest/), thus it is the _model_ of the system. Graphite have it's own front-end, but we are utilizing [Grafana](http://docs.grafana.org/) since it utilizes modern fronted development tools (es6 and angular to mention a few). The application logic, that thing that we will be building, is the **Analytic Engine** component. It will take request from Grafana and acquires data from Graphite. Since we anticipated the possibility of statistical analysis, we added **Statistical Engine** as a component. This could easily the [R-Project](https://www.r-project.org/).

![Component Diagram](https://raw.githubusercontent.com/CMPUT401Group/CMPUT401-RunWith-IT/software-design-documents/Component-Diagram.png)

## Logical Model
![Logical Diagram - Client(Browser)](https://raw.githubusercontent.com/CMPUT401Group/CMPUT401-RunWith-IT/software-design-documents/Logical-Diagram-Front-End.png)
* The whole view will be under the _Grafana_ component (see component model above).
* Since angular updates the view when the model changes thus making the view almost strictly a markup issue, the view is omitted from the model.
![Logical Diagram - Analytic Server](https://raw.githubusercontent.com/CMPUT401Group/CMPUT401-RunWith-IT/software-design-documents/Logical-Diagram-Analytic-Server.png)

## Core Dynamic Behaviour
### [Use Case 1.0](https://github.com/CMPUT401Group/CMPUT401-RunWith-IT/wiki/User-Stories) - System Level
![Use Case 1.0 - System Level](https://raw.githubusercontent.com/CMPUT401Group/CMPUT401-RunWith-IT/software-design-documents/uc-1.0-sys-lvl.png)
### [Use Case 1.1](https://github.com/CMPUT401Group/CMPUT401-RunWith-IT/wiki/User-Stories) - System Level
![Use Case 1.1 - System Level](https://raw.githubusercontent.com/CMPUT401Group/CMPUT401-RunWith-IT/software-design-documents/uc-1.1-sys-lvl.png)
### [Use Case 4.0](https://github.com/CMPUT401Group/CMPUT401-RunWith-IT/wiki/User-Stories) - System Level
![Use Case 1.4 - System Level](https://raw.githubusercontent.com/CMPUT401Group/CMPUT401-RunWith-IT/software-design-documents/uc-1.4-sys-lvl.png)