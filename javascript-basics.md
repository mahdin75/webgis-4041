# JavaScript Syntax Basics

## Variables

### Declaration

```javascript
variable = "new value";
// Using var (function-scoped, avoid in modern JS)
var oldVariable = "value";

// Using let (block-scoped, can be reassigned)
let variable = "value";

// Using const (block-scoped, cannot be reassigned)
const constant = "value";
// constant = "new value"; // Error!
```

## Data Types

### Primitive Types

```javascript
// String
let name = "John";
let greeting = "Hello";
let template = `Hello ${name}`; // Template literal

// Number
let age = 25;
let price = 19.99;
let infinity = Infinity;
let notANumber = NaN;

// Boolean
let isActive = true;
let isComplete = false;

// Undefined
let undefinedVar; // undefined

// Null
let empty = null;

// Symbol (ES6)
let sym = Symbol("description");
```

### Type Checking

```javascript
typeof "hello"; // "string"
typeof 42; // "number"
typeof true; // "boolean"
typeof undefined; // "undefined"
typeof null; // "object" (quirk!)
```

## Operators

### Arithmetic

```javascript
let a = 10,
  b = 3;
a + b; // 13 (addition)
a - b; // 7 (subtraction)
a * b; // 30 (multiplication)
a / b; // 3.333... (division)
a % b; // 1 (modulus/remainder)
a ** b; // 1000 (exponentiation)
a++; // 11 (increment)
a--; // 9 (decrement)
```

### Comparison

```javascript
5 == "5"; // true (loose equality)
5 === "5"; // false (strict equality)
5 != "5"; // false (loose inequality)
5 !== "5"; // true (strict inequality)
5 > 3; // true
5 < 3; // false
5 >= 5; // true
5 <= 3; // false
```

### Logical

```javascript
true && false; // false (AND)
true || false; // true (OR)
!true; // false (NOT)
```

### Assignment

```javascript
let x = 10;
x += 5; // x = x + 5 (15)
x -= 3; // x = x - 3 (12)
x *= 2; // x = x * 2 (24)
x /= 4; // x = x / 4 (6)
```

## Control Structures

### If/Else

```javascript
if (condition) {
  // code
} else if (anotherCondition) {
  // code
} else if (anotherCondition) {
  // code
} else if (anotherCondition) {
  // code
} else {
  // code
}

// Ternary operator
let result = condition ? valueIfTrue : valueIfFalse;
```

### Switch

```javascript
switch (value) {
  case "ali":
    // code
    break;
  case "Morteza":
    // code
    break;
  default:
  // code
}
```

### Loops

#### For Loop

```javascript
for (let i = 0; i < 10; i++) {
  console.log(i);
}
```

#### While Loop

```javascript
let i = 0;
while (i < 10) {
  console.log(i);
  i++;
}
```

#### Do-While Loop

```javascript
let i = 0;
do {
  console.log(i);
  i++;
} while (i < 10);
```

#### For...Of Loop (Arrays)

```javascript
const arr = [1, 2, 3];
for (const item of arr) {
  console.log(item);
}
```

#### For...In Loop (Objects)

```javascript
const obj = { a: 1, b: 2 };
for (const key in obj) {
  console.log(key, obj[key]);
}
```

## Functions

### Function Declaration

```javascript
function greet(name, age) {
  return `Hello, ${name}! Are you ${age} years old?`;
}
```

### Function Expression

```javascript
const greet = function (name) {
  return `Hello, ${name}!`;
};
```

### Arrow Functions (ES6)

```javascript
// Single parameter, single expression
const greet = (name) => `Hello, ${name}!`;

// Multiple parameters
const add = (a, b) => a + b;

// Multiple statements
const process = (x) => {
  const result = x * 2;
  return result;
};

// No parameters
const sayHello = () => console.log("Hello");
```

### Default Parameters

```javascript
function greet(name = "Guest") {
  return `Hello, ${name}!`;
}
```

### Rest Parameters

```javascript
function sum(...numbers) {
  return numbers.reduce((a, b) => a + b, 0);
}
sum(1, 2, 3, 4); // 10
```

## Arrays

### Creating Arrays

```javascript
const arr1 = [1, 2, 3];
const arr2 = new Array(1, 2, 3);
const empty = [];
```

### Array Methods

```javascript
const arr = [1, 2, 3];

// Adding/Removing
arr.push(4); // Add to end: [1, 2, 3, 4]
arr.pop(); // Remove from end: [1, 2, 3]
arr.unshift(0); // Add to start: [0, 1, 2, 3]
arr.shift(); // Remove from start: [1, 2, 3]

// Iteration
arr.forEach((item) => console.log(item));
const doubled = arr.map((item) => item * 2);
const filtered = arr.filter((item) => item > 1);
const sum = arr.reduce((acc, item) => acc + item, 0);

// Finding
arr.find((item) => item > 1); // 2
arr.findIndex((item) => item > 1); // 1
arr.includes(2); // true
arr.indexOf(2); // 1

// Other
arr.length; // 3
arr.slice(1, 3); // [2, 3] (new array)
arr.splice(1, 1); // [2] (modifies original)
arr.join(", "); // "1, 2, 3"
```

## Objects

### Creating Objects

```javascript
// Object literal
const person = {
  name: "John",
  age: 30,
  greet: function () {
    return `Hello, I'm ${this.name}`;
  },
};

// Shorthand (ES6)
const name = "John";
const person = { name, age: 30 };

// Method shorthand (ES6)
const person = {
  name: "John",
  greet() {
    return `Hello, I'm ${this.name}`;
  },
};
```

### Accessing Properties

```javascript
person.name; // "John"
person["name"]; // "John"
person.greet(); // "Hello, I'm John"
```

### Destructuring (ES6)

```javascript
const { name, age } = person;
const [first, second] = [1, 2, 3];
```

## Classes (ES6)

```javascript
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    return `Hello, I'm ${this.name}`;
  }
}

const person = new Person("John", 30);
```

## Comments

```javascript
// Single-line comment

/* 
   Multi-line
   comment
*/
```

## Template Literals (ES6)

```javascript
const name = "John";
const age = 30;

// String interpolation
const message = `Hello, my name is ${name} and I'm ${age} years old.`;

// Multi-line strings
const multiLine = `
    Line 1
    Line 2
    Line 3
`;
```

## Spread Operator (ES6)

```javascript
// Arrays
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = [...arr1, ...arr2]; // [1, 2, 3, 4, 5, 6]

// Objects
const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3, ...obj1 }; // { c: 3, a: 1, b: 2 }
```

## Error Handling

```javascript
try {
  // code that might throw an error
  throw new Error("Something went wrong");
} catch (error) {
  console.error(error.message);
} finally {
  // code that always runs
}
```

## Common Patterns

### Immediately Invoked Function Expression (IIFE)

```javascript
(function () {
  // code
})();
```

### Optional Chaining (ES2020)

```javascript
const user = { profile: { name: "John" } };
user?.profile?.name; // "John"
user?.address?.city; // undefined (no error)
```

### Nullish Coalescing (ES2020)

```javascript
const value = null ?? "default"; // "default"
const value2 = 0 ?? "default"; // 0 (not "default")
```
