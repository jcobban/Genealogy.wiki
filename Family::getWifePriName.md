# $family->getWifePriName()

Up: [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family)

Get the instance of [class Name](https://github.com/jcobban/Genealogy/wiki/class-Name) for the primary name of the wife.

If `$family['idirwife']` is not zero this returns `new Name(array('idir'   => $family['idirwife']))`, otherwise it returns null.

Next: [$family->getWifeMarName()](https://github.com/jcobban/Genealogy/wiki/Family::getWifeMarName)