All features from the [Business Process Technology Lab's fcm-js tool](https://github.com/bptlab/fCM-design-support) were adopted. The respective wiki entry can be found [here](https://github.com/bptlab/fCM-design-support/wiki/Data-Model).
In the construction context, inheritance relationships exist, e.g., between a general Door class and a specialized class such as a Glass Door. To represent such relationships in the data model, an inheritance association was added. In an association's context menu, the user can switch between a general association and an inheritance association by clicking on the screwdriver symbol and selecting the appropriate type.

![grafik](https://github.com/Noel-Bastubbe/for-Construction-Modeling/assets/82374600/2c46c8c8-31a1-46ec-914a-06d3ab8e89ac)
![grafik](https://github.com/Noel-Bastubbe/for-Construction-Modeling/assets/82374600/e5870d03-27f7-4a9f-bac1-ad1c2a40e18d)

Every association has an inheritance property which is set to true or false depending on the type of association. In the case of an inheritance association, multiplicities are removed, meaning the sourceCardinality and targetCardinality properties are changed to an empty string.

<od:class name="Glass Door" id="Object_08qoa48" attributeValues="" type="od:Class"><od:associations>Association_1ltyv2o</od:associations></od:class>

<od:class name="Door" id="Object_1etjr7n" attributeValues="" type="od:Class" />

<od:association id="Association_1ltyv2o" type="od:Association" sourceCardinality="" targetCardinality="" sourceRef="Object_08qoa48" targetRef="Object_1etjr7n" inheritance="true" />

### Data model of the [example](https://github.com/Noel-Bastubbe/for-Construction-Modeling/wiki/Example-Use-Case-Construction-Process)
<img width="524" alt="wikiDataclasses" src="https://github.com/Noel-Bastubbe/for-Construction-Modeling/assets/82881590/198c3668-409d-444e-88c9-9eb96105f1a6">

 