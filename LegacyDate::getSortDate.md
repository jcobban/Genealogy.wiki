# $date->getSortDate()

Up: [class LegacyDate](https://github.com/jcobban/Genealogy/wiki/class-LegacyDate)

This returns a numeric sort key that is used whenever the user requests that events or facts be ordered by date.  For dates between 1 Jan 1 and 4 Oct 1582 this is yyyymmdd where yyyy, mm, and dd are the Julian year, month, and date. For dates after 4 Oct 1582 this is yyyymmdd where yyyy, mm, and dd are the Gregorian year, month, and date.  For BC dates it is -y * 10000 + mmdd where  yyyy, mm, and dd are the proleptic Julian year, month, and date.  Remember that year numbers are actually ordinals so there is no year zero in the Julian Calendar.  2019 is the 2019th year of the Common Era.  In any event to the Romans, who were the only people using the calendar at the time, the year 756 AUC, our 1 BC, was followed by the year 757 AUC, our 1 AD. Actually most people knew those two years as the year of the consuls Cossus Cornelius Lentulus and L. Calpurnius Piso, and the year of the consuls [C. Julius Caesar](https://en.wikipedia.org/wiki/Gaius_Caesar) and L. Aemilius Paullus.

Next: [$date->getJulianDate()](https://github.com/jcobban/Genealogy/wiki/LegacyDate::getJulianDate)