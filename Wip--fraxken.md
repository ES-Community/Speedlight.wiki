# Wip fraxken

> Author: **fraxken** 

The framework is composed with three major components : 

- Core ( With a default root Fiber )
- Fiber ( Kind of middleware/router )
- Package ( Packages can be connected only with Fiber ).

All components can be loaded at the core level with their name.

## Self instance

### Explicit middleware (Fiber) declaration 

Fiber are kind of Middleware / Router at the same time. If a Fiber have no parent this one is directly linked at root. Each fiber name represent an url.

```js
const FiberTest = new Speedlight.Fiber('test');
// localhost/test
// OR Declare with a object
const FiberBar = new Speedlight.Fiber({ name: 'bar', parent: 'test', inherit: false });
// localhost/test/bar
```

### Middleware data definition with Proxy (**idea**) or fallback with getter/setter

The context (data) is all variables and objets attached to a Fiber (AKA Middleware). Variables can be herited between fiber (or not) it's depending on the configuration.

> Words : context,vars,data

```js
FiberTest.data = {
    a: 5
};
// FiberTest.data.set('a',5);
FiberTest.data = {
    b: 10
}; 
// FiberTest.data.set('b',10);
console.log(FiberTest.data); // a: 5, b: 10
``` 

### Data is a package / class 

The default Fiber class use the package "Data".

```js
const Speedlight = require('speedlight');

class Fiber extends eventEmitter {
     constructor() {
         super();
         this.connect(Speedlight.Data); 
     }
     
     connect(PKG) {
         if(PKG instanceof Speedlight.Package) {
             ...
         }
     }
}

// ETC...
FiberTest.data.freeze(); 
```

### Use package

> Other words can be used like : Connector,Switch etc..

```js
class Router extends Speedlight.Package {
    constructor() {
        super();
    }
}
const RouterPKG = new Router('name'); 
RouterPKG.get('/usersList',async function(data,next) {
    ...
});

FiberTest.connect(RouterPKG);
// OR RouterPKG.connect(FiberTest) or Fiber string name
// localhost/test/usersList
```

> Package using another package ?

### Core 

```js
const speedlight = require('speedlight');
const server = speedlight.Server();

// Prototype use...
server.use(async function(data,next){
     data.body = 'Hello World';
     await next();
});

server.loadNetwork( path.join( __dirname , 'routers' ) )
.then( _ => {
    server.fork({ nbFork: 3, port: 3000 });
    //server.listen(3000);
})
.catch( err => {
    console.log(err);
});

```

## Static

Get all Fibers (Maybe list or three).

```js
console.log(Speedlight.Fiber.three) // [ {Fiber Object 'test'} ] 
```
