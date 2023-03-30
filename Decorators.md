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

// @Logger('LOGGING - PERSON')
@withNameTemplate('<h1> </h1>', 'app')
class Person {
  name = 'Max';

  constructor() {
    console.log('Creating a person ...');
  }
}
```

