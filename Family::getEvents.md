# $family->getEvents()

Up: [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family)

This factory method is used to obtain a [`RecordSet`](https://github.com/jcobban/Genealogy/wiki/class-RecordSet) of all of the events associated with this instance of Family.  This method exists for symmetry with [$child->getEvents()](https://github.com/jcobban/Genealogy/wiki/Child::getEvents) and [$person->getEvents()](https://github.com/jcobban/Genealogy/wiki/Person::getEvents).

This returns an empty `RecordSet` if there are no events associated with this `Family`.  Otherwise it returns a `RecordSet` containing instances of [class Event](https://github.com/jcobban/Genealogy/wiki/class-Event) which are identified either by the numeric `'ider'` value identifying the corresponding record in table `tblER` (or `Events`) or else by a string constant representing an `Event` that is still represented by the obsolete use of multiple fields within the `Family` record itself.  

```
$events                    = $family->getEvents();
$numEvents	           = count($events);
foreach($events as $ider => $event)
{
    ...
}
```
Next: [$family->addEvent($xml)](https://github.com/jcobban/Genealogy/wiki/Family::addEvent)