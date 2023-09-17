State management has always been a vital yet somewhat dreadful of working with React.

While managing a state locally, inside one class component, was pretty easy and straightforward, managing a global state that a large portion of your app should have access to, was really painful. The main problem was that React by default did not provide a way to manage the data globally across the application.

Because of this, third-party libraries like Redux, Recoil, Zustand, or Jotai were created. If you wanted to use React in larger applications you had to also learn these libraries.

React came up with its own solution in version 16.3.0 (new context API) and then improved it further in version 16.8.0 (Hooks). Today you don't really need any third-party global state management libraries and React's context API will suffice.

## Why global state

While having components self-sufficient and not relying on their context is great, there are cases where you need to share some data across your whole application. Some examples may include user preferences, your app theme, translations, or backend data cache.

We have already used multiple contexts already, the mui's `ThemeProvider` and react-router's `BrowserRouter`. Both of these components provide a global state for all their other components to use.

Let's demonstrate how a global state can help make our application easier to maintain with a simple localization global state.

```ts
// src/localization/en.ts
export default {
  'app.title': 'Example application',
  'app.description': 'This example is used to understand localization.',
  'change_language': 'Change language',
  'cs': 'Czech',
  'en': 'English'
};

// src/localization/cs.ts
export default {
  'app.title': 'Príklad aplikácie',
  'app.description': 'Tento príklad slúži na pochopenie lokalizácie.',
  'change_language': 'Změnit jazyk',
  'cs': 'Čeština',
  'en': 'Angličtina'
};

// src/localization/index.ts
import en from './en';
import cs from './cs';

export default { en, cs };
```

With this data, you can use localization like this:

```tsx
// @mui imports ...

import localization from '../localization';

const LocalizationSwitch = () => {
  const [language, setLanguage] = useState<'en' | 'cs'>('en');
  const currentLoc = localization[language];
  return (
    <FormControl component="fieldset">
      <FormLabel component="legend">{currentLoc['change_language']}</FormLabel>
      <RadioGroup
        value={language}
        onChange={e => setLanguage(e.target.value as never)}
      >
        {['en', 'cs'].map(l => (
          <FormControlLabel
            key={l}
            value={l}
            control={<Radio />}
            label={currentLoc[l]}
          />
        ))}
      </RadioGroup>
    </FormControl>
  );
};
```

This example works perfectly. You have the current language saved in a state. All the labels are localized by accessing the localization based on the current language. You can also change the language by changing the state.

But what if we now want to use the `language` state in the rest of our application? Since we can only pass state from top to bottom of React component tree we would need to move our language state to the topmost component that needs it and then pass it back down to our `LocalizationSwitch` component as a prop.

## Prop drilling

If our component tree is simple like the example below, it isn't a big deal to pass add a new prop to the `LocalizationSwitch` and just pass it from `App`

```
App
  LocalizationSwitch
```

But what if our component tree is much more complex?

```
App
  Layout
    Toolbar
      LocalizationSwitch
```

Now we would need to pass this prop through multiple components in order to get it to our `LocalizationSwitch` component. This is only the first part of our problem, how to get the localization state back to the `LocalizationSwitch` so it can change it. We also need to pass the `language` state to all other components in our application that need it for localization. You can imagine how inefficient and tedious this would be.

This is called **prop drilling** and it is an anti-pattern that makes your code less flexible, longer, and much harder to refactor and maintain.

## React Context

The concept is pretty easy and straightforward. When you need to create a global state, you'll find the common ancestor of all the components that need this state and create the state there. So far same approach as in the previous example. But the main difference is that you don't send this state to props of all the children of the component, instead you wrap these child components with a `Context.Provider`. This provider is holding the state information and when some descendant needs this state, it can access the data with `useContext` hook, no matter how deep in the component hierarchy it is. We can also use a `Context.Consumer` that uses render props to provide you with the state.

First, we need to create the context with `createContext` function. Since we are using TypeScript, we also need to type it.

```ts
type LanguageState = ['en' | 'cs', Dispatch<SetStateAction<'en' | 'cs'>>];

export const LanguageContext = createContext<LanguageState>(undefined as never);
```

> `createContext` accepts one argument, the default value that is returned is the context accessed outside of any context provider. Since we have no meaningful default value to provide, we can use `undefined` with `as never` cast to silence TypeScript.

Now that we have our context, we need to create a provider for it and set its value.

```tsx
const App = () => {
  const languageState = useState<'en' | 'cs'>('en');
  return (
    <LanguageContext.Provider value={languageState}>
      <Layout />
    </LanguageContext.Provider>
  );
};
```

