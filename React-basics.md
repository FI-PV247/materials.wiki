React is a declarative, efficient and flexible JavaScript library for building user interfaces. Components allow you to split the UI into independent, reusable pieces, and to think about each piece in isolation.

## React component tree

React components are structured into a hierarchical tree structure. The structure ensures a one-way data flow (via props). The children cannot update the data it receives from its parent. If data needs to be updated, children can receive another prop from the parent, that contains a function to update it. Each component is declaring what will be rendered on the screen based on the props it renders.

<center>

![React data flow between components](./assets/dataFlow.png)

</center>

## Function and Class components

There are two ways to define a React component. In the Create React App you could already see a function component `App`. To define new function component simply declare a function with first letter capital, that returns a `ReactElement`.

```tsx
const App: FC = () => {
  return <div>Hello world</div>;
};
```

You can also write this component as a class. Class components have a set of methods, each of them evoked in concrete time during the component's life cycle. In the following example, the App component has only a single lifecycle method `render` which serves the same purpose as the return value of a function component. In other words, it renders JSX on the screen.

```tsx
class App extends Component {
  render() {
    return <div />;
  }
}
```

Since we will be using the newer function components and hooks we won't go deep into the class component's lifecycle and other related topics. While React developers said that there are no plans of deprecating class components, we can safely assume that they won't be receiving any new features.

## Props

React components accept arbitrary values (called “props” which is short for properties) and return React elements describing what should appear on the screen. We can expand the example of the function component above with props like this.

```tsx
type Props = { name: string };

const App: FC<Props> = props => {
  return <div>Hello {props.name}</div>;
};
```

It's common to use destructuring on props, so many examples you come across will look like this.

```tsx
const App: FC<Props> = ({ name }) => {
  return <div>Hello {name}</div>;
};
```

### PropsWithChildren

When you inspect the type of props you get when using TypeScript, you can see that your Props type is wrapped in a `PropsWithChildren` helper which adds the `children: React.ReactNode` to your props. The children prop is a special prop that each component has and it's value is equal to what you pass to it between it's opening and closing tags.

```tsx
type Props = { title: string };

const Button: FC<Props> = ({ title, children }) => {
  return <button title={title}>{children}</button>;
};

// Usage
<Button title="Click me">OK</Button>;
```

Here you can see one simple example where a button component simply passes the children prop to the DOM element it renders.

You can also change the type of children prop (which TypeScript will also remind you of) to anything else. Most commonly it's used to expect an array of components or in a pattern called **Render props**. You can find this pattern used in various component libraries and it may look something like this.

```tsx
// Type of children is `(close: () => void) => ReactNode` instead of `ReactNode`
<Dialog>
  {close => (
    <div>
      <p>Hello</p>
      <button onClick={close}>Back</button>
    </div>
  )}
</Dialog>
```

### Rerendering

Important note about props is that the component is rerendered each time the props change. In class components, you could use multiple methods to change this behavior, but in function components there was no such a thing until hooks came along. Hooks are what allows functional components with linear code execution to have things like persistent state and other features, but more on hooks later.

## State

Each component (class or function) is able to store local state. Below, we will go over differences in these two approaches.

### State in Class components

```tsx
type Props = {
  /* ... */
};
type State = { foo: string };

class App extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = {
      foo: 'bar'
    };
  }

  render() {
    return <div>{this.state.foo}</div>;
  }
}
```

State and props are key mechanisms in React and both invoke rerendering the component after the change of their values. It means that if we have a button element calling `setState` method (reserved method in class component, which sets values into state) we can change the value of `this.state.foo` this way...

```tsx
<button onClick={() => this.setState({ foo: 'baz' })}>Click</button>
```

... and then the state will contain the value of `'baz'` under the `foo` key and the component will also be rerendered.

### State in Function components

```tsx
import { FC, useState } from 'react';

const App: FC = () => {
  const [foo, setFoo] = useState('bar');
  return <div>{foo}</div>;
};
```

In function components, there is no constructor nor reserved `setState` method. We need to use the already mentioned hooks, specifically `useState` hook.

This hook returns a tuple consisting of current value (foo) and setter (setFoo) and takes an optional value which if provided will be the initial value of this state.

> Array destructuring is used to extract the value and setter from the returned value, therefore you can choose any names for these two variables. You should still follow the convention `[x, setX]` whenever possible though.

If an initial value is provided, the type of the return value is inferred from it. However if there is no initial value you should explicitly provide the type. Also in this case the type will automatically be expanded with `undefined`.

```ts
const [foo, setFoo] = useState<string>(); // Type of foo is string | undefined
```

