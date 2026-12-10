# JavaScript and TypeScript --- Beginner-Friendly Learning Notes

> **Goal:** Learn JavaScript first, understand how TypeScript builds on
> it, and practise both with examples that connect to real frontend and
> backend development.
>
> We will use practical examples such as a shopping cart, user profile,
> API request, and employee records.

# 1. Understand JavaScript and TypeScript

## What is JavaScript?

JavaScript is a programming language used to make applications
interactive and dynamic.

It runs in: - **Browsers:** React, Next.js, websites, form validation,
UI interactions. - **Servers:** Node.js, Express.js, backend APIs. -
**Other environments:** Desktop tools, automation, and mobile
application frameworks.

Example:

``` javascript
const userName = "Shivam";

console.log(`Hello, ${userName}!`);
```

Output:

``` text
Hello, Shivam!
```

## What is TypeScript?

TypeScript is JavaScript with a static type system and additional
development features.

You can specify what kind of value a variable, function parameter, or
object property should contain. TypeScript checks many mistakes before
the code runs.

``` typescript
let userName: string = "Shivam";
let age: number = 25;

console.log(userName, age);
```

TypeScript code is normally compiled or transformed into JavaScript
before it runs in browsers or standard Node.js production environments.

## JavaScript vs TypeScript

  -----------------------------------------------------------------------
  JavaScript                          TypeScript
  ----------------------------------- -----------------------------------
  Dynamically typed                   Statically checks declared types

  Runs directly in supported JS       Usually needs
  runtimes                            compilation/transformation

  Types are generally checked while   Many type errors are caught during
  code runs                           development

  Flexible for quick scripts          Helpful for larger codebases and
                                      teams

  Uses `.js` or `.jsx`                Uses `.ts` or `.tsx`
  -----------------------------------------------------------------------

**Important:** TypeScript does not replace JavaScript. TypeScript is
built on JavaScript. Understanding JavaScript makes TypeScript much
easier.

# 2. Set Up Your Development Environment

Install: 1. Node.js --- provides the JavaScript runtime and npm. 2.
Visual Studio Code or another code editor. 3. A browser such as Chrome
or Edge.

Check installation in PowerShell or terminal:

``` bash
node --version
npm --version
```

Create a JavaScript practice folder:

``` bash
mkdir javascript-practice
cd javascript-practice
```

Create a file named `index.js`:

``` javascript
console.log("JavaScript is working!");
```

Run it:

``` bash
node index.js
```

For TypeScript, initialise a project:

``` bash
mkdir typescript-practice
cd typescript-practice
npm init -y
npm install --save-dev typescript
npx tsc --init
```

Create `src/index.ts` after creating the `src` folder:

``` typescript
const message: string = "TypeScript is working!";
console.log(message);
```

Compile it:

``` bash
npx tsc src/index.ts
```

This produces JavaScript output according to the compiler settings. For
a real project, configure `rootDir` and `outDir` in `tsconfig.json` so
source and generated files stay organised.

# 3. Variables: let, const, and var

Variables store values.

``` javascript
let userName = "Shivam";
const country = "India";
var oldStyleVariable = "Avoid using var in modern code";
```

## let

Use `let` when you need to reassign a variable.

``` javascript
let score = 10;
score = 20;

console.log(score); // 20
```

## const

Use `const` when the variable binding should not be reassigned.

``` javascript
const appName = "Employee Management";
// appName = "Another App"; // TypeError
```

A `const` object can still have its properties changed:

``` javascript
const employee = {
  name: "Amit"
};

employee.name = "Rahul"; // Allowed
```

## var

`var` is the older variable declaration keyword. It has function scope
and can cause confusing behaviour due to hoisting. Prefer `const` by
default and `let` when reassignment is needed.

# 4. JavaScript Data Types

JavaScript has primitive types and objects.

## Primitive data types

``` javascript
const name = "Shivam";       // string
const age = 25;              // number
const isDeveloper = true;    // boolean
const salary = 65000.50;     // number
const result = undefined;    // undefined
const selectedValue = null;  // null
const uniqueId = Symbol("id");
const bigNumber = 12345678901234567890n; // bigint
```

## Object

An object stores related information as key-value pairs.

``` javascript
const employee = {
  id: 1,
  name: "Amit",
  department: "Engineering",
  salary: 65000
};

console.log(employee.name);
console.log(employee["department"]);
```

## Array

An array stores an ordered collection of values.

``` javascript
const employees = ["Amit", "Neha", "Rahul"];

console.log(employees[0]); // Amit
console.log(employees.length); // 3
```

## typeof

Use `typeof` to inspect the type of a value.

