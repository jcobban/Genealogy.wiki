# $family->getChildren()

Up: [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family)

This method is used to obtain a [`RecordSet`](https://github.com/jcobban/Genealogy/wiki/class-RecordSet) of all of the instances of [`class Child`](https://github.com/jcobban/Genealogy/wiki/class-Child) associated with this instance of Family.

This returns an empty `RecordSet` if there are no children associated with this `Family`.  Otherwise it returns a `RecordSet` containing instances of [`class Child`](https://github.com/jcobban/Genealogy/wiki/class-Child) which are identified by the numeric `'idcr'` value. 

For example:

```
$children             = $family->getChildren();
foreach($children as $idcr => $child)
{
    $person           = $child->getPerson();
    ...
}
```

Next: [$family->addChild($idir)](https://github.com/jcobban/Genealogy/wiki/Family::addChild)