# $family->getHusbPriName()

Up: [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family)

Get the instance of [class Name](https://github.com/jcobban/Genealogy/wiki/class-Name) for the primary name of the husband.

If `$family['idirhusb']` is not zero this returns `new Name(array('idir'   => $family['idirhusb']))`, otherwise it returns `null`.

Next: [$family->getHusbMarName()](https://github.com/jcobban/Genealogy/wiki/Family::getHusbMarName)