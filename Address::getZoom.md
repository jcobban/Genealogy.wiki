# $address->getZoom()

Up: [class Address](https://github.com/jcobban/Genealogy/wiki/class-Address)

This method returns the map zoom level associated with the instance of `Address`. This method exists for symmetry with [class Location](https://github.com/jcobban/Genealogy/wiki/class-Location).

The return value is an integer.  At the moment there is no field in the `Address` record to store this value so the value is 12.

`$address['zoom']` is a synonym for this method.

Next: [$address->getPreposition()](https://github.com/jcobban/Genealogy/wiki/Address::getPreposition)
