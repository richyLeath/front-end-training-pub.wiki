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