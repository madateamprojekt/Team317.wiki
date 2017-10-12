To add attributes to the feature model, right-click anywhere on a free space in the feature model and select "Manage Attributes". Please ensure that no feature is selected.
![](https://user-images.githubusercontent.com/32126687/31428620-b3e1f120-ae6b-11e7-88ac-5bf5f342c9b3.png)
Each Attribute can have a **name, type, value,** and a **unit**. **Type** is limited to the types `long, boolean, String` and `double`. The attributes can also have the boolean values **recursive** and **configurable**. If **recursvie** is set to `true`, all subfeatures will adopt this attribute. In inherited attributes you can only edit the **value**. If **configurable** is set to `false` you cannot change the attribute at all. 

In the following treetable you can add, edit or remove attributes from the features:
![](https://user-images.githubusercontent.com/32126687/31432370-c420952c-ae76-11e7-8197-efcb5012bc8e.png)

### Add Attributes:
To add an attribute click on "Add Attribute". In the following dialogue you can define the attributes. 

![](https://user-images.githubusercontent.com/32126687/31491833-f4e13540-af48-11e7-8a6d-35033b94c9e8.png)

Each attribute has six characteristics. Make sure that you define at least a name, type and a value. **Recursive** and **configurable** are set on `false` by default. Click on "Add" to submit your attribute to the feature model.
![](https://user-images.githubusercontent.com/32126687/31492038-aab734dc-af49-11e7-9191-c0b2e5ffa826.png)


### Add recursive Attributes:
If all subfeatures should inherit an attribute set **recursive** on `true`.
![](https://user-images.githubusercontent.com/32126687/31492585-0b6f3e12-af4c-11e7-988e-8428ef812860.png)
![](https://user-images.githubusercontent.com/32126687/31492828-fe2645ce-af4c-11e7-80ad-d177ea3a8fbf.png)

### Remove Attributes:
Delete an attribute by clicking on an attribute and then pressing the delete button. Note that deleting a recursive attribute, all inherited attributes will be also deleted.

### Edit Attributes:
Double-click on an attribute to directly make changes in line.

![](https://user-images.githubusercontent.com/32126687/31432658-61ffb822-ae77-11e7-8fbb-5f36fb99dad5.png) 

In inherited attributes you can only change the valaue. If you change anything in the parent attribute, these changes are automatically applied to the children.

After applying all changes you can see the added attributes in the XML file or by hovering the mouse over the features in the feature model.

