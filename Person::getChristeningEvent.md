# $person->getChristeningEvent($create)

Up: [class Person](https://github.com/jcobban/Genealogy/wiki/class-Person)

This factory method returns an instance of [class Event](https://github.com/jcobban/Genealogy/wiki/class-Event) or `null`.  Formerly this information was kept in the `Person` record, but that violated 3rd Normal Form (3NF).  The `Event` contains information about the christening, that is baptism within a Nicene Christian Church, of the `Person`.  It has one optional parameter: 

| parameter | description |
| --------- | ----------- |
| $create   | If this is `boolean true` this method returns an `Event` even if there is no recorded information about the christening of the Person. If the parameter is omitted or is not `boolean true` the method returns `null` if there is no information about the event. |



Next: [$person->getBaptismEvent($create)](https://github.com/jcobban/Genealogy/wiki/Person::getBaptismEvent)