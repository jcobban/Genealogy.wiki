# class Census1891
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/CensusLine.inc)

This table is used to contain transcriptions of the population census of the 1891 census of Canada.

```
CREATE TABLE `Census1891` (
`Province` CHAR(2) DEFAULT NULL,
`District` DECIMAL(4,
1) NOT NULL,
`SubDistrict` VARCHAR(4) NOT NULL,
`Division` VARCHAR(4) NOT NULL DEFAULT '',
`Page` INT(11) NOT NULL,
`Line` INT(11) NOT NULL,
`Family` CHAR(4) NOT NULL,
`Surname` VARCHAR(120) DEFAULT NULL,
`SurnameSoundex` CHAR(4) DEFAULT NULL,
`GivenNames` VARCHAR(120) DEFAULT NULL,
`Sex` CHAR(1) DEFAULT NULL,
`Age` VARCHAR(8) DEFAULT NULL,
`BYear` INT(11) DEFAULT NULL,
`MStat` CHAR(1) DEFAULT NULL,
`Relation` VARCHAR(32) DEFAULT NULL,
`BPlace` VARCHAR(32) DEFAULT NULL,
`French` CHAR(1) DEFAULT NULL,
`FathersBPlace` VARCHAR(32) DEFAULT NULL,
`MothersBPlace` VARCHAR(32) DEFAULT NULL,
`Religion` VARCHAR(32) DEFAULT NULL,
`Occupation` VARCHAR(48) DEFAULT NULL,
`Remarks` VARCHAR(255) DEFAULT NULL,
`Employer` CHAR(1) NOT NULL DEFAULT '',
`Employee` CHAR(1) NOT NULL DEFAULT '',
`Unemployed` CHAR(1) NOT NULL DEFAULT '',
`NumHands` INT(5) DEFAULT NULL,
`CanRead` CHAR(1) NOT NULL DEFAULT '',
`CanWrite` CHAR(1) NOT NULL DEFAULT '',
`Deaf` CHAR(1) NOT NULL DEFAULT '',
`Blind` CHAR(1) NOT NULL DEFAULT '',
`Insane` CHAR(1) NOT NULL DEFAULT '',
`IDIR` INT(10) UNSIGNED DEFAULT NULL,
PRIMARY KEY (`District`,
`SubDistrict`,
`Division`,
`Page`,
`Line`),
KEY `Surname` (`Surname`),
KEY `SurnameSoundex` (`SurnameSoundex`),
KEY `GivenNames` (`GivenNames`),
KEY `Relation` (`Relation`),
KEY `BPlace` (`BPlace`),
KEY `FathersBPlace` (`FathersBPlace`),
KEY `MothersBPlace` (`MothersBPlace`),
KEY `Religion` (`Religion`),
KEY `Occupation` (`Occupation`),
KEY `BYear` (`BYear`),
KEY `IDIR` (`IDIR`) )
ENGINE=InnoDB DEFAULT CHARSET=utf8 
```

Next: [class Census1901](https://github.com/jcobban/Genealogy/wiki/class-Census1901)
