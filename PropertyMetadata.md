This is the metadata Tweezers will save for each property in the Discoverable class.

The data contains the following fields:
* PropertyName - The default property name from the discovered class.
* DisplayName - The wanted display name for the property. Injected from an [[TweezersField|TweezersFieldAttribute]].
* [PropertyType](PropertyTypes) - The property's translated type.
* Values - A dictionary of string => object that represents the possible values of a field. Enum properties automatically generate this dictionary.

If needed, you can mark your property as not discoverable with [[TweezersIgnore|TweezersIgnoreAttribute]]