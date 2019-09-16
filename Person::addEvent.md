# $person->addEvent($event)

Up: [class Person](https://github.com/jcobban/Genealogy/wiki/class-Person)

Add a new [Event](https://github.com/jcobban/Genealogy/wiki/class-Event) to this Person.  It has one parameter: 

| parameter | description |
| --------- | ----------- |
| $event    | An instance of class Event or an associative array of parameters to initialize the instance of Event. If this parameter is omitted a default instance of Event is added with 'idtype' = Event::IDTYPE_INDIV | 


This method returns the instance of class Event that it has added.

Next: [$person->mergeFrom($individ2)](https://github.com/jcobban/Genealogy/wiki/Person::mergeFrom)