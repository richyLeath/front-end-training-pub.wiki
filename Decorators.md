## a decorator for a class

A function that can be associated with the class. It will be called when the class is declared, not when the class is instantiated.

Use the @ symbol to show the decorator. ie. @FunctionName

The decorator function accepts the constructor of the class as an argument (of type Function) 

```
function Logger(constructor: Function) {
  console.log("Logging... ");
  console.log(constructor);
}

@Logger
class Person {
  name = "Max";

  constructor() {
    console.log("Creating a person ...");
  }
}
```

## Decorator Factories
Can create a factory that returns the actual decorator function
The factory function will return the actual decorator function (which still accepts the constructor function)
The factory accepts arguments that can be used inside of the decorator function

```
function Logger(logString: string) {
  return function (constructor: Function) {
    console.log(logString);
    console.log(constructor);
  };
}
```

When wanting to use the decorator function, you actually call the factory decorator, this will return the decorator function.

```
@Logger('LOGGING - PERSON')
class Person {
  name = 'Max';

  constructor() {
    console.log('Creating a person ...');
  }
}
```

## Using decorators to render html associated with a class
Can create a decorator that you associate with a class, and it will render data from that class using a supplied html template and at a supplied hook point

This example will render the text "My Person Object" at the element with the id 'app'.

```
function withTemplate(template: string, hookId: string) {
  
  // Can use _ to show we know this arguement is needed but we aren't going to use it
  return function (_: Function) {
   const hookElement = document.getElementById(hookId);

   if (hookElement) {
    hookElement.innerHTML = template;
   }
  };
}

@withTemplate('<h1> My Person Object </h1>', 'app')
class Person {
  name = 'Max';

  constructor() {
    console.log('Creating a person ...');
  }
}
```

This example allows the decorator to make use of property of the decorated class by creating an instance of it inside the decorator
```
function withNameTemplate(template: string, hookId: string) {
  
  return function (constructor: any) {
   const hookElement = document.getElementById(hookId);

   // can create an instance of the decorated class by using the supplied constructor
   const person = new constructor();

   if (hookElement) {
    hookElement.innerHTML = template;

    // querying for h1 (we are making the assumption that an h1 element will always be here)
    hookElement.querySelector('h1')!.textContent = person.name;
   }
  };
}

@Logger('LOGGING - PERSON')
@withNameTemplate('<h1> </h1>', 'app')
class Person {
  name = 'Max';

  constructor() {
    console.log('Creating a person ...');
  }
}
```

## Adding Multiple Decorators

Can have multiple decorators to a single class
The factories are called in order of how they are declared (top down) but the actual calling of the decorators will be in reverse order (bottom up)

```
@Logger('LOGGING - PERSON')
@withNameTemplate('<h1> </h1>', 'app')
class Person {
  name = 'Max';
```

## Property decorators

These will be called when the class the property is in is defined
The target will be the prototype of the object(if non static)
propertyName will be the name of the property

```
// Property decorator
function Log(target: any, propertyName: string) {
  console.log('Property decorator');
  console.log(target, propertyName);
}

class Product {

  @Log
  title: string;
  _price: number;

  set price(val: number) {
    if (val >0) {
      this._price = val;
    }
  }

  constructor(t: string, p: number) {
    this.title = t;
    this._price = p;
  }

  getPriceWithTax(tax: number) {
    return this._price * (1 + tax);
  }
}
```

## Accessor decorator

// Accessor decorator
These will be called when the class the accessor is in is defined
The target will be the prototype of the object(if non static)
name will be the name of the accessor e.g. price
descriptor will be a Property Descriptor, an object describing the property

```
function Log2(target: any, name: string, descriptor: PropertyDescriptor) {
  console.log('Accessor decorator');
  console.log(target);
  console.log(name);
  console.log(descriptor);

}

class Product {
  @Log
  title: string;
  _price: number;

  @Log2
  set price(val: number) {
    if (val >0) {
      this._price = val;
    }
  }
```

## Method decorator

These will be called when the class the method is in is defined
The target will be the prototype of the object(if non static)
name will be the name of the method (string or Symbol) e.g. getPriceWithTax
descriptor will be a Property Descriptor, an object describing the method