``` javascript
console.log(typeof "Hello"); // string
console.log(typeof 100);     // number
console.log(typeof true);    // boolean
console.log(typeof {});      // object
```

A famous JavaScript quirk:

``` javascript
console.log(typeof null); // object
```

This is a historical language behaviour. To check for null, use
`value === null`.

# 5. Operators

## Arithmetic operators

``` javascript
const a = 10;
const b = 3;

console.log(a + b); // 13
console.log(a - b); // 7
console.log(a * b); // 30
console.log(a / b); // 3.333...
console.log(a % b); // 1
console.log(a ** b); // 1000
```

## Comparison operators

``` javascript
console.log(10 > 5);   // true
console.log(10 < 5);   // false
console.log(10 >= 10); // true
console.log(10 === 10); // true
console.log(10 !== 5); // true
```

Prefer strict equality (`===`) and strict inequality (`!==`) instead of
loose equality (`==`).

``` javascript
console.log(5 == "5");  // true
console.log(5 === "5"); // false
```

## Logical operators

``` javascript
const hasAccount = true;
const isActive = true;

console.log(hasAccount && isActive); // true
console.log(hasAccount || false);    // true
console.log(!isActive);              // false
```

## Nullish coalescing

`??` uses the fallback only when the left side is `null` or `undefined`.

``` javascript
const displayName = null;
console.log(displayName ?? "Guest"); // Guest
```

## Optional chaining

`?.` safely reads a property when an earlier value might be null or
undefined.

``` javascript
const user = {
  profile: {
    city: "Delhi"
  }
};

console.log(user.profile?.city); // Delhi
console.log(user.address?.city); // undefined
```

# 6. Conditions

Conditions allow a program to make decisions.

## if / else

``` javascript
const age = 20;

if (age >= 18) {
  console.log("Eligible");
} else {
  console.log("Not eligible");
}
```

## else if

``` javascript
const marks = 75;

if (marks >= 90) {
  console.log("Grade A");
} else if (marks >= 70) {
  console.log("Grade B");
} else if (marks >= 50) {
  console.log("Grade C");
} else {
  console.log("Needs improvement");
}
```

## Ternary operator

Use it for a simple conditional expression.

``` javascript
const isLoggedIn = true;
const message = isLoggedIn ? "Welcome back" : "Please log in";
```

## switch

``` javascript
const status = "shipped";

switch (status) {
  case "pending":
    console.log("Order is pending");
    break;
  case "shipped":
    console.log("Order is on the way");
    break;
  case "delivered":
    console.log("Order delivered");
    break;
  default:
    console.log("Unknown status");
}
```

# 7. Loops

Loops repeat a block of code.

## for loop

``` javascript
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

## while loop

``` javascript
let count = 1;

while (count <= 3) {
  console.log(count);
  count++;
}
```

## for...of

Useful for values in arrays and other iterables.

``` javascript
const fruits = ["Apple", "Mango", "Banana"];

for (const fruit of fruits) {
  console.log(fruit);
}
```

## for...in

Iterates over enumerable property keys of an object.

``` javascript
const employee = {
  name: "Amit",
  department: "QA"
};

for (const key in employee) {
  console.log(key, employee[key]);
}
```

For arrays, prefer `for...of`, `forEach`, or array methods rather than
using `for...in`.

# 8. Functions

A function is a reusable block of code that performs a task.

## Function declaration

``` javascript
function add(a, b) {
  return a + b;
}

console.log(add(10, 20)); // 30
```

## Function expression

``` javascript
const multiply = function (a, b) {
  return a * b;
};
```

## Arrow function

``` javascript
const subtract = (a, b) => {
  return a - b;
};

console.log(subtract(20, 5)); // 15
```

For a single expression, you can omit braces and `return`:

``` javascript
const square = number => number * number;
```

## Default parameters

``` javascript
function greet(name = "Guest") {
  return `Hello, ${name}`;
}

console.log(greet());
console.log(greet("Shivam"));
```

## Rest parameters

Rest parameters collect multiple arguments into an array.

``` javascript
function total(...numbers) {
  return numbers.reduce((sum, number) => sum + number, 0);
}

console.log(total(10, 20, 30)); // 60
```

## Callback function

A callback is a function passed to another function to be called later.

``` javascript
function processUser(name, callback) {
  callback(name);
}

processUser("Amit", name => {
  console.log(`Welcome ${name}`);
});
```

## Pure function

A pure function: - Returns the same output for the same inputs. - Does
not change external state or cause side effects.

``` javascript
function calculatePrice(price, tax) {
  return price + price * tax;
}
```

Pure functions are easier to test and reason about.

# 9. Scope and Hoisting

## Scope

Scope determines where a variable can be accessed.

### Global scope

``` javascript
const appName = "My App";

