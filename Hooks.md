This lecture will be about hooks feature of React. You will learn what hooks there are in React, how do they work and most importantly, why should we use them. But first, you need to understand how a component lifecycle works in order to understand why hooks are useful.

## Lifecycle of a component

Each component goes through a few steps during its existence. Just like there is a `constructor` and a `destructor` or a `garbage collector` controlling a lifecycle of memory/objects in object-oriented languages, React also manages a lifecycle of its components.

With class components, these lifecycle steps were more obvious since you could directly define `constructor`, `render`, and `componentWillUnmount` methods, but function components also share the same lifecycle steps.

A lifecycle diagram for a [class component](https://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/) vs a diagram for a [function component](https://wavez.github.io/react-hooks-lifecycle/).

## Mounting

When a new instance of a component is added to a component tree and renders for the first time, all of its code is run. Also, all the hooks get initialized and returned JSX gets rendered.

```tsx
// Let's say we render below component like this
<Checkbox>Foo</Checkbox>;

// children receives 'Foo' as a value
const Checkbox: FC<PropsWithChildren> = ({ children }) => {
  // initialValue false is used for the value of checked
  const [checked, setChecked] = useState(false);
  // New function is assigned to toggleChecked
  const toggleChecked = useCallback(() => setChecked(v => !v), [setChecked]);
  // New variable is assigned to originalTitle
  const originalTitle = useMemo(() => document.title, []);
  // document.title is set to 'Setting "Foo"'
  useEffect(() => {
    document.title = `Setting ${JSON.stringify(children)}`;
    return () => {
      document.title = originalTitle;
    };
  }, [children]);

  // JSX gets rendered to DOM
  return (
    <button onClick={toggleChecked}>
      {children} {checked ? 'on' : 'off'}
    </button>
  );
};
```

## Rerendering

Component rerenders if its **props** or **state** changes or if its **parent was rerendered**. This time as its code is run, hooks use their **memoized** value from the previous render or are executed if their **dependencies** changed which updates the value. Lastly, the returned JSX is compared with the currently rendered one in DOM and if needed, changes are rendered to DOM.

### Memoization

Memoization is an optimization technique used in computer science, where if we ask for a calculation with the same arguments as was asked before, instead of running it again we return the previously calculated value. In React, memoization is used to improve the performance of our applications by memoizing resource expensive tasks so they don't need to be executed each rerender.

### Dependency array

Dependency arrays are used by multiple React hooks and define which values are important for the given hook. During a rerender, current values from the dependency array are compared with previous values and if they did not change, the hook's execution is skipped (or returns memoized value).

Now let's demonstrate all of this in an example.

```tsx
// Rerender is triggered when we click on the button
const Checkbox: FC<PropsWithChildren> = ({ children }) => {
  // State is changed to `true`
  const [checked, setChecked] = useState(false);
  // toggleChecked is unchanged since its dependency setChecked has not changed
  const toggleChecked = useCallback(() => setChecked(v => !v), [setChecked]);
  // originalTitle is unchanged since it has no dependencies
  const originalTitle = useMemo(() => document.title, []);
  // effect is not run again since children did not change
  useEffect(() => {
    document.title = `Setting ${JSON.stringify(children)}`;
    return () => {
      document.title = originalTitle;
    };
  }, [children]);

  // JSX gets rendered to DOM
  return (
    <button onClick={toggleChecked}>
      {children} {checked ? 'on' : 'off'}
    </button>
  );
};
```

```tsx
// Now instead of passing 'Foo' we change it to 'Goo'
<Checkbox>Goo</Checkbox>;

// Rerender is triggered because a prop children changed
const Checkbox: FC<PropsWithChildren> = ({ children }) => {
  // State is unchanged and retains value true from previous render
  const [checked, setChecked] = useState(false);
  // toggleChecked and originalTitle remain unchanged
  const toggleChecked = useCallback(() => setChecked(v => !v), [setChecked]);
  const originalTitle = useMemo(() => document.title, []);
  // Effect is executed and document.title is set to 'Setting "Goo"'
  useEffect(() => {
    document.title = `Setting ${JSON.stringify(children)}`;
    return () => {
      document.title = originalTitle;
    };
  }, [children]);

  // JSX gets rendered to DOM
  return (
    <button onClick={toggleChecked}>
      {children} {checked ? 'on' : 'off'}
    </button>
  );
};
```

## Unmounting

When a component is removed from the DOM, its resources like initialized hooks are freed and it is then removed from DOM. With function components, the only hook that allows us to do our custom clean-up when a component is getting unmounted is a `useEffect` hook.

```tsx
// Now as the component unmounts none of its code executes
const Checkbox: FC<PropsWithChildren> = ({ children }) => {
  const [checked, setChecked] = useState(false);
  const toggleChecked = useCallback(() => setChecked(v => !v), [setChecked]);
  const originalTitle = useMemo(() => document.title, []);
  useEffect(() => {
    document.title = `Setting ${JSON.stringify(children)}`;
    // Only the cleanup function is executed setting title back to the memoized value
    return () => {
      document.title = originalTitle;
    };
  }, [children]);

  return (
    <button onClick={toggleChecked}>
      {children} {checked ? 'on' : 'off'}
    </button>
  );
};
```

## Hooks

Hooks are special functions that are aware of a component's life cycle. React provides us with a few built-in hooks that we can either use directly or build our own more complex hooks with.

When using hooks there are a few rules that you need to follow:

- **Only Call Hooks at the Top Level:** Hooks are dependant on the order they are called in. This means that they shouldn't be inside any `if` statements or after any early `return`s. Make sure that each render of your component, all hooks are called in the same order.
- **Only Call Hooks from React Functions:** Use hooks only in function components or inside other hooks that are inside function components.

### `useState` hook

We have already talked about the `useState` hook so just to recap:

```ts
// Declaration
const [foo, setFoo] = useState<T>(initialValue);

// Direct setter
setFoo(newValue);
// Function setter with previous value
setFoo(previousValue => previousValue + 1);
```

It accepts one argument, the initial value, that is used to initialize the state when the component is mounted. With TypeScript, we can define the type of the state with the first generic argument. It returns a tuple consisting of a current value and a setter for the value. Setter can be either pass a new value directly or you can use a function that gives you the previous value in its argument.

### `useEffect` hook

The effect can be used to run specific code such as data fetching or side effects after a component is rendered. It accepts a callback and a **dependency array** as a second argument, with which we can specify when exactly the callback should be called.

```ts
useEffect(() => {
  // Callback
  // Only called when 'dependency' changes
}, [dependency]);

useEffect(() => {
  // Callback
  // Called each render
});

useEffect(() => {
  // Callback
  // Called only once when the component mounts
}, []);
```

#### **Cleanup**

The provided callback can also return another callback that is then called during the unmounting of a component or when dependencies change that can be used for cleanup.

```ts
useEffect(() => {
  // Effect callback
  // Only called when 'foo' or 'goo' changes
  return () => {
    // Cleanup callback
    // Called on unmount or before the effect callback is called because dependencies changed
  };
}, [foo, goo]);
```

#### **Implementation**

In our Tic Tac Toe app, we are calling the `setWinner` setter function inside the `onSquareClicked` handler with the new value of `getWinner` every time a square is clicked.

```ts
const onSquareClicked = (index: Indexes) => {
  if (board[index]) return;
  const newBoard = { ...board, [index]: player };
  setBoard(newBoard);
  setPlayer(p => (p === 'O' ? 'X' : 'O'));

  // Update winner
  setWinner(getWinner(newBoard));
};
```

We also need to call it inside the `onBoardRestart` handler to set it back to `undefined`.

```ts
const onBoardRestart = () => {
  setPlayer('X');
  setBoard({});
  setWinner(undefined);
};
```

This behavior can be optimized with `useEffect`. Since `board` is in the dependency list, this effect will run each time its value changes, no matter from what source.

```ts
// State
const [player, setPlayer] = useState<Player>('X');
const [board, setBoard] = useState<BoardState>({});
const [winner, setWinner] = useState<Player>();

// Handlers
const onSquareClicked = (index: Indexes) => {
  if (board[index]) return;
  setBoard(b => ({ ...b, [index]: player }));
  setPlayer(p => (p === 'O' ? 'X' : 'O'));
};

const onBoardRestart = () => {
  setPlayer('X');
  setBoard({});
};

// Update winner
useEffect(() => {
  setWinner(getWinner(board));
}, [board]);
```

### `useMemo` hook

It's quite similar to `useEffect`, with one major difference, in that it returns a value. It is used to speed up and optimize your app by storing the results of expensive function calls by returning the cached result when its dependencies don't change between renders. Inside `useMemo`, there should not be any side effects running, they should be performed within the `useEffect` hook instead.

#### **Implementation**

With this hook, we can simplify our `Board` component even further. Since the `winner` is completely dependent on the current board state and calculating it has no side effects, instead of holding it as state we can just memoize it.

```ts
// State
const [player, setPlayer] = useState<Player>('X');
const [board, setBoard] = useState<BoardState>({});

const winner = useMemo(() => getWinner(board), [board]);

// Handlers
const onSquareClicked = (index: Indexes) => {
  if (board[index]) return;
  setBoard(b => ({ ...b, [index]: player }));
  setPlayer(p => (p === 'O' ? 'X' : 'O'));
};

const onBoardRestart = () => {
  setPlayer('X');
  setBoard({});
};
```

### `useCallback` hook

Specialized version of the `useMemo` hook, used for memoizing functions. Most commonly it's used for handlers that are passed as props to other components to prevent unnecessary re-renders.

`useCallback(fn, deps)` is equivalent to `useMemo(() => fn, deps)`.

#### **Implementation**

In our app, we have two handlers that are passed to child components, `onSquareClicked` and `onBoardRestart`. With our new knowledge of `useCallback` hook, we can now attempt to improve these as well. It may seem like we can simply wrap both in `useCallback` and call it a day, but it's also important to think about the usage and benefits.

```ts
const onBoardRestart = useCallback(() => {
  setPlayer('X');
  setBoard({});
}, []);

// Usage
<Status player={player} winner={winner} onRestart={onBoardRestart} />;
```

After converting `onBoardRestart` to `useCallback`, we can see that it has no dependencies and it's also directly passed to `onRestart` prop as a value. This means that now the `Status` component will no longer be unnecessarily rerendering because it was receiving a new reference to our previously non-hook callback. So far so good.

```ts
const onSquareClicked = useCallback((index: Indexes) => {
  if (board[index]) return;
  setBoard(b => ({ ...b, [index]: player }));
  setPlayer(p => (p === 'O' ? 'X' : 'O'));
}, [board]);

// Usage
<Square onClick={() => onSquareClicked(i)}>
```

In `onSquareClicked` we need to add the `board` to the dependency array. What's complicating it now is its usage. This time it's not passed as a value but called inside an inline arrow function. Because of this, the `Square` component receives a different reference for each render anyway. In this case, there is no benefit from using `useCallback` so we are better off just keeping the handler as it was before.

## "Advanced" hooks

Here are a couple more hooks that are commonly used, however, will not be required to be used in this class. For more information about the hooks, [check out the official documentation](https://react.dev/reference/react).

### `useLayoutEffect` hook

In React, `useLayoutEffect` is a hook that is similar to `useEffect`, but with a few important differences.

While `useEffect` is asynchronous and runs after the component has rendered, `useLayoutEffect` is synchronous and runs before the browser has a chance to paint the screen. This means that any updates made inside of `useLayoutEffect` will be visible to the user immediately, without any flicker or delay.

The main use case for `useLayoutEffect` is when you need to measure or manipulate the DOM in some way that affects the layout of the page. For example, if you need to measure the size of an element and use that size to position other elements on the page, you would want to do that inside of `useLayoutEffect`.

It's important to note that because `useLayoutEffect` runs synchronously, it can potentially cause performance issues if it's used excessively or if it does a lot of work. In general, you should only use `useLayoutEffect` when you absolutely need to manipulate the layout of the page, and you should try to keep the amount of work that it does to a minimum.

### `useRef` hook

`useRef` is a built-in hook in React that allows you to create a mutable reference to a DOM element or to a value, which persists between component re-renders.

The main use case for `useRef` is to access a DOM element and its properties or methods in your component's logic, without triggering a re-render when its value changes. It can also be used to store a value that persists between renders, like an object, array, or function, without triggering a state update.

```tsx
import { useRef } from 'react';

function MyComponent() {
  const inputRef = useRef(null);

  function handleClick() {
    inputRef.current.focus();
  }

  return (
    <div>
      <input type="text" ref={inputRef} />
      <button onClick={handleClick}>Focus input</button>
    </div>
  );
}
```

In this example, we create a reference to the input element using `useRef`, and then use it to focus the input when the button is clicked. Without using `useRef`, we would have needed to add state to our component to store the value of the input, and then use that state to update the input's value and focus it, which would have triggered a re-render.

## Custom hooks

You can also define your own hooks in React to more easily reuse code or to keep your components cleaner.

```tsx
const App: FC = () => {
  // Number counter
  const [counter, setCounter] = useState(0);
  // Effect to set number into Title
  useEffect(() => {
    document.title = `${counter}`;
  }, [counter]);
  // Handler for button onClick method
  const incrementCounter = () => setCounter(p => ++p);

  return (
    <div className="App">
      <header className="App-header">
        <img src={logo} className="App-logo" alt="logo" />
        <p>{counter}</p>
        <button onClick={incrementCounter}>CLICK</button>
      </header>
    </div>
  );
};
```

To create a custom hook from this code we can simply cut the code we want to reuse into a new function. One important rule about creating custom hooks is that their name should always start with **use** (like `useFoo`, `useCounter`, etc.). React provides two eslint rules that check the correctness of using hooks (see rules in [Hooks](#Hooks) section) which would not work if you don't follow the naming convention.

Here is the finished example:

```tsx
const useCounter = () => {
  // Number counter
  const [counter, setCounter] = useState(0);
  // Effect to set number into Title
  useEffect(() => {
    document.title = `${counter}`;
  }, [counter]);
  // Handler for button onClick method
  const increment = () => setCounter(p => ++p);
  return { counter, increment };
};

const App: FC = () => {
  const { counter, increment } = useCounter();
  return (
    <div className="App">
      <header className="App-header">
        <img src={logo} className="App-logo" alt="logo" />
        <p>{counter}</p>
        <button onClick={increment}>CLICK</button>
      </header>
    </div>
  );
};
```
