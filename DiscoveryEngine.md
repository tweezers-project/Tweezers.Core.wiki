This class is responsible for generating the [[metadata|DiscoverableMetadata]] for selected classes. 

## Public Methods
 - Discover(assembly:Assembly):Void - static - Discovers all classes marked as [[Discoverable|TweezersEntityAttribute]] in the passed assembly.
 - GetData(clazz:Type):[[DiscoverableMetadata]] - static - Discovers a specific class.
