# Wip Object-Oriented Router 

Class Router

```js
class MyRouter extends speedlight.MVCRouter {
     constructor() {
          super({name : "test"})
     }

     getUsers(id) {
          console.log(id);
     }
}
// localhost/test/getUsers/10
// -> 10
```