There may be cases (we will even come across one in this week's task) where you want to change state based on its current value. Most commonly, this can be used for boolean state which you simply want to toggle between true and false. For this use case, the set function instead of value can accept a function that provides you with the current value of its state (this is usually most important when using state setter in asynchronous code).

```ts
const [flag, setFlag] = useState(false);
const toggleFlag = () => setFlag(prev => !prev);
```

## TicTacToe in React

Now let's demonstrate all the basics on a Tic-Tac-Toe game example. Our starting point will be a clean Create React App project.

```
yarn create react-app tic-tac-toe --template typescript
```

First create a new `components` folder and do some minor cleanup of CRA template. This project will contain multiple components declared in multiple files so it's useful to organize your files a bit. We can now prepare basic components of the game. Create two new files, `Square.tsx` and `Board.tsx` in the `components` folder.

Square component will represent one field in the tic tac toe board.

```tsx
import { FC } from 'react';

const Square: FC = ({ children }) => <div>{children}</div>;

export default Square;
```

Board component will represent the board of the tic tac toe game, containing Squares.

```tsx
import { FC } from 'react';
import Square from './Square';

const Board: FC = () => <Square>1</Square>;

export default Board;
```

Now we need to import the Board component in `App.tsx` and add it into it's JSX.

```tsx
const App = () => <Board />;
```

At this point we created a tree of components `App -> Board -> Square`. We can inspect it in the Chrome React extension.

<center>

![Component tree in dev tools](./assets/componentTree.png)

</center>

Next we should prepare our components and style them. For that we will be using the MaterialUI framework.

```
yarn add @mui/material @emotion/react @emotion/styled @mui/icons-material
```

We just installed the `@mui/material` core package, its peer dependencies `@emotion/react @emotion/styled` and then an additional package `@mui/icons-material` that contains icons.

## Box component

The `Box` component of MaterialUI is the base building block of most of their components. It wraps a simple all purpose `div` element that you can modify to fit all your needs.

You can change it's underlying DOM element with the `component` prop.

```tsx
// Usage
<Box component="main">Content</Box>

// Result
<main class="MuiBox-root css-0">Content</main>
```

What's more important is its `sx` prop that allows you to seamlessly style it. It uses syntax similar to default `style` prop that is used for inline styles, but it creates an optimized css. This approach to styling is called CSS-in-JS. There are multiple libraries that provide this approach with some differences, most popular ones right now are `styled-components` and `emotion`. MaterialUI's solution is using `emotion` in the background by default, but they also offer an option to use `styled-components` instead.

```tsx
// Usage
<Box
  component="main"
  sx={{
    display: 'flex',
    flexDirection: 'column',
    alignItems: 'center',
    my: 4,
    color: 'primary.main'
  }}
>
  Hi
</Box>
```

In the example above, we can see the `sx` prop in action. It uses camelCased css property names instead of the snake-case names used in css.

You can also see the `my` shorthand that stands for `margin-top` and `margin-bottom`. Multiple shorthands similar to this are supported and you can [find the whole list here](https://mui.com/system/basics/#shorthands).

Another great feature is that it can pull values directly from the `theme` object. You can see this in the `color: 'primary.main'` which uses the value of `theme.palette.primary.main` or the `my: 4`, which uses the `theme.spacing` to get the resulting `px` value for consistent spacing.

## Grid system

The grid system creates visual consistency between layouts and allows flexibility across many different screen sizes and orientations. It is more related to design of web pages and not something specific to React or Material UI. The grid system from Material UI we will be using follows many common principles of any grid system:

- Based on a 12-column grid layout
- Supports two types of components: containers and items
- Widths of items are specified in percentages, which allows us to create a fluid and responsive layout, relative to their parent element
- In Material UI, there are five grid breakpoints: xs, sm, md, lg and xl

### Basics

Breakpoints refer to screen widths at which the specific rule is applied (you can see the exact values and more detailed explanation in [MUI's documentation](https://mui.com/customization/breakpoints/)). Sizes of breakpoints are specified in a mobile first approach, therefore by specifying xs size, we also set all larger sizes.

By providing multiple values, the grid items will be sized based on current breakpoint.

```tsx
<Grid container spacing={3}>
  <Grid item xs={12}>
    xs=12
  </Grid>
  <Grid item xs={12} sm={6}>
    xs=12 sm=6
  </Grid>
  <Grid item xs={12} sm={6}>
    xs=12 sm=6
  </Grid>
  <Grid item xs={6} sm={3}>
    xs=6 sm=3
  </Grid>
  <Grid item xs={6} sm={3}>
    xs=6 sm=3
  </Grid>
  <Grid item xs={6} sm={3}>
    xs=6 sm=3
  </Grid>
  <Grid item xs={6} sm={3}>
    xs=6 sm=3
  </Grid>
</Grid>
```

On screens larger than `sm` breakpoint (>=600px):

<center>

![Grid layout](./assets/gridBasics.png)

</center>

On screens smaller than `sm` breakpoint (<600px):

<center>

![Grid layout](./assets/gridBasicsSm.png)

</center>

### Implementation

Our tic tac toe board will consist of 3 rows and 3 columns of `Card` components, spaced out in a `Grid`. We can use the fact that by default `Grid` wraps it's items into the next row if they don't fit into its 12 columns.

```tsx
const Square: FC = ({ children }) => (
  <Grid item xs={4}>
    <Button variant="contained">{children}</Button>
  </Grid>
);
```

```tsx
const Board: FC = () => (
  <Grid container spacing={1}>
    <Square>1</Square>
    <Square>2</Square>
    <Square>3</Square>
    <Square>4</Square>
    <Square>5</Square>
    <Square>6</Square>
    <Square>7</Square>
    <Square>8</Square>
    <Square>9</Square>
  </Grid>
);
```

### Styling

Now that we have the basic components in place, we can focus on styling. First, we would like to make the `Square` components look like an actual square. To achieve a always square component in css we can use the padding trick. In order to work, it needs a `relative` positioned element with `padding-bottom: 100%`, this make it always square. Then inside it, we put a `absolute` positioned element with both its width and height set to `100%`. For the outer element we can use the `Box` component styled with `sx` prop, and then style the inner `Button` with the `sx` prop as well.

```tsx
const Square: FC = ({ children }) => (
  <Grid item xs={4}>
    <Box sx={{ position: 'relative', pb: '100%' }}>
      <Button
        variant="contained"
        sx={{
          position: 'absolute',
          width: '100%',
          height: '100%',
          fontSize: 32
        }}
      >
        {children}
      </Button>
    </Box>
  </Grid>
);
```

> Using this trick we can also force any other aspect ratio other than 1:1 by changing the padding percentage.

<details>
<summary>Creating a reusable aspect ratio component</summary>

We can easily create an `Aspect` component that forces given aspect ration on it's child component.

```tsx
const Aspect: FC<{ ratio: number }> = ({ ratio = 100, children }) => (
  <Box
    sx={{
      'position': 'relative',
      'pb': `${ratio}%`,
      '& > *': {
        position: 'absolute !important' as never,
        width: '100%',
        height: '100%'
      }
    }}
  >
    {children}
  </Box>
);

// Usage
// The button will have an aspect ratio 3:2 (66%)
<Aspect ratio={66}>
  <Button variant="contained">{children}</Button>
</Aspect>;
```

</details>

Then we can add a `Container` component that wraps the whole grid so it's max width is limited and consistent. For accessibility correctness we should change it's component to `main` since it contains the main content of our page. We can also vertically center the board using css flexbox and `height: '100vh'` (`vh` represents viewport height so 100 is always the height of current window).

```tsx
const Board: FC = () => (
  <Container
    maxWidth="sm"
    component="main"
    sx={{
      display: 'flex',
      flexDirection: 'column',
      justifyContent: 'center',
      height: '100vh'
    }}
  >
    <Grid container spacing={1}>
      <Square>1</Square>
      {/* ... */}
    </Grid>
  </Container>
);
```

### Functionality

Now that we have some basic layout done, we can start working on implementing the functionality of tic tac toe. For a game of tic tac toe to play out, we need to keep track of two things. State of the board and which player is supposed to go next. For both of these things we can learn the `useState` hook.

```ts
const Board: FC = () => {
  // State
  const [player, setPlayer] = useState<Player>('X');
  const [board, setBoard] = useState<BoardState>({});

  // ...
};
```

With TypeScript we can neatly declare what values our two states should accept. For Player type we can use the `'X'` and `'O'` string literal values.

```ts
type Player = 'O' | 'X';
```

Since we know that our board has exactly 9 fields and each field will either be empty or selected by either player we have few options.

First and the simplest approach would be to use an array of optional players but this does not limit the board to have exactly 9 values.

```ts
type BoardState = (Player | undefined)[];
```

Next option that solves the length problem is to use a tuple type. This type technically describes our board perfectly but from a code style perspective is not very clean and readable. It would also make it harder to insert elements into arbitrary indexes.

```ts
type BoardState = [
  Player?,
  Player?,
  Player?,
  Player?,
  Player?,
  Player?,
  Player?,
  Player?,
  Player?
];
```

Here TypeScript's utility types can come to rescue. We can write out the expected indexes as a numeric literal type (there are also more advanced automatic options but for this use case this is sufficient). With these indexes we can create a `Partial` `Record` of players. This will allow us to write to an arbitrary index of our "array" object and also provides a neat and safe type to describe our indexes.

```ts
type Indexes = 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8;
type BoardState = Partial<Record<Indexes, Player>>;
```

Now that we have our state described, we can move on to the next task, implementing a function that sets the board's value on a given index and switches to the next player.

```ts
const Board: FC = () => {
  // State
  const [player, setPlayer] = useState<Player>('X');
  const [board, setBoard] = useState<BoardState>({});

  // Handlers
  const onSquareClicked = (index: Indexes) => {
    // Disallow clicking on already set square
    if (board[index]) {
      return;
    }

    // Mark square with current player's symbol
    setBoard(b => ({ ...b, [index]: player }));
    // Switch to other player
    setPlayer(p => (p === 'O' ? 'X' : 'O'));
  };

  // ...
};
```

> In both cases we want to update the value based on the previous one, therefore we use the function setter variant that provides us with the previous value. With the board we want to keep the old state and just add the new change. For the player we want to set it to the other one.

### Mouse events

In order to interact with our app, we need to implement and use event handlers. React normalizes events so that they have consistent properties across different browsers. There are many different events and for handling the direct interaction (click or touch) we can use the `onClick` handler. In general, any DOM element can have a `onClick` handler, but there are few recommendations to keep in mind. Mostly for accessibility purposes, it's a good practice to provide an `onClick` handler only on elements that are supposed to be interactive. You can see this property with Chrome's inspect element tool under the `Role` key.

<center>

![Element role displayed in Chrome dev tools](./assets/elementRole.png)

</center>

This makes sure that for example users that can't use a mouse, can select this element by hitting tab on their keyboard.

Since `Button` is supposed to be interactive and MaterialUI follows these accessibility principles, it is the correct element to provide a `onClick` handler to. You can test it out with this code.

```tsx
<Button
  variant="contained"
  onClick={() => alert(children)}
  sx={{ position: 'absolute', width: '100%', height: '100%' }}
>
```

Now that our `Square` component is properly clickable, we can expand it to expect a callback that is executed when it is clicked.

```tsx
type Props = {
  onClick: () => void;
};

const Square: FC<Props> = ({ onClick, children }) => (
  <Grid item xs={4}>
    <Box sx={{ position: 'relative', pb: '100%' }}>
      <Button
        variant="contained"
        onClick={onClick}
        sx={{ position: 'absolute', width: '100%', height: '100%' }}
      >
        {children}
      </Button>
    </Box>
  </Grid>
);
```

This change will give us a compilation error since all usages of the `Square` component in `Board` are now expecting `onClick` prop that they did not receive. Let's fix that.

```tsx
<Grid container spacing={1}>
  {([0, 1, 2, 3, 4, 5, 6, 7, 8] as const).map(i => (
    <Square key={i} onClick={() => onSquareClicked(i)}>
      {board[i] ?? i}
    </Square>
  ))}
</Grid>
```

Instead of copy pasting same code 9 times we can change it an array of components. We simply start with an array of our indexes (the `as const` is there so TypeScript interprets them as literals) and then `map` them into an array of `Square` components.

> You can notice that a new prop `key={i}` is now provided for the `Square` component. We will explain it's function in a later lecture.

### Icons

Now to finalize our Square component we can use `Cross` and `Circle` icons instead of rendering plain text. Material UI provides a large set of consistent and clean icons. You can [browse through them here](https://mui.com/components/material-icons/) and [read the documentation here](https://mui.com/components/icons/).

We will be using these two icons for our players:

```ts
import Cross from '@mui/icons-material/Clear';
import Circle from '@mui/icons-material/PanoramaFishEye';
```

To keep our components small and simple we can extract this logic into a new `PlayerIcon` component which we can use in our `Square` component.

```tsx
const PlayerIcon: FC = ({ children }) => {
  switch (children) {
    case 'X':
      return <Cross sx={{ color: 'red', fontSize: 'inherit' }} />;
    case 'O':
      return <Circle sx={{ color: 'blue', fontSize: 'inherit' }} />;
    default:
      return <div>{children}</div>;
  }
};
```

And that's all we will spoil from this week's task. You can freely use any code from these materials in the assignment but your own creative solutions can and will be awarded.

<center>

![Preview of how our Tic Tac Toe app looks now](./assets/basicTicTacToe.png)

</center>