function showAppName() {
  console.log(appName);
}
```

### Function scope

Variables declared with `var` are function-scoped.

``` javascript
function example() {
  var message = "Inside function";
  console.log(message);
}

// console.log(message); // Not available here
```

### Block scope

`let` and `const` are block-scoped.

``` javascript
if (true) {
  let city = "Delhi";
  const country = "India";
}

// city and country are not accessible here
```

## Hoisting

JavaScript processes declarations before executing code, but different
declarations behave differently.

``` javascript
console.log(message); // undefined
var message = "Hello";
```

A `var` declaration is hoisted and initialised with `undefined`.

``` javascript
// console.log(user); // ReferenceError
let user = "Shivam";
```

`let` and `const` are also hoisted internally, but cannot be accessed
before their declaration because they are in the temporal dead zone.

Function declarations can generally be called before their declaration:

``` javascript
sayHello();

function sayHello() {
  console.log("Hello");
}
```

# 10. Arrays and Important Array Methods

Arrays are used constantly in frontend and backend development.

``` javascript
const products = [
  { id: 1, name: "Laptop", price: 55000 },
  { id: 2, name: "Mouse", price: 800 },
  { id: 3, name: "Keyboard", price: 1500 }
];
```

## map()

Creates a new array by transforming each item.

``` javascript
const productNames = products.map(product => product.name);

console.log(productNames);
// ["Laptop", "Mouse", "Keyboard"]
```

Use `map` when you want one output item for each input item.

## filter()

Creates a new array containing items that pass a condition.

``` javascript
const expensiveProducts = products.filter(product => product.price > 1000);
```

## find()

Returns the first matching item, or `undefined`.

``` javascript
const laptop = products.find(product => product.id === 1);
```

## findIndex()

Returns the index of the first matching item, or `-1`.

``` javascript
const mouseIndex = products.findIndex(product => product.name === "Mouse");
```

## reduce()

Combines array values into one result.

``` javascript
const totalPrice = products.reduce((total, product) => {
  return total + product.price;
}, 0);

console.log(totalPrice); // 57300
```

## some()

Checks whether at least one item passes a condition.

``` javascript
const hasCheapProduct = products.some(product => product.price < 1000);
```

## every()

Checks whether all items pass a condition.

``` javascript
const allHaveNames = products.every(product => product.name.length > 0);
```

## forEach()

Runs a function for each item. It does not create a transformed array.

``` javascript
products.forEach(product => {
  console.log(product.name);
});
```

## sort()

Sorts an array in place. For numbers, provide a comparison function.

``` javascript
const prices = [100, 5, 20];

prices.sort((a, b) => a - b); // ascending
prices.sort((a, b) => b - a); // descending
```

To avoid mutating the original array, copy it first:

``` javascript
const sortedProducts = [...products].sort((a, b) => a.price - b.price);
```

# 11. Objects and Destructuring

## Object properties

``` javascript
const employee = {
  id: 101,
  name: "Amit",
  department: "Engineering"
};

console.log(employee.name);
```

## Destructuring

Destructuring extracts values into variables.

``` javascript
const { name, department } = employee;

console.log(name);
console.log(department);
```

Array destructuring:

``` javascript
const coordinates = [28.6, 77.2];
const [latitude, longitude] = coordinates;
```

## Spread operator

Spread expands values from an array or object.

``` javascript
const first = [1, 2];
const second = [3, 4];

const combined = [...first, ...second];
```

For objects:

``` javascript
const updatedEmployee = {
  ...employee,
  department: "QA"
};
```

This creates a shallow copy. Nested objects are still shared unless
copied separately.

## Rest syntax

Rest collects remaining values.

``` javascript
const { id, ...employeeDetails } = employee;
```

## Optional property access

``` javascript
const user = {
  profile: {
    email: "user@example.com"
  }
};

console.log(user.profile?.email);
```

# 12. Strings and Template Literals

Template literals use backticks and support interpolation.

``` javascript
const name = "Shivam";
const role = "Software Engineer";

const introduction = `My name is ${name} and I am a ${role}.`;
```

Useful string methods:

``` javascript
const text = "  JavaScript and TypeScript  ";

console.log(text.trim());
console.log(text.toLowerCase());
console.log(text.toUpperCase());
console.log(text.includes("Script"));
console.log(text.replace("JavaScript", "JS"));
console.log(text.slice(0, 10));
```

# 13. DOM Basics (Browser JavaScript)

The DOM (Document Object Model) represents an HTML page as objects that
JavaScript can read and change.

HTML:

``` html
<h1 id="heading">Hello</h1>
<button id="changeButton">Change Text</button>
```

JavaScript:

``` javascript
const heading = document.querySelector("#heading");
const button = document.querySelector("#changeButton");

