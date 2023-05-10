# Test Cases 
Since there are no automatic tests for our project, we have decided to set up a manuelle test list. These test cases can be used to check the functionality of the code before pushing on main. The order of test is as follows: isolated tests, import/ export tests and then interaction tests. 
## Explanation of Terms
## Fragment Model
| Step | Action | Desired Result |
| --- | --- | --- |
| 1 | create a start event using the "Create StartEvent" Button from the panel | Start event exists |
| 2 | create an intermediate/ boundary event using the "Create Intermediate/ Boundary Event" Button from the panel | Intermediate/ Boundary event exists |
| 3 | create a gateway using the "Create Gateway" button from the panel | Gateway exists |
| 4 | create an activity using the "Create Task" button from the panel | Activity exists |
| 5 | create a data object reference using the "Create DataObjectReference" button from the panel | Data object reference exists |
| 6 | create the class "Class 0" using the drop down menu of the data object reference and select this class | Data object reference has the class "Class 0" |
| 7 | create the state "State 0" using the drop down menu of the data object reference and select this state| Data object reference has the state "State 0" |
| 8 | close the drop down menu by clicking outside of all objects| Drop down menu disappears |
## Data Model
| Step | Action | Desired Result |
| --- | --- | --- |
| 9 | change to Data Model | in Data Model |
| 10 | create a class using the "Create Class" button from the panel | class exists |
| 11 | name this class "Class 1" by clicking on the class | class is called "Class 1"|
| 12 | connect a new class with Class 1 using the "Link with new object" button| second connected class exists |
| 13 | name the new class "Class 2" | new class is called "Class 2" |
| 14 | create a new class using the "Create Class" Button from the panel | class exists |
| 15 | name this class "Class 3" by clicking on the class | class is called "Class 3"|
| 16 | connect Class 2 and Class 3 using the "Link object to other objects" button from the context pad of Class | Class 2 and Class 3 are connected |
| 17 | create a new class using the "Create Class" Button from the panel | class exists |
| 18 | name this class "Class 4" by clicking on the class | class is called "Class 4"|
| 19 | connect Class 3 and Class 4 using the "Associate Classes" button from the panel | Class 3 and Class 4 are connected|
| 20 | delete Class 4 *| Class 4 ist gone (including all connections)|
##Objective Model
| 21 | change to Objective Model | in Objective Model | 
| 22 | create an objective using the "Create Objective" button from the panel | objecte exists |
| 23 | create a class called "Class 4" using the dropdown menu and select it | object is off Class 4 | 






