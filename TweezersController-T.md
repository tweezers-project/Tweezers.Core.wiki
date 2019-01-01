This class is responsible for generating the CRUD RESTful API for the entity T. 

Note: You must pass an [[IDatabaseProxy]] instance to the constructor.

## Public Methods
 - TweezIt():ActionResult \<[[DiscoverableMetadata]]\>
 - List():ActionResult \<IEnumerable \<T\>\>
 - Get(id:String):ActionResult \<T\>
 - Post(value:T):ActionResult \<T\>
 - Patch(id:String, value:T):ActionResult \<T\>
 - Delete(id:String):Void

## Protected Methods
 - ForbiddenResult(method:string, id:string):ActionResult - used to create custom error messages when there are no permissions for the action. Tweezers returns an empty 404(NotFound) message by default.

## Usage Example
```csharp
    public class PersonController : TweezersController<Person>
    {
        public PersonController()
        {
        }
    }
```
