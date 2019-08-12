# $child->getParSealEvent()

Up: [class Child](https://github.com/jcobban/Genealogy/wiki/class-Child)

This method returns an instance of [class Event](https://github.com/jcobban/Genealogy/wiki/class-Event) describing the  sealing of a child to his/her parents by the Church of Latter Day Saints.  If the sealed event has not been previously recorded, or is described in the obsolete implementation by fields within the record in table `tblCR`, then the `'ider'` field of this instance of Event is zero.  In this case if the contents of the Event are altered then `$event->save()` creates a new record in table `tblER` and sets the obsolete fields to their default values. 

Next: [$child->clearEvent($type)](https://github.com/jcobban/Genealogy/wiki/Child::clearEvent)
