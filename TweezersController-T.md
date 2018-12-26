This class is responsible for generating the CRUD RESTful API for the entity T. 

Note: You must pass an [[IDatabaseProxy]] instance to the constructor.

## Public Methods
 - TweezIt():ActionResult \<[[DiscoverableMetadata]]\>
 - List():ActionResult \<IEnumerable \<T\>\>
 - Get(id:String):ActionResult \<T\>
 - Post(value:T):ActionResult \<T\>
 - Patch(id:String, value:T):ActionResult \<T\>
 - Delete(id:String):Void


## Usage Example
```csharp
    public class PersonController : TweezersController<Person>
    {
        public PersonController()
        {
        }
    }
```