button.addEventListener("click", () => {
  heading.textContent = "Welcome to JavaScript";
});
```

Important DOM methods: - `document.querySelector()` --- find the first
matching element. - `document.querySelectorAll()` --- find all matching
elements. - `document.createElement()` --- create an element. -
`element.textContent` --- read or set text. - `element.classList.add()`
--- add a CSS class. - `element.addEventListener()` --- listen for an
event.

DOM APIs are available in browsers, not in ordinary Node.js code unless
a DOM environment is provided.

# 14. Events

An event is an action such as a click, key press, form submission, or
page load.

``` javascript
const button = document.querySelector("#saveButton");

button.addEventListener("click", event => {
  console.log("Button clicked");
  console.log(event.type);
});
```

## Form submission

``` javascript
const form = document.querySelector("#loginForm");

form.addEventListener("submit", event => {
  event.preventDefault();

  const formData = new FormData(form);
  const email = formData.get("email");

  console.log(email);
});
```

`preventDefault()` stops the browser's default form submission
behaviour. It does not validate the data or send it to an API
automatically.

# 15. Asynchronous JavaScript

JavaScript often needs to wait for work such as API calls, file
operations, or timers.

## Synchronous code

Synchronous code runs one step at a time.

``` javascript
console.log("First");
console.log("Second");
console.log("Third");
```

## setTimeout

Schedules a callback to run after at least the specified delay.

``` javascript
console.log("Start");

setTimeout(() => {
  console.log("Runs later");
}, 1000);

console.log("End");
```

The output begins with Start and End; the callback runs later.

## Promise

A Promise represents the eventual result of an asynchronous operation.

It can be: - Pending - Fulfilled - Rejected

``` javascript
const promise = new Promise((resolve, reject) => {
  const success = true;

  if (success) {
    resolve("Operation successful");
  } else {
    reject(new Error("Operation failed"));
  }
});

promise
  .then(result => console.log(result))
  .catch(error => console.error(error));
```

## async / await

`async` and `await` make Promise-based code easier to read.

``` javascript
function getUser() {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve({ id: 1, name: "Amit" });
    }, 1000);
  });
}

async function showUser() {
  const user = await getUser();
  console.log(user);
}

showUser();
```

An `async` function always returns a Promise. `await` pauses that async
function until the Promise settles; it does not block the entire
JavaScript runtime.

## Error handling with try / catch

``` javascript
async function loadData() {
  try {
    const result = await getUser();
    console.log(result);
  } catch (error) {
    console.error("Unable to load user", error);
  }
}
```

# 16. Fetch API and HTTP Requests

The Fetch API sends HTTP requests from supported environments.

``` javascript
async function getEmployees() {
  try {
    const response = await fetch("https://api.example.com/employees");

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const employees = await response.json();
    console.log(employees);
  } catch (error) {
    console.error("Request failed:", error);
  }
}

getEmployees();
```

Important points: - `fetch()` returns a Promise. - `response.json()`
also returns a Promise. - A 404 or 500 response does not automatically
reject the Fetch Promise. Check `response.ok`. - Network errors and some
request failures reject the Promise.

## POST request

``` javascript
async function createEmployee() {
  const employee = {
    fullName: "Ankit Kumar",
    email: "ankit@example.com",
    salary: 65000
  };

  const response = await fetch("https://api.example.com/employees", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify(employee)
  });

  if (!response.ok) {
    throw new Error(`Unable to create employee: ${response.status}`);
  }

  return response.json();
}
```

# 17. Modules: import and export

Modules help organise code into separate files.

`math.js`:

``` javascript
export function add(a, b) {
  return a + b;
}

export const appName = "Employee App";
```

`index.js`:

``` javascript
import { add, appName } from "./math.js";

console.log(add(10, 20));
console.log(appName);
```

Default export:

``` javascript
// user.js
export default function getUser() {
  return { id: 1, name: "Amit" };
}
```

``` javascript
// index.js
import getUser from "./user.js";
```

Named exports use the exported name. A default export can be imported
with a chosen local name.

# 18. Error Handling

Errors can occur because of invalid input, network failures, or
unexpected code behaviour.

``` javascript
try {
  const result = JSON.parse("{ invalid json }");
  console.log(result);
} catch (error) {
  console.error("Invalid JSON:", error.message);
} finally {
  console.log("Finished");
}
```

You can create your own error:

``` javascript
function withdraw(balance, amount) {
  if (amount > balance) {
    throw new Error("Insufficient balance");
  }

  return balance - amount;
}
```

Use meaningful error messages. In production APIs, return appropriate
HTTP status codes and avoid exposing internal stack traces to clients.

# 19. Important JavaScript Concepts

## 19.1 Truthy and falsy values

Falsy values include: - `false` - `0` - `-0` - `0n` - `""` - `null` -
`undefined` - `NaN`

Most other values are truthy, including empty arrays and empty objects.

``` javascript
if ([]) {
  console.log("An empty array is truthy");
}
```

## 19.2 Type coercion

JavaScript sometimes converts values automatically.

``` javascript
console.log("5" + 2); // "52"
console.log("5" - 2); // 3
```

Prefer explicit conversions when the intent matters:

``` javascript
const total = Number("5") + 2;
```

## 19.3 Pass by value and object references

JavaScript passes arguments by value. When the value is an object, that
value is a reference to the object.

``` javascript
const user = { name: "Amit" };

