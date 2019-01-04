This attribute is used to inject custom data into a property's [[PropertyMetadata]]. 
The user can use it to determine a different data for the property:
1. DisplayName: string.
2. Values: string[] - optional, only for string types.

Example:
```csharp
    [TweezersField("Student Name")]
    public string Name { get; set; }

    [TweezersField("Shoe Brand", Values = new []{"Adidas", "Vans"})]
    public string ShoeBrand { get; set; }
```
