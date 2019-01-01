This attribute is used to inject custom data into a property's [[PropertyMetadata]]. 
The user can use it to determine a different data for the property, such as DisplayName.

Example:
```csharp
    [TweezersField("Student Name")]
    public string Name { get; set; }
```
