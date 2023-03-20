## Generics functions

```
function merge<T, U>(objA: T, objB: U) {
  
  let combined = {};

  Object.assign(combined, objA, objB);

  return combined;
}

const mergedObj = merge({name: 'Max'}, {age: 30});
```
