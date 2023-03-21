## Generics functions
Can make a function generic by using angled brackets to contain the types that are generic within the function, then use these types in the parameters/body.

```
function merge<T, U>(objA: T, objB: U) {  
  let combined = {};
  Object.assign(combined, objA, objB);
  return combined;
}

const mergedObj = merge({name: 'Max'}, {age: 30});
```

## Working with constraints

Can use the to constrain the types that can be passed in as the generic types by using the extends keyword when stating the type names. For example, you may want to constrain the types to be of object types to ensure you can use the object.assign method on them.

`function merge<T extends object, U extends object>(objA: T, objB: U) {  `

## Another generic function

If you wanted to use generic types in the function that have a common property, e.g. length for arrays, strings etc can do this by creating an interface with that property and then extending from it when declaring the type.

```
interface Lengthy {
  length: number;
}

function countAndDescribe<T extends Lengthy>(element: T): void {
  if (element.length > 0) {
   ...do stuff
  else
}
```

## keyof

This can be used with the extends to ensure that if you are trying to access an object property using a key, you can ensure that a parameter you pass in actually is a key to the objects property.

```
function extractAndConvert<T extends object, U extends keyof T> (obj: T, key: U) {
  
  return 'Value: ' + obj[key];

}

extractAndConvert({name: 'Rich'}, 'name');
```

### Generic Classes

Can declare classes that use a generic type. This type can then be used in the properties and methods of the class. May need to extend from specific types if the actions in the class are only possible with certain types, e.g. the remove item here might not work for all objects because the indexOf might not find a given item to remove if the object passed in wasn't the exact object that was added previously. 

```
class DataStorage<T extends string | number | boolean> {
  private data : T[] = [];

  addItem(item: T) {
    this.data.push(item);
  }

  removeItem(item: T) {
    this.data.splice(this.data.indexOf(item), 1);
  }

  getItems() {
    return [...this.data];
  }
}

const textStorage = new DataStorage<string>();
const numStorage = new DataStorage<number>();
```

## Generic Utility Types

Some examples of built in utility types available in typescript

### Partial

Allows you to create an object that can be only partially defined when extending from an interface, don't have to have set all the values.
```
interface CourseGoal {
  title: string;
  description: string;
  completeUntil: Date;
}

function createCourseGoal(title: string, desc: string, date: Date): CourseGoal {
  let courseGoal: Partial<CourseGoal> = {}; // don't have to have defined all the interface properties 
  courseGoal.title = title;
  courseGoal.description = desc;
  courseGoal.completeUntil = date;
  return courseGoal as CourseGoal;
}
```

### Readonly

Make an array, object etc readonly so errors thrown if try to modify it.

`const names: Readonly<string>[]> = ['Rich', 'Doug'];`