Finally, we can use the `useContext` hook to access the state, no additional props or changes in other components are required.

```tsx
const LocalizationSwitch = () => {
  const [language, setLanguage] = useContext(LanguageContext);
  // ...
};
```

### Wrapping the context

Often, it's cleaner and safer to not expose the context to your whole application but only export hooks that provide limited access to it and wrap some common logic. This is a common case with libraries using a Context API like the `ThemeProvider` that does not expose the context itself but only this provider component.

```tsx
import localization from '../localization';

type Languages = keyof typeof localization;
type LocalizationKeys = keyof typeof localization[Languages];
type LanguageState = [Languages, Dispatch<SetStateAction<Languages>>];

const LanguageContext = createContext<LanguageState>(undefined as never);

// Wrapped context provider
export const LanguageProvider: FC = ({ children }) => {
  const languageState = useState<Languages>('en');
  return (
    <LanguageContext.Provider value={languageState}>
      {children}
    </LanguageContext.Provider>
  );
};

// Only used by language switch
export const useLanguage = () => useContext(LanguageContext);

// Convenience hook for localizing translations
export const useTranslation = () => {
  const [language] = useContext(LanguageContext);
  return (key: LocalizationKeys) => localization[language][key];
};
```

Now we don't need to hold the language state in our `App` and the whole system is nicely wrapped.

```tsx
const App = () => (
  <LanguageProvider>
    <Layout />
  </LanguageProvider>
);
```

And the updated usage:

```tsx
const LocalizationSwitch = () => {
  const [language, setLanguage] = useLanguage();
  const t = useTranslation();
  return (
    <FormControl component="fieldset">
      <FormLabel component="legend">{t('change_language')}</FormLabel>
      <RadioGroup
        value={language}
        onChange={e => setLanguage(e.target.value as never)}
      >
        {(['en', 'cs'] as const).map(l => (
          <FormControlLabel
            key={l}
            value={l}
            control={<Radio />}
            label={t(l)}
          />
        ))}
      </RadioGroup>
    </FormControl>
  );
};
```

Usage of localization in other components:

```tsx
const Toolbar = () => {
  const t = useTranslation();
  return (
    <AppBar>
      <Toolbar>
        <Typography component="h1" variant="h3">
          {t('app.title')}
        </Typography>
        {/* ... */}
      </Toolbar>
    </AppBar>
  );
};
```

### Multiple context providers

What happens if we have multiple context providers in our component tree? It works similarly to how error handling inside try/catch block handles thrown errors. When you use a `useHook` (or `Consumer` component), they look for their nearest `Provider` higher in the tree. If none is found, the value that was provided to the `createContext` is used. This can be useful when you need to override a context in a specific part of an application.

> For example, you can have a settings menu where user can change their theme preferences, and to provide a preview you can wrap it in a new theme provider that receives the current changes.

Let's demonstrate the context overriding the example below:

```tsx
const ExampleContext = createContext<number>(1);

const Example: FC = () => {
  const index = 2;
  const firstProps = useContext(ExampleContext);
  return (
    <ExampleContext.Provider value={index}>
      <ExampleContext.Consumer>
        {secondProps => (
          <ExampleContext.Provider value={3}>
            <ExampleContext.Consumer>
              {thirdProps => (
                <>
                  {thirdProps}
                  <ExampleContext.Provider value={index}>
                    <ExampleContext.Consumer>
                      {fourthProps => <>{fourthProps}</>}
                    </ExampleContext.Consumer>
                  </ExampleContext.Provider>
                </>
              )}
            </ExampleContext.Consumer>
          </ExampleContext.Provider>
        )}
      </ExampleContext.Consumer>
    </ExampleCtx.Provider>
  );
};
```

1. The `useContext` is used before any `Provider` is specified, so the `firstProps` contain value **1**.
1. The `secondProps` are just under the first `Provider`, so they contain value **2**.
1. The `thirdProps` are under the second `Provider`, so they contain value **3**.
1. The `fourthProps` are the same as the `secondProps`.

## 3rd party libraries

As mentioned before, Redux was a huge part of React ecosystem a while ago, but nowadays with React Context, it is not as important as before. Apart from Redux, there are more state management libraries that focus on other things than simply providing a global state.

### Redux Toolkit

