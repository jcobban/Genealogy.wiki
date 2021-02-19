Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

[Source Code](https://github.com/jcobban/Genealogy/blob/master/includes/Genealogy/Record.inc)

This is a base class that implements common functionality used by all database record classes. In particular:

* The value of a column within a record is read and modified by using subscripts, as if it is an array, with the class implementation maintaining the logical integrity of the database.
* The database is updated by `$record->save()` which takes care of details such as whether the UPDATE or INSERT command is required.

## Extended By
* [class Address](https://github.com/jcobban/Genealogy/wiki/class-Address)
* [class Birth](https://github.com/jcobban/Genealogy/wiki/class-Birth)
* [class Blog](https://github.com/jcobban/Genealogy/wiki/class-Blog)
* [class Census](https://github.com/jcobban/Genealogy/wiki/class-Census)
* [class CensusLine](https://github.com/jcobban/Genealogy/wiki/class-CensusLine)
* [class Child](https://github.com/jcobban/Genealogy/wiki/class-Child)
* [class Citation](https://github.com/jcobban/Genealogy/wiki/class-Citation)
* [class Concession](https://github.com/jcobban/Genealogy/wiki/class-Concession)
* [class Country](https://github.com/jcobban/Genealogy/wiki/class-Country)
* [class CountryName](https://github.com/jcobban/Genealogy/wiki/class-CountryName)
* [class County](https://github.com/jcobban/Genealogy/wiki/class-County)
* [class CountyMarriage](https://github.com/jcobban/Genealogy/wiki/class-CountyMarriage)
* [class CountyMarriageReport](https://github.com/jcobban/Genealogy/wiki/class-CountyMarriageReport)
* [class Death](https://github.com/jcobban/Genealogy/wiki/class-Death)
* [class District](https://github.com/jcobban/Genealogy/wiki/class-District)
* [class Domain](https://github.com/jcobban/Genealogy/wiki/class-Domain)
* [class DontMergeEntry](https://github.com/jcobban/Genealogy/wiki/class-DontMergeEntry)
* [class Event](https://github.com/jcobban/Genealogy/wiki/class-Event)
* [class EventType](https://github.com/jcobban/Genealogy/wiki/class-EventType)
* [class Family](https://github.com/jcobban/Genealogy/wiki/class-Family)
* [class FieldComment](https://github.com/jcobban/Genealogy/wiki/class-FieldComment)
* [class GraveStone](https://github.com/jcobban/Genealogy/wiki/class-GraveStone)
* [class Language](https://github.com/jcobban/Genealogy/wiki/class-Language)
* [class LegacyHeader](https://github.com/jcobban/Genealogy/wiki/class-LegacyHeader)
* [class Location](https://github.com/jcobban/Genealogy/wiki/class-Location)
* [class Marriage](https://github.com/jcobban/Genealogy/wiki/class-Marriage)
* [class MarriageParticipant](https://github.com/jcobban/Genealogy/wiki/class-MarriageParticipant)
* [class MethodistBaptism](https://github.com/jcobban/Genealogy/wiki/class-MethodistBaptism)
* [class Name](https://github.com/jcobban/Genealogy/wiki/class-Name)
* [class Nickname](https://github.com/jcobban/Genealogy/wiki/class-Nickname)
* [class Ocfa](https://github.com/jcobban/Genealogy/wiki/class-Ocfa)
* [class Page](https://github.com/jcobban/Genealogy/wiki/class-Page)
* [class Participant](https://github.com/jcobban/Genealogy/wiki/class-Participant)
* [class Person](https://github.com/jcobban/Genealogy/wiki/class-Person)
* [class Picture](https://github.com/jcobban/Genealogy/wiki/class-Picture)
* [class RecordPic](https://github.com/jcobban/Genealogy/wiki/class-RecordPic)
* [class RecOwner](https://github.com/jcobban/Genealogy/wiki/class-RecOwner)
* [class Source](https://github.com/jcobban/Genealogy/wiki/class-Source)
* [class SubDistrict](https://github.com/jcobban/Genealogy/wiki/class-SubDistrict)
* [class Surname](https://github.com/jcobban/Genealogy/wiki/class-Surname)
* [class Temple](https://github.com/jcobban/Genealogy/wiki/class-Temple)
* [class ToDo](https://github.com/jcobban/Genealogy/wiki/class-ToDo)
* [class Township](https://github.com/jcobban/Genealogy/wiki/class-Township)
* [class User](https://github.com/jcobban/Genealogy/wiki/class-User)

In the documentation of derived classes methods are only documented if the class-specific implementation exists and has significant behavior that differs from the base implementation.

## Constants
This class defines the following constants which are used in parameters to methods which modify records in the database.

| constant                  | description                    | value  |
| ------------------------- | ------------------------------ | ------ |
| Record::XML               | generate output in XML syntax  | true   |
| Record::JSON              | generate output in JSON syntax | 'json' |

The methods [$record->postUpdate($output)](https://github.com/jcobban/Genealogy/wiki/Record::postUpdate), [$record->save($output)](https://github.com/jcobban/Genealogy/wiki/Record::save), and [$record->delete($output)](https://github.com/jcobban/Genealogy/wiki/Record::delete), which modify records in the database can, if requested, generate diagnostic information about the update.  By default they generate no output, but these parameters permit requesting either XML or JSON output.

## Table of Contents
* [new Record($dbrow, $newTable)](https://github.com/jcobban/Genealogy/wiki/new-Record)
* [$record->getInfo()](https://github.com/jcobban/Genealogy/wiki/Record::getInfo)
* [Record::getInformation($tableName)](https://github.com/jcobban/Genealogy/wiki/Record::getInformation)
* [$record->getTableName()](https://github.com/jcobban/Genealogy/wiki/Record::getTableName)
* [$record->getId()](https://github.com/jcobban/Genealogy/wiki/Record::getId)
* [$record->getName($options)](https://github.com/jcobban/Genealogy/wiki/Record::getName)
* [$record->getLastSqlCmd()](https://github.com/jcobban/Genealogy/wiki/Record::getLastSqlCmd)
* [$record->__toString()](https://github.com/jcobban/Genealogy/wiki/Record::__toString)
* [$record->isExisting()](https://github.com/jcobban/Genealogy/wiki/Record::isExisting)
* [$record->isValid()](https://github.com/jcobban/Genealogy/wiki/Record::isValid)
* [$record->setTemplate($template)](https://github.com/jcobban/Genealogy/wiki/Record::setTemplate)
* [$record->setGetModeHTML($newvalue)](https://github.com/jcobban/Genealogy/wiki/Record::setGetModeHTML)
* [$record->get($field)](https://github.com/jcobban/Genealogy/wiki/Record::get)
* [$record->set($field, $value)](https://github.com/jcobban/Genealogy/wiki/Record::set)
* [$record->isOwner()](https://github.com/jcobban/Genealogy/wiki/Record::isOwner)
* [$record->addOwner($username)](https://github.com/jcobban/Genealogy/wiki/Record::addOwner)
* [$record->getErrors()](https://github.com/jcobban/Genealogy/wiki/Record::getErrors)
* [$record->dump($label)](https://github.com/jcobban/Genealogy/wiki/Record::dump)
* [$record->postUpdate($output)](https://github.com/jcobban/Genealogy/wiki/Record::postUpdate)
* [$record->save($output)](https://github.com/jcobban/Genealogy/wiki/Record::save)
* [$record->changed()](https://github.com/jcobban/Genealogy/wiki/Record::changed)
* [$record->delete($output)](https://github.com/jcobban/Genealogy/wiki/Record::delete)
* [$record->compare($other)](https://github.com/jcobban/Genealogy/wiki/Record::compare)
* [$record->toXml($top, $print, $options)](https://github.com/jcobban/Genealogy/wiki/Record::toXml)
* [$record->toJson($print, $options)](https://github.com/jcobban/Genealogy/wiki/Record::toJson)
* [$record->constDebug($className, $parms)](https://github.com/jcobban/Genealogy/wiki/Record::constDebug)
* [$record->debugBacktrace()](https://github.com/jcobban/Genealogy/wiki/Record::debugBacktrace)
* [$record->log($cmd, $parms)](https://github.com/jcobban/Genealogy/wiki/Record::log)
* [Record::slog($cmd, $parms, $key, $before, $after)](https://github.com/jcobban/Genealogy/wiki/Record::slog)
* [Record::getRealFieldName($fldname)](https://github.com/jcobban/Genealogy/wiki/Record::getRealFieldName)
* [foreach($record as $fieldname => $value)](https://github.com/jcobban/Genealogy/wiki/Record::foreach)
* [$record[$fieldName]](https://github.com/jcobban/Genealogy/wiki/Record::subscripting)
* [$record->selected](https://github.com/jcobban/Genealogy/wiki/Record::selected)
* [$record->row](https://github.com/jcobban/Genealogy/wiki/Record::row)
* [$record->changed](https://github.com/jcobban/Genealogy/wiki/Record::changedrow)
* [$record->former](https://github.com/jcobban/Genealogy/wiki/Record::former)
* [$record->extras](https://github.com/jcobban/Genealogy/wiki/Record::extras)
* [$record->needInsert](https://github.com/jcobban/Genealogy/wiki/Record::needInsert)
* [$record->table](https://github.com/jcobban/Genealogy/wiki/Record::table)
* [$record->prime](https://github.com/jcobban/Genealogy/wiki/Record::prime)
* [$record->msg](https://github.com/jcobban/Genealogy/wiki/Record::msg)
* [static Record::$info](https://github.com/jcobban/Genealogy/wiki/Record::$info)
* [static Record::$initRow](https://github.com/jcobban/Genealogy/wiki/Record::$initRow)
* [static Record::$translate](https://github.com/jcobban/Genealogy/wiki/Record::$translate)
* [static Record::$defaultOrder](https://github.com/jcobban/Genealogy/wiki/Record::$defaultOrder)
* [debugPrepQuery($sqlCmd, $sqlParms, $escape)](https://github.com/jcobban/Genealogy/wiki/debugPrepQuery)

Next: [class RecordPic](https://github.com/jcobban/Genealogy/wiki/class-RecordPic)