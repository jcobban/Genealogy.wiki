# $address->set($fieldname, $value)

Up: [class Address](https://github.com/jcobban/Genealogy/wiki/class-Address)

This changes the value of the identified field and returns the former value. It overloads the base implementation as follows:

| field name  | description |
| ----------- | ----------- |
| 'latitude'  | The input value as a floating point number in degrees is converted to the internal representation and the return value is the former internal value converted to a floating point value in degrees. |
| 'longitude'  | The input value as a floating point number in degrees is converted to the internal representation and the return value is the former internal value converted to a floating point value in degrees. |
| 'kind'       | The field is only altered if the new value is valid. |
| 'zoom'       | The new value is ignored. |
| 'preposition' | The new value is ignored. |


Next: [$address->toString()](https://github.com/jcobban/Genealogy/wiki/Address::toString)
