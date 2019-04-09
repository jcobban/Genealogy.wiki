# $family->getWifeMarName()

Up: [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family)

Get the instance of [class Name](https://github.com/jcobban/Genealogy/wiki/class-Name) for the married name of the wife.

If `$family['idirwife']` is not zero this returns `new Name(array('idir'   => $family['idirwife'], 'idmr' => $this))`, otherwise it returns null.

Next: [$family->getWifePriName()](https://github.com/jcobban/Genealogy/wiki/Family::getWifePriName)