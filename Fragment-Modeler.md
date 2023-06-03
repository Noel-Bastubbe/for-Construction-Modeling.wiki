All features from the ["fcm design support"](https://github.com/bptlab/fCM-design-support) tool were adopted. The respective wiki entry can be found [here](https://github.com/bptlab/fCM-design-support/wiki/Fragments). 

In the construction context, the execution of activities gets [planned](https://github.com/Noel-Bastubbe/for-Construction-Modeling/wiki/Planner). In this context activities need estimated durations and are assigned to employees. Therefore we extended the definition of activities and added the possibility to define a duration and a role able to execute the specific activity together with a needed number of people (NoP).

Roles are modeled in the [Role Model](https://github.com/Noel-Bastubbe/for-Construction-Modeling/wiki/Role-Model) and instantiated (assigned to resources) in the [Resource-Model](https://github.com/Noel-Bastubbe/for-Construction-Modeling/wiki/Resource-Model). One specific role of the Role Model can be set together with a positive NoP (defaults to one, when none given). Setting a NoP without a Role is not possible, thus NoP gets removed when no Role is assigned. The assigned Role is written before the name of the activity. Together with a sperating colon(:) the name moves to a newline. The NoP is written in parentheses after the roll.

The duration doesn't have to be set (default assumption is zero), otherwise it must be a non negative integer and is written in the top-right corner of the activity together with a clock symbol.

### Fragments of the [example](https://github.com/Noel-Bastubbe/for-Construction-Modeling/wiki/Example-Use-Case-Construction-Process)
![](https://github.com/Noel-Bastubbe/for-Construction-Modeling/assets/82881590/aca58140-f00e-4c3d-bc09-6f3ce02152f3)
