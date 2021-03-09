# $tree->getEvent($idmr)

Up: [class FamilyTree](https://github.com/jcobban/Genealogy/wiki/class-FamilyTree)

This is a factory method to get an instance of [class Event](https://github.com/jcobban/Genealogy/wiki/class-Event).  It takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $ider     | the value of unique numeric key `'ider'` |

This returns a shared instance of `class Event` which is identified by the value of `'ider'`.  This differs from `new Event(array('ider' => $idmr))` in that if the current application process has previously created an instance of `class Event` for that value of `'ider'`   by calling `$tree->getEvent($ider)` then `$tree->getEvent($ider)` returns that existing instance rather than creating a new instance.

This has two advantages:

1. If the current thread has previously created an instance then this is much faster than creating a new entry, which would, among other things, require reading the record from the database again.
2. If all parts of the application use `$tree->getEvent($idlr)` then all parts of the application will be using the same copy of the object and all changes made by any part of the application will be reflected when the instance is saved to the database by any part of the application.

This method invokes the static class function `Event::getEvent($idmr)`.


Next: [$tree->getTemple($ider)](https://github.com/jcobban/Genealogy/wiki/FamilyTree::getTemple)

