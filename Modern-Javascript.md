## Running JavaScript

JavaScript is a scripting language, which means it is not compiled but rather interpreted. In order to be executed, it must be fed to an interpreter which then does a just-in-time compilation and runs it. Compared to compiled languages, their source code needs to be compiled beforehand into a binary executable (or library `.dll`) which then runs independently from the compiler. Therefore to run JavaScript we need an interpreter which for the common user is a browser or for local or server development is a Node.js environment.

### Node.js

Node.js is a JavaScript environment able to run JavaScript code outside of a web browser. It is based on the Chrome V8 JavaScript engine.

### V8 engine?

V8 is an open-source high-performance JavaScript WebAssembly engine, written in C++. It is used in Chrome web browser or Node.js, among others. It implements ECMAScript (explanation next) and WebAssembly, runs on every popular OS like Windows 7 and higher, macOS 10.12+, and Linux systems that use x64, IA-32, ARM, or MIPS processors ([further reading](https://v8.dev/)).

## Writing JavaScript

React is a Javascript framework for the development of web applications. So just from that, we know there is a relation between them. To further separate what each is used for we may ask another question "What do frontend applications do?".

We need to display some information to users and for that, React or other user interface frameworks are used. It supplies many useful features such as virtual DOM, that speed up development and allow better programmer experience than writing plain JavaScript. It then results in plain HTML + CSS + JS files that a browser can interpret.

Information, in most cases, is represented by data that needs to be transformed and retrieved from the source (backend server). Since React is a user interface framework, the rest of the application logic is handled via normal JavaScript.

### Modern JavaScript

In this section, it is assumed you have some basic knowledge of JavaScript. The most common constructs will be described and shown in examples. Also, there will be explained the difference between the older version, ECMAScript 5 (everyone who creates at least a basic HTML page, meets this standard), and the newer version, ES6, which comes with some news and syntactic changes. At this moment, a frontend developer can not exist without knowledge of this standard.

There are of course a lot more differences between ES5 and ES6 than described in the lesson, but online sources are available and we hope a frontend developer can find the correct information by him/herself :)

Extra: brace yourselves, [JS can be quite fun/weird sometimes](https://www.destroyallsoftware.com/talks/wat).

### Data types (Value vs. Reference)

In JavaScript data types are split into these three types:

- **Primitives** - undefined, Boolean, Number, String, BigInt, Symbol
- **Structural Types** - object (Object, Array, Map, Set, WeakMap, WeakSet), function
- **Structural Root Primitive** - null

Just like in many other languages there is a difference between primitives and structural types in the way they are stored. Each non-primitive type is stored as a reference pointing to memory on the heap. This means that you can get unexpected side effects such as modifying seemingly unrelated values through its reference.

Why this is important to keep in mind, especially in React is because of the way it checks for updates in props of components. React uses shallow comparison which means that by passing objects (and functions) as props, while containing the same values, their references can differ, which can trigger unnecessary change (more on that later).

### Falsy and Truthy values

When using any value type as a boolean JavaScript uses _coercion_ to decide whether the result is considered `true` or `false`. _Truthiness_ or _falseness_ of an expression, therefore, means whether the expression is considered `true` or `false` in this context.

| Value       | Meaning                                                                         |
| ----------- | ------------------------------------------------------------------------------- |
| `false`     | The keyword false                                                               |
| `0`         | The number zero                                                                 |
| `-0`        | The number negative zero                                                        |
| `0n`        | BigInt, when used as a boolean, follows the same rule as a Number. 0n is falsy. |
| `""`        | Empty string value                                                              |
| `null`      | null - the absence of any value                                                 |
| `undefined` | undefined - the primitive value                                                 |
| `NaN`       | NaN - not a number                                                              |

All other values are considered [_truthy_](https://developer.mozilla.org/en-US/docs/Glossary/Truthy). (f.e. empty objects `[]` and arrays `{}`). This means that if not used correctly, you can get false negatives when checking string or number values for truthiness.

```ts
function checkDefined(val) {
  return !!val;
}

checkDefined(null); // false
checkDefined(''); // false because of "" being falsy
checkDefined(0); // false because of 0 being falsy
```

### Template literals `` `${}` ``

Also known as template strings. Based on usage of back-tick (`` ` ` ``) compared to classic single/double ticks (`' '`/`" "`). Text between brackets is managed like a classic string, but the sequence of characters `${}` is replaced by the expression inside (ex. variable, logic operation).

```ts
var name = 'Slim';
var surname = 'Shady';

// Classic ES5 version
console.log('Hi, my name is ' + name + ' ' + surname + '.');

// Written with template literals
console.log(`Hi, my name is ${name} ${surname}.`);

// Both outputs:
// > Hi, my name is Slim Shady.
```

Also supports multiline strings.

```ts
// Classic ES5 version
console.log(
  'Hi! My name is - what?\n' +
    'My name is - who?\n' +
    'My name is\n' +
    'Slim Shady!'
);

// Written with template literals
console.log(`Hi! My name is - what?
My name is - who?
My name is
Slim Shady!`);

// Both outputs:
// > Hi! My name is - what?
// > My name is - who?
// > My name is
// > Slim Shady!
```

### Constants `let`, `const`

Keyword `const` marks variable as constant (mind-blowing, I know) - it must be assigned value when declared, it can't be changed later during its lifetime. On the other hand, if you want to override a variable, you should use keyword let.

```ts
const a = 10;

try {
  a = 20; // Uncaught SyntaxError: Identifier 'a' has already been declared
} catch (e) {
  console.error(e);
}

console.log(a); // 10
```

If you want to be able to rewrite the value of a variable, use `let` keyword.

```ts
let a = 10;
a = 20;

console.log(a); // 20
```

If you want to use `var`, just don't. There should never be a reason to use `var` in your code. You should always use `const` by default, and if it's not possible and you need to reassign the value of a variable, use `let`.

> It's important to note that `const` / `let` variable is accessible only inside of its [scope](https://developer.mozilla.org/en-US/docs/Glossary/Scope) (unlike `var`).

```ts
if (true) {
  var aVar = 10;
  const aConst = 10;
  let aLet = 10;
}

console.log(aVar); // 10
console.log(aConst); // undefined
console.log(aLet); // undefined
```

### Arrow function `() => x`

It's a more modern variant to using `function`. Main difference is that the arrow functions don't have `this` context which is present if you are writing a classic function.

1. Arrow function returning a number

   ```ts
   function getNumber() {
     return 10;
   }

   // With return statement
   const getNumber = () => {
     return 10;
   };

   // Inline variant
   const getNumber = () => 10;
   ```

1. Arrow function returning array

   ```ts
   function getArray() {
     return [1, 2, 3];
   }

   const getArray = () => [1, 2, 3];
   ```

1. Arrow function returning object

   ```ts
   function getObject() {
     return {
       a: 1
     };
   }

   const getObject = () => ({ a: 1 });
   ```

1. Arrow function with arguments

   ```ts
   function getHigherValue(a, b) {
     if (a > b) {
       return a;
     } else {
       return b;
     }
   }

   const getHigherValue = (a, b) => (a > b ? a : b); // Ternary operator
   ```

### Spread operator `...`

This new syntax allows you to _spread_ values of arrays and objects in places that expect multiple variables. This functionality is easier to understand in the following examples.

1. Passing multiple arguments to function call

   ```ts
   const sum = (a, b, c) => a + b + c;

   const array = [1, 2, 3];

   const value = sum(...array);
   console.log(value); // 6

   // Bonus question: How to create a sum function for N values using a spread operator?
   const sumN = (a, ...rest) => (rest.length > 0 ? a + sumN(...rest) : a);
   ```

1. Joining arrays

   ```ts
   const array1 = [1, 2, 3];
   const array2 = [4, 5, 6];

   const array3 = [...array1, ...array2];
   console.log(array3); // [1, 2, 3, 4, 5, 6]
   ```

1. Cloning and combining objects

   ```ts
   const obj1 = { foo: 'bar', x: 1 };
   const obj2 = { foo: 'baz', y: 2 };

   const clonedObj = { ...obj1 }; // { foo: "bar", x: 1 }
   const mergedObj = { ...obj1, ...obj2 }; // { foo: "baz", x: 1, y: 2 }
   ```

### Destructuring

The destructuring assignment syntax is an expression that makes it possible to unpack values from arrays, or properties from objects into separate variables. Let's see it in practice.

1. Array destructuring

   ```ts
   const [a, b] = [10, 20];

   console.log(a); // 10
   console.log(b); // 20
   ```

1. From function call

   ```ts
   const getAB = () => [10, 20];

   const [a, b] = getAB();

   console.log(a); // 10
   console.log(b); // 20
   ```

   > React's `useState` commonly uses destructuring (`const [foo, setFoo] = useState()`)

1. Object destructuring

   ```ts
   const getObject = () => ({
     a: 10,
     b: {
       c: 20
     }
   });

   const {
     a,
     b: { c }
   } = getObject();

   console.log(a); // 10
   // `b` is not defined
   console.log(c); // 20
   ```

1. Destructuring with spread operator

   ```ts
   const getObject = () => ({
     arr: [0, 1, 2],
     b: 3,
     c: 4
   });

   const {
     arr: [head, ...tail],
     ...rest
   } = getObject();

   // `arr` is not defined
   console.log(head); // 0
   console.log(tail); // [1, 2]
   console.log(rest); // { b: 3, c: 4 }
   ```

### Optional chaining `?.`

This operator allows you to safely try to access nested properties of objects that are possibly undefined, without the need to manually write all the checks. For more information please read the [documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining).

```ts
const foo = {};
const goo = { a: { b: 1 } };

// Without optional chaining, without checks
console.log(foo.a.b); // Uncaught TypeError: Cannot read property 'b' of undefined
console.log(goo.a.b); // 1

// Without optional chaining, with checks
console.log(foo.a && foo.a.b); // undefined
console.log(goo.a && goo.a.b); // 1

// With optional chaining
console.log(foo?.a?.b); // undefined
console.log(goo?.a?.b); // 1
```

### Nullish coalescing `??`

This operator works great together with the optional chaining operator. It replaces previously used || operator which achieved a similar goal but was less safe to use because of false negatives when using falsy values (0, empty string, etc.). For more information please read documentation.

```ts
const foo = {};
const goo = { a: { b: 0 } };

// Without nullish coalescing
console.log(foo?.a?.b || 42); // 42
console.log(goo?.a?.b || 42); // 42 (wrong because 0 is falsy)

// With nullish coalescing
console.log(foo?.a?.b ?? 42); // 42
console.log(goo?.a?.b ?? 42); // 0
```

### Shallow Comparison vs Deep Comparison

Understanding this concept is paramount unless you want to shoot yourself in the foot while working with JS (React).

#### Shallow Comparison

Shallow comparison does check for equality (using `===`). When comparing scalar values (numbers, strings) it compares their values. When comparing objects, it does not compare their's attributes - only their references are compared (e.g. "do they point to the same object in memory?).

Let's consider the following shape of user object

```ts
user = {
  name: "John",
  surname: "Doe"
};
```

**Example 1:**

```ts
const user = this.state.user;
user.name = "Jane";

console.log(user === this.state.user); // true
```

Notice you changed the user's name. Even with this change objects are equal. Their references are the same. Meaning no change and no re-render

**Example 2:**

```ts
const user = clone(this.state.user);
console.log(user === this.state.user); // false
```

Now, without any changes to object properties, they are completely different. By cloning the original object you create a new copy, with a different reference.

And the clone function might look like this (ES6 syntax), using `Object.assign()` method, or the Spread operator

```ts
const clone = obj => Object.assign({}, ...obj);
```

Shallow compare is an efficient way to detect changes. It expects you don't mutate data.

#### Deep Comparison

Deep comparison determines deep equality between two objects, meaning that during the shallow check if the compared properties are objects, a recursive shallow equality check is performed on these nested objects. 

To create a deep copy, one can utilize `structuredClone` [link](https://developer.mozilla.org/en-US/docs/Web/API/structuredClone) function which is part of browser api or `deepClone` function from [lodash library](https://www.geeksforgeeks.org/lodash-_-clonedeep-method/) or `JSON.stringify/parse` methods (which, however, only works with Number and String and Object literal without function or Symbol properties).

### Functional approach

Lately, functional programming-inspired patterns are finding their way into traditionally imperative languages. JavaScript is no different and it provides many functions that allow you to write functional-like code. Before you decide to use these functions there are few thing to keep in mind:

**Pros**

- cleaner and shorter code
- named functions better describe the functionality
- no side effects ([immutability](https://www.geeksforgeeks.org/why-is-immutability-so-important-in-javascript/))

**Cons**

- harder to understand/write if you are not familiar with the functions
- harder to debug individual steps

Now let's go over few useful functions that help you write cleaner and shorter code:

```ts
// Baseline object used in examples
const response = {
  paging: { page: 0, pageSize: 25 },
  content: [
    { entry: { name: 'foo', size: 2 } },
    { entry: { name: 'goo', size: 14 } },
    { entry: { name: 'bar', size: 8 } }
  ]
};
```

1. [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) - applies given function on each element and replaces it with the returned value

   ```ts
   // Transform data from response for easier use
   const items = response.content.map(c => c.entry);
   console.log(names); // [{ name: 'foo', size: 2 }, { name: 'goo', size: 14 }, { name: 'bar', size: 8 }]
   ```

1. [join](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join) - joins items in array with a given separator, returning a single string

   ```ts
   // Get comma-separated list of names
   const names = items.map(item => item.name).join(', ');
   console.log(names); // 'foo, goo, bar'
   ```

1. [filter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter) - returns only items that satisfy given condition

   ```ts
   // Get all small entries
   const smallEntries = items.filter(item => item.size < 10);
   console.log(smallEntries); // [{ name: 'foo', size: 2 }, { name: 'bar', size: 8 }]
   ```

1. [some](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some) - returns true if **any of** the items return true for given condition

   ```ts
   // Check if there is a large item
   const hasLarge = items.some(item => item.size >= 10);
   console.log(hasLarge); // true
   ```

1. [every](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every) - returns true if **all of** the items return true for given condition

   ```ts
   // Check if all items are large
   const allLarge = items.every(item => item.size >= 10);
   console.log(allLarge); // false
   ```

   > `every` stops iterating over the values as soon as the first falsy value is returned, therefore it doesn't have to run the provided function against all elements. `some` on the other hand stops iterating as soon as the first truthy value is returned. You can use this to optimize your code.

1. [reduce](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce) - accepts initial value and then iterates over all elements, providing previous value and current item and uses returned value as the new previous value for next iteration

   ```ts
   // Get the sum of all sizes
   const sizeSum = items.reduce((sum, item) => sum + item.size, 0);
   console.log(sizeSum); // 24

   // Create object from array
   const sizes = items.reduce(
     (prev, item) => ({ ...prev, [item.name]: item.size }),
     {} // Start with empty object as initial value
   );
   console.log(sizes); // { foo: 2, goo: 14, bar: 8 }
   ```
