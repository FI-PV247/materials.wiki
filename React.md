Source: [React documentation](https://react.dev/learn/describing-the-ui)

## What is React?
React is a **JavaScript library** for rendering **user interfaces** (UI). UI is built from **small units** like buttons, text, and images. React lets you combine them into **reusable**, **nestable** components. From web sites to phone apps, everything on the screen can be **broken down into components**.
## React component
React applications are built from **isolated pieces** of UI called **components**. A React component is a **JavaScript function** that you can sprinkle with markup. Components can be as small as a **button**, or as large as an **entire page**. Here is a `Gallery` component rendering three `Profile` components:

```tsx
function Profile() {
  return (
    <img
      src="https://i.imgur.com/MK3eW3As.jpg"
      alt="Katherine Johnson"
    />
  );
}

export default function Gallery() {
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

## Single Page Application

**Modern web applications** are also called **Single Page Applications**, so what does it mean?

In the past, when **browsers** were much **less capable** than today and JS performance was poor, every page was **coming from a server**. Every time you clicked on some element, there was a **new request** created and the browser subsequently **rendered the new page**. Browser's main task was to **serve mostly static documents** (HTML) and **switching between then** (hyperlinks).

Single page application is an **approach**, where you **load application code** (HTML, CSS, JS) only **once**. When you **interact** with a **browser**, instead of a request to the server that returns a new document, the **client** (browser) **requests some data** (JSON) with a fetch or runs some **JavaScript locally**, but the page that you see is **never completely replaced** with a new document. This approach (popularized by modern front-end frameworks like React, Angular, etc.) is made possible because of JavaScript and **works in the browser**, but behaves more like a desktop application.

Examples of SPAs:
* Google
* Facebook
* Twitter

A Single Page Application **feels much faster** to the user, because instead of waiting for a server to rerender your page, you can have **instant feedback in UI**. This solution is ideal for building a complex UI with **highly interactive elements**.

The main negative of SPAs is how **heavily they rely on JavaScript**, which means that developers need to think about **performance**, and they can run **slowly** on some **older devices**. Also mechanisms like **web crawlers** and indexers **don't run** the page's JavaScript code so **discoverability of SPAs can suffer** because of that.

## Importing and exporting components 

You can declare many components in one file, but large files can get **difficult to navigate**. To solve this, you can **export** a component into its **own file**, and then **import** that component from **another file**:

```tsx
import Profile from './Profile.js';

export default function Gallery() {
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

**ES6** brings new options of how to **split code** between **multiple files**. Before this official approach, there were other solutions like [RequireJs](https://requirejs.org/) which **allowed importing of code** from other files and you can still sometimes see this approach in **older code** or code written for **NodeJS environment**.

```jsx
// ES6 modules import
import App from './App';

// RequireJS import
const App = require('./App');
```

### Default export

These serve to export the main variable of a given file (so for React components it usually is the component itself) and there can always be only one.

```tsx
const App = () => <div className="App">{/* ... */}</div>;

export default App;
```

### Named export

They export your variables under specified names. In the Vite template, there are no named exports but we can add some as can be seen below.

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

## Writing markup with JSX 

Each **React component** is a **JavaScript function** that may contain some markup that React renders into the **browser**. React components use a syntax extension called **JSX** to represent that markup. JSX looks a lot like **HTML**, but it is a bit stricter and can display **dynamic information**.

```tsx
export default function TodoList() {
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

## JavaScript in JSX with curly braces

**JSX** lets you write **HTML-like markup** inside a **JavaScript file**, keeping rendering logic and content in the same place. Sometimes you will want to add a little **JavaScript logic** or reference a dynamic property inside that markup. In this situation, you can use **curly braces** in your JSX to “open a window” to JavaScript:
```jsx
const person = {
  name: 'Gregorio Y. Zara',
  theme: {
    backgroundColor: 'black',
    color: 'pink'
  }
};

export default function TodoList() {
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

React components use **props** to **communicate with each other**. Every parent component can **pass some information** to its child components by giving them **props**. Props might remind you of **HTML attributes**, but you can pass any **JavaScript value** through them, including **objects**, **arrays**, **functions**, and even **JSX**!

```jsx
import { getImageUrl } from './utils.js'

export default function Profile() {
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

function Avatar({ person, size }) {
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

function Card({ children }) {
  return (
    <div className="card">
      {children}
    </div>
  );
}
```

## Conditional rendering

Your components will often need to display **different things** depending on **different conditions**. In React, you can **conditionally render** JSX using **JavaScript syntax** like `if` statements, `&&`, and `? :` operators.

In this example, the JavaScript `&&` operator is used to **conditionally render** a checkmark:

```tsx
function Item({ name, isPacked }) {
  return (
    <li className="item">
      {name} {isPacked && '✔'}
    </li>
  );
}

export default function PackingList() {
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

Some JavaScript functions are pure. A pure function:

* **Minds its own business.** It does not change any objects or variables that existed before it was called.
* **Same inputs, same output.** Given the same inputs, a pure function should always return the same result.

By strictly only writing your components as pure functions, you can avoid an entire class of baffling bugs and unpredictable behavior as your codebase grows. Here is an example of an impure component:

```tsx
let guest = 0;

function Cup() {
  // Bad: changing a preexisting variable!
  guest = guest + 1;
  return <h2>Tea cup for guest #{guest}</h2>;
}

export default function TeaSet() {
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
function Cup({ guest }) {
  return <h2>Tea cup for guest #{guest}</h2>;
}

export default function TeaSet() {
  return (
    <>
      <Cup guest={1} />
      <Cup guest={2} />
      <Cup guest={3} />
    </>
  );
}

Output:
```
Tea cup for guest #1
Tea cup for guest #2
Tea cup for guest #3
```

## Adding Interactivity

Some things on the screen update in response to user input. For example, clicking an image gallery switches the active image. In React, data that changes over time is called state. You can add state to any component, and update it as needed.

## Responding to events

React lets you add **event handlers** to your **JSX**. Event handlers are your **own functions** that will be **triggered** in response to **user interactions** like **clicking**, **hovering**, **focusing** on form inputs, and so on.

**Built-in components** like <button> only support **built-in browser events** like onClick. However, you can also **create your own components**, and give their event handler props any **application-specific names** that you like.

[DEMO](https://react.dev/learn/adding-interactivity#responding-to-events)
```jsx
export default function App() {
  return (
    <Toolbar
      onPlayMovie={() => alert('Playing!')}
      onUploadImage={() => alert('Uploading!')}
    />
  );
}

function Toolbar({ onPlayMovie, onUploadImage }) {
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

function Button({ onClick, children }) {
  return (
    <button onClick={onClick}>
      {children}
    </button>
  );
}
```
## Compilation and Bundling

Although vanilla JavaScript can be run directly (f.e. in browser console), when we are developing a larger scale application with external dependencies and features like JSX or TypeScript, we need to think about how to build our app.

What are all the steps in getting a React app from a source code to a bundled package ready for deployment?
* Compile TypeScript into JS
* Transform JSX into vanilla JS
* Convert newest ECMAScript syntax and features down to JS version that older browsers can run
* Add polyfills for features that are missing from some browsers
* Load other resource files such as fonts, styles and images
* Strip out unused code from both our source code and imported dependencies (tree shaking)
* Bundle the code into chunks that are faster to download and can also be lazily loaded on demand
* Minify all the chunks so they are as small and as easy to download as possible

All of this is taken care of by Vite and that's one of the main reasons of using it. Under the hood, it uses 2 main tools to achieve this, [SWC](https://swc.rs/) and [ESbuild](https://esbuild.github.io/) together with multiple plugins for these tools.