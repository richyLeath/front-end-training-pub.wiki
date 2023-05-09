## Ternary operator

[condition] ? [true result] : [false result]

```
return mark >= 65 ? "Pass" : "Fail"
```

## Short circuit evaluation

Use OR operator || to assign default value to a variable when intended value is falsy (ie. === null or === undefined or === '')

```
let str = ''
let finalStr = str || 'default string' // finalStr becomes 'default string'
```

## Nullish coalescing operator

Use nullish coalescing operator ?? to assign default value to a variable when intended value is nullish (ie. === null or === undefined)

```
let num = null
let actualNum = num ?? 0 // actualNum becomes 0
```

## Logical nullish assignment operator

Allows check for nullish value of variable and assign a default if it is nullish

```
let num = null
num ??= 0 // num becomes 0
```

## Temporal literals

Allows concatenation of multiple variables in a string

```
const name = 'Iby'
const hobby = 'to read'

const fullStr = `${name} loves ${hobby}`
```

## Object property assignment

Can assign a property to an object in shorthand by mentioning the variable in the object literal. To do this, the variable must be named with the intended key.

```
const x = 8
const y = 10
const obj = { x, y }
```

## Optional chaining

Use the ? to show a value might be undefined without causing a crash



Shorthand
```
const obj = {
  others: [
    'test',
    'tested'
  ] 
}

// Longhand
if (obj.hasProperty('others') && others.length >= 2) {
  console.log('2nd value in others: ', obj.others[1])
}

// Shorthand
console.log('2nd value in others: ', obj.others?.[1]) // 'tested'
console.log('3rd value in others: ', obj.others?.[2]) // undefined
```

## Object destructuring

Destructuring objects properties in to their own values.

```
const obj = {
  x: {
    y: 1,
    z: 2
  },
  other: 'test string'
}

const {x, other} = obj
const {z} = x

console.log('Value of z in x: ', z)
console.log('Value of other: ', other)

You can also rename the variables you destructure from the object. Here's an example:
const obj = {x: 1, y: 2}
const {x: myVar} = obj

console.log('My renamed variable: ', myVar) // My renamed variable: 1
```
 
## Spread operator
The spread operator … is used to access the content of arrays and objects

```
const arr = [1, 2, 3]
const biggerArr = [...arr, 4, 5, 6] // biggerArr now has [1, 2, 3, 4, 5, 6]

const smallObj = {x: 1,
                  y: 2}

const otherObj = {...smallObj, z: 3} // otherObj now has {x: 1, y: 2, z: 3}

const secObj = {...smallObj, y: 6} // secObj now has {x: 1, y: 6}
```

## Casting value to boolean using !!

```
const simpleInt = 3
const intAsBool = !!simpleInt
```

## Implicit return using arrow function expressions

In JavaScript, we typically use the return keyword to return a value from a function. When we define our function using arrow function syntax, we can implicitly return a value by excluding braces {}.

For multi-line statements, such as expressions, we can wrap our return expression in parentheses (). 

```
const capitalize = (name: string) => name.toUpperCase()

const add = (numA: number, numB: number) => (numA + numB)
```

## Double bitwise NOT operator
The Math.trunc() (available in ES6) returns the integer part of a decimal. Number(s) before the decimal of a given number achieves this same result using the Double bitwise NOT operator ~~.

```
// Longhand
const num = 4.5
const floorNum = Math.trunc(num) // 4

// Shorthand
const num = 4.5
const floorNum = ~~num // 4
```

## Exponent power shorthand

Another mathematical function with a useful shorthand is the Math.pow() function. The alternative is the ** shorthand.

```
// Longhand
const num = Math.pow(3, 4) // 81

// Shorthand
const num = 3 ** 4 // 81
```

## TypeScript constructor shorthand

There is a shorthand for creating a class and assigning values to class properties via the [ constructor in TypeScript] 
When using this method, TypeScript will automatically create and set the[ class properties]

```
// Longhand
class Person {
  private name: string
  public age: int
  protected hobbies: string[]

  constructor(name: string, age: int, hobbies: string[]) {
    this.name = name
    this.age = age
    this.hobbies = hobbies
  }
}

// Shorthand
class Person {
  constructor(
    private name: string,
    public age: int,
    protected hobbies: string[]
  ) {}
}
```

