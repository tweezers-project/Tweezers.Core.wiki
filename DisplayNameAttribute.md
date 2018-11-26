This attribute is used to inject a custom display name into a property's [[PropertyMetadata]]. 
The user can use it to determine a different display name than the property's name.

Example:
```csharp
    [DisplayName("Student Name")]
    public string Name { get; set; }
```
