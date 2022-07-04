# class Census1871
Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/CensusLine.inc)

This table is used to contain transcriptions of the population census of the 1871 census of Canada.

```
CREATE TABLE `Census1871` (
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
`BInYear` VARCHAR(6) DEFAULT NULL,
`BPlace` VARCHAR(32) DEFAULT NULL,
`Religion` VARCHAR(32) DEFAULT NULL,
`Origin` VARCHAR(32) DEFAULT NULL,
`Occupation` VARCHAR(48) DEFAULT NULL,
`MStat` CHAR(1) DEFAULT NULL,
`MInYear` VARCHAR(4) DEFAULT NULL,
`Address` VARCHAR(255) DEFAULT NULL,
`Remarks` VARCHAR(255) DEFAULT NULL,
`School` CHAR(1) NOT NULL DEFAULT '',
`CantRead` CHAR(1) NOT NULL DEFAULT '',
`CantWrite` CHAR(1) NOT NULL DEFAULT '',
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
KEY `BPlace` (`BPlace`),
KEY `Religion` (`Religion`),
KEY `Origin` (`Origin`),
KEY `Occupation` (`Occupation`),
KEY `BYear` (`BYear`),
KEY `Address` (`Address`),
KEY `IDIR` (`IDIR`) )
ENGINE=InnoDB DEFAULT CHARSET=utf8
```

Next: [class Census1881](https://github.com/jcobban/Genealogy/wiki/class-Census1881)