function updateUser(person) {
  person.name = "Rahul";
}

updateUser(user);
console.log(user.name); // Rahul
```

The function receives a copy of the reference value, so it can mutate
the same object.

## 19.4 Closures

A closure happens when a function remembers variables from the scope
where it was created.

``` javascript
function createCounter() {
  let count = 0;

  return function () {
    count++;
    return count;
  };
}

const counter = createCounter();

console.log(counter()); // 1
console.log(counter()); // 2
```

Closures are useful for private state, callbacks, and function
factories.

## 19.5 `this`

The value of `this` depends on how a regular function is called.

``` javascript
const employee = {
  name: "Amit",
  showName() {
    console.log(this.name);
  }
};

employee.showName(); // Amit
```

Arrow functions do not create their own `this`; they use `this` from the
surrounding lexical scope.

# 20. Introduction to TypeScript

Now that the JavaScript foundations are clear, learn how TypeScript adds
types.

## 20.1 Basic types

``` typescript
let userName: string = "Shivam";
let age: number = 25;
let isActive: boolean = true;

let numbers: number[] = [10, 20, 30];
let names: Array<string> = ["Amit", "Neha"];
```

TypeScript can often infer types:

``` typescript
let city = "Delhi"; // inferred as string
// city = 100; // Type error
```

You do not need to annotate every variable. Add explicit types where
they improve clarity or define an important boundary.

## 20.2 any

`any` disables many type checks for a value.

``` typescript
let data: any = "Hello";
data = 100;
data = true;
```

Avoid using `any` everywhere because it removes much of TypeScript's
benefit.

## 20.3 unknown

`unknown` is safer than `any`. You must check the value before using it
as a specific type.

``` typescript
let value: unknown = "Hello";

if (typeof value === "string") {
  console.log(value.toUpperCase());
}
```

## 20.4 Union types

A union allows a value to have one of several types.

``` typescript
let userId: string | number;

userId = 101;
userId = "EMP101";
```

Narrow the type before using type-specific operations:

``` typescript
function printId(id: string | number): void {
  if (typeof id === "string") {
    console.log(id.toUpperCase());
  } else {
    console.log(id.toFixed(0));
  }
}
```

## 20.5 Literal types

A literal type restricts a value to specific options.

``` typescript
type OrderStatus = "pending" | "confirmed" | "shipped" | "cancelled";

let status: OrderStatus = "pending";
```

## 20.6 Type aliases

A type alias gives a reusable name to a type.

``` typescript
type EmployeeId = number;

type Employee = {
  id: EmployeeId;
  name: string;
  email: string;
  salary: number;
};

const employee: Employee = {
  id: 1,
  name: "Amit",
  email: "amit@example.com",
  salary: 65000
};
```

## 20.7 Interfaces

An interface describes the shape of an object.

``` typescript
interface Product {
  id: number;
  name: string;
  price: number;
  inStock: boolean;
}

const product: Product = {
  id: 1,
  name: "Laptop",
  price: 55000,
  inStock: true
};
```

Interfaces and type aliases overlap. Interfaces are commonly used for
object contracts; type aliases can describe unions, primitives, tuples,
and more.

## 20.8 Optional and readonly properties

``` typescript
interface User {
  readonly id: number;
  name: string;
  phone?: string;
}

const user: User = {
  id: 1,
  name: "Neha"
};
```

-   `phone?` means the property may be absent.
-   `readonly` prevents reassignment through this type after creation.
    It is a compile-time restriction, not runtime immutability.

## 20.9 Function types

``` typescript
function addNumbers(a: number, b: number): number {
  return a + b;
}

const multiplyNumbers = (a: number, b: number): number => a * b;
```

`void` is commonly used when a function does not return a useful value.

``` typescript
function logMessage(message: string): void {
  console.log(message);
}
```

## 20.10 Arrays of objects

``` typescript
interface Employee {
  id: number;
  name: string;
  department: string;
}

