# class Census1916
Up: [class CensusLine](https://github.com/jcobban/Genealogy/wiki/class-CensusLine)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/CensusLine.inc)

This table is used to contain transcriptions of the population census of the 1916 census of the Prairie Provinces of Canada.

```
CREATE TABLE `Census1916` (
`Province` CHAR(2) DEFAULT NULL,
`District` DECIMAL(4,
1) NOT NULL,
`SubDistrict` DECIMAL(4,
0) NOT NULL,
`Division` VARCHAR(4) NOT NULL DEFAULT '',
`Page` INT(11) NOT NULL,
`Line` INT(11) NOT NULL,
`Family` CHAR(6) NOT NULL,
`Surname` VARCHAR(120) DEFAULT NULL,
`SurnameSoundex` CHAR(4) DEFAULT NULL,
`GivenNames` VARCHAR(120) DEFAULT NULL,
`Military` CHAR(1) DEFAULT '',
`AddrTwp` VARCHAR(4) DEFAULT '',
`AddrRng` VARCHAR(32) DEFAULT '',
`AddrMdn` VARCHAR(4) DEFAULT '',
`AddrMuni` VARCHAR(48) DEFAULT '',
`Relation` VARCHAR(32) DEFAULT '',
`Sex` CHAR(1) DEFAULT '',
`MStat` CHAR(1) DEFAULT '',
`Age` VARCHAR(8) DEFAULT '',
`BYear` INT(11) DEFAULT '0',
`BPlace` VARCHAR(32) DEFAULT '',
`Religion` VARCHAR(32) DEFAULT '',
`ImmYear` VARCHAR(8) DEFAULT NULL,
`NatYear` VARCHAR(4) DEFAULT '',
`Nationality` VARCHAR(16) DEFAULT 'Canadian',
`Origin` VARCHAR(16) DEFAULT '',
`SpkEnglish` CHAR(1) DEFAULT '',
`SpkFrench` CHAR(1) DEFAULT '',
`SpkOther` VARCHAR(16) DEFAULT '',
`CanRead` CHAR(1) DEFAULT '',
`CanWrite` CHAR(1) DEFAULT '',
`Occupation` VARCHAR(48) DEFAULT '',
`EmpType` CHAR(1) DEFAULT '',
`EmpWhere` VARCHAR(24) DEFAULT '',
`Remarks` VARCHAR(255) DEFAULT NULL,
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
KEY `BYear` (`BYear`),
KEY `BPlace` (`BPlace`),
KEY `Origin` (`Origin`),
KEY `Nationality` (`Nationality`),
KEY `Religion` (`Religion`),
KEY `Occupation` (`Occupation`),
KEY `IDIR` (`IDIR`) )
ENGINE=InnoDB DEFAULT CHARSET=utf8 
```

Next: [class Census1921](https://github.com/jcobban/Genealogy/wiki/class-Census1921)
