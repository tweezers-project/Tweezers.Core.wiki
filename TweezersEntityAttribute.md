This attribute is used to mark classes as Discoverable by Tweezers. 
Every discoverable class will be translated to [[DiscoverableMetadata]]

For example:
```csharp
    [TweezersEntity("Student", AllowedActions = TweezersAllowedActions.None)]
    public class Student
    {
       ...
    }
```