const employees: Employee[] = [
  { id: 1, name: "Amit", department: "Engineering" },
  { id: 2, name: "Neha", department: "QA" }
];
```

Use array methods with type inference:

``` typescript
const engineeringEmployees = employees.filter(
  employee => employee.department === "Engineering"
);
```

## 20.11 Tuples

A tuple represents an array with a defined position and type for each
element.

``` typescript
let employeeRecord: [number, string, boolean];

employeeRecord = [1, "Amit", true];
```

## 20.12 Enums

Enums define a set of named constants.

``` typescript
enum UserRole {
  Admin,
  Editor,
  Viewer
}

const role: UserRole = UserRole.Admin;
```

String literal unions are often a simpler alternative:

``` typescript
type UserRoleType = "admin" | "editor" | "viewer";
```

# 21. TypeScript Functions and Advanced Types

## 21.1 Optional and default parameters

``` typescript
function greetUser(name: string, title?: string): string {
  return title ? `Hello ${title} ${name}` : `Hello ${name}`;
}

function calculateTax(amount: number, rate: number = 0.18): number {
  return amount * rate;
}
```

## 21.2 Generics

Generics allow reusable code to work with different types while
preserving type information.

``` typescript
function identity<T>(value: T): T {
  return value;
}

const name = identity<string>("Shivam");
const score = identity<number>(100);
```

TypeScript can often infer the generic type:

``` typescript
const city = identity("Delhi");
```

## 21.3 Generic interfaces

``` typescript
interface ApiResponse<T> {
  success: boolean;
  data: T;
  message?: string;
}

interface Employee {
  id: number;
  name: string;
}

const response: ApiResponse<Employee> = {
  success: true,
  data: {
    id: 1,
    name: "Amit"
  }
};
```

The same response structure can be reused for products, users, and
orders.

## 21.4 Type narrowing

Type narrowing means checking a value so TypeScript can identify a more
specific type.

``` typescript
function showValue(value: string | number) {
  if (typeof value === "string") {
    console.log(value.toUpperCase());
  } else {
    console.log(value.toFixed(2));
  }
}
```

## 21.5 Intersection types

An intersection combines multiple types.

``` typescript
type Person = {
  name: string;
};

type HasEmail = {
  email: string;
};

type Employee = Person & HasEmail & {
  employeeId: number;
};
```

## 21.6 Utility types

TypeScript provides useful built-in type transformations.

``` typescript
interface Employee {
  id: number;
  name: string;
  email: string;
  salary: number;
}
```

`Partial<T>` makes properties optional:

``` typescript
type EmployeeUpdate = Partial<Employee>;
```

`Required<T>` makes properties required:

``` typescript
type CompleteEmployee = Required<Employee>;
```

`Pick<T, K>` selects properties:

``` typescript
type EmployeeSummary = Pick<Employee, "id" | "name">;
```

`Omit<T, K>` removes properties:

``` typescript
type PublicEmployee = Omit<Employee, "salary">;
```

`Readonly<T>` makes properties readonly:

``` typescript
type ReadonlyEmployee = Readonly<Employee>;
```

`Record<K, V>` creates an object type with keys and values:

``` typescript
type DepartmentCounts = Record<string, number>;

const counts: DepartmentCounts = {
  Engineering: 10,
  QA: 4
};
```

# 22. TypeScript Classes and Object-Oriented Programming

A class is a blueprint for creating objects.

``` typescript
class Employee {
  constructor(
    public id: number,
    public name: string
  ) {}

  introduce(): string {
    return `My name is ${this.name}`;
  }
}

const employee = new Employee(1, "Amit");
console.log(employee.introduce());
```

## Access modifiers

-   `public` --- accessible from anywhere.
-   `private` --- accessible only inside the class.
-   `protected` --- accessible inside the class and subclasses.

``` typescript
class BankAccount {
  private balance: number;

  constructor(initialBalance: number) {
    this.balance = initialBalance;
  }

  getBalance(): number {
    return this.balance;
  }
}
```

TypeScript's `private` is enforced by the type checker. JavaScript also
supports runtime private fields using `#field`.

## Inheritance

``` typescript
class Manager extends Employee {
  constructor(id: number, name: string, public teamSize: number) {
    super(id, name);
  }

  showTeam(): string {
    return `${this.name} manages ${this.teamSize} people`;
  }
}
```

## Interface implementation

``` typescript
interface Printable {
  print(): void;
}

class Invoice implements Printable {
  print(): void {
    console.log("Printing invoice");
  }
}
```

Use classes when object instances and encapsulated behaviour are useful.
Not every TypeScript application needs classes; functions and plain
objects are also common.

# 23. TypeScript with Async/Await and APIs

You can type the data returned from an API.

