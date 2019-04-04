# $date->getSortDate()

Up: [class LegacyDate](https://github.com/jcobban/Genealogy/wiki/class-LegacyDate)

This returns a numeric sort key that is used whenever the user requests that events or facts be ordered by date.  The algorithm for calculating this sort key is defined in the internal documentation for [Legacy Family Tree](https://legacyfamilytree.com/), although a few minor amendments have been made to the algorithm to yield more intuitive results in some rare cases, in particular for dates before the Common Era (BCE).

Next: [$date->getJulianDate()](https://github.com/jcobban/Genealogy/wiki/LegacyDate::getJulianDate)