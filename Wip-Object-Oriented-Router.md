# Wip Object-Oriented Router 

Class Router

```js
class MyRouter extends speedlight.MVCRouter {
     constructor() {
          super({name : "test"});
          const route1 = this.registerRoute('/user/:id',this.getUsers);
          route1.firewalls([FirewallObject]);
     }

     getUsers(id) {
          console.log(id);
     }
}
// localhost/test/getUsers/10
// -> 10
// or localhost/test/user/10
```