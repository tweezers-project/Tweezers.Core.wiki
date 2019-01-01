This is the metadata Tweezers will save for each property in the Discoverable class.

The data contains the following fields:
* PropertyName - The default property name from the discovered class.
* DisplayName - The wanted display name for the property. Injected from an [[TweezersEntity|TweezersEntityAttribute]].
* [PropertyType](PropertyTypes) - The property's translated type.

If needed, you can mark your property as not discoverable with [[TweezersIgnore|TweezersIgnoreAttribute]]