Redux toolkit is an official package from the Redux team and it is now a preferred way of working with redux. It provides many useful helpers that avoid all the problems with the original Redux framework. Since none of us have worked with Redux Toolkit and we've used only older versions of Redux, it wouldn't be very productive to teach you out-of-date information. In our projects, Redux was replaced by other newer and more specialized libraries. React Query for handling Backend data and Final Form for handling form state.

### Final Form

As we mentioned previously, there are two approaches to handling forms and user input in React, controlled and uncontrolled. While a controlled approach may seem simpler and closer to the "React way" of handling it, it's not that optimal. Final Form is a form state management library that focuses on performance by giving you the option to select which changes you want to _subscribe_ to.

Thanks to the _subscription_ system, we can avoid constant rerendering of the whole form when its values change just like with an uncontrolled approach, but we also don't need to sacrifice the conveniences of the controlled approach, like being able to easily access the form state programmatically.

#### Getting started

We will demonstrate how to use Final Form on a sample project that uses a public API to query for MTG cards. We start with a simple form containing one controlled input, using only vanilla React and MUI components.

```tsx
const SearchForm = () => {
  const [params, setParams] = useSearchParams();

  // State
  const [query, setQuery] = useState(params.get('q') ?? '');

  // Handlers
  const onSubmit = (e: FormEvent) => {
    e.preventDefault();
    setParams({ q: query });
  };

  return (
    <Box component="form" onSubmit={onSubmit} sx={{ width: '100%' }}>
      <TextField
        id="query"
        label="Search"
        fullWidth
        variant="standard"
        value={query}
        onChange={e => setQuery(e.target.value)}
        InputProps={{
          endAdornment: (
            <InputAdornment position="end">
              <IconButton type="submit" size="large">
                <Search />
              </IconButton>
            </InputAdornment>
          ),
          sx: { typography: 'h3' }
        }}
      />
    </Box>
  );
};
```

