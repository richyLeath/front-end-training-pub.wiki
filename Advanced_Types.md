## Intersection types

This is creating a type that is the intersection of other types. For objects, this would be combining all their properties
Note: you could get the same by using interfaces.

```
type Admin = {
  name: string;
  privileges: string[];
};

type Employee = {
  name: string;
  startDate: Date;
};

type ElevatedEmployee = Admin & Employee;

const e1: ElevatedEmployee = {
  name: 'Max',
  privileges: ['create-server'],
  startDate: new Date()
};
```

You could also intersect union types. In this case, the new type will be the common base type that is the intersection.

```
type Combinable = string | number;
type Numberic = number | boolean;

// this will be a number as this is the intersection type
type Universal = Combinable & Numberic;
```

## Type Guards

If using a union of object types, we won't know what properties the type will have when it as actually defined e.g. is it a prop of A or a prop of B.
We can use type guards using the in keyword: if ('aProperty' in instance)

```
type UnknownEmployee = Admin | Employee;

function printEmployeeInformation(emp: UnknownEmployee) {

  console.log('Name: ' + emp.name);

  // Type guard using the in to check if a property is in 
  if ('privileges' in emp) {
    console.log('Privileges: ' + emp.privileges);
  }

  if ('startDate' in emp) {
    console.log('Start Date :' + emp.startDate);
  }
}

printEmployeeInformation(e1);
```

For checking types of unions of classes, we could also do the same using the in keyword or we could using the instanceof keyword.

```
if (vehicle instanceof Truck) {
{
  vehicle.truckOnlyMethod();
}
```

## Discriminated Unions

A pattern when using object types with unions to make guards available. Useful for interface unions.
In the interface/object, create a type property and set it to a specific value. This can then be checked against.

```
// Discriminated Unions
interface Bird {
  type: 'bird';
  flyingSpeed: number;
}

interface Horse {
  type: 'horse';
  runningSpeed: number;
}

type Animal = Bird | Horse;

function moveAnimal(animal: Animal) {
  let speed : number;
  switch(animal.type) {
    case 'bird':
      speed = animal.flyingSpeed;
      break;
    case 'horse':
      speed = animal.runningSpeed;
      break;
  }
}
```

## Type Casting
Sometimes you may need to cast to a specific type so that you can use one of its specific methods/properties. For instance, getting html elements from the DOM.

Two ways you can do this:
First uses angled brackets.

```
const userInputElement = <HTMLInputElement>document.getElementById('user-input')!;
```

This may clash with Reacts use of angled brackets so second way using **as** keyword.

```
const userInputElement = document.getElementById('user-input')! as HTMLInputElement;
```

## Index Properties

Allows you to specify a set of properties where you don't know how many there will be but they will all be of the same type. 
Restrictions:
* Works for strings, numbers, symbols only.
* Can have other properties in the object but they need to have the same type as the index property

```
interface ErrorContainer {

  // [<name of property>: <name type>] : <type value>
  [prop: string] : string;
}

const erroBag: ErrorContainer = {
  email: 'Not a valid email!',
  status: 'Very bad',
  userName: 'Must start with a capital'
}
```

## Function overloads

By overloading a function declaration where the type(s) are a union, you can specify what the return parameter will be. This will allow you to use the
return value as that specific type.

```
type Combinable = string | number;

function add(a: number, b: number) : number;
function add(a: string, b: string) : string;
function add(a: string, b: number) : string;
function add(a: number, b: string) : string;
function add(a: Combinable, b: Combinable) {
  if (typeof a === 'string' || typeof b === 'string') {
    return a.toString() + b.toString();
  }

  return a + b;
}

const result = add('Rich', 'Land');
result.split(' ');
```

## Optional Chaining
Can use the **?** symbol when trying to access nested properties of objects in case of objects not existing and causing an error. If an object is null when using the ?, nothing will happen (same as if you'd put it in a if (<obj> !== null) block) 

```
const fetchedUserData = {
  id: 'u1',
  name: 'Max',
  job: {title: 'CEO', description: ' My own company'}
};

console.log(fetchedUserData?.job?.title);
```

## Nullish coalescing

If want to have an alternative if the value being checked is null or undefined, can use the **??** symbols to provide that alternative.

```
const userInput = null;

const storedData = userInput ?? 'DEFAULT';
console.log(storedData); // will show 'DEFAULT' as userInput was null
```

## Keyof and Lookup types

An indexed type query keyof T yields the type of permitted property names for T. A keyof T type is considered a subtype of string.

```
interface Person {
  name: string;
  age: number;
  location: string;
}
type K1 = keyof Person; // "name" | "age" | "location"
```

Indexed access types, also called lookup types give you the type from inside another type/interface etc. Syntactically, they look exactly like an element access, but are written as types:

```
type P1 = Person["name"]; // string
type P2 = Person["name" | "age"]; // string | number
```

Combining the keyof and lookup

```
export interface AssuranceValidityLengthMap {
  UNKNOWN: 0;
  NONE: 1;
  ONE_MONTH: 2;
}

// The key of will return "UNKOWN" | "NONE" | "ONE_MONTH"
// Using this union in the lookup  on AssuranceValidityLengthMap will provide a union of allowed values: 0 | 1 | 2 
validityLength: AssuranceValidityLengthMap[keyof AssuranceValidityLengthMap] // 0 | 1 | 2
```


