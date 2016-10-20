## packages

- [json-fast-patch@1.1.1](https://github.com/Starcounter-Jack/JSON-Patch) `compare()`
- [json8-patch@0.4.0](https://github.com/json8/patch) `diff()`
- [jiff@0.7.3](https://github.com/cujojs/jiff) `diff()`
- [rfc6902@1.2.2](https://github.com/chbrown/rfc6902) `createPatch()`

## add to object
### test case
```js
const a = { data: { foo: "foo", bar: "bar" } };
const b = { data: { foo: "foo", bar: "bar", baz: "baz" } };
```

### expected
```js
[ { op: "add", path: "/data/baz", value: "baz" } ]
```

### actual
:+1: fast-json-patch, json8-patch, jiff, rfc6902
```js
[ { op: "add", path: "/data/baz", value: "baz" } ]
```

## add to array
### test case
```js
const a = { data: [ 0, 1, 2, 3 ] };
const b = { data: [ 0, 1, 4, 2, 3 ] };
```

### expected
```js
[ { op: "add", path: "/data/2", value: 4 } ]
```

### actual
:+1: rfc6902
```js
[ { op: "add", path: "/data/2", value: 4 } ]
```

fast-json-patch
```js
[ { op: "replace", path: "/data/3", value: 2 },
  { op: "replace", path: "/data/2", value: 4 },
  { op: "add"    , path: "/data/4", value: 3 } ]
```

json8-patch
```js
[ { op: "replace", path: "/data", value: [ 0, 1, 4, 2, 3 ] } ]
```

jiff
```js
[ { op: "add", path: "/data/2", value: 4, context: undefined } ]
```

## remove from object
### test case
```js
const a = { data: { foo: "foo", bar: "bar", baz: "baz" } };
const b = { data: { foo: "foo", bar: "bar" } };
```

### expected
```js
[ { op: "remove", path: "/data/baz" } ]
```

### actual
:+1: fast-json-patch, json8-patch, rfc6902
```js
[ { op: "remove", path: "/data/baz" } ]
```

jiff
```js
[ { op: "test"  , path: "/data/baz", value: "baz" },
  { op: "remove", path: "/data/baz" } ]
```

## remove from array
### test case
```js
const a = { data: [ 0, 1, 4, 2, 3 ] };
const b = { data: [ 0, 1, 2, 3 ] };
```

### expected
```js
[ { op: "remove", path: "/data/2" } ]
```

### actual
:+1: rfc6902
```js
[ { op: "remove", path: "/data/2" } ]
```

fast-json-patch
```js
[ { op: "remove" , path: "/data/4" },
  { op: "replace", path: "/data/3", value: 3 },
  { op: "replace", path: "/data/2", value: 2 } ]
```

json8-patch
```js
[ { op: "replace", path: "/data", value: [ 0, 1, 2, 3 ] } ]
```

jiff
```js
[ { op: "test"  , path: "/data/2", value: 4, context: undefined },
  { op: "remove", path: "/data/2", context: undefined } ]
```

## replace on object
### test case
```js
const a = { data: { foo: "foo", bar: "bar" } };
const b = { data: { foo: "foo", bar: "qux" } };
```

### expected
```js
[ { op: "replace", path: "/data/bar", value: "qux" } ]
```

### actual
:+1: fast-json-patch, json8-patch, rfc6902
```js
[ { op: "replace", path: "/data/bar", value: "qux" } ]
```

jiff
```js
[ { op: "test"   , path: "/data/bar", value: "bar" },
  { op: "replace", path: "/data/bar", value: "qux" } ]
```

## replace on array
### test case
```js
const a = { data: [ 0, 1, 2, 3 ] };
const b = { data: [ 0, 1, 4, 3 ] };
```

### expected
```js
[ { op: "replace", path: "/data/2", value: 4 } ]
```

### actual
:+1: fast-json-patch, rfc6902
```js
[ { op: "replace", path: "/data/2", value: 4 } ]
```

jiff
```js
[ { op: "add"   , path: "/data/2", value: 4, context: undefined },
  { op: "test"  , path: "/data/3", value: 2, context: undefined },
  { op: "remove", path: "/data/3", context: undefined } ]
```

json8-patch
```js
[ { op: "replace", path: "/data", value: [ 0, 1, 4, 3 ] } ]
```
