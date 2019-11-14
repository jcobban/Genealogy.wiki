# $address->getPreposition()

Up: [class Address](https://github.com/jcobban/Genealogy/wiki/class-Address)

This method returns the preposition to be used when displaying the instance of `Address` as part of text. This method exists for symmetry with [class Location](https://github.com/jcobban/Genealogy/wiki/class-Location).

The return value is an string.  At the moment there is no field in the `Address` record to store this value so the value is 'at'.

`$address['preposition']` is a synonym for this method.

Next: [$address->get($fieldname)](https://github.com/jcobban/Genealogy/wiki/Address::get)