```
function Log3(target: any, name: string | Symbol, descriptor: PropertyDescriptor) {
  console.log('Method decorator');
  console.log(target);
  console.log(name);
  console.log(descriptor);
}

class Product {

  @Log
  title: string;
  _price: number;

  @Log2
  set price(val: number) {
    if (val >0) {
      this._price = val;
    }
  }

  constructor(t: string, p: number) {
    this.title = t;
    this._price = p;
  }

  @Log3
  getPriceWithTax(tax: number) {
    return this._price * (1 + tax);
  }
}
```

## Parameter Decorator
These will be called when the class the method is in is defined
The target will be the prototype of the object(if non static)
name will be the name of the method (string or Symbol) that the parameter is of e.g. getPriceWithTax
index will be the index (starting 0) position of the parameter in the list of parameters


```
//parameter decorator
function Log4(target: any, name: string | Symbol, index: number) {
  console.log('Parameter decorator');
  console.log(target);
  console.log(name);
  console.log(index);
}

class Product {

  @Log
  title: string;
  _price: number;

  @Log2
  set price(val: number) {
    if (val >0) {
      this._price = val;
    }
  }

  constructor(t: string, p: number) {
    this.title = t;
    this._price = p;
  }

  @Log3
  getPriceWithTax(@Log4 tax: number) {
    return this._price * (1 + tax);
  }
}
```

## Returning and changing a class in a decorator

Class decorators can be made to return values 
For a class decorator, you can return a constructor function that replaces the class which you are decorating. i.e. you can extend that class with additional functionality

```
function withNameTemplateThatReturns(template: string, hookId: string) {
  
  return function <T extends { new (...args: any[]): { name: string } }>(
    originalConstructor: T
  ) {
    return class extends originalConstructor {
      constructor(..._: any[]) {
        super();

        const hookElement = document.getElementById(hookId);

        if (hookElement) {
          hookElement.innerHTML = template;

          // querying
          hookElement.querySelector('h1')!.textContent = this.name;
        }
      }
    };
  };
}

// @Logger('LOGGING - PERSON')
// @withNameTemplate('<h1> </h1>', 'app')
@withNameTemplateThatReturns('<h1> </h1>', 'app')
class Person {
  name = 'Max';

  constructor() {
    console.log('Creating a person ...');
  }
}
```

### Breakdown of what is happening

The return type will be a class that extends from the constructor function of the decorated class
Can use the keyword class to show we are returning a constructor function
By using extends for the originalConstructor, we are able to keep properties from the original class

`return **class** extends originalConstructor { `

In the new constructor function, need to call super to ensure we are calling the original constructor function
Also the constructor parameters has to show (using ...) that we could have any amount of parameters but (by using _ for its name) that we don't care about them as we don't use them 

```
 constructor(..._: any[]) {
        super();
```

Functionality can be implemented in the constructor

```
 const hookElement = document.getElementById(hookId);

 if (hookElement) {
   hookElement.innerHTML = template;

   // querying
   hookElement.querySelector('h1')!.textContent = this.name;
}
```

Where we setup the actual decorator to be returned, we need to specify that the type of class we are dealing with (T) extends from a class that accepts any number of arguments and returns an object that contains a name string. This is because we use the name string in the returned constructor functionality so a name property must exist.

```
return function <T extends { new (...args: any[]): { name: string } }>(
    originalConstructor: T
  ) {
```

### Accessor and Method decorators returning values.
Accessors and methods can return a PropertyDescriptor value, so that the original PropertyDescriptor of the accessor/method is modified e.g. can change values of the properties like writable, enumerable.

Can use this to bind the 'this' to an object when its being called by an eventHandler which otherwise wouldn't be able to access the this.

```
function Autobind( _: any,  _2 : string, descriptor: PropertyDescriptor) {
  
  const originalMethod = descriptor.value;
  const adjDescriptor : PropertyDescriptor = {
    configurable: true,
    enumerable: false,

    // having this get allows this extra code to be executed before the actual method property is executed
    get() {

      // binding boundFn to the original method where we bind the 'this' to it. The 'this' will be of the
      // original object the method is on.
      const boundFn = originalMethod.bind(this);
      return boundFn;
    }
  }

  // return the new Descriptor object, overriding the original Descriptor
  return adjDescriptor;
}

class Printer {
  message = 'this works';

  @Autobind
  showMessage() {
    console.log(this.message);
  }
}

const p = new Printer();

const button = document.querySelector('button');

button?.addEventListener('click', p.showMessage);
```

## Decorators for Validation

TODO - see the udemy course to update these notes

