# $tree->get($key)

Up: [class FamilyTree](https://github.com/jcobban/Genealogy/wiki/class-FamilyTree)

This is a method to obtain the string value of a [Legacy Family Tree &copy;]() header setting.  It takes one parameter: 

| parameter | description |
| --------- | ----------- |
| $key      | the name of the header setting |

This returns the string value of the header setting.  Since these settings are not used by this application there is no support for setting them, and the interface [ArrayAccess](https://www.php.net/manual/en/class.arrayaccess.php) is not supported for access using subscripts.

Next: [$tree->toXml($top, $print, $options)](https://github.com/jcobban/Genealogy/wiki/FamilyTree::toXml)


