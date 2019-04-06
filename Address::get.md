# $address->get($fieldname)

Up: [class Address](https://github.com/jcobban/Genealogy/wiki/class-Address)

This gets the current value of the identified field.  It overloads the base implementation as follows:

| field name  | description |
| ----------- | ----------- |
| 'idar'      | currently always returns a non-zero value |
| 'latitude'  | it returns the external floating point value in degrees. |
| 'longitude' | it returns the external floating point value in degrees. | 
| 'zoom'      | 12 |
| 'preposition' | 'at' |


Next: [$address->set($fieldname, $value)](https://github.com/jcobban/Genealogy/wiki/Address::set)
