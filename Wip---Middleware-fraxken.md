# Wip middleware

> Author: **fraxken** 

## Self instance

### Explicit middleware declaration 

```js
const MID_test = new Middleware('test');
```

### Middleware scope definition with Proxy (**idea**) or fallback with getter/setter

> Other words : context,vars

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
MID_test.scope.freeze(); 
MID_test.scope.cache(); 
```

### Use package

```js
const RouterPKG = new Router('name'); 
RouterPKG.get(....);

MID_test.use(RouterPKG);
// Scope is a package
Middleware.use(scopePackage);
```

## Static

Get all Middleware

```js
console.log(Middleware.list) // [ {Middleware Object 'test'} ] 
```
