# $child->set($fieldname, $value)

Up: [class Child](https://github.com/jcobban/Genealogy/wiki/class-Child)

This changes the value of the identified field and returns the former value.  It has two parameters: 

| parameter | description |
| --------- | ----------- |
| $field    | The field name is case insensitive and may be a synonym defined by the class Child to facilitate readability.  Late static binding is used so this method takes advantage of field name definitions in the class Child.  The method can also define a temporary field. |
| $value    | The new value to assign to the field. | 

It overloads the base implementation as follows:

| field name  | description |
| ----------- | ----------- |
| 'latitude'  | The input value as a floating point number in degrees is converted to the internal representation and the return value is the former internal value converted to a floating point value in degrees. |
| 'longitude'  | The input value as a floating point number in degrees is converted to the internal representation and the return value is the former internal value converted to a floating point value in degrees. |
| 'kind'       | The field is only altered if the new value is valid. |
| 'zoom'       | The new value is ignored. |
| 'preposition' | The new value is ignored. |


Next: [$child->toString()](https://github.com/jcobban/Genealogy/wiki/Child::toString)
