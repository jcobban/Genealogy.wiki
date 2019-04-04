Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This is a class that extends Record to implement common functionality used by all database record classes that can have dependent instances of the [class Picture](https://github.com/jcobban/Genealogy/wiki/class-Picture).  Those classes are as follows, with the indicated default picture type:

| Table | External  | Default Picture Type     | value |
| ----- | --------  | ------------------------ | ----- |
| tblAR | Addresses | Picture::IDTYPEAddress   | 70    |
| tblER | Events    | Picture::IDTYPEEvent     | 30    |
| tblIR | Persons   | Picture::IDTYPEPerson    |  0    |
| tblLR | Locations | Picture::IDTYPELocation  | 71    |
| tblMR | Families  | Picture::IDTYPEMar       | 20    |
| tblSR | Sources   | Picture::IDTYPESrcMaster | 40    |
| tblSX | Citations | Picture::IDTYPESrcDetail | 41    |
| tblTR | Temples   | Picture::IDTYPETemple    | 72    |
| tblTD | ToDo      | Picture::IDTYPEToDo      | 50    |

## Table of Contents
* new RecordPic($dbrow, $newTable)
* $record->displayPictures($type)

Next: [class RecordSet](https://github.com/jcobban/Genealogy/wiki/class-RecordSet)