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