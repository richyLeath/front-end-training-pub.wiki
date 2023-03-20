## Declaring types
1. Should declare for parameters of a function

   `Function Add (firstNum: number, secNum: number, show: Boolean);`

2. Don’t need to declare for a variable when it can be known from inference

   `Const count = 5; // doesn’t need the ‘count : number = 5’`

3. If you don’t assign a value for a variable, should give its type.

   `let score : number;`

## Core Types
### number 
* 1, 5.3, -10
* All numbers, no differentiation between integers or floats.

### string
* ‘Hi’, “Hi”, `Hi’
* All text values

### boolean
* true, false
* Just these 2, no truthy or falsy values.

### object
* { age: 30, name: string}
* Any javascript object
* Can be declared with types but not good practice unless the object contains a type which inference can’t tell.

```
Const person : { name: string;  age : number} = {
   name: rich, age: 30}; 
```

### Array

* [1, 3, 5]
* Any javascript array, type can be flexible or script
* const hobbies = [‘football’, ‘swimming’, ‘rugby’]; // inference

```
  let favouriteSports : string [];
  favouriteSports = [‘rugby’];
```

### Tuple
* [1, “Steve”]
* Added by typescript, fixed length and type array.
* Should explicitly declare the tuple type so its not inferred as an array

```
Const person : { name: string;  age : number; role : [number, string] } = {
   name: rich, age: 30, role: [2, ‘Rich’]}; 
```
					
### Enum
* enum {NEW, OLD}
* Added by typescript, automatically enumerated global constant identifiers

```
enum Role {ADMIN, READ_ONLY, AUTHOR)
Const person = {name: rich, age: 30, role: Role.AUTHOR};`
```

### Any

* Any type assignment

### Union
* Can declare a type as a union, where a variable/param can be more than one type but not any. 
* This is done using the | to separate the types it can be.

`Function add(input1 : string | number, input2: string | number);`

### Literal

* Can declare a literal i.e a specific value of a type e.g. 5, ‘rich’
* Often used with union to provide options e.g. ‘as-number’ | ‘as-text’

`function add (input1: number | string, input2: number | string, resultConversion : 'as-number' | 'as-text') {`

### Alias 
* Can rename something to have an alias, useful when the thing being renamed is complex.
* Use the word type e.g.

  `type Combinable = number | string;`

* Can also create aliases for objects

```
type User = { name: string; age: number }; 
function greet(user: User) {
   console.log('Hi, I am ' + user.name);
}
```

### Return types

* Can explicitly declare the return type of a function but this is rarely necessary as it is inferred.

  `Function add (num1: number, num2: number) : number { return num1 + num2};`

* If the function didn’t return anything (no return statement) or just had returns with no value, it would be returning void as its type 

  `Function printName (name : string) : void { console.log(‘Your name is ‘ + name) };`

### Function types

* Can have a type that describes a function with its parameters and return type

```
let combineValues : (arg1: number, arg2: number) => number;
combineValues = add; 
```

### Function types as callbacks

* Can use function types as callbacks in another function
* It is important to match the parameters in the function type but the return type is not checked as 

```
function addAndHandle( n1: number, n2: number, callBk: (num: number) => void)
{
  const result = n1 + n2;

  callBk(result);
}
addAndHandle(10, 10, (result) => {console.log(result)});
```

### Unknown Type

* Similar to any (can assign any values to it of different types) but has some type checking associated with it to ensure you don’t assign it to something that is expecting a specific type.

```
Let myInput : unknown;
myInput = 5; // fine
myInput = ‘Rich’; // also fine
myName : string = myInput // wouldn’t work as can’t guarantee string
if (typeof userInput === 'string') { myName = myInput;} // this is ok
```
 
### Never type

* Can be used as a return type if you want to say the function doesn’t return anything, not even undefined. This might be the case in a function that throws errors so halts execution.

`Function generateError(msg: string) : never { throw {message: message} };`
