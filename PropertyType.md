The property type is the translation from the user's object type into a single JSON supported type.

Tweezers.Core supports 6 types:
* Enum
* Number
* String
* Boolean
* Array
* Object

While the translation goes as follows:
* Enum - translated from enum types.
* Number - translated from any type of integer or a float.
* String - translated from character or string types.
* Boolean - translated from bool.
* Array - translated from any enumerated type except strings.
* Object - any other type.