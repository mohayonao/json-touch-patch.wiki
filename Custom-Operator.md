_TODO: write description_

## Usage

### define custom operator

```js
const custom = {
  "@increment": (api, patch) => {
    const value = api.get(patch.path);

    if (value === undefined) {
      return "ERROR!"; // should return error message if error occur
    }

    return api.replace(patch.path, value + patch.value);
  }
};
```

### apply

```js
const prevObject = { value: 10 };
const patches = [
  { op: "@increment", path: "/value", value: 5 },
];

const nextObject = patch(prevObject, patches, { custom });
// → { value: 15 }
```

## API


### operation methods
- `api.add(path: string, value: any): void`
- `api.remove(path: string): void`
- `api.replace(path: string, value: any): void`
- `api.move(from: string, path: value): void`
- `api.copy(from: string, path: value): void`
- `api.test(path: string, expected: any): void`
  - tests that a value at `path` is deep equal to `expected`

_CAUTION: 
The operation methods return void basically. But if error occurs, they return an error message._

```js
if ( ! api.test("/path/to/value", 1) ) {
  // test passing
}
```


### utility methods
- `api.get(path: string): any`
- `api.deepEqual(a: any, b: any): boolean`
- `api.shallowCopy(a: any): any`
- `api.toKeys(path: string): string[]`
