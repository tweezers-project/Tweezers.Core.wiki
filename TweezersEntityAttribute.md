This attribute is used to mark classes as Discoverable by Tweezers. 
Every discoverable class will be translated to [[DiscoverableMetadata]]

The tweezers entity supports the following modifications:
 - DisplayName:String
 - AllowedActions:[[TweezersAllowedActions]]

For example:
```csharp
    [TweezersEntity("Student", AllowedActions = TweezersAllowedActions.None)]
    public class Student
    {
       ...
    }
```