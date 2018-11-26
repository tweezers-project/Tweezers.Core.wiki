This attribute is used to mark classes as Discoverable by Tweezers. 
Every discoverable class will be translated to [[DiscoverableMetadata]]

For example:
```csharp
    [Discoverable("Students")]
    public class Student
    {
       ...
    }
```