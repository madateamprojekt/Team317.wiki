With this extension it is now possible to add attributes to a feature. Each Attribute can have a **name, type, value,** and a **unit**. **Type** is limited to the types `long, boolean, String` and `double`. The attributes can also have the boolean values **recursive** and **configurable**. If **recursvie** is set to `true`, all subfeatures will adopt this attribute. In inherited attributes you can only edit the **value**. If **configurable** is set to `false` you cannot change the attribute at all. 
To create an attribute, right-click anywhere on a free space in the feature model and select "Manage Attributes". Please ensure that no feature is selected.
![rightclick](https://user-images.githubusercontent.com/32126687/31427416-750b9090-ae67-11e7-915f-1f73ad4daa13.png)

 In the following tableview you can now add, edit or remove attributes from the features.

### Add Attributes:
To add an attribute click on "add attribute". In the following dialog you can now define the attributes. Make sure that you define at least a name, type and a value. **Recursive** and **configurable** are set on `false` by default.

### Delete Attributes:
Delete an attribute simply by clicking on an attribute and then pressing the delete button.

### Change Attributes:
To change an attribute you have to double-click on an attribute. You can now edit the whole attribute.

