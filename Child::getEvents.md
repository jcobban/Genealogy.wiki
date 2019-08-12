# $child->getEvents()

Up: [class Child](https://github.com/jcobban/Genealogy/wiki/class-Child)

This method is used to obtain an array of all of the events associated with this instance of Child.  This method exists for symmetry with [$person->getEvents()](https://github.com/jcobban/Genealogy/wiki/Person::getEvents) and [$family->getEvents()](https://github.com/jcobban/Genealogy/wiki/Family::getEvents).  This allows for some future time when there may be more than one event associated with a Child.

This returns an empty array if there are no events associated with this Child.  Otherwise it returns an array containing a single instance of [class Event](https://github.com/jcobban/Genealogy/wiki/class-Event) which is identified either by the numeric `'ider'` value identifying the corresponding record in table `tblER` (or `Events`) or else by the string `'parseal'`.  

Next: [class ChildSet](https://github.com/jcobban/Genealogy/wiki/class-ChildSet)