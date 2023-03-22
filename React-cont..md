This lesson is aimed at building on your React basics knowledge and introducing more React specific concepts. All examples extend the Tic-Tac-Toe game created in the previous lesson.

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
type Props = { name: string; isMe?: boolean };
const Chip = ({ name, isMe }: Props) => (
  <div>
    {name}
    {isMe && <PersonIcon title="It's you" />}
  </div>
);
```

Let's say we have this `Chip` component that can be used for listing users. We can use the `isMe` prop to distinguish current user from the others by conditionally showing an icon next to the name.

Why this example works? First of all you need to know that there are values which if passed to JSX, don't render at all. Those are:

```tsx
<>
  {true}
  {false}
  {''}
  {[]}
  {null}
  {undefined}
</>
```

Next, we need to talk about how JavaScript evaluates boolean expressions. They are evaluated lazily, always returning first value that makes evaluating the rest redundant, so for `||` chain it's the first **truthy** value and for `&&` chain it's the first **falsy** value.

```ts
console.log(0 || 'foo' || 'goo'); // 'foo'
console.log('foo' && 0 && 'goo'); // 0
```

And this is why we can write the expression in the first example and it behaves as expected. If `isMe` is `false`, the whole expression returns **false**, therefore nothing gets rendered. If `isMe` is `true`, last truthy expression is returned which is the **PersonIcon** component.

Keep in mind that not all falsy values won't show up in resulting HTML. A common mistake is with receiving `0` when using array `.length` as a condition to check for empty array.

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

Another common use case is iterating over an array and mapping it to a list of components. Because of this, React also accepts arrays wherever `ReactNode` is expected (f.e. return of function components). Every time an array is used instead of single component, React requires us to add a `key` prop to each element. In previous lecture we used an array to map board indexes to `Square` components.

```tsx
<Grid container spacing={1}>
  {([0, 1, 2, 3, 4, 5, 6, 7, 8] as const).map(i => (
    <Square key={i} onClick={() => onSquareClicked(i)}>
      {board[i] ?? i}
    </Square>
  ))}
</Grid>
```

**Keys** are used by React to identify individual elements of the array. They must be unique and they also should stay the same for individual elements no matter the order. These keys are then used to rerender only the elements that changed. Using array indexes is not recommended since if the order of items change, their keys change as well. The `key` prop always needs to be on the top-most element you are rendering in an array.

## Controlled vs Uncontrolled elements

Interactive HTML elements like form elements work a little bit differently than static elements because they need to store their state. There are 3 basic HTML form elements: `input`, `textarea`, `select` and also other interactive elements like `details` or `dialog`.

In React there are two approaches we can choose when dealing with interactive HTML elements. They can either be **controlled** or **uncontrolled**. The main difference is that **controlled** elements have their value directly controlled by React while with **uncontrolled** elements, the state is handled by the HTML itself and you must access their value through their DOM reference.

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

To create an uncontrolled input, we must provide it with an `name` in order to find it in our form in `onSubmit` event.

```tsx
const UncontrolledForm = () => (
  <form
    onSubmit={e => {
      e.preventDefault();
      console.log({ email: (e.target as any).email?.value });
    }}
  >
    <input name="email" />
    <button>Submit</button>
  </form>
);
```

## Routing in React

Although Single Page Applications are only single page, that does not mean they can't use different url's for different parts of the app.

We will be using a package, that is currently in beta version, but is very promising and provides complete type-safety. Another option is to use React router, which is also a solid option.

### How to setup

As mentioned above, tanstack router is still in beta version and docs for it are not fully completed. You can view this repository, where I created step-by-step guide, on how to start new project with Vite and implement basic tanstack router.

You need to install tanstack react-router package

```
npm install @tanstack/react-router@beta
```

This library includes all building blocks that we're going to need. Note that tanstack router docs want you to install `@tanstack/router` and work with components from this package, but it won't work :)

### Create root route

```ts
import { RootRoute } from '@tanstack/react-router';

const rootRoute = new RootRoute();
```

If you want to have some layout, that will apply to all of your routes, you can specify it here in rootRoute like this:

```tsx
const rootRoute = new RootRoute({
  component: () => (
    <div>
      <nav>My navigation</nav>

      {/* This element will render component, that is specified in a certain route. 
          For instance if current location is "/blog", it will render component `() => <h1>Blog Index</h1>`... 
          It will render null if current location is "/"
      */}
      <Outlet />
    </div>
  )
});
```

Create another route by calling `new Route()`. To achieve maximum type safety, you need to specify `getParentRoute` callback for each route. Let's start by creating index route.

> It might seem we've already created root route, but if we want to create any subroutes (for example `/blog`), we need to also create `indexRoute` and specify parent route as `rootRoute`

```tsx
const rootRoute = new RootRoute();

