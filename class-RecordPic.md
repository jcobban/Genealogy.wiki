Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This is a class that extends Record to implement common functionality used by all database record classes that can have dependent instances of the class LegacyPicture.  Those classes are as follows, with the indicated default picture type:

| Table | External  | Default Picture Type     |
| ----- | --------  | ------------------------ |
| tblAR | Addresses | Picture::IDTYPEAddress   |
| tblER | Events    | Picture::IDTYPEEvent     |
| tblIR | Persons   | Picture::IDTYPEIndiv     |
| tblLR | Locations | Picture::IDTYPELocation  |
| tblMR | Families  | Picture::IDTYPEMar       |
| tblSR | Sources   | Picture::IDTYPESrcMaster |
| tblSX | Citations | Picture::IDTYPESrcDetail |
| tblTR | Temples   | Picture::IDTYPETemple    |

## Table of Contents
* new RecordPic($dbrow, $newTable)
* $record->displayPictures($type)

Next: [class RecordSet](https://github.com/jcobban/Genealogy/wiki/class-RecordSet)