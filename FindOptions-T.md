This class is responsible for the data needed on List() requests from the [[Tweezers Controller T]]. In order to support pagination.

## Properties
 - Skip:Int32 - How many entities to skip.
 - Take:Int32 - How many entities to fetch.
 - Predicate:Func\<T, bool\> - Filter function.

## Public Methods
 - Default(skip:Int32, take:Int32):[[FindOptions T]] - static.
