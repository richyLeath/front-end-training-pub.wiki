# CLASSES

## Class Definition

```
class Department {
  name : string;
  constructor(n: string) {
    this.name = n;
  }
}
```

## Instance of Class

`const department = new Department("Accounting");`

## Use of 'this' keyword

For methods, can ensure that we use the this correctly by adding the this as an implicit argument to the method. This ensures that only classes of the this type can call this method (avoids problems where an object (not from class) is created with a pointer to the method but doesn’t match the rest of the class e.g. doesn’t have its fields and other methods.)

```
 describe(this : Department) {
    console.log("The Department: " + this.name);
  }
```

## Shorthand initialization

Can setup a shorthand to create and initialise class variables from the constructor, just need to add the access modifier when defining the constructor parameters.

`constructor(private id: number, private name : string) `

## Readonly

Can add the readonly modifier to show that a variable cannot be modified.

`private readonly id: number;`

or

`constructor(private readonly id: number, private name : string) {`

## Inheritance

One class can inherit from another class using the implements word.

`class ITDepartment extends Department {`

Need to call the base class constructor from the derived class constructor, using super. Must be the first thing in the constructor.

```
constructor(id: number, public admins: string[]) {
    // call to super must be first
    super(id, 'IT');
```

## Overriding and protected

Can add a method with the same name/params in derived classes and they override the base class version of the method.
Can set a base class property as protected so that it can be access from within derived classes. 

## Getters and Setters

Can add a getter to a class which allows a property to be accesses as a property i.e. without the method brackets (), using another name.

```
private lastReport: string;
get mostRecentReport() {
    if (this.lastReport)
    {
      return this.lastReport;
    }
    throw new Error ('No report found');
  }

console.log(it.mostRecentReport);
```

Can add a setter to a class which allows a property to be set as a property i.e. without the method brackets (), using another name.

```
set mostRecentReport(value : string) {
    if (value === "") {
      throw new Error("Invalid report");
    }
    this.addReport(value);
  }
it.mostRecentReport = 'A value';
```

## Static
Can add the static keyword to properties and methods to make them static so they are accessible from the class, not instances of the class.

```
class Department {
  static fiscalYear = 2020;
  
  static createEmployee(name: string) {
    return {name: name};
  }
```

To access them, use the class name (this includes if you access them from non static methods within the class):

```
const employee = Department.createEmployee("Richy");
console.log(Department.fiscalYear);
```

## Abstract Classes

Set a method as abstract in a base class to force a derived class to override that method. Need to declare the class as abstract. 
Can’t provide any implementation in the abstract method and must show the return type.

```
abstract class Department {
  abstract describe(this : Department) : void;
```

When overriding, I think its ok to put the this parameter.

```
class ITDepartment extends Department {
  public describe(this : ITDepartment) {
    console.log(`IT Department: ${this.id} ${this.name}`);
  }
```

## Private constructor / Singleton pattern

Allows the enforcement of only a single instance of a class.

First, create a static instance of class within the class itself

`private static instance : ITDepartment;`

Then create a static getInstance method to return that instance.
```
static getInstance() {
    if (!ITDepartment.instance) {
      ITDepartment.instance = new ITDepartment(123, [], "Initial report");
      return ITDepartment.instance;
    }

    return ITDepartment.instance;
  }
```
Ensure the actual constructor is private so it can’t be access outside of the class.

`private constructor(id: number, public admins: string[], report: string) {`

Finally, to obtain the instance of the class in your code

`const it = ITDepartment.getInstance();`

# INTERFACES

Note: Interfaces only exist in typescript, after compilation they will not be included in the js code. They only force behaviour and structure on the classes in the js.

## Defining an interface


'''
interface Person {
  name: string;
  age:  number;

  greet(phrase: string) : void;
}
'''

And to create an object directly off this interface

'''
let userOne : Person;

userOne = {
  name: 'Jack',
  age: 23,

  greet(phrase: string) {
    console.log("Hello " + phrase);
  }

}
userOne.greet("World");
'''

## Interfaces with classes

You can use the intertface when declaring the class so that the properties and methods in the interface have to be defined in the class

```
interface Greetable {
  name: string;
  greet(phrase: string) : void;
}

class Person implements Greetable {
  name: string;
  age:  number = 30;

  constructor(aName : string) {
    this.name = aName;
  }

  greet(phrase: string) {
    console.log(phrase + ' ' + this.name);
  }
}
```

Then you can just use the class as normal

```
let userOne : Person;
userOne = new Person("Doug");
userOne.greet("Hello");
```

## Readonly

Can set the properties of the interface to be readonly, so that they can only be set once in the class
```
interface Greetable {
  name: string;
```

In the class, you don't have to specify that its readonly, it will automatically just enforce it

```
class Person implements Greetable {
  name: string;
```

## Extending Interfaces

You can extend interfaces 

```
interface Named {
  name: string;
}

interface Greetable extends Named {
  greet(phrase: string) : void;
}

class Person implements Greetable {
```

## Interfaces as function types

Can use interfaces to be used as function types, although just declaring a function type is more common

```
interface AddFn {
  (n1: number, n2: number) : number;
}

let myFunc : AddFn;

myFunc = (one: number, two: number) : number => {
  return one + two;
};

const result = myFunc(10, 10);
```

## Optional properties and parameters

You can set properties and parameters to be optional by using the ?

If you set it in an interface, it means the class that extends the interface doesn't have to implement it

```
interface Greetable {
  name: string;
  outputValue?: string;
}
```

You can also have this in the class to show that a value doesn't have to be set, you would need to have logic to ensure you deal with this.

```
interface Greetable {
  name?: string;
}

class Person implements Greetable {
  name?: string;
  age:  number = 30;

  constructor(aName?: string) {
    if (aName) {
      this.name = aName;
    }
  }
```