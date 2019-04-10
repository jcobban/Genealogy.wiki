# $address->set($fieldname, $value)

Up: [class Address](https://github.com/jcobban/Genealogy/wiki/class-Address)

This changes the value of the identified field and returns the former value.  It has two parameters: 

| parameter | description |
| --------- | ----------- |
| $field    | The field name is case insensitive and may be a synonym defined by the derived class to facilitate readability.  Late static binding is used so this method takes advantage of field name definitions in the derived class.  The field name may also be a temporary field defined by assigning a value to it in this method. This method creates a trace entry if the field name does not correspond to any field in the record and debugging is enabled. |
| $value    | The new value to assign to the field. | 

It overloads the base implementation as follows:

| field name  | description |
| ----------- | ----------- |
| 'latitude'  | The input value as a floating point number in degrees is converted to the internal representation and the return value is the former internal value converted to a floating point value in degrees. |
| 'longitude'  | The input value as a floating point number in degrees is converted to the internal representation and the return value is the former internal value converted to a floating point value in degrees. |
| 'kind'       | The field is only altered if the new value is valid. |
| 'zoom'       | The new value is ignored. |
| 'preposition' | The new value is ignored. |


Next: [$address->toString()](https://github.com/jcobban/Genealogy/wiki/Address::toString)
