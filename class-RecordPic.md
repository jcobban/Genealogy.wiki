Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This is a class that extends Record to implement common functionality used by all database record classes that can have dependent instances of the [class Picture](https://github.com/jcobban/Genealogy/wiki/class-Picture).  Those classes are as follows, with the indicated default picture type:

| Table | External  | Class    | Default Picture Type     | value |
| ----- | --------  | -------- | ------------------------ | ----- |
| tblAR | Addresses | [Address](https://github.com/jcobban/Genealogy/wiki/class-Address)  |  Picture::IDTYPEAddress   | 70    |
| tblER | Events    | [Event](https://github.com/jcobban/Genealogy/wiki/class-Event)    | Picture::IDTYPEEvent     | 30    |
| tblIR | Persons   | [Person](https://github.com/jcobban/Genealogy/wiki/class-Person)   | Picture::IDTYPEPerson    |  0    |
| tblLR | Locations | [Location](https://github.com/jcobban/Genealogy/wiki/class-Location) | Picture::IDTYPELocation  | 71    |
| tblMR | Families  | [Family](https://github.com/jcobban/Genealogy/wiki/class-Family)   | Picture::IDTYPEMar       | 20    |
| tblSR | Sources   | [Source](https://github.com/jcobban/Genealogy/wiki/class-Source)   | Picture::IDTYPESrcMaster | 40    |
| tblSX | Citations | [Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation) | Picture::IDTYPESrcDetail | 41    |
| tblTR | Temples   | [Temple](https://github.com/jcobban/Genealogy/wiki/class-Temple)   | Picture::IDTYPETemple    | 72    |
| tblTD | ToDo      | [ToDo](https://github.com/jcobban/Genealogy/wiki/class-ToDo)     | Picture::IDTYPEToDo      | 50    |

## Extended By
* [class Address](https://github.com/jcobban/Genealogy/wiki/class-Address) 
* [class Event](https://github.com/jcobban/Genealogy/wiki/class-Event)  
* [class Person](https://github.com/jcobban/Genealogy/wiki/class-Person)   
* [class Location](https://github.com/jcobban/Genealogy/wiki/class-Location)
* [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family)  
* [class Source](https://github.com/jcobban/Genealogy/wiki/class-Source)  
* [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation)
* [class Temple](https://github.com/jcobban/Genealogy/wiki/class-Temple)  
* [class ToDo](https://github.com/jcobban/Genealogy/wiki/class-ToDo) 

## Table of Contents
* [new RecordPic($dbrow, $newTable)](https://github.com/jcobban/Genealogy/wiki/new-RecordPic)
* [$record->displayPictures($type)](https://github.com/jcobban/Genealogy/wiki/RecordPic::displayPictures)

Next: [class RecordSet](https://github.com/jcobban/Genealogy/wiki/class-RecordSet)