> Full [source code](https://github.com/Haaxor1689/MTGCollection/tree/v2) can be found on github.

The input value is held in the `query` state and on submit we push its value to URL search parameters. It is then used by `SearchResults` component to send a request to our API and then results are rendered.

Let's add the final form library to our project:

```
npm i final-form react-final-form
```

#### Form component

The `Form` component is the core of react-final-form. It receives an `initialValues` object and `onSubmit` handler. Unlike the normal form `onSubmit`, you receive the form values directly. You can also provide **form-level validation** with a `validate` function that is run against the form values and that must return true in order for the form to submit. Then we need to hook up the provided `handleSubmit` to a DOM `form` element.

```tsx
const SearchForm = () => {
  const [params, setParams] = useSearchParams();
  return (
    <Form
      initialValues={{
        query: params.get('q') ?? ''
      }}
      onSubmit={values => {
        setParams({ q: values.query });
      }}
      render={({ handleSubmit }) => (
        <Box component="form" onSubmit={handleSubmit} sx={{ width: '100%' }}>
          {/* ... */}
        </Box>
      )}
    />
  );
};
```

#### Form fields

The next step is to adjust the inputs so they work with the react final form. For that, we will use the `useField` hook. This hook accepts the `id` of the form field we want to control and then an options object. In the options object, we can again specify a `validate` function if we want to add some **field-level validation**. We can also specify the **subscriptions** here to say when should the values update. This hook then returns an `input` and `meta` object.

- `input` object contains all the props that the DOM input element requires to function
- `meta` object contains other information about the input such as whether it was touched or if it has some errors

We can wrap this hook in a reusable component that sets it up with MUI's `TextField` component:

```tsx
type Props = {
  id: string;
} & Omit<TextFieldProps, 'value' | 'onChange' | 'onBlur' | 'error'>;

const TextInput = ({ id, helperText, ...props }: Props) => {
  const { input, meta } = useField(id, {
    subscription: { value: true, touched: true, error: true }
  });
  const hasError = meta.touched && meta.error;
  return (
    <TextField
      {...props}
      {...input}
      helperText={hasError ? meta.error : helperText}
      error={hasError}
    />
  );
};
```

We are subscribing only to `value`, `touched`, and `error` changes since any other changes will not what this component renders. This is also only a subscription to changes in field with provided `id` so if any other field changes, this field does not update.

To further improve this `TextInput` we should add the `validate` function to its props so we can provide field-level validation easily, but since there is no validation needed in the current example, let's not complicate it.

Now we can use this new `TextInput` in the search form:

```tsx
const SearchForm = () => {
  const [params, setParams] = useSearchParams();
  return (
    <Form
      initialValues={{
        query: params.get('q') ?? ''
      }}
      onSubmit={values => {
        setParams({ q: values.query });
      }}
      render={({ handleSubmit }) => (
        <Box component="form" onSubmit={handleSubmit} sx={{ width: '100%' }}>
          <TextInput
            id="query"
            label="Search"
            fullWidth
            variant="standard"
            InputProps={{
              endAdornment: (
                <InputAdornment position="end">
                  <IconButton type="submit" size="large">
                    <Search />
                  </IconButton>
                </InputAdornment>
              ),
              sx: { typography: 'h3' }
            }}
          />
        </Box>
      )}
    />
  );
};
```

Now we have successfully integrated Final Form into the application. We can easily add new inputs by adding them to the `initialValues` object and then adding a new `TextInput` with the correct `id`. Values we receive are automatically typed in the `onSubmit` method. We can also add error handling by providing `validate` callbacks and the `TextInput` component will show the errors by getting them from the form meta data.

### React Query

Caching is a hugely important part of building performant and optimal web services. While it's a big concern for backend technologies, we should also think about it on the frontend side. React Query helps with reducing redundant API calls and saving the client from downloading unnecessary data. React query handles fetching, caching, and updating backend data while keeping the need for manual data management to the minimum.

Start by adding the react-query package to your project

```
npm i @tanstack/react-query
```

Now we need to add the `QueryClientProvider`, a context provider that accepts an instance of `QueryClient` that we can optionally set up with some global options but the defaults are quite reasonable. What's great about React Query is its dev tools. We can add `ReactQueryDevtools` component into our app and we should see the React Query logo in bottom left corner of our app that opens the dev tools. These dev tools are automatically hidden in the production build.

```tsx
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: 0,
      refetchOnWindowFocus: false,
      staleTime: 3600000
    }
  }
});

const App = () => (
  <QueryClientProvider client={queryClient}>
    <BrowserRouter>
      <ThemeProvider theme={theme}>
        <CssBaseline />
        <Routes />
        <ReactQueryDevtools />
      </ThemeProvider>
    </BrowserRouter>
  </QueryClientProvider>
);
```

> The defaults used in the example make sense since the data we will be using doesn't change much. That means we can set high stale time and we also don't need to refetch when the user gets back to our app.

#### useQuery

Queries are the basis of how to work with React Query. Each query is identified by a `key` that can be a simple string, string array, or any JSON serializable object. You can hierarchically prepare these keys for related queries, so you can also refer to them collectively. The second important part of a query is the callback that returns a `Promise`. This means that you don't necessarily need to manage only network requests using React Query, but any async data you would like.

In our example app, we have two functions that represent API endpoints for searching in the card database with a query and retrieving specific cards by id.

```ts
export const cardsSearch = (q: string) =>
  api.get(`cards/search?order=cmc&q=${q}`).json<ScryList<ScryCard>>();

export const cardById = (id: string) => api.get(`cards/${id}`).json<ScryCard>();
```

We can refactor these two simple functions to queries:

```ts
export const useCardSearch = (query: string) =>
  useQuery(['list', 'cards', 'search', { query }], () =>
    api.get(`cards/search?order=cmc&q=${query}`).json<ScryList<ScryCard>>()
  );

export const useCardById = (id: string) =>
  useQuery(['get', 'cards', { id }], () =>
    api.get(`cards/${id}`).json<ScryCard>()
  );
```

What changed:

- To follow the hooks naming convention, we renamed the functions (`cardsSearch` => `useCardsSearch`)
- We added keys that are logically structured to describe what given query returns. Remember to always include everything that can change the response of a query in its key. You can think of it as a form of dependency array.
  - Query starts with either `'list'` or `'get'` to specify if it returns single object or a list
  - Then `'cards'` describes what object it returns
  - `'search'` key is used to distinguish between this endpoint and other endpoints that also return a list if we were to add them later
  - Last is an object containing the arguments of the query
- Original fetch is now wrapped in a callback and provided as a second argument

Since we also know the structure of error messages returned by the API we can type the query to give us the correct typing on errors. This means that we also need to explicitly provide the first generic argument that was implicitly deduced before, but oh well, could be worse.

```tsx
export const useCardSearch = (query: string) =>
  useQuery<ScryList<ScryCard>, ScryError>(
    ['list', 'cards', 'search', { query }],
    () =>
      api.get(`cards/search?order=cmc&q=${query}`).json<ScryList<ScryCard>>()
  );

export const useCardById = (id: string) =>
  useQuery<ScryCard, ScryError>(['get', 'cards', { id }], () =>
    api.get(`cards/${id}`).json<ScryCard>()
  );
```

We also need to update the usage from the original:

```tsx
const Card = () => {
  const { id } = useParams();

  const [result, setResult] = useState<ScryCard>();
  const [error, setError] = useState<ScryError>();

  useEffect(() => {
    setResult(undefined);
    setError(undefined);

    id && cardById(id).then(setResult).catch(setError);
  }, [id]);

  if (error) {
    return (
      <Box sx={{ display: 'flex', alignItems: 'center', flexGrow: 1 }}>
        <Typography color="error" variant="h4" textAlign="center">
          {error.details}
        </Typography>
      </Box>
    );
  }

  if (!result) {
    return (
      <Box sx={{ display: 'flex', alignItems: 'center', flexGrow: 1 }}>
        <CircularProgress />
      </Box>
    );
  }

  return <CardDetail {...result} />;
};
```

To use the new hook.

```tsx
const Card = () => {
  const { id } = useParams();
  const result = useCardById(id ?? '');

  if (result.isError) {
    return (
      <Box sx={{ display: 'flex', alignItems: 'center', flexGrow: 1 }}>
        <Typography color="error" variant="h4" textAlign="center">
          {result.error.details}
        </Typography>
      </Box>
    );
  }

  if (result.isLoading || !result.data) {
    return (
      <Box sx={{ display: 'flex', alignItems: 'center', flexGrow: 1 }}>
        <CircularProgress />
      </Box>
    );
  }

  return <CardDetail {...result.data} />;
};
```

As you can see, we have removed two states and an effect we needed to manage manually before, we get nice `.isLoading` and `.isError` flags to check, and also we can use `.refetch()` to trigger the call again if needed. What's most important though is that the result is now actually cached and is not re-fetched if we have a fresh version of the data.

#### Query states

Queries can be in multiple distinct states:

- **fresh**: query has up-to-date data
- **fetching**: actively waiting for a new data
- **stale**: query has some data from the previous fetch, but they will be re-fetched when requested again
- **inactive**: query data is no longer actively used but is still saved in the query cache and won't need to be re-fetched

Tied to these four states are two important settings:

- `cacheTime` specifies how long the query will be kept in the cache, if it is not actively used anywhere, it will be deleted
- `staleTime` specifies for how long the data stays _fresh_, fresh data is not re-fetched but directly used

#### Mutations

We have demonstrated how to use React Query to get data, but when working with backend data, we also usually send changes to our backend as well. For these kinds of operations, React Query provides us with a `useMutation` hook. It's a simple wrapper that accepts a callback returning a Promise. To execute the mutation we need to call the `.mutate(args)` function or better `.mutateAsync(args)` that actually returns a promise we can await if needed. Together with the callback, we can also provide an options object with additional callbacks like `onSuccess` or `onError` where you can manipulate the query cache with the new changes.

Since the example we used for demonstration so far does not have any meaningful API we can use to cause mutations, lets instead create a simple standalone example:

```tsx
type Todo = { id: string; note: string };

// List query
const useListTodo = () =>
  useQuery(['list', 'todo'], () => api.get('todo/all').json<Todo[]>());

// Get query
const useGetTodo = (id: string) =>
  useQuery(['get', 'todo', { id }], () => api.get(`todo/${id}`).json<Todo>());

// Delete mutation
const useDeleteTodo = () =>
  useMutation((id: string) => api.delete(`todo/${id}`), {
    onSuccess: (_data, id) => {
      // Remove item from get cache by id
      queryClient.removeQueries(['get', 'todo', { id }]);

      // Remove items from list cache
      queryClient.setQueriesData<Todo[]>(['list', 'todo'], oldData =>
        oldData?.filter(t => t.id !== id)
      );
    }
  });
```

By using the `useDeleteTodo` mutation, we can automatically update relevant queries and remove the deleted item from our cache without the need to refetch anything. We can programmatically update query cache even in other queries, so now back to the original example, we can easily populate our `get card` cache with a response from `list card`. Now when we open up the card detail, there is no new request sent since we already have the data in the cache from the search endpoint.

```tsx
export const useCardSearch = (query: string) =>
  useQuery<ScryList<ScryCard>, ScryError>(
    ['list', 'cards', 'search', { query }],
    () =>
      api.get(`cards/search?order=cmc&q=${query}`).json<ScryList<ScryCard>>(),
    {
      onSuccess: data =>
        data.data.forEach(card => {
          queryClient.setQueryData(['get', 'cards', { id: card.id }], card);
        })
    }
  );
```
