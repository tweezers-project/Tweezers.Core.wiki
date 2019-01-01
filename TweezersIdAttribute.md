This attribute is used for [[TweezersController|TweezersController T]] to determine which property in the T entity is the ID of the instance. ?
Only **one** property can be marked as [[TweezersId|TweezersIdAttribute]].

## Example Usage
```csharp
    [TweezersEntity("Person", AllowedActions = TweezersAllowedActions.Edit)]
    public class Person
    {
        [TweezersId]
        public string Id { get; set; }

        ....
    }
```