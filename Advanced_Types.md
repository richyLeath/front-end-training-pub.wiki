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
