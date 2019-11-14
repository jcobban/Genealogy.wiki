# $family->getHusbName($options)

Up: [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family)

Get the instance of [`class Name`](https://github.com/jcobban/Genealogy/wiki/class-Name) for the married name of the male partner in the `Family`.

If `$family['idirhusb']` is not zero this returns the value returned by [`$family->getHusbPriName()->getName($options)`](https://github.com/jcobban/Genealogy/wiki/Name::getName), otherwise it returns an empty string.

Next: [$family->getWife()](https://github.com/jcobban/Genealogy/wiki/Family::getWife)