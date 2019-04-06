# $address->set($fieldname, $value)

Up: [class Address](https://github.com/jcobban/Genealogy/wiki/class-Address)

This changes the value of the identified field and returns the former value. It overloads the base implementation as follows:

For 'latitude' and 'longitude' $value is the new external floating point value in degrees.   If the $fieldname is unsupported this method adds a message to $warn and returns null.
