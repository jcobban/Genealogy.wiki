
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/FamilyTree.inc)

This class represents the top level functionality of the Family Tree.  Only a single instance of this class is created in the common initialization code and assigned to the global variable `$tree`.  Its primary purpose is to provide a set of factory methods for obtaining existing instances of classes derived from [class Record](https://github.com/jcobban/Genealogy/wiki/class-Record) in such a way as to avoid creating duplicate instances.  

It also provides access to the global settings table defined by [Legacy Family Tree](https://legacyfamilytree.com/)©, although that table is not used by this application.  This class provides access to the information in the table tblHR.

```sql
      CREATE TABLE `tblHR` (
         `Item`       VARCHAR(10) NOT NULL DEFAULT '',
         `Setting`    VARCHAR(255) DEFAULT NULL,
          PRIMARY KEY (`Item`) )
      ENGINE=InnoDB DEFAULT CHARSET=utf8
```

This class is not derived from [class Record](https://github.com/jcobban/Genealogy/wiki/class-FamilyTree) but implements part of the same interface.


## Fields
This record presents the following fields:

| name           | description   | synonyms |
| -------------- | ------------- | -------- |
| 'item'         | string identifier | |
| 'setting'      | string value      | |



### Table of Contents
* [new FamilyTree()](https://github.com/jcobban/Genealogy/wiki/new-FamilyTree)
* [$tree->getPerson($idir)](https://github.com/jcobban/Genealogy/wiki/FamilyTree::getPerson)
* [$tree->getLocation($idlr)](https://github.com/jcobban/Genealogy/wiki/FamilyTree::getLocation)
* [$tree->getFamily($idmr)](https://github.com/jcobban/Genealogy/wiki/FamilyTree::getFamily)
* [$tree->getEvent($ider)](https://github.com/jcobban/Genealogy/wiki/FamilyTree::getEvent)
* [$tree->getTemple($idtr)](https://github.com/jcobban/Genealogy/wiki/FamilyTree::getTemple)
* [$tree->getAddress($idar)](https://github.com/jcobban/Genealogy/wiki/FamilyTree::getAddress)
* [$tree->getSource($idsr)](https://github.com/jcobban/Genealogy/wiki/FamilyTree::getSource)
* [$tree->getCitation($idsx)](https://github.com/jcobban/Genealogy/wiki/FamilyTree::getCitation)
* [$tree->get($item)](https://github.com/jcobban/Genealogy/wiki/FamilyTree::get)
* [foreach($tree as $item => $setting)](https://github.com/jcobban/Genealogy/wiki/FamilyTree::foreach)
* [$tree->isValid()](https://github.com/jcobban/Genealogy/wiki/FamilyTree::isValid)
* [$tree->getErrors()](https://github.com/jcobban/Genealogy/wiki/FamilyTree::getErrors)
* [$tree->dump($title)](https://github.com/jcobban/Genealogy/wiki/FamilyTree::dump)
* [$tree->toXml($top, $print, $options)](https://github.com/jcobban/Genealogy/wiki/FamilyTree::toXml)
* [$tree->toJson($top, $print, $options)](https://github.com/jcobban/Genealogy/wiki/FamilyTree::toJson)


Next: [new FamilyTree()](https://github.com/jcobban/Genealogy/wiki/new-FamilyTree)
