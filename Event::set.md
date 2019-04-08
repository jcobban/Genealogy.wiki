# $event->set($fieldname, $value)

Up: [class Event](https://github.com/jcobban/Genealogy/wiki/class-Event)

This changes the value of the identified field and returns the former value. It overloads the base implementation as follows:

| field name  | description |
| ----------- | ----------- |
| 'idtype'    | value is validated for range |
| 'eventd'    | support external date value identified by leading space |
| 'idlrevent' | support string location name or instance of [Location](https://github.com/jcobban/Genealogy/wiki/class-Location) or instance of [Temple](https://github.com/jcobban/Genealogy/wiki/class-Temple) as well as the unique integer key of the associated record. |


Next: [$event->getCitations()](https://github.com/jcobban/Genealogy/wiki/Event::getCitations)
