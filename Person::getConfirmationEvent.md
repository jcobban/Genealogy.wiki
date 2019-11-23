# $person->getConfirmationEvent($create)

Up: [class Person](https://github.com/jcobban/Genealogy/wiki/class-Person)

This factory method returns an instance of [class Event](https://github.com/jcobban/Genealogy/wiki/class-Event) or `null`.  Formerly this information was kept in the `Person` record, but that violated 3rd Normal Form (3NF).  The `Event` contains information about the confirmation sacrament of the Church of Latter Day Saints.  It has one optional parameter: 

| parameter | description |
| --------- | ----------- |
| $create   | If this is `boolean true` this method returns an `Event` even if there is no recorded information about the LDS confirmation of the Person. If the parameter is omitted or is not `boolean true` the method returns `null` if there is no information about the event. |



Next: [$person->getInitiatoryEvent($create)](https://github.com/jcobban/Genealogy/wiki/Person::getInitiatoryEvent)