# Component lifecycle, state & other hooks

In this lesson, we will cover the topic of interactivity in our application. Until now, we have implemented mostly static components that failed to change the UI dynamically based on external or internal events. A modern web application implemented with React benefits precisely from being able to respond quickly to user input. First, we'll look at the basic concept of the component lifecycle, discuss hooks and their usage rules, take a detailed look at defining and updating state, and look at the most used hooks you're very likely to encounter in practice. Some of them are also used to optimize application performance. Finally, we will show how to create a custom hook.

## Component lifecycle

A component goes through its lifecycle from when it is first rendered to the screen. A component has to go through its lifecycle in practically two cases:

- the initial render
- when the state of the component or its parent changes

The lifecycle of a component consists of three phases:

1. **Trigger** - when the state or props of the component changes
2. **Render** - when the `render` method is called.
3. **Commit** - when the DOM is changed

The trigger is just triggered by a change of state or props. The render phase in React is meant by calling the component function. This call should be "pure" - i.e., it should not change the application state. If the component that is currently executing renders other components, these components are also called. If this is the initial render, React creates all DOM elements such as `<h1>`, `<section>,` etc. If it is a state change, React compares the old and new states and modifies the DOM based on that.

At the commit stage, what needs to be changed in the DOM is already clear. If it is an initial render, all elements are added using the DOM API, specifically `appendChild().` If it is a state change, React has figured out in the Render phase what specific elements need to be changed and makes those changes in the commit phase.

