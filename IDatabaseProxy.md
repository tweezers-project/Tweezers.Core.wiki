This is the basic interface needed for implementing a Tweezers-friendly database connector. The [[TweezersController T]] requires an instance of such a connector to work.

## Interface methods
 - Get(id:Object):T
 - Add(id:Object, data:T):T
 - Edit(id:Object, data:T):T
 - Delete(id:Object):Void
 - List(opts:[[FindOptions \<T\>]]):IEnumerable \<T\>
