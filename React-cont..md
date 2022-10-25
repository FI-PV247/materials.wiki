This lesson is aimed at building on your React basics knowledge. Now, we are going to show you the ways of doing things even better than in the previous lesson. All examples extend the Tic-Tac-Toe game created in the previous lesson.

## Fragments

React fragments are used to group JSX elements without the need to create unnecessary DOM elements. In earlier versions of React, they were not available. If you wanted to return multiple React elements, you had to wrap them into a `<div />` element or an array. Let's demonstrate with an example.

So let's say we want to have a component with 2 child elements.

```tsx
const Title = () =>(
	<h1>I am the first line</h1>
	<p>Hello, my name is second line</p>
);
```

This is not allowed even in the newest version of React. You always have to return a single React element.

**Before:**

```tsx
const Title = () => (
  <div>
    <h1>I am the first line</h1>
    <p>Hello, my name is second line</p>
  </div>
);
```

We wrapped our 2 child elements in a redundant `div`. While this works in this case, you may be required to use specific element structure because of styling and you also don't wan't your source code littered with redundant `div`s.

**With fragments:**

```tsx
const Title = () => (
  <>
    <h1>I am the first line</h1>
    <p>Hello, my name is second line</p>
  </>
);
```

Now if we inspect the resulting HTML there are no redundant elements in the DOM. Instead of using `<>` you can also use `<Fragment>` imported from `React` if you f.e. need to assign a `key` to it.

## Conditional rendering

With inline JavaScript we can easily show/hide parts of the component tree. The simplest example of conditional rendering can look something like this.

```tsx
type Props = { name: string; isMe: boolean };
const Chip: FC<Props> = ({ name, isMe }) => (
  <div>
    {name}
    {isMe && <PersonIcon title={"It's you"} />}
  </div>
);
```

Let's say we have this `Chip` component that can be used for listing users. We can use the `isMe` prop to distinguish current user from the others by conditionally showing an icon next to the name.

Why this example works? First of all you need to know that there are values which if passed to JSX, nothing get's rendered.

```tsx
<div>
  {true}
  {false}
  {''}
  {[]}
  {null}
  {undefined}
</div>
```

Next, we need to talk about how JavaScript evaluates boolean expressions. They are evaluated lazily, always returning first value that makes evaluating the rest redundant, so for `||` chain it's the first **truthy** value and for `&&` chain it's the first **falsy** value.

```ts
console.log(0 || 'foo' || 'goo'); // 'foo'
console.log('foo' && 0 && 'goo'); // 0
```

And this is why we can write the expression in the first example and it behaves as expected. If `isMe` is `false` the whole expression returns false, therefor nothing gets rendered. If `isMe` is `true`, last truthy expression is returned which is the `PersonIcon` component.

> Keep in mind that not all falsy values will not be rendered by React. A common mistake is using array `.length` as a condition to check for empty array.

```tsx
// This example will render '0' for empty array here
<>{arr.length && <div>There are {arr.length} results</div>}</>

// By using double negation `!!` we can safely coerce length to boolean
<>{!!arr.length && <div>There are {arr.length} results</div>}</>
```

We can also use conditional rendering to instead of hiding parts of the app, show different elements. We will use an example from the assignment for demonstration.

```tsx
switch (children) {
  case 'X':
    return <Cross sx={{ color: 'red', fontSize: 'inherit' }} />;
  case 'O':
    return <Circle sx={{ color: 'blue', fontSize: 'inherit' }} />;
  default:
    return <div>{children}</div>;
}
```

Depending on the value of `children` a different JSX will be returned. This example can also be written differently:

**Using boolean operators**

```tsx
<>
  {children === 'X' && <Cross sx={{ color: 'red', fontSize: 'inherit' }} />}
  {children === 'O' && <Circle sx={{ color: 'blue', fontSize: 'inherit' }} />}
  {children !== 'X' && children !== 'O' &&  <div>{children}</div>}
<>
```

**Using ternary operators**

```tsx
<>
  {children === 'X' ? (
    <Cross sx={{ color: 'red', fontSize: 'inherit' }} />
  ) : children === 'O' ? (
    <Circle sx={{ color: 'blue', fontSize: 'inherit' }} />
  ) : (
    <div>{children}</div>
  )}
</>
```

