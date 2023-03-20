## Generics functions

```
function merge<Typ, U>(objA: Typ, objB: U) {
  
  let combined = {};

  Object.assign(combined, objA, objB);

  return combined;
}

const mergedObj = merge({name: 'Max'}, {age: 30});
```
