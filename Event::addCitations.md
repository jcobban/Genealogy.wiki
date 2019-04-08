# $event->addCitations($citations)

Up: [class Event](https://github.com/jcobban/Genealogy/wiki/class-Event)

This method adds Citations to the Event.  It takes one parameter:

| parameter  | description |
| ---------- | ----------- |
| $citations | an instance of Citation, or an array of instances of Citation, or a RecordSet of Citations|

As the Citations are added it is ensured that each Citation correctly refers to this event as this method is used to move Citations from one Event to another.

Next: [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family)