``` typescript
interface Employee {
  id: number;
  name: string;
  email: string;
}

async function getEmployees(): Promise<Employee[]> {
  const response = await fetch("/api/employees");

  if (!response.ok) {
    throw new Error(`Request failed: ${response.status}`);
  }

  const data: Employee[] = await response.json();
  return data;
}
```

**Important:** The annotation `Employee[]` tells TypeScript what shape
you expect, but it does not validate untrusted JSON at runtime. For data
from external APIs, validate the response at runtime when correctness or
security matters.

A generic API response type:

``` typescript
interface ApiResponse<T> {
  data: T;
  success: boolean;
}

async function getEmployee(id: number): Promise<ApiResponse<Employee>> {
  const response = await fetch(`/api/employees/${id}`);

  if (!response.ok) {
    throw new Error("Unable to fetch employee");
  }

  return response.json() as Promise<ApiResponse<Employee>>;
}
```

The type assertion above is a compile-time claim, not runtime
validation. Use a runtime schema validator when the API response must be
checked.

# 24. TypeScript Configuration: tsconfig.json

`tsconfig.json` controls TypeScript compiler behaviour.

Example settings to understand:

``` json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "rootDir": "./src",
    "outDir": "./dist"
  },
  "include": ["src"]
}
```

Meaning: - `target` --- JavaScript language version to emit. - `module`
--- module system rules for the project. - `strict` --- enables stricter
type checking. - `esModuleInterop` --- helps interoperability with some
CommonJS modules. - `skipLibCheck` --- skips checking declaration files
from dependencies. - `rootDir` --- source directory. - `outDir` ---
output directory. - `include` --- files to compile.

Configuration depends on whether you are building for a browser,
Node.js, or a framework such as Next.js. Do not blindly copy a
Node-specific module setting into every project.

# 25. JavaScript and TypeScript in Frontend Development

## JavaScript example: render a list

``` javascript
const employees = [
  { id: 1, name: "Amit" },
  { id: 2, name: "Neha" }
];

const employeeList = employees
  .map(employee => `<li>${employee.name}</li>`)
  .join("");

document.querySelector("#employeeList").innerHTML = employeeList;
```

For untrusted data, avoid inserting values through `innerHTML` because
it can create cross-site scripting risks. Prefer creating elements and
setting `textContent`.

## TypeScript example: employee model

``` typescript
interface Employee {
  id: number;
  name: string;
  department: string;
}

function getEmployeeNames(employees: Employee[]): string[] {
  return employees.map(employee => employee.name);
}
```

## React with TypeScript example

``` tsx
interface UserCardProps {
  name: string;
  role: string;
}

function UserCard({ name, role }: UserCardProps) {
  return (
    <article>
      <h2>{name}</h2>
      <p>{role}</p>
    </article>
  );
}
```

The `.tsx` extension is used when a TypeScript file contains JSX.

# 26. JavaScript and TypeScript in Backend Development

JavaScript can run on the server using Node.js. Express is a popular
framework for building HTTP APIs.

## Express with JavaScript

``` javascript
import express from "express";

const app = express();

app.use(express.json());

app.get("/api/employees", (req, res) => {
  res.json([
    { id: 1, name: "Amit" },
    { id: 2, name: "Neha" }
  ]);
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

## Express with TypeScript (illustrative)

``` typescript
import express, { Request, Response } from "express";

interface Employee {
  id: number;
  name: string;
}

const app = express();

app.use(express.json());

