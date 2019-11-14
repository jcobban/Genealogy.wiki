# $family->getWifeName($options)

Up: [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family)

Get the instance of [`class Name`](https://github.com/jcobban/Genealogy/wiki/class-Name) for the married name of the female partner in the family.

If `$family['idirwife']` is not zero this returns the value returned by [`$family->getWifePriName()->getName($options)`](https://github.com/jcobban/Genealogy/wiki/Name::getName), otherwise it returns an empty string.

Next: [$family->setName()](https://github.com/jcobban/Genealogy/wiki/Family::setName)