We have 8 components, one for each modeler, which are connected by an eventbus to the mediator. The guideline-checker uses predefined guidelines to guarantee model consistency. It is also linked to the mediator which ensures interconnectivity. This link is required to check for guidelines dealing with the interaction of multiple modelers.

The model-object-parser translates the relevant models into data objects the planner can use. The generated plan then gets converted into an excel file using the schedule-exporter.

## FMC diagram

![FMC Erweiterung fCM js-3](https://github.com/Noel-Bastubbe/for-Construction-Modeling/assets/82448447/eafee9d8-f68f-409f-a249-f87ff9e222cf)
