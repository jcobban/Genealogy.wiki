
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/FamilyTree.inc)

This class represents the top level functionality of the Family Tree.  Only a single instance of this class is created in the common initialization code and assigned to the global variable `$tree`.  Its primary purpose is to provide a set of factory methods for obtaining existing instances of classes derived from class Record in such a way as to avoid creating duplicate instances.

It also provides access to the global settings table defined by Legacy Family Tree, although that table is not used by this application.  The contents are:

| item            | setting     |
| --------------- | ----------- |
| Compiler0       | 13 Dec 2009 |
| Compiler1       |  |
| Compiler2       |  |
| Compiler3       |  |
| Compiler4       |  |
| Compiler5       |  |
| Compiler6       |  |
| Compiler7       |  |
| Compiler8       |  |
| Compiler9       |  |
| cReturn0       | 0 |
| cReturn1       | 0 |
| cReturn2       | 0 |
| FileDesc       |  |
| IDIRHead       | 0 |
| IDIRLast       | 0 |
| IDMRHead       | 0 |
| IDMRLast       | 0 |
| IVWhoLast       | 0 |
| Language       | EnglishCA |
| LegacyVer       | 7.4.0.45 |
| MLIDBook       | 0 |
| MLIDLast       | 0 |
| MLWhoLast       | 0 |
| mReturn0       | 0 |
| mReturn1       | 0 |
| mReturn2       | 0 |
| NLIDBook       | 0 |
| NLIDLast       | 30357 |
| NLWhoLast       | 0 |
| NoHolesIR       | -1 |
| NoHolesMR       | -1 |
| SLIDBook       | 0 |
| SLIDLast       | 57014 |
| SLWhoLast       | 0 |
| TagDesc10       |  |
| TagDesc2       |  |
| TagDesc3       |  |
| TagDesc4       |  |
| TagDesc5       |  |
| TagDesc6       |  |
| TagDesc7       |  |
| TagDesc8       |  |
| TagDesc9       |  |
| TempleVer       | 005 |
| UseDelIR       | -1 |
| Version       | 7k  |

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

Next: [new FamilyTree()](https://github.com/jcobban/Genealogy/wiki/new-FamilyTree)
