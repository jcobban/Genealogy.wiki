# $person->getParents()

Up: [class Person](https://github.com/jcobban/Genealogy/wiki/class-Person)

This factory method is used to obtain a [`RecordSet`](https://github.com/jcobban/Genealogy/wiki/class-RecordSet) of all of the instances of `Child` in which this instance of `Person` is a child.

This returns an empty `RecordSet` if this `Person` is not a child in any `Family`, that is no parents have been recorded.  Otherwise it returns a `RecordSet` containing instances of [class Child](https://github.com/jcobban/Genealogy/wiki/class-Child) which are identified either by the numeric `'IDCR'` value identifying the corresponding record in table `tblCR` (or `Children`).

For example:

```
$parents                   = $person->getParents();
$numParents	           = count($parents);
foreach($parents as $idcr => $child)
{
    $family                = $child->getFamily();
    $father                = $family->getHusband();
    $mother                = $family->getWife();
    ...
}
```
Next: [$person->addEvent($event)](https://github.com/jcobban/Genealogy/wiki/Person::AddEvent)