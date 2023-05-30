In order to model objectives we implemented the Objective Modeler, where it is possible to model many objectives which then can be ordered to one goal in the Dependency Modeler. As a way of representing objectives, we decided to use UML Object Diagrams since objectives consist of related objects. In the Objective Model, objects (which have to belong to one of the classes in the Data Model) can be given names and a state in order to be more precise.

## OM1 - Objects should be mapped to classes in the Data Model.

**Description:** In order to ensure consistency, the objective model and the data model have to be connected. More precisely, when defining a new class for an object in the dropdown of the objective model, this class has to appear in the data model. To ensure more convenience, it is also possible to select a class for an object in the objective modeler dropdown that already was defined in the data model. 

These updates also work when a class is edited or deleted. When editing the name of a class in the data model, all objects of this class in the objective model will be updated with the new name. When a class is deleted in the data model, all objects of this class in the objective model also will be removed (there will be a warning before). However, when an object of a class is deleted in the objective model, the class won't be deleted in the data model.

## OM2 - Object states should be mapped to corresponding OLC's

**Description:** In order to ensure consistency, the objective model and the OLCs have to be connected. More precisely, when defining a new state for an object in the dropdown of the objective modeler, this state has to appear in the OLC of the referenced class. To ensure more convenience, it is also possible to select a state for an object in the objective modeler dropdown that already was defined in the OLC of the referenced class. 

These updates also work when a state is edited or deleted. When editing the name of a state of a specific class in the OLC, all objects of this class in the objective model will be updated with the new name if they have the edited state. When a state is deleted in the OLC Model, the state of the affected objects in the objective model will be set to "undefined" (there will be a warning before).

## OM3 (not implemented) - Associations between Goal Model Objects correspond to Multiplicities of Data Model.

**Description:** The designer can only connect objects that have associations in the data model. Furthermore, it should only be possible to link as many objects in the goal model as specified by the multiplicities of the data model.

**Example:** In this example, we have the following data model.

![image](https://user-images.githubusercontent.com/82677197/232507809-4cc033a3-7a0a-47d9-9d3b-a17e6b2e2947.png)

Now, in the objective model, there are some constraints. First of all, it should only be possible to connect two objects which have the classes _Lift_ and _House_ or _House_ and _Floor_. Connecting two objects that have the classes _Lift_ and _Floor_ shouldn't be possible since they aren't connected in the data model. Moreover, one has to connect at least one but at most three floor objects to one house object because of the multiplicities in the data model.

## OM4 (not implemented)- Objects don't change belongingness between objectives.

**Description:** In order to ensure consistency, the relations (connections to other objects) of objects can't be changed within two or more objectives. 

**Example:** We assume that there are two objectives: _Objective1_ and _Objective2_ (this is also their temporal order). Now there are the following objects: _Floor1_, _Floor2_ and _Flat1_. Now, in _Objective1_, _Flat1_ belongs (is linked) to _Floor1_ and _Floor2_ has no flat. Therefore, in _Objective2_, this scenario has to be the same as in _Objective1_ and _Flat1_ can't change its belongingness and thus can't belong to _Floor2_. 
