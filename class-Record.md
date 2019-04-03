Up: [Object-Oriented Access to Database Records](https://github.com/jcobban/Genealogy/wiki/Object-Oriented-Access-to-Database-Records)

This is a base class that implements common functionality used by all database record classes.

## Table of Contents
* new Record($dbrow, $newTable)
* $record->getInfo()
* Record::getInformation()
* $record->getTableName()
* $record->getId()
* $record->getName($options)
* $record->isExisting()
* $record->setTemplate($template)
* $record->setGetModeHTML($newvalue)
* record->get($field)
* $record->set($field, $value)
* $record->isOwner()
* $record->addOwner($username)
* $record->getErrors()
* $record->dump($label)
* $record->postUpdate($xml)
* $record->save($xml)
* $record->changed()
* $record->delete($xml)
* $record->toXml($top, $print, $options)
* $record->toJson($print, $options)
* $record->log($cmd, $parms)
* Record::slog($cmd, $parms, $key, $before, $after)
* Record::getRealFieldName($fldname)
* foreach($record as $fieldname => $value)
* $record[$fieldName]
* $record->offsetExists($field)
* $record->offsetGet($field)
* $record->offsetSet($field,$value)
* $record->offsetUnset($field)
* $record->row
* $record->changed
* $record->former
* $record->extras
* $record->needInsert
* $record->table
* $record->prime
* $record->msg
* static Record::$initRow
* static Record::$translate
* static Record::$defaultOrder
* debugPrepQuery($sqlCmd, $sqlParms)

Next: [class RecordPic](https://github.com/jcobban/Genealogy/wiki/class-RecordPic)