# $advertiser->get($fieldname)

Up: [class Advertiser](https://github.com/jcobban/Genealogy/wiki/class-Advertiser)

This gets the current value of the identified field.  It has one parameter: 

| parameter | description |
| --------- | ----------- |
| $field    | The field name is case insensitive and may be a synonym defined by the derived class to facilitate readability.  Late static binding is used so this method takes advantage of field name definitions in the derived class.  The field name may also be a temporary field defined by assigning a value to it in the [set method](https://github.com/jcobban/Genealogy/wiki/Record::set). This method creates a trace entry if the field name does not correspond to any field in the record and debugging is enabled. |

It overloads the base implementation as follows:

| field name    | description |
| ------------- | ----------- |
| 'total'       | returns the total of all of the monthly counter fields. |


This method returns the current value of the field. This method returns null if the field name does not correspond to any field in the record, and generates a warning message.


Next: [$advertiser->getName()](https://github.com/jcobban/Genealogy/wiki/Advertiser::getName)
