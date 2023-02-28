## Introduction

TypeScript is a programming language, a strict syntactical superset of JavaScript that transpiles into plain JavaScript and adds optional static typing to the language.

The language itself is developed and maintained by Microsoft. TypeScript was first published in October 2012, after two years of internal development at Microsoft.

TypeScript can be used for developing JavaScript applications for both client-side and server-side applications as well.
The two most used options for transpiling TypeScript into JavaScript are the default TypeScript checker (tsc) or Babel compiler can be invoked for the process of conversion.

TypeScript adds many features to JavaScript including:

- Type annotations and compile-time type checking
- Type inference
- Type erasure
- Interfaces
- Enumerated types
- Generics
- Namespaces
- Tuples

## Reasons to use TypeScript

### Bug prevention

Saying this, of course, TypeScript will not make your software bug free, but it can prevent a lot of type-related errors by providing static checks.

[Top 10 JavaScript errors from 1000+ projects](https://rollbar.com/blog/top-10-javascript-errors-from-1000-projects-and-how-to-avoid-them/):

- Uncaught TypeError: Cannot read property
- TypeError: 'undefined' is not an object (evaluating
- TypeError: null is not an object (evaluating
- (unknown): Script error
- TypeError: Object doesn't support property
- TypeError: 'undefined' is not a function
- Uncaught RangeError
- TypeError: Cannot read property 'length'
- Uncaught TypeError: Cannot set property
- ReferenceError: event is not defined

Most of the presented errors are about mixing up your types, accessing wrong/non-existent variables or object properties, calling 'undefined' function, etc.

All these errors could be prevented by using TypeScript as its safe typed strictness warns us about the possibility of running into an error.

### Better developer experience

Often, when writing an application in JavaScript, you might wonder "what arguments this function accepts?", "what fields are in that object?" or "what properties this component should have?". These things can slow your development process down a lot, especially while working with new packages and libraries. You have to go through multiple files to find where the values come from sometimes. With TypeScript integration in your IDE, these problems are the past.

<center>

![Intellisense](./assets/intellisense.png)

</center>

TypeScript can also save you time because instead of having to look up the documentation of libraries, TypeScript can suggest to you all the available options, e.g. properties in components of functions/classes, and often comes with partial or complete documentation comments right in the library typings.

<center>

![Intellisense for external libraries](./assets/intellisense2.png)

</center>

### Code quality

Defining data structures in the beginning, using types and interfaces, forces you to think about your app's data structure from the start and make better design decisions.

### Easy to start and adopt

If you want to use TypeScript, it's very easy to get started with it. Are you developing an application that's already written in plain JavaScript? You can introduce TypeScript to your existing project incrementally because it also compiles `.js` files. No need to rewrite your whole codebase at once. You can do it step by step.

### Community/Popularity

At this point, TypeScript is starting to take the majority share of all newly written JavaScript code. Unlike a few years ago, many libraries are either written directly in TypesScript or come with their own typings as well.

<center>

![State of JavaScript flavors](https://assets.devographics.com/captures/js2022/en-US/js_ts_balance.png)
Source: [_stateofjs.com_](https://2022.stateofjs.com/en-US/usage/#js_ts_balance)

</center>

### `tsconfig.json` file

It's a file that specifies the `tsc` (TypeScript compiler) options and the scope of the project file structure.

```ts
{
  // all the tsc options
  "compilerOptions": {
    // What version of JavaScript to transpile your TS code to
    "target": "es5",
    // What (newer) features from TypeScript do you want to use
    "lib": ["dom", "dom.iterable", "esnext"],
    // How to interpret jsx files
    "jsx": "react-jsx",
    // Lets you set a base directory to resolve non-absolute module names
    "baseUrl": "./src",
    // Allows .js files in the project
    "allowJs": true,
    // ...
  },
  // Another configuration file to inherit from
  "extends": "./configs/base",
  // Which folders/files are part of the project and will be compiled
  "include": ["src/**/*", "tests/**/*"],
  // ...
}
```

## Fundamentals

The type system represents the different types of values supported by the language. It checks the validity of the supplied values before they are stored or manipulated by the application. This ensures that the code behaves as expected.

```ts
let isDone: boolean = false; // Boolean
let age: number = 22; // Number
let color: string = 'blue'; // String
let array: number[]; // Array of numbers
let tuple: [string, number] = ['hello', 10]; // Tuple
let data: any; // Any
let u: undefined = undefined; // Undefined
let n: null = null; // Null
let notSure: unknown = 4; // Unknown
notSure = 'maybe a string instead';

const sayHello = (): void => {
  console.log('Hello :)');
}; // Function
```

## The `any` type

The `any` data type is the supertype of all types in TypeScript. It denotes a dynamic type. Using the `any` type is equivalent to opting out of type-checking a variable. It is not advised to use this type if possible.

```ts
let value: any;

value = true; // OK
value = 42; // OK
value = 'Hello World'; // OK
value = []; // OK
value = {}; // OK

value.foo.bar; // OK
value.trim(); // OK
```

## The `unknown` type

TypeScript 3.0 introduced a new unknown type which is the type-safe counterpart of the `any` type.
The main difference between `unknown` and `any` is that `unknown` is much less permissive than `any`: we have to do some form of checking before performing most operations on values of type `unknown`, whereas we don't have to do any checks before performing operations on values of type `any`.

```ts
let value: unknown;

let value1: unknown = value; // OK
let value2: any = value; // OK
let value3: boolean = value; // Error
let value4: number = value; // Error
let value5: string = value; // Error

value.foo.bar; // Error
value.trim(); // Error
value(); // Error
```

## Built-in types

The following table shows all the build-in TypeScript types:

| Data type | Keyword     | Description                                                                                              |
| --------- | ----------- | -------------------------------------------------------------------------------------------------------- |
| Number    | `number`    | Double precision 64-bit floating point values. It can be used to represent both, integers and fractions. |
| String    | `string`    | Represents a sequence of Unicode characters.                                                             |
| Boolean   | `boolean`   | Represents logical values, true and false.                                                               |
| Void      | `void`      | Used on function return types to represent non-returning functions.                                      |
| Null      | `null`      | Represents an intentional absence of an object value.                                                    |
| Undefined | `undefined` | Denotes value given to all uninitialized variables                                                       |

The `null` and the `undefined` types are often a source of confusion. At first, they may seem to do the same thing but the difference is in their meaning. Undefined is used when a value was not yet defined and has **no value** (that's why e.g. accessing a non-existing property of an object returns undefined), while null is used to specify that this property exists (was defined) and it specifically has a **null (empty) value**.

## Arrays

An array is a homogenous collection of values. To simplify, an array is a collection of values of the same data type. It is a user-defined type.

Here are examples of an array of numbers and an array of strings:

```ts
let list: number[] = [1, 2, 3];
let list: string[] = ['one', 'two', 'three'];
```

## Tuples

Sometimes there might be a need to store a collection of values of varied types. Arrays will not serve this purpose. TypeScript gives us a data type called a tuple that helps to achieve such a purpose.

It represents a heterogeneous collection of values. In other words, tuples enable storing multiple fields of different types.

```ts
// Declare a tuple type
let x: [string, number];
// Initialize it
x = ['hello', 10]; // OK
// Initialize it incorrectly
x = [10, 'hello']; // Error
// Type 'number' is not assignable to type 'string'.
// Type 'string' is not assignable to type 'number'.

// Labeled tuple, new in TypeScript 4.0
let y: [a: string, b: number];
```

## Enums

Enums are one of the few features TypeScript has which emit JavaScript code on a build. Enums allow developers to define a set of named constants. TypeScript provides both numeric and string-based enums.

```ts
// Numeric enums
enum Direction {
  Up = 1, // "= 1" is optional, all other members will auto-increment
  Down,
  Left,
  Right
}

// String enums
enum Direction {
  Up = 'UP',
  Down = 'DOWN',
  Left = 'LEFT',
  Right = 'RIGHT'
}
```

## Type casting

Sometimes you will need to explicitly change the types yourself. You can do that with the `as` operator. Most often, you'll need to typecast whenever you are working with `unknown` and `any` values (like the result of `JSON.stringify` or when `catch`ing errors), or when you want to narrow down a type that you are pretty sure about, but TypeScript is not. Type casting has no runtime impact and is used purely by the compiler.

```ts
try {
  const parsed = JSON.parse({ foo: 'goo' }) as { foo: string };
} catch (e) {
  alert((e as { message?: string })?.message ?? 'Unknown error occurred');
}
```

While TypeScript lets you override types manually with the `as` operator, these type casts are still type checked. If you try to directly cast two unrelated types you get a type error (this check can be avoided by casting to `unknown`).

```ts
const foo = 1;
foo as string; // Error
foo as unknown as string; // OK
```

Type casts are a way to tell the compiler "Trust me, I know what I'm doing" so try to use them sparingly.

## Interfaces

Interfaces, just like in other languages, define the shape of an object in terms of its properties and methods. They do not contain any implementation and are completely removed during runtime. You can use them with `implements` keyword in class declarations and expand them using the `extends` keyword.

```ts
interface Entity {
  id: number;
  name: string;
}

interface DatedEntity extends Entity {
  created: Date;
  updated?: Date;
  deleted?: Date;
}

class Course implements Entity {
  id: number;
  name: string;
  code: string;
  constructor(id: number, name: string, code: string) {
    this.id = id;
    this.name = name;
    this.code = code;
  }
}

const log = (obj: Entity) => console.log(obj.name);

log(new Course(1, 'Modern Development of User Interfaces', 'PV247'));
```

Interfaces also support a feature called declaration merging. Each time you declare an already existing interface, this new declaration will be merged with the existing one. This is often used together with module augmentation to extend customizable library types. For example, `@mui` library uses this to allow developers to override the default breakpoints defined in the theme object.

```ts
declare module '@mui/material/styles' {
  interface BreakpointOverrides {
    xs: false; // removes the `xs` breakpoint
    sm: false;
    md: false;
    lg: false;
    xl: false;
    mobile: true; // adds the `mobile` breakpoint
    tablet: true;
    laptop: true;
    desktop: true;
  }
}
```

### Optional properties

You can mark the properties of an object as optional with a postfix `?`.

```ts
interface LabeledValue {
  label: string;
  size?: number; // Optional property
}
const printLabel = (obj: LabeledValue) => console.log(obj.label);

// OK
printLabel({ size: 10, label: 'Size 10 Object' });

// OK, 'size' property is optional
printLabel({ label: 'Size Optional Object' });

// Error, "Property 'label' is missing in type"
printLabel({ size: 5 });
```

### Readonly properties

You can also mark properties `readonly` which will disallow assigning new values to them. Keep in mind though that the object itself won't become immutable, it only won't be able to be re-assigned a new value.

```ts
type Foo = {
  readonly value: Set<number>;
};

const foo: Foo = { value: new Set([1, 2, 3]) };

foo.value = new Set([4, 5, 6]); // Cannot assign to 'value' because it is a read-only property.
foo.value.add(4); // OK - mutates the value
```

## Functions

Functions are the basic building blocks of any JavaScript application. TypeScript functions can be created by using both named functions or arrow functions. This allows you to choose the most appropriate approach for your application, whether you're building a list of functions in an API or a one-off function to hand off to another function.

```ts
// Named function
function myAdd(x: number, y: number): number {
  return x + y;
}

// Anonymous function
let myAdd = function (x: number, y: number): number {
  return x + y;
};

// Arrow function
let myAdd = (x: number, y: number): number => x + y;
```

### Inferring types

It's often best to let TypeScript infer the types automatically. Usually, you don't need to write return types since they can be inferred from the usage, the only exceptions are edge cases where you might want to narrow down the return type manually or keep a generic return type.

You can also explicitly define and provide a function type to a variable. This will then allow you to also skip explicitly typing the function arguments.

```ts
type MyFunc = (lhs: number, rhs: number) => number;
let myAdd: MyFunc = (x, y) => x + y;
```

### Optional parameters

In JavaScript, every parameter is optional, and users may leave them out as they see fit. When they do, the value is undefined.

In TypeScript, every parameter is assumed to be required by the function. This doesn't mean that it can't be given null or undefined, but rather, when the function is called, the compiler will check that the user has provided a value for each parameter. The compiler also assumes that these parameters are the only parameters that will be passed to the function.

To provide optional parameters in TypeScript, add a `?` suffix to the parameter name we want to be optional.

```ts
const buildName = (firstName: string, lastName?: string) => {
  if (lastName) return `${firstName} ${lastName}`;
  return firstName;
};

// OK, `lastName` is optional
let result1 = buildName('Bob');
// Error, too many parameters
let result2 = buildName('Bob', 'Adams', 'Sr.');
// OK, all parameters provided
let result3 = buildName('Bob', 'Adams');
```

### Default parameters

We can also set a value that a parameter will have if the user does not provide one, or if the user passes undefined in its place. These are called default-initialized parameters.

```ts
const buildName = (firstName: string, lastName = 'Smith') => {
  return `${firstName} ${lastName}`;
};

// Works correctly now, returns "Bob Smith"
let result1 = buildName('Bob');
// Still works, returns "Bob Smith"
let result2 = buildName('Bob', undefined);
// Error, too many parameters
let result3 = buildName('Bob', 'Adams', 'Sr.');
// Works, returns "Bob Adams"
let result4 = buildName('Bob', 'Adams');
```

> Notice that when providing default value we don't need to also explicitly specify the argument type since it is inferred from the value.

### Rest parameter

To allow function to accept unspecified number of parameters we can use a rest parameter. It always must have an array type and be the last parameter of the function and use a `...` prefix before the parameter name.

```
const getFirstBigger = (val: number, ...args: number[]) => args.find(v => val < v);
getFirstBigger(29, 21, 1, 9, 16, 38, 11);
```

## Deriving types

Since TypeScript is free from runtime restrictions of type declarations other statically typed languages need to follow, we get many powerful tools that can derive new types from existing ones, creating strong dependencies between them. This can lead to a more robust code base, resistant to refactoring-related bugs.

## Union types

A union type describes a value that can be one of several types. We use the bitwise OR operator `|` to separate each type, so `number | string | boolean` is the type of a value that can be a number, a string, or a boolean.

```ts
/**
 * Function takes a string and adds 'padding' to the left.
 * If 'padding' is a string, then 'padding' is appended to the left side.
 * If 'padding' is a number, then that number of spaces is added to the left side.
 */
const padLeft = (value: string, padding: string | number) => {
  if (typeof padding === 'number') {
    return Array(padding + 1).join(' ') + value;
  }
  if (typeof padding === 'string') {
    return padding + value;
  }
  throw new Error(`Expected string or number, got '${padding}'.`);
};

padLeft('Hello world', 4); // returns "    Hello world"
```

## Intersection types

Intersection types are closely related to union types, but they are used very differently. An intersection type combines multiple types into one. This allows you to add together existing types to get a single type that has all the properties you need. We use the bitwise AND operator `&` to intersect the types.

```ts
type Student = {
  id: string;
  age: number;
};

type Worker = {
  companyId: string;
};

type Person = Student & Worker;

let x: Person;
x.age = 5;
x.companyId = 'CID5241';
x.id = 'ID3241';
```

## Literal types

Instead of using general types such as `string`, `number`, and `boolean` we can narrow them down to exact values with literal types. Using literal types lets TypeScript know we only want to allow that exact values for a given variable.

```ts
// `variant`'s type is a union of three string literal types
type Button = {
  variant: 'outlined' | 'contained' | 'text';
  size: 8 | 16;
};
```

Related to literal type is also the usage of `const` and `let` when declaring variables. Since the value of a variable declared with the `const` keyword can't be changed later, TypeScript automatically narrows its type to a literal.

```ts
const foo = 'Hello'; // type: 'Hello'
let goo = 'World'; // type: string
```

We can also use a special `as const` typecast to tell TypeScript that the type should be narrowed down. Apart from narrowing literal types where possible, this cast also narrows down arrays to tuples.

```ts
const foo = {
  a: 'hello',
  b: [1, true]
} as const;
//{
//    readonly a: "hello";
//    readonly b: readonly [1, true];
//}

const goo = {
  a: 'hello',
  b: [1, true]
};
//{
//    a: string;
//    b: (number | boolean)[];
//}
```

## Discriminating unions

By creating a union of types that share one property that has different non-overlapping type in each of them, we can create a discriminating union. Accessing this shared property can then be used to narrow down the type of this union to the specific union member keeping strict type checking.

The following example is from a data validation library Zod where a discriminating union is used for a return type of `safeParse` function.

```ts
declare function safeParse<T>(
  data: unknown
): { success: true; data: T } | { success: false; error: unknown };

const result = safeParse('foo');
if (result.success) {
  console.log(result.data);
} else {
  alert(result.error);
}
```

When using a discriminating union, to access attributes that are not common between the types you first need to check the value of the discriminating property. Based on its value, TypeScript then automatically narrows the type.

```ts
type Loading = { status: 'loading' };
type Success = { status: 'success'; data: [] };
type Response = Loading | Success;

const logger = (response: Response) => {
  // Error: Property 'data' doesn't exist on type 'Loading'
  console.log(response.data);

  if (response.status === 'success') {
    // OK
    console.log(response.data);
  }
};
```

## Type index access `[]`

Another way to create derived types is to derive them from properties of existing object types using the index access operator `[]`. Just like you would read the properties of an object, you can also read property types from an object type.

```ts
type Address = {
  street: {
    name: string;
    no: number;
  };
};

type Street = Address['street']; // { name: string; no: number }
```

Instead of using literal types to access specific properties, you can also use more general types to derive more complex types.

```ts
type Entries = Date[];
type Entry = Entries[number]; // Date

type LanguagesTuple = ['en', 'cz', 'sk'];
type Language = LanguagesTuple[number]; // 'en' | 'cz' | 'sk'
```

## Generics

In languages like C# and Java, one of the main tools in the toolbox for creating reusable components is generics, that is, creating a component that can work over a variety of types rather than a single one. This allows users to consume these components and use their own types.

For example, the identity function is a function that will return back whatever is passed in:

```ts
const identity = <T>(arg: T): T => arg;

// Explicitly set 'T' to be a string as one of the arguments to the function call
let output = identity<string>('myString');
// output: string

// Type of 'T' is automatically inferred based on the type of argument passed
let output = identity('myString');
// output: string
```

We've now added a type variable `T` to the identity function. This `T` allows us to capture the type the user provides (e.g. `number`) so that we can use that information later. Here, we use `T` again as the return type.

## Utility types

TypeScript provides several utility types to facilitate common type transformations. We will demonstrate how to use them on following type.

```ts
type Student = {
  uco: string;
  firstName: string;
  middleName?: string;
  lastName: string;
  semester?: number;
  credits: number;
};
```

### `Partial<T>` and `Required<T>`

Can be used to make all properties of a given object required/optional.

#### `Partial<Student>`

![Partial example](./assets/tsPartial.png)

#### `Required<Student>`

![Required example](./assets/tsRequired.png)

### `Record<Keys, Type>`

Defines a dictionary-like object with keys `Keys` and values of type `Type`.

```ts
type Dictionary = Record<string, unknown>;
const dictionary: Dictionary = {
  foo: 'hi',
  goo: 2,
  bar: null
};
```

A more useful use case is to use a union of string literal types as keys. You can also get keys of any object with the special operator `keyof`.

#### `Record<keyof Student, boolean>`

![Record example](./assets/tsRecord.png)

### `Pick<Type, Keys>` and `Omit<Type, Keys>`

With these two types, you can get rid of properties that you don't need. Either keep only selected ones with `Pick` or remove unwanted ones with `Omit`.

```ts
type Student = {
  id: string;
  firstName: string;
  lastName: string;
  study: string;
  semester: string;
  address: string;
};

type Person = Omit<Student, 'study' | 'semester'>;
type Redacted = Pick<Student, 'id' | 'semester' | 'study'>;
```

#### `Pick<Student, 'firstName' | 'lastName'>`

![Pick example](./assets/tsPick.png)

#### `Omit<Student, 'semester' | 'credits'>`

![Omit example](./assets/tsOmit.png)

## Advanced types

On top of the types we've mentioned here, there are many more advanced types you can learn about. There are [more utility types](https://www.typescriptlang.org/docs/handbook/utility-types.html), [mapped types](https://www.typescriptlang.org/docs/handbook/2/mapped-types.html) or [conditional types](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html) to mention few. There are also many concepts we haven't gone too deep into like [narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) or [type guards](https://www.typescriptlang.org/docs/handbook/advanced-types.html#type-guards-and-differentiating-types). There is much to learn about TypeScript in order to fully utilize it.

## Working with Third-Party Types

As many solutions for the problems you are dealing with while developing an application are already dealt with, we tend to use third-party solutions in the form of libraries. One of the problems you can and will run into, is using a third party library written in JavaScript that does not have necessary typings to use in your TypeScript codebase.

There are two ways of dealing with this problem:

1. Importing typings from **@types/<<library_name>>** (project DefinitelyTyped)

   **DefinitelyTyped** is a massive GitHub repository that stores types for many JavaScript libraries. These types are published to the npm namespace _@types_, e.g. _@types/react_ or _@types/styled-components_.

1. Creating our own types is pretty easy in TypeScript. By default, TypeScript will automatically pick up any type definitions that are inside the _@types_ directory in _node_modules_, as well as any `*.d.ts` files. You can create a `index.d.ts` file wherever you want in your project, and TypeScript will use it.