![lecture4-clock-code](https://github.com/FI-PV247/materials/assets/72815195/d07303c7-f7b6-4206-8f19-995bf2d5f058)

The `Clock` component accepts `time` as its property. Consider that this property changes every second, so the `Clock` component is rendered every second over and over again. In the DOM itself, only the value of the text in `<h1>` changes each time, `<input>` remains unchanged by the state or property of the `Clock` component. Therefore, the input remains the same all the time. This example shows us that React can only effectively update the parts of the DOM that have changed.

## Hooks

> Hooks are specials functions that are only available while React is rendering. They let you "hook into" different React features.

There are a few rules we must follow when using hooks:

- **Can only be called at the top of your component** - So you can't call conditionals, loops, or other nested functions. To reduce bugs, there is a convention that all hooks start with the word `use.`

- **Cannot be called from a regular function** - That is, cannot be called from a regular function that is not a component or other hook.

![lecture4-invalid-use-hook](https://github.com/FI-PV247/materials/assets/72815195/9350d025-8449-4889-beb4-b1c70f41dd79)

> In the example, this is a bad use of hook. The eslint rule can already point out this case - React Hook "usePerson" is called conditionally. React Hooks must be called in the exact same order in every component render.

## Hooks and SSR

Although we have yet to talk about Nextjs, it's important to mention that hooks cannot be called in server code. In Nextjs, all components are rendered exclusively on the server by default, preventing the use of any hooks solely intended to enable client-side interactivity. If we want to specify in Nextjs that a component be rendered client-side, we need to use the "use client" directive on the first line in the file. We will learn more details about Nextjs in the following lessons.

![lecture4-use-client](https://github.com/FI-PV247/materials/assets/72815195/785915c6-633d-4d46-b98a-71f985a5083b)

## State

Without the hook, we wouldn't be able to dynamically change the UI and maintain the component's state in React.

![lecture4-naive-state](https://github.com/FI-PV247/materials/assets/72815195/8cfb557c-108d-4167-a277-b896509253e0)

> This updates the local variable `name.` Between re-renders, local variables are not kept. In addition, changing a local variable does not trigger a re-render of the component. If we want to display the new state each time the component changes state, we must use the `useState` hook.

![lecture4-state-simple](https://github.com/FI-PV247/materials/assets/72815195/c85ec341-111e-4a00-bd54-22155ac97c1a)

The function (hook) `useState` result returns a pair - value and state setter. A naming convention is introduced. The setter always starts with the word `set.` In this case, we have named our state `name,` so the state setter will be `setName.` At the same time, it is customary to use destructuring so that we can access the value and setter directly.

### How updating works

The initial component render takes the passed default value and creates a new state. This state is stored in memory, creating a new state whenever the component is changed. This new state is compared to the previous one; if it differs, the component is re-rendered. It is important to note that React does not update the state immediately after the setter is called but only after the entire function in which the setter is called has been completed.

Let's use an example where we have a `Counter` component with a button that increments the value by 1. This example will show us how React behaves when the state changes.

![lecture4-counter-1](https://github.com/FI-PV247/materials/assets/72815195/c86bf8d7-06be-41df-94f2-833f72d9ed79)

The component sets the initial value of the state to 0. Each time the button is clicked, the value is incremented by 1. The screen immediately displays the new value.

Let's take a slightly more complex example where we want to increment by one and then by 2.

![lecture4-counter-2](https://github.com/FI-PV247/materials/assets/72815195/b6068821-f470-4f00-b40e-4694777d87f5)

> This example won't work and is the wrong way to update the state. React works on the principle that it has some counter state defined in the rendering phase and creates local variables or functions with that state. After the initial state is set, the `Counter` component will look like this:

```tsx
function Counter() {
  const [0, setCount] = useState(0);

  const onAddOneClick = () => {
    setCount(0 + 1);
  };

  const onAddTwoClick = () => {
    onAddOneClick();
    onAddOneClick();
  };

  return (
    ...
  );
}
```

And let's keep only `onAddTwoClick` for even more simplicity:

```tsx
function Counter() {
  const [0, setCount] = useState(0);

  const onAddTwoClick = () => {
    setCount(0 + 1);
    setCount(0 + 1);
  };

  return (
    ...
  );
}
```

As we can see, the same function is called twice with the same parameter, i.e., 1. So the result will be the same as if we called it only once. React does not set a state immediately after the first call to the setter function but waits for the function to complete (unless it is an asynchronous function).

Typically, erroneous code also looks something like this:

![lecture4-double-counter](https://github.com/FI-PV247/materials/assets/72815195/ac12f679-658f-43f3-ac27-779d0d907887)

> We added a second state that serves as a bool flag whether to add two or one. This is the same principle as in the previous example, and the result will be the same and, therefore, wrong.

To fix the code, we have two options:

- First, decide how much we need to add and then call the state setter.
- Use the callback function to give us the current state and update the state based on that.

The first option would look like this:

![lecture4-double-count-fix-v1](https://github.com/FI-PV247/materials/assets/72815195/e14da205-377a-4cd2-a451-d6337e065c02)

The second option is to use the callback function as a parameter of the state setter. If we look at the definition of the `setCount` function, we see that we can either pass the value directly or pass a function whose parameter is the current state and return the new state.

![lecture4-double-count-fix-v2](https://github.com/FI-PV247/materials/assets/72815195/679c7889-4af6-4786-9505-281836282535)

> The `currentCount` parameter will always be the most recent set value, even within the same function. React will still not rerender after each such setter function call.

This behavior is called **batching**, making React applications very fast. It also takes away the so-called half states, where the user would see an incomplete state because the function in which the setter was called has not yet finished.

### State is private

Each component instance manages its own state; it does not share it with anyone. For example, we can have two instances of the `Counter` component on our page.

![lecture4-private-state](https://github.com/FI-PV247/materials/assets/72815195/67db45f4-4dac-4a4e-b26b-4a63ee434b15)

**What would we need to do to make both counter components share the same state?**

We would have to move the state to the nearest common parent in the component tree. In our case, this is the "Page" component. This approach is called "lifting state up".

![lecture4-lifting-state-up](https://github.com/FI-PV247/materials/assets/72815195/3122251e-96f5-4909-9a80-b53604689b18)

### Working with objects in state

If we need to maintain a more complex state structure, we must use objects. And in many cases, that's a good idea. If we have multiple elements on the screen whose state is connected, it's better to have all of those states in one object.

**Mutability**

Basic (primitive) types in JS are immutable. What does it mean? For example, if we have a number 5 and assign it to another variable, a new instance of 5 is created. So, in the same way, when setting a state, if we have `const [x, setX] = useState(0)` and somewhere in the code, we call the setter `setX(5)`, a new instance of the number 5 is created. The primitive types include numbers, strings, booleans, undefined, and null.

On the other hand, objects and arrays are mutable. If we have an object and assign it to another variable, a new instance of the object is not created, only a reference to it. This means that if we change a value in an object, it will change wherever that object is referenced.

In the context of a state, let's have `const [person, setPerson] = useState({ name: "John" })`. Technically, it is possible to modify `name` directly:

```ts
person.name = 'Jane';
```

However, when we work with an object as a state, it is necessary to look at it as an immutable structure. If we want to change the value of an object in a state, we must again use the state setter and create a new instance of the object.

```ts
setPerson({ name: 'Jane' });
```

Modifying the object is technically no problem. The important thing is to treat the object correctly when modifying the state. The following two codes are equivalent, with the latter being the preferred method.

![lecture4-state-object](https://github.com/FI-PV247/materials/assets/72815195/26f60700-a07b-4031-9740-fcc461fb4887)

When we use an object in a state, it is common that the object does not contain only one key, like our example with `person.` Often, however, we will want to update only part of the values in our object, in which case we need to assign all the other values that remain unchanged to the new object instance.

![lecture4-state-object-copy-old-fields](https://github.com/FI-PV247/materials/assets/72815195/b8329066-2aff-4694-945b-7460d4172c64)

Such a function can be made original for all keys that the object can contain.

![lecture4-object-state-original-handler](https://github.com/FI-PV247/materials/assets/72815195/3fde13af-79b9-49e4-81be-c138d657bacb)

If the situation requires that we work with more complex types and we want to ensure that the `onChange` function is called with the correct parameters, i.e., key-value pairs that are type correct, we can type the function as follows:

![lecture4-object-state-handler-typed](https://github.com/FI-PV247/materials/assets/72815195/e18204c1-4676-4757-bef1-07f17c3fb950)

A similar principle must be applied when updating an object that contains nested objects or arrays. In this case, we must ensure that all nested objects and fields are new instances.

![lecture4-nested-object-state](https://github.com/FI-PV247/materials/assets/72815195/10aa122c-502d-402b-bd53-5fc7f2c20147)

### Working with arrays in state

The use of a value sheet is also common in the component state. It is usually a list of items that can be added, deleted, or edited. In React, you must look at the list as an immutable structure. If we want to modify a list, we need to create a new instance of the list.

A list has several methods defined in JS, some modifying existing fields and some creating new fields.

Here's a list of methods that are best avoided when working with the state:

- `push` - adds a new element to the end of the array
- `pop` - removes the last element of the array
- `shift` - removes the first element of the array
- `unshift` - adds a new element to the beginning of the array
- `splice` - modifies the array based on the index
- `sort` - sorts the array
- `reverse` - reverses the order of elements in the array

List of methods that create a new array:

- `concat` - connects an array
- `slice` - creates a new array based on indexes
- `map` - creates a new array based on element transformation
- `filter` - creates a new array based on element filtering

Below we have an example of working with an array, where we have defined the `people` state and the functions for adding a new person and editing a person based on id.

![lecture4-working-with-array](https://github.com/FI-PV247/materials/assets/72815195/2b3e7b30-904b-4ec3-b85e-49a0dd6e74ba)

### How to choose the ideal state structure

There are some basic principles to follow when working with a state in a React component. Some of these rules are:

- **Related states should be together** - If we often need to update two states simultaneously, it is better to put the data into one.

- **Avoid redundant state** - If we can compute something from the props or an existing state of the component, it is neither necessary nor advisable to store it in the state.

- **Reduce duplication** - If two states repeat the same information, it is hard to maintain synchronization between them.

- **Avoid deeply nested state** - Multiple nested structures become opaque for updates and reads.

- **Avoid impossible states** - If you have two related states that could contradict each other, it is better to have them in one state.

  - Typical examples are two states - `isSedning` and `isSent,` or `isError` and `isSuccess.` Impossible state could be `isSuccess == true` && `isError == true`. In this case, it is better to have a single `status` with a value of `sending,` `sent,` `error`, or `success.` If we still want to have the naming convention `isError`, etc, we can create derived variables, not states:

  - ![lecture4-derived-state](https://github.com/FI-PV247/materials/assets/72815195/847dddb5-39b0-4fb8-880c-c5f3d09f5a27)

### Advanced state structure with useReducer

If you have a more complex state structure consisting of related values, it is advisable to use `useReducer`. The `useReducer` is a hook that allows us to work with more complex states and update them. It is useful to use `useReducer` when we have more complex logic that updates the state based on some action.

In the example, we see the `useReducer` hook, which accepts as its first parameter a function that decides what should happen to the state based on what action. The second parameter is the initial state.

![lecture4-reducer](https://github.com/FI-PV247/materials/assets/72815195/0c0542c5-2583-4a87-b4b1-c46d37f1957f)

## Custom hooks

A custom hook is a function that starts with the word `use` and that may contain other hooks. Custom hooks are useful for sharing logic between components. If we have some logic that is repeated in several components, it is useful to extract that logic into a custom hook.

For example, let's show a custom hook that creates a state. We extracted this hook because we need to calculate the initial value of the state in a more complex way, which should no longer be the responsibility of the component that uses this hook. We also need to use this hook in multiple components. We define the custom hook as a standard function or as an arrow function. We will use the `useStatus` function from one of the previous examples:

![lecture4-custom-hook](https://github.com/FI-PV247/materials/assets/72815195/80fdae76-d811-4196-8b70-5af21b713d95)

If we wanted to keep the same return type format as the `useState` hook, we would run into a problem with the typescript:

![lecture4-status-state](https://github.com/FI-PV247/materials/assets/72815195/c8daf719-2d35-4e1e-9ed9-56c73e62a7ae)

> `status` is not only of type `Status.` Typescript derives the return type of the `useStateStatus` function so that it is an array of either setters or statuses.

If we want typescript to derive the return type as `StatusState,` we must use the `as const` directive:

![lecture4-status-state-typed](https://github.com/FI-PV247/materials/assets/72815195/bc8bd154-9f4c-481d-9469-ebdb43579e4f)

Custom hooks can contain any other built-in hooks or our own, and it's a standard way of extracting logic away from a component.

## useEffect

A hook that allows you to perform side effects, which can be operations to retrieve data from an API or other storage or I/O. As developers, we specify at what point the effect should be executed using a dependency array, where we specify the variables that, when changed, will execute the effect. If the dependency array is empty, the effect is only executed once during the initial render.

```ts
useEffect(() => {
  console.log('I run every time component is rendered');

  // This is something you won't likely want 99 % of the time!
});
```

If we want the effect to execute only once during the initial render, we need to use an empty dependency array:

```ts
useEffect(() => {
  console.log('I run only once');
}, []);
```

If we want the effect to take place only when a variable is changed, we need to specify this variable in a dependency array:

```ts
useEffect(() => {
  console.log('I run only when name changes');
}, [name]);
```

useEffect may be necessary in some specific cases, but generally, the fewer side effects our code has, the better. Let's take a particular example of a wrong use of useEffect.

![lecture4-infinite-effect](https://github.com/FI-PV247/materials/assets/72815195/8aa0d04e-d06b-4bf3-973c-091c57121804)

> The code reaches an infinite loop; the application will not work. Since the second useEffect hook is executed every time the status changes, and the status is constantly changing in this hook, this hook will be run continuously.

![lecture4-effect-bad-use](https://github.com/FI-PV247/materials/assets/72815195/f3d7e5ab-fbb5-45dd-99b1-22e4d8c04463)

> In the case above, not only do we use states that directly depend on each other, but we set one state in the event handler of the button, and in response to the state change, we set a second state using the useEffect, which triggers the call to the next useEffect. This can be simplified as follows:

![lecture4-removed-effects](https://github.com/FI-PV247/materials/assets/72815195/368d6f3e-a642-4dcf-871a-4be80596dda4)

In many cases, even if it doesn't seem like it at first glance, we don't need useEffect at all. It's best to invoke all actions directly in the event handler, not in response to a state change.

## Next lecture

V příští lekci se podíváme a další hooky, které slouží k optimalizaci aplikace a zlepšení výkonu. Vysvětlíme si princip `ref` a hlavním tématem bude také implementace tabulky.

## Assignment

This week your task is to create an interactive single page application called **Task manager**. The application will display a list of tasks it retrieves from a "database," and you will be able to filter them based on a label, delete them, and add a new task
