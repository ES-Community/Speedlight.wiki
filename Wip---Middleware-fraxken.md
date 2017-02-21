# Wip middleware

> Author: **fraxken** 

## Self instance

### Explicit middleware declaration 

```js
const MID_test = new Speedlight.Middleware('test');
```

### Middleware context definition with Proxy (**idea**) or fallback with getter/setter

> Words : scope,context,vars

```js
MID_test.context = {
    a: 5
};
// MID_test.context.set('a',5);
MID_test.context = {
    b: 10
}; 
// MID_test.context.set('b',10);
console.log(MID_test.context); // a: 5, b: 10
``` 

### Context is a package / class 

```js
MID_test.context.freeze(); 
MID_test.context.cache(); 
```

### Use package

```js
class Router extends Speedlight.Package {
    constructor() {
        super();
    }
}
const RouterPKG = new Router('name'); 
RouterPKG.get(....);

MID_test.use(RouterPKG);
```

## Static

Get all Middleware

```js
console.log(Speedlight.Middleware.list) // [ {Middleware Object 'test'} ] 
```