However, to prevent shooting yourself in the foot, [preferably use ternaries rather than && in JSX](https://kentcdodds.com/blog/use-ternaries-rather-than-and-and-in-jsx).

## Lists and keys

Another common use case is iterating over an array and mapping it to a list of components. Because of this, React also accepts arrays wherever `ReactNode` is expected (f.e. return of function components). Every time an array is used instead of single component, React requires us to add to each element a `key` prop. In previous lecture we used an array to map board indexes to `Square` components.

```tsx
<Grid container spacing={1}>
  {([0, 1, 2, 3, 4, 5, 6, 7, 8] as const).map(i => (
    <Square key={i} onClick={() => onSquareClicked(i)}>
      {board[i] ?? i}
    </Square>
  ))}
</Grid>
```

**Keys** are used by React to identify individual elements of the array. They must be unique and they also should stay the same for individual elements no matter the order. These keys are then used to rerender only the elements that changed. Using array indexes is not recommended since if the order of items change, also their keys change. The `key` prop always needs to be on the top-most element you are rendering in an array.

## Forms

HTML form elements work a little bit differently than static elements because they naturally need to store user input. There are 3 basic HTML form elements: `input`, `textarea`, `select`.

In React there are two approaches we can choose when dealing with form components. They can either be **controlled** or **uncontrolled**. The main difference is that **controlled** elements have their value directly controlled by React while with **uncontrolled** elements, you must access their value through their DOM reference.

Let's demonstrate the differences in an example. To create a new controlled input element we need a state (`useState` hook) and a `onChange` handler.

```tsx
const ControlledForm = () => {
  // We need to provide an initial value to our state
  const [email, setEmail] = useState('');
  return (
    <form
      onSubmit={e => {
        e.preventDefault();
        console.log({ email });
      }}
    >
      <input value={email} onChange={e => setEmail(e.target.value)} />
      <button>Submit</button>
    </form>
  );
};
```

> We must provide an initial value to the `useState` hook, otherwise React would interpret the input as uncontrolled at first and then complain that you are switching between two approaches after setting its value.

To create an uncontrolled input, we must provide it with an `id` in order to find it in our form in `onSubmit` event.

```tsx
const UncontrolledForm = () => (
  <form
    onSubmit={e => {
      e.preventDefault();
      console.log({
        email: (e.target as any)['email']?.value
      });
    }}
  >
    <input id="email" />
    <button>Submit</button>
  </form>
);
```

## React Router

Although Single Page Applications are only single page, that does not mean they can't use different url's for different parts of the app.

React Router provides us with easy to set up system that conditionally renders our components based on the browser url. This is how a basic React Router setup can look.

To use React Router in DOM we need to install the dependency (type definitions are already shipped with this package, therefore, there is no need to install them separately):

```
yarn add react-router-dom
```

Library `react-router-dom` also includes `react-router` base library as its dependency and provides us with browser-specific functionality and components such as `Link` to use in DOM.

```tsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';

const App = () => (
  <BrowserRouter>
    <div>
      {/* Navigation will be rendered on all pages */}
      <nav>
        <ul>
          <li>
            <Link to="/">Home</Link>
          </li>
          <li>
            <Link to="/users">Users</Link>
          </li>
        </ul>
      </nav>
      <Routes>
        {/* Display index page only if pathname is "/" */}
        <Route path="/" element={<Home />} />

        {/* Display page about users, if pathname is "/users" */}
        <Route path="/users" element={<Users />} />

        {/* Display child routes of users page, if pathname is "/users" */}
        <Route path="/users/*" element={<Users />} />

        {/* Display page about the specific user, if pathname contains a param named "id" */}
        <Route path="/users/:id" element={<UserProfile />} />

        {/* Fallback page to show if no other route matches, and setting its `variant` prop to "NotFound" */}
        <Route element={<Error variant="NotFound" />} />
      </Routes>
    </div>
  </BrowserRouter>
);

export default App;
```

Extra: In order to render child routes, `<Outlet>` component is used in the parent route. For more information, [read here](https://reactrouter.com/en/main/components/outlet).

### URL Parameters

We often want to use not only static routes but also have routes that contain some variable that we can use, like id of the object we want to show. We can use route parameters for that. To specify a parameter for a route, you need to prefix that segment with `:`. We can have multiple parameters and their names are defined by the names provided in the path.

```tsx
// Will have one parameter `{ id: string }`
<Route path="/users/:id" exact component={Users} />

// Will have two parameters `{ id: string; post: string }`
<Route path="/users/:id/post/:post" exact component={Posts} />
```

To access the url parameters, you have two options:

1. Either read them from props of a component passed to `Route`s `component` prop. In TypeScript you can set its props to `RouteComponentProps<T>` type, where `T` is an object containing all the params as keys.
2. Second option is to use the `useParams` hook. Again provide a type to its first generic argument to get proper typings.

```tsx
const Users: FC<RouteComponentProps<{ id: string }>> = ({ match }) => (
  <h2>User {match.params.id}</h2>
);

const Posts = () => {
  const { id, post } = useParams<{ id: string; post: string }>();
  return (
    <h2>
      Post {post} of user {id}
    </h2>
  );
};
```

### Query string

React Router does not directly support using query string values but easily add this functionality using vanilla JavaScript's `URLSearchParams` class. Query string starts with the `?` symbol symbol at the end of a url. After that you can use `key=value` pairs separated by `&`.

```tsx
// Example using a youtube's video link https://www.youtube.com/watch?v=dw7U3BYMs4U&ab_channel=SteveMould
const params = new URLSearchParams('?v=dw7U3BYMs4U&ab_channel=SteveMould');
params.get('v'); // 'dw7U3BYMs4U'
params.get('ab_channel'); // 'SteveMould'
```

In react router we can combine it with the `useLocation` hook and wrap it in a custom hook (more about custom hooks next lecture) for easy reuse.

> `Route` with `exact` flag will ignore the query string part of the url so you can safely use query strings to preserve state that is important when sharing a url and it won't affect your apps routing.

```ts
const useQueryString = () => new URLSearchParams(useLocation().search);
```

<details>
  <summary>

Here is a more advanced version that instead of returning `URLSearchParams` object that you need to call `.get` on, returns a plain object that can also be typed with generic argument.

  </summary>

```ts
const useQueryString = <T extends Record<string, string>>() => {
  const params = new URLSearchParams(useLocation().search);
  return [...params.entries()].reduce(
    (obj, [key, value]) => ({
      ...obj,
      [key]: value
    }),
    {} as T
  );
};

// Usage
const params = useQueryString<{ v: string; ab_channel: string }>();
params.v; // 'dw7U3BYMs4U'
params.ab_channel; // 'SteveMould'
```

</details>

### Navigation

You can't use normal `a` links with `href` attribute to navigate your single page application. Using these links causes the page to reload which is not what we want in SPA. To navigate between routes correctly we have two options:

#### `Link`

`Link` component from `react-router-dom`. This component server as replacement for `a` links and provides unstyled element.

```tsx
// Make sure to import from correct package, Link component is also in @mui/material
import { Link } from 'react-router-dom';

const Nav = () => <Link to="/users">Users</Link>;
```

Since we are using MUI, we would like to properly style it using MUI's components.

```tsx
// Here we need to rename one of the imported Link components
import { Button, Link } from '@mui/material';
import { Link as RouterLink } from 'react-router-dom';

const Nav = () => (
  <>
    {/* Inline text link */}
    <Link component={RouterLink} to="/users">
      Users
    </Link>
    {/* Button link */}
    <Button
      component={RouterLink}
      to="/users" /* `variant="text"` is default */
    >
      Users
    </Button>
  </>
);
```

#### `useHistory`

There is also a hook option to use for navigation. This is useful for indirect route manipulation, for example if you want to redirect user to home page after logging in. This hook returns a [history](https://reactrouter.com/web/api/history) object that can be used to read and manipulate page history.

```tsx
const Login = () => {
  // History
  const { push } = useHistory();

  return (
    <form
      onSubmit={async e => {
        e.preventDefault();
        // Send login request to BE
        const response = await fetch('/api/login', {
          method: 'POST' /* ... */
        });

        if (response.ok) {
          // Redirect to homepage after successful login
          push('/');
        }
      }}
    >
      {/* ... */}
    </form>
  );
};
```

Most notable functions you get access to through `history` object are:

- `push(path, [state])` - Pushes a new entry onto the history stack
- `replace(path, [state])` - Replaces the current entry on the history stack. Useful when you don't want to fill browser history with many changes, f.e. updating query string
- `goBack()` - Same as clicking back button in browser

## Theming

Often you want to declare a consistent set of rules for the styling of your app, a theme. It is recommended to extract repeating values in your CSS/JS into constants (good programming practice). For example you may want all of your title texts to have the same font size, and all your components have the consistent padding in the application. To avoid unwanted _"magic values"_ it's much smarter to extract your paddings, colors etc. into constants. Then, you can easily change them for all your elements in one place. We are going to show you the MUI's approach.

The theme specifies the color of the components, darkness of the surfaces, default variants of buttons, etc.

If you wish to customize the theme, you need to use the `ThemeProvider` component in order to inject a theme into your application. However, this is optional, MUI components come with a default theme.

```tsx
import { createTheme } from '@mui/material/styles';

export const theme = createTheme({
  palette: {
    primary: {
      main: '#E20074',
      dark: '#8c0048'
    },
    text: {
      primary: '#4B4B4B'
    }
  }
});
```

`ThemeProvider` relies on the context feature of React to pass the theme down to the components, so you need to make sure that the `ThemeProvider` is a parent of the components you are trying to customize.

```tsx
const App = () => (
  <MuiThemeProvider theme={theme}>{/* Rest of you app */}</MuiThemeProvider>
);
```

### Dark mode

With MUI theme, you can easily turn on the default dark mode style. You simply need to set the `palette.mode` property of you theme to `'dark'`. This changes some of the default colors like backgrounds and text.

```tsx
export const theme = createTheme({
  palette: {
    mode: 'dark'
  }
});
```

In order for the background of your app to change to the dark color, you should also use the `CssBaseline` component. This component is similar to `sanitize.css` collection of styles you've used in previous assignment and it servers teh same purpose.

```tsx
const App = () => (
  <ThemeProvider theme={theme}>
    <CssBaseline />
    {/* Rest of you app */}
  </ThemeProvider>
);
```