const indexRoute = new Route({
  getParentRoute: () => rootRoute,
  path: '/',
  component: () => (
    <div>
      <h1>Index</h1>
    </div>
  )
});
```

Let's also create already mentioned sub-route `/blog`. Again, we first create a route, that has `rootRoute` set as parent route. Then, we create index route, that has `blogRoute` set as parent route.

```tsx
const blogRoute = new Route({
  getParentRoute: () => rootRoute,
  path: '/blog'
});

const blogIndexRoute = new Route({
  getParentRoute: () => blogRoute,
  path: '/',
  component: () => <h1>Blog Index</h1>
});
```

### Splat/Wildcard routes

Let's imagine that each blog has its own "slug" and we can route each blog post as `/blog/slug`. We can do it with tanstack router using `$`

> Note that now we don't create both postRoute and postIndexRoute. As long as we don't want to create any subroute for /blog/slug, we don't need to create index route.

```tsx
const postRoute = new Route({
  getParentRoute: () => blogRoute,
  path: '$slug',
  component: () => {
    const { slug } = useParams();

    return <h1>Blog Post: {slug}</h1>;
  }
});
```

Inside a page /blog/slug, we can determine on what slug we're currently at by calling `const { slug } = useParams()`. We can then fetch data from API for this slug for example.

### Not found route

If user wants to access a route, that does not exist, we may want to display him some 404 page. We can achieve it like this. See [Route matching](https://tanstack.com/router/v1/docs/guide/route-matching) how it works.

```tsx
const notFoundRoute = new Route({
  getParentRoute: () => rootRoute,
  path: "*",
  component: () => <h1>Not Found</h1>,
})
```

### Route tree

We need to specify `routeTree`, that will later be passed to Router. We specify each route and add subroutes as children. Note that for example `blogIndexRoute` is a child of `blogRoute`

```ts
const routeTree = rootRoute.addChildren([
  indexRoute,
  blogRoute.addChildren([blogIndexRoute, postRoute]),
  notFoundRoute
]);
```

### Router and types

Finally, we can create our router. In order to have great type safety, we need to augment `@tanstack/react-router` module.

```ts
const router = new Router({ routeTree: routeTree });

declare module '@tanstack/react-router' {
  // eslint-disable-next-line @typescript-eslint/consistent-type-definitions
  interface Register {
    router: typeof router;
  }
}
```

We can then use our router like this in `App` component:

```tsx
function App() {
  return <RouterProvider router={router} />;
}
```

### Query string

Query string starts with the `?` symbol at the end of a URL, and can be used e.g. for choosing the appearance of a page, or jumping to positions in multimedia content. After the `?` symbol, you can use `key=value` pairs separated by `&`.

With tanstack query, we can create fully type safe query parameters on each route. Even before React router v6, developers needed to handle search params with vanilla javascript. You can read more about tanstack search (query) params [here](https://tanstack.com/router/v1/docs/guide/search-params).

Simple example, on how to use search param `page` in `/blog` route. We will use [zod](https://zod.dev/) for typescript object validation. We can create `blogSearchSchema` to specify shape of search params for `/blog` route.

```tsx
const blogSearchSchema = z.object({
  page: z.number().optional()
});
```

Then, we need to add `validateSearch` callback for our `/blog` Route.

```tsx
const blogRoute = new Route({
  getParentRoute: () => rootRoute,
  path: '/blog',
  validateSearch: search => {
    return blogSearchSchema.parse(search);
  }
});
```

Then, you can specify `search` prop for `Link` component that is used for navigation. VScode will suggest you correct search param `page` and will also check type of this param.

```tsx
<Link to="blog" search={{ page: 1 }}>
  To Blog index
</Link>
```

### Navigation

You can't use normal `a` links with `href` attribute to navigate your single-page application. Using these links causes the page to reload which is not what we want in SPA. To navigate between routes correctly we have two options:

#### `Link`

Mentioned above.

#### `useNavigate`

There is also a hook option to use for navigation. This is useful for indirect route manipulation, for example, if you want to redirect user after clicking submit button of a login form.

```tsx
const indexRoute = new Route({
  getParentRoute: () => rootRoute,
  path: '/',
  component: () => {
    const navigate = useNavigate();

    return (
      <div>
        <button onClick={() => navigate({ to: '/blog', search: { page: 1 } })}>
          Button navigates to blog route
        </button>
      </div>
    );
  }
});
```

## Theming

Often you want to declare a consistent set of rules for the styling of your app, a theme. It is recommended to extract repeating values in your CSS/JS into constants (good programming practice). For example you may want all of your title texts to have the same font size, and all your components to have consistent padding across whole application. To avoid unwanted _"magic values"_ it's much smarter to extract your paddings, colors etc. into constants. Then, you can easily change them for all your elements in one place. We are going to show you the MUI's approach.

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

In order for the background of your app to change to the dark color, you should also use the `CssBaseline` component. This component is similar to `sanitize.css` collection of styles you've used in previous assignment and it servers the same purpose.

```tsx
const App = () => (
  <ThemeProvider theme={theme}>
    <CssBaseline />
    {/* Rest of you app */}
  </ThemeProvider>
);
```
