# $tree->getTemple($idtr)

Up: [class FamilyTree](https://github.com/jcobban/Genealogy/wiki/class-FamilyTree)

This is a factory method to get an instance of [class Temple](https://github.com/jcobban/Genealogy/wiki/class-Temple).  It takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $idtr     | the value of unique numeric key `'idtr'` |

This returns a shared instance of `class Temple` which is identified by the value of `'idtr'`.  This differs from `new Temple(array('idtr' => $idtr))` in that if the current application process has previously created an instance of `class Temple` for that value of `'idtr'`   by calling `$tree->getTemple($idtr)` then `$tree->getTemple($idtr)` returns that existing instance rather than creating a new instance.

This has two advantages:

1. If the current thread has previously created an instance then this is much faster than creating a new entry, which would, among other things, require reading the record from the database again.
2. If all parts of the application use `$tree->getTemple($idtr)` then all parts of the application will be using the same copy of the object and all changes made by any part of the application will be reflected when the instance is saved to the database by any part of the application.

This method invokes the static class function `Temple::getTemple($idtr)`.


Next: [$tree->getAddress($ider)](https://github.com/jcobban/Genealogy/wiki/FamilyTree::getAddress)


