# $event->addCitations($citations)

Up: [class Event](https://github.com/jcobban/Genealogy/wiki/class-Event)

This method adds Citations to the Event.  It takes one parameter:

| parameter  | description |
| ---------- | ----------- |
| $citations | an instance of [Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation), or an array of instances of [Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation), or a [RecordSet](https://github.com/jcobban/Genealogy/wiki/class-RecordSet) of [Citations](https://github.com/jcobban/Genealogy/wiki/class-Citation)|

As the Citations are added each [Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation) is changed to refer to this Event as this method is used to move Citations from one Event to another.

```php
$oldCitations         = $oldevent->getCitations);
$newEvent->addCitations($oldCitations);
$oldevent->delete(false);
```

Next: [$event->toJson($top, $print, $options)](https://github.com/jcobban/Genealogy/wiki/Event::toJson)

