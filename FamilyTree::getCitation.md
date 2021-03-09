# $tree->getCitation($idcr)

Up: [class FamilyTree](https://github.com/jcobban/Genealogy/wiki/class-FamilyTree)

This is a factory method to get an instance of [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation).  It takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $idcr     | the value of unique numeric key `'idcr'` |

This returns a shared instance of `class Citation` which is identified by the value of `'idcr'`.  This differs from `new Citation(array('idcr' => $idcr))` in that if the current application process has previously created an instance of `class Citation` for that value of `'idcr'`   by calling `$tree->getCitation($idcr)` then `$tree->getCitation($idcr)` returns that existing instance rather than creating a new instance.

This has two advantages:

1. If the current thread has previously created an instance then this is much faster than creating a new entry, which would, among other things, require reading the record from the database again.
2. If all parts of the application use `$tree->getCitation($idcr)` then all parts of the application will be using the same copy of the object and all changes made by any part of the application will be reflected when the instance is saved to the database by any part of the application.

This method invokes the static class function `Citation::getCitation($idcr)`.


Next: [$tree->get($key)](https://github.com/jcobban/Genealogy/wiki/CitationTree::get)
