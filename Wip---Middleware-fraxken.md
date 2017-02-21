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
MID_test.scope = {
    a: 5
};
// MID_test.scope.set('a',5);
MID_test.scope = {
    b: 10
}; 
// MID_test.scope.set('b',10);
console.log(MID_test.scope); // a: 5, b: 10
``` 

### Scope can be a class, some cool examples : 

```js
MID_test.scope.freeze(); 
MID_test.scope.cache(); 
```

### Use package

```js
MID_test.use(package)
// Scope is a package
Middleware.use(scopePackage)
```

## Static

Get all Middleware

```js
console.log(Middleware.list) // [ {Middleware Object 'test'} ] 
```
