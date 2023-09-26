Source: [React documentation](https://react.dev/learn/describing-the-ui)

## What is React?
React is a **JavaScript library** for rendering **user interfaces** (UI). UI is built from **small units** like buttons, text, and images. React lets you combine them into **reusable**, **nestable** components. From web sites to phone apps, everything on the screen can be **broken down into components**.


## React component tree

React components are structured into a hierarchical tree structure. The structure ensures a one-way data flow (via props). The children cannot update the data it receives from its parent. If data needs to be updated, children can receive another prop from the parent, that contains a function to update it. Each component is declaring what will be rendered on the screen based on the props it renders.

<center>

![React data flow between components](./assets/dataFlow.png)

</center>

## React component
React applications are built from **isolated pieces** of UI called **components**. A React component is a **TypeScript function** that you can sprinkle with markup. Components can be as small as a **button**, or as large as an **entire page**. Here is a `Gallery` component rendering three `Profile` components:

```tsx
const Profile = () => {
  return (
    <img
      src="https://i.imgur.com/MK3eW3As.jpg"
      alt="Katherine Johnson"
    />
  );
}

export default const Gallery = () => {
  return (
    <section>
      <h1>Amazing scientists</h1>
      <Profile />
      <Profile />
      <Profile />
    </section>
  );
}
```

![image](https://github.com/FI-PV247/materials/assets/15870876/fba68255-06f4-4cd5-9bdb-636a8302f324)

## Single Page Application (SPA)

A SPA is a **web application** or **website** that interacts with the user by **dynamically rewriting** the current page, rather than loading entire new pages from the server. In the context of React, a SPA is a web application that uses **React** as its **TypeScript library** for building the **user interface**, and it typically leverages **routing libraries** to manage the navigation and rendering of different "pages" within the application.

## Importing and exporting components 

You can declare many components in one file, but large files can get **difficult to navigate**. To solve this, you can **export** a component into its **own file**, and then **import** that component from **another file**:

```tsx
import Profile from './Profile.js';

export default const Gallery = () => {
  return (
    <section>
      <h1>Amazing scientists</h1>
      <Profile />
      <Profile />
      <Profile />
    </section>
  );
}
```

**ES6** brings new options of how to **split code** between **multiple files**.

```tsx
// ES6 modules import
import App from './App';
```

### Default export

These serve to export the main variable of a given file (so for React components it usually is the component itself) and there can always be only one.

```tsx
const App = () => <div className="App">{/* ... */}</div>;

export default App;
```

### Named export

They export your variables under specified names.

```tsx
export const a = 1;
export const b = 2;
export const c = 3;

const App = () => <div className="App">{/* ... */}</div>;

export default App;
```

### Default import

You can import the App variable from the example above like this. It's also good to know that the name you give a default import does not need to match the name of the exported variable because the export is considered unnamed.

```tsx
import App from './App';
import DefaultComponent from './App'; // Will also work
```

### Named import

To import named exports, wrap them in braces and separate them with comma. Here the name must match the name of the exported variable name. You can rename the variable locally with the keyword as followed by a new name.

```tsx
import { a, b, c } from './App';
import { a as changedA } from './App'; // With a rename
import App, { a, b, c } from './App'; // With default import
```

### Dynamic import

One final import option is to use the import function. This function is used to dynamically load modules during runtime. In React apps it can be used to f.e. load different components for different page routes only when they are requested and React provides a useful lazy helper function together with the Suspense component for exactly that.

```tsx
import { lazy, Suspense } from 'react';
const LazyApp = lazy(() => import('./App'));

// Usage
<Suspense fallback={<div>Loading...</div>}>
  <LazyApp />
</Suspense>;
```

## Writing markup with TSX 

Each **React component** is a **TypeScript function** that may contain some markup that React renders into the **browser**. React components use a syntax extension called **TSX** to represent that markup. TSX looks a lot like **HTML**, but it is a bit stricter and can display **dynamic information**.

```tsx
export default const TodoList = () => {
  return (
    <>
      <h1>Hedy Lamarr's Todos</h1>
      <img
        src="https://i.imgur.com/yXOvdOSs.jpg"
        alt="Hedy Lamarr"
        className="photo"
      />
      <ul>
        <li>Invent new traffic lights</li>
        <li>Rehearse a movie scene</li>
        <li>Improve spectrum technology</li>
      </ul>
    </>
  );
```

## TypeScript in TSX with curly braces

**TSX** lets you write **HTML-like markup** inside a **TypeScript file**, keeping rendering logic and content in the same place. Sometimes you will want to add a little **TypeScript logic** or reference a dynamic property inside that markup. In this situation, you can use **curly braces** in your TSX to “open a window” to TypeScript:
```tsx
const person = {
  name: 'Gregorio Y. Zara',
  theme: {
    backgroundColor: 'black',
    color: 'pink'
  }
};

export default const TodoList = () => {
  return (
    <div style={person.theme}>
      <h1>{person.name}'s Todos</h1>
      <img
        className="avatar"
        src="https://i.imgur.com/7vQD0fPs.jpg"
        alt="Gregorio Y. Zara"
      />
      <ul>
        <li>Improve the videophone</li>
        <li>Prepare aeronautics lectures</li>
        <li>Work on the alcohol-fuelled engine</li>
      </ul>
    </div>
  );
}
```

![image](https://github.com/FI-PV247/materials/assets/15870876/39f5ef30-2c3a-4ccc-ba51-87bedd860c6a)

## Passing props to a component 

React components use **props** to **communicate with each other**. Every parent component can **pass some information** to its child components by giving them **props**. Props might remind you of **HTML attributes**, but you can pass any **TypeScript value** through them, including **objects**, **arrays**, **functions**, and even **TSX**!

```tsx
import { PropsWithChildren } from 'react'

import { getImageUrl } from './utils.js'

export default const Profile = () => {
  return (
    <Card>
      <Avatar
        size={100}
        person={{
          name: 'Katsuko Saruhashi',
          imageId: 'YfeOqp2'
        }}
      />
    </Card>
  );
}

type AvatarProps = {
  person: Person;
  size: number;
}

const Avatar = ({ person, size }: AvatarProps) => {
  return (
    <img
      className="avatar"
      src={getImageUrl(person)}
      alt={person.name}
      width={size}
      height={size}
    />
  );
}

const Card = ({ children }: PropsWithChildren) => {
  return (
    <div className="card">
      {children}
    </div>
  );
}
```

### Rerendering

Important note about props is that the component is rerendered each time the props change. In class components, you could use multiple methods to change this behavior, but in function components there was no such a thing until hooks came along. Hooks are what allows functional components with linear code execution to have things like persistent state and other features, but more on hooks later.

## Conditional rendering

Your components will often need to display **different things** depending on **different conditions**. In React, you can **conditionally render** TSX using **TypeScript syntax** like `if` statements, `&&`, and `? :` operators.

In this example, the TypeScript `&&` operator is used to **conditionally render** a checkmark:

```tsx
type ItemProps = {
  name: string;
  isPacked: boolean;
}

const Item = ({ name, isPacked }: ItemProps) => {
  return (
    <li className="item">
      {name} {isPacked && '✔'}
    </li>
  );
}

export default const PackingList = () => {
  return (
    <section>
      <h1>Sally Ride's Packing List</h1>
      <ul>
        <Item
          isPacked={true}
          name="Space suit"
        />
        <Item
          isPacked={true}
          name="Helmet with a golden leaf"
        />
        <Item
          isPacked={false}
          name="Photo of Tam"
        />
      </ul>
    </section>
  );
}
```

![image](https://github.com/FI-PV247/materials/assets/15870876/571bfd9f-d6ed-4465-9b47-eaba67273d21)

## Keeping components pure 

Some TypeScript functions are pure. A pure function:

* **Minds its own business.** It does not change any objects or variables that existed before it was called.
* **Same inputs, same output.** Given the same inputs, a pure function should always return the same result.

By strictly only writing your components as pure functions, you can avoid an entire class of baffling bugs and unpredictable behavior as your codebase grows. Here is an example of an impure component:

```tsx
let guest = 0;

const Cup = () => {
  // Bad: changing a preexisting variable!
  guest = guest + 1;
  return <h2>Tea cup for guest #{guest}</h2>;
}

export default const TeaSet = () => {
  return (
    <>
      <Cup />
      <Cup />
      <Cup />
    </>
  );
}
```

Output:
```
Tea cup for guest #2
Tea cup for guest #4
Tea cup for guest #6
```

You can make this component pure by passing a prop instead of modifying a preexisting variable:

```tsx
type CupProps = {
  guest: number;
}

const Cup = ({ guest }: CupProps) => {
  return <h2>Tea cup for guest #{guest}</h2>;
}

export default const TeaSet = () => {
  return (
    <>
      <Cup guest={1} />
      <Cup guest={2} />
      <Cup guest={3} />
    </>
  );
}
```

Output:
```
Tea cup for guest #1
Tea cup for guest #2
Tea cup for guest #3
```

## Adding Interactivity

Some things on the screen update in response to user input. For example, clicking an image gallery switches the active image. In React, data that changes over time is called state. You can add state to any component, and update it as needed.

## Responding to events

React lets you add **event handlers** to your **TSX**. Event handlers are your **own functions** that will be **triggered** in response to **user interactions** like **clicking**, **hovering**, **focusing** on form inputs, and so on.

**Built-in components** like <button> only support **built-in browser events** like `onClick`. However, you can also **create your own components**, and give their event handler props any **application-specific names** that you like.

### Understanding Event Handling in Functional Components

In React functional components, event handling is straightforward and follows a similar pattern as in class components. We define event handler functions and attach them to TSX elements to respond to user interactions.

#### Basic example

```tsx
const EventExample = () => {
  const handleClick = () => {
    // Event handling logic goes here
      alert("Hello there!");
  };

  return (
    <button onClick={handleClick}>Click me</button>
  );
}
```

- We define a `handleClick` function inside our functional component. This function will be called when the button is clicked.
- We attach the `handleClick` function to the `onClick` event of the button.


### Event Parameters

To access information about the event itself, such as the mouse position or the target element, you can pass the event object to your event handler function, just like in class components.

```tsx
const MouseTracker = () => {
  const handleMouseMove = (event) => {
    console.log(`Mouse position: x=${event.clientX}, y=${event.clientY}`);
  };

  return (
    <div onMouseMove={handleMouseMove}>
      Move your mouse over me!
    </div>
  );
}
```

### Preventing Default Behavior

To prevent the default behavior of an event, such as preventing a form from submitting or stopping a link from navigating to a new page, you can call `event.preventDefault()` within your event handler.

```tsx
const PreventDefaultExample = () => {
  const handleSubmit = (event) => {
    // prevent browser refresh
    event.preventDefault(); 
    console.log(event.target.surname.value);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="surname" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

### Common Event Types

React supports a wide range of events that you can handle in your functional components, just like in class components. Some common event types include:

- `onClick`: Triggered when an element is clicked.
- `onChange`: Triggered when the value of an input element changes (e.g., input field, textarea, select).
- `onSubmit`: Triggered when a form is submitted.
- `onMouseEnter` and `onMouseLeave`: Triggered when the mouse enters or leaves an element.
- `onKeyDown`, `onKeyPress`, and `onKeyUp`: Triggered when a key is pressed, while a key is being pressed, or when a key is released, respectively.

You can attach these event handlers to various elements within your functional components to create interactive and responsive user interfaces.

### Passing event handlers as props

Often you’ll want the parent component to specify a child’s event handler. Consider buttons: depending on where you’re using a `Button` component, you might want to execute a different function—perhaps one plays a movie and another uploads an image.

[DEMO](https://react.dev/learn/adding-interactivity#responding-to-events)
```tsx
export default const App = () => {
  return (
    <Toolbar
      onPlayMovie={() => alert('Playing!')}
      onUploadImage={() => alert('Uploading!')}
    />
  );
}

type ToolbarProps = {
  onPlayMovie: () => void;
  onUploadImage: () => void;
}

const Toolbar = ({ onPlayMovie, onUploadImage }: ToolbarProps) => {
  return (
    <div>
      <Button onClick={onPlayMovie}>
        Play Movie
      </Button>
      <Button onClick={onUploadImage}>
        Upload Image
      </Button>
    </div>
  );
}

type ButtonProps = {
  onClick: () => void;
  children: ReactNode;
}

const Button = ({ onClick, children }: ButtonProps) => {
  return (
    <button onClick={onClick}>
      {children}
    </button>
  );
}
```