app.get("/api/employees", (req: Request, res: Response<Employee[]>) => {
  const employees: Employee[] = [
    { id: 1, name: "Amit" },
    { id: 2, name: "Neha" }
  ];

  res.json(employees);
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

The example demonstrates typing a route response. A production API also
needs request validation, error handling, authentication where required,
and database integration.

# 27. JavaScript vs TypeScript: When to Use Which?

Use JavaScript when: - You are writing a small script. - You need a
quick browser interaction. - You are learning programming
fundamentals. - The project is small and has limited type complexity.

Use TypeScript when: - The codebase is growing. - Multiple developers
work on the same project. - API data structures are important. - You
want editor support and compile-time type checking. - You work with
React, Next.js, Node.js, or Express in a larger application.

TypeScript does not prevent every runtime error. It helps catch
type-related mistakes, but you still need tests, validation, and good
application design.

# 28. Practical Project: Employee Management

Build a small project to practise the concepts.

## Requirements

Create an Employee Management application with: - Add an employee. -
Display all employees. - Search by employee ID. - Update employee
details. - Delete an employee. - Filter employees by department. -
Calculate total salary.

## JavaScript data model

``` javascript
const employees = [
  {
    id: 1,
    name: "Amit",
    department: "Engineering",
    salary: 65000
  },
  {
    id: 2,
    name: "Neha",
    department: "QA",
    salary: 55000
  }
];
```

## TypeScript model

``` typescript
interface Employee {
  id: number;
  name: string;
  department: string;
  salary: number;
}
```

## Example operations

``` typescript
function getEmployeeById(
  employees: Employee[],
  id: number
): Employee | undefined {
  return employees.find(employee => employee.id === id);
}

function getEmployeesByDepartment(
  employees: Employee[],
  department: string
): Employee[] {
  return employees.filter(employee => employee.department === department);
}

function calculateTotalSalary(employees: Employee[]): number {
  return employees.reduce((total, employee) => total + employee.salary, 0);
}
```

Try implementing add, update, and delete operations without mutating the
original array.

# 29. Practice Questions

## JavaScript fundamentals

1.  What is the difference between `var`, `let`, and `const`?
2.  What is the difference between `==` and `===`?
3.  What are primitive and reference values?
4.  What is the difference between `null` and `undefined`?
5.  What is scope?
6.  What is hoisting?
7.  What is a closure?
8.  How does `this` work?
9.  What is the difference between a regular function and an arrow
    function?
10. What is the difference between `map`, `filter`, and `reduce`?
11. What is a callback?
12. What is a Promise?
13. What is the difference between synchronous and asynchronous code?
14. How do `async` and `await` work?
15. How do you handle errors in asynchronous code?

## TypeScript fundamentals

1.  What is TypeScript?
2.  How is TypeScript different from JavaScript?
3.  What is type inference?
4.  What is the difference between `any` and `unknown`?
5.  What is a union type?
6.  What is the difference between `type` and `interface`?
7.  What are optional properties?
8.  What are generics?
9.  What is type narrowing?
10. What are utility types?
11. What is the difference between `void` and `never`?
12. What is a tuple?
13. What is an enum?
14. What is `tsconfig.json`?
15. Does TypeScript validate API responses at runtime?

# 30. Coding Exercises

Practise these without looking at the solution first.

1.  Reverse a string.
2.  Check whether a string is a palindrome.
3.  Find the largest number in an array.
4.  Find duplicate values in an array.
5.  Remove duplicates from an array.
6.  Count the frequency of each character in a string.
7.  Sort employees by salary.
8.  Group employees by department.
9.  Calculate the total salary using `reduce`.
10. Find the employee with the highest salary.
11. Write a function with optional parameters in TypeScript.
12. Create a generic function that returns the first item of an array.
13. Create an `Employee` interface and an array of employees.
14. Write an async function that fetches employee data.
15. Handle API errors using `try...catch`.

# 31. Suggested Learning Roadmap

Follow this order rather than trying to learn everything at once.

  Stage   Topics                             Practice
  ------- ---------------------------------- -------------------------------
  1       Variables, data types, operators   Small calculations
  2       Conditions and loops               Grade calculator
  3       Functions and scope                Reusable utility functions
  4       Arrays and objects                 Employee data operations
  5       Array methods and destructuring    Product filtering
  6       DOM and events                     Interactive form
  7       Promises, async/await, Fetch       API integration
  8       Modules and error handling         Organised JavaScript app
  9       TypeScript basic types             Convert JS functions to TS
  10      Interfaces, unions, generics       Typed employee API
  11      Classes and utility types          Small domain model
  12      React / Next.js or Node.js         Build a practical application

## Recommended order for a frontend developer

1.  Strengthen JavaScript fundamentals.
2.  Practise array methods, objects, closures, and asynchronous
    JavaScript.
3.  Understand DOM events and browser APIs.
4.  Learn TypeScript types, interfaces, unions, and generics.
5.  Use TypeScript in React and Next.js components.
6.  Type API responses, props, state, and reusable functions.
7.  Learn Node.js and Express if moving towards backend development.

------------------------------------------------------------------------

# Final Mental Model

-   **JavaScript** is the language that runs application logic.
-   **TypeScript** adds static types and stronger tooling on top of
    JavaScript.
-   **Variables and data types** store and describe information.
-   **Functions** organise reusable logic.
-   **Arrays and objects** represent collections and structured data.
-   **DOM and events** make browser interfaces interactive.
-   **Promises and async/await** handle asynchronous work.
-   **Fetch and HTTP** connect applications to APIs.
-   **Modules** organise code across files.
-   **Interfaces, types, and generics** describe data contracts in
    TypeScript.
-   **Node.js and Express** use JavaScript or TypeScript to build
    backend applications.

**Best learning rule:** Learn a JavaScript concept, write a small
working example, and then learn how TypeScript describes that same
concept. This makes TypeScript easier to understand instead of
memorising types without understanding the underlying JavaScript.

