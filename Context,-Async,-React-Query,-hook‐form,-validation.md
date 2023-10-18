## Why a global state?

While having components self-sufficient and not relying on their context is great, there are cases where you need to share some data across your whole application. Some examples may include user preferences, your app theme, translations, or backend data cache.

### Prop drilling 

Let's have a `LocalizationSwitch` component that changes the language of our app. If our component tree is simple like the example below, it isn't a big deal to pass add a new prop to the `LocalizationSwitch` and just pass it from `App`

![image](https://github.com/FI-PV247/materials/assets/49610117/30bbeead-ec1f-491c-841c-a45a04ac58d5)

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

Now, we would need to pass this prop through multiple components in order to get it to our `LocalizationSwitch` component. This is only the first part of our problem, how to get the localization state back to the `LocalizationSwitch` so it can change it. We also need to pass the `language` state to all other components in our application that need it for localization. You can imagine how inefficient and tedious this would be.

This is called **prop drilling**, and it is an anti-pattern that makes your code less flexible, longer, and much harder to refactor and maintain.

## We are still at the client side

If you want to use React Context, it needs to be on the client side of the application. So don't forget to use `"use client"` at the top of the files. 

## React Context

The concept is easy and straightforward. When you need to create a global state, you'll find the common ancestor of all the components that need this state and create the state there. So far, the same approach as in the previous example. But the main difference is that you don't send this state to props of all the children of the component, instead you wrap these child components with a `Context.Provider`. This provider is holding the state information, and when some descendant needs this state, it can access the data with `useContext` hook, no matter how deep in the component hierarchy it is. We can also use a `Context.Consumer` that uses render props to provide you with the state.

![image](https://github.com/FI-PV247/materials/assets/49610117/3ccf18f9-3609-44ab-ba4d-2ea074a8042d)

First, we need to create the context with `createContext` function. Since we are using TypeScript, we also need to type it.

```ts
type LanguageState = ['en' | 'cs', Dispatch<SetStateAction<'en' | 'cs'>>];

export const LanguageContext = createContext<LanguageState>(undefined as never);
```

> `createContext` accepts one argument. The default value that is returned is the context accessed outside of any context provider. Since we have no meaningful default value to provide, we can use `undefined` with `as never` cast to silence TypeScript.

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

Finally, we can use the `useContext` hook to access the state. No additional props or changes in other components are required.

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

## Async

This is not the case with JavaScript. That is because a JavaScript program is single threaded and all code is executed in a sequence, not in parallel. In JavaScript this is handled by using what is called an "asynchronous non-blocking I/O model". What that means is that while the execution of JavaScript is blocking, I/O operations are not.

**I/O operations can be:**

1. fetching data over the internet with `fetch` or over WebSocket connections,
1. querying data from a database such as MongoDB,
1. accessing the filesystem with the NodeJS "fs" module.

All these kinds of operations are done in parallel to the execution of your code and **it is not JavaScript that does these operations** to put it simply, the underlying engine does.


```ts
const myPromise = new Promise((resolve, reject) => {
  // Asynchronous operation
  if (/* operation successful */) {
    resolve('Data was retrieved successfully');
  } else {
    reject('An error occurred');
  }
});
```

### Async/Await

Async/Await is a language feature that is a part of the ES8 standard. It is the next step in the evolution of handling asynchronous operations in JavaScript. It gives you two new keywords to use in your code: `async` and `await`.

**Async** is for declaring that a function will handle asynchronous operations. **Await** is used to declare that we want to wait for ("await") the result of an asynchronous operation.

```ts
const fetchJson = async (path: string) => {
  const result = await fetch(`http://www.somepage.com/${path}`);
  const json = await result.json();
  return json;
};
```

You can only use the `await` keyword on a "awaitable" expression. An expression is "awaitable" if it returns a `Promise` and all `async` functions automatically return a `Promise`. Also you can only use `await` inside a `async` function.

This means we can also manually create an "awaitable" function by returning a instance of `Promise` class from it.

```ts
const myFetch = (url: string) =>
  new Promise<string>((resolve, reject) => {
    if (!url) {
      reject(`Url can't be empty.`);
      return;
    }
    resolve('Hi');
  });

const fetchJson = async (path: string) => {
  const result = await myFetch(`http://www.somepage.com/${path}`);
  return result;
};
```

#### Error handling

Inside the scope of an async function you can use try/catch for error handling and even though you await an asynchronous operation, any errors will end up in that catch block:

```ts
const fetchJson = async (path: string) => {
  try {
    const result = await myFetch(`http://www.somepage.com/${path}`);
    return result;
  } catch (error) {
    // Handle error
  }
};
```

#### More reading

It's good to have a basic understanding of how async calls work in JS more in-depth. You can read our old [materials](https://github.com/FI-PV247/materials/wiki/zOld-Async)

## React Query

Caching is a hugely important part of building performant and optimal web services. While it's a big concern for backend technologies, we should also think about it on the frontend side. React Query helps with reducing redundant API calls and saving the client from downloading unnecessary data. React query handles fetching, caching, and updating backend data while keeping the need for manual data management to a minimum.

### Prerequisites

It's good to have a basic understanding of how async calls work in JS. You can read our old [materials](https://github.com/FI-PV247/materials/wiki/zOld-Async)

Start by adding the react-query package to your project.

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
    <MyComponent />
    <ReactQueryDevtools />
  </QueryClientProvider>
);
```

> The defaults used in the example make sense since the data we will be using doesn't change much. That means we can set high stale time and we also don't need to refetch when the user gets back to our app.

### useQuery

Queries are the basis of how to work with React Query. Each query is identified by a `key` that can be a simple string, string array, or any JSON serializable object. You can hierarchically prepare these keys for related queries, so you can also refer to them collectively. The second important part of a query is the callback that returns a `Promise`. This means that you don't necessarily need to manage only network requests using React Query, but any async data you would like.

In our example app, we have two functions that represent API endpoints for searching in the card database with a query and retrieving specific cards by id.

```ts
export const cardsSearch = async (q: string) => {
  const response = fetch(`cards/search?order=cmc&q=${q}`);
  return (await response.json()) as ScryList<ScryCard>;
}

export const cardById = async (id: string) => {
  const response = await fetch(`cards/${id}`);
  return (await response.json()) as ScryCard; 
}
```

We can refactor these two simple functions to queries:

```ts
export const useCardSearch = (query: string) =>
  useQuery(['list', 'cards', 'search', { query }], async () => {
    const response = fetch(`cards/search?order=cmc&q=${q}`);
    return (await response.json()) as ScryList<ScryCard>;
  }
  );

export const useCardById = (id: string) =>
  useQuery(['get', 'cards', { id }], async () => {
    const response = await fetch(`cards/${id}`);
    return (await response.json()) as ScryCard; 
  }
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
    async () => {
      const response = await fetch(`cards/search?order=cmc&q=${query}`);
      return (await response.json()) as ScryList<ScryCard>;
    }
  );

export const useCardById = (id: string) =>
  useQuery<ScryCard, ScryError>(['get', 'cards', { id }], async () => {
     const response = await fetch(`cards/${id}`);
     return (await response.json()) as ScryCard;
   }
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

### Query states

Queries can be in multiple distinct states:

- **fresh**: query has up-to-date data
- **fetching**: actively waiting for a new data
- **stale**: query has some data from the previous fetch, but they will be re-fetched when requested again
- **inactive**: query data is no longer actively used but is still saved in the query cache and won't need to be re-fetched

Tied to these four states are two important settings:

- `cacheTime` specifies how long the query will be kept in the cache, if it is not actively used anywhere, it will be deleted
- `staleTime` specifies for how long the data stays _fresh_, fresh data is not re-fetched but directly used

### Mutations

We have demonstrated how to use React Query to get data, but when working with backend data, we also usually send changes to our backend as well. For these kinds of operations, React Query provides us with a `useMutation` hook. It's a simple wrapper that accepts a callback returning a Promise. To execute the mutation we need to call the `.mutate(args)` function or better `.mutateAsync(args)` that actually returns a promise we can await if needed. Together with the callback, we can also provide an options object with additional callbacks like `onSuccess` or `onError` where you can manipulate the query cache with the new changes.

Since the example we used for demonstration so far does not have any meaningful API we can use to cause mutations, lets instead create a simple standalone example:

```tsx
type Todo = { id: string; note: string };

// List query
const useListTodo = () =>
  useQuery(['list', 'todo'], async () => {
    const response = await fetch('todo/all');
    return (await response.json()) as Todo[];
  });

// Get query
const useGetTodo = (id: string) =>
  useQuery(['get', 'todo', { id }], async () => {
    const response = await fetch(`todo/${id}`)
    return (await response.json()) as Todo;
  });

// Delete mutation
const useDeleteTodo = () =>
  useMutation((id: string) => fetch(`todo/${id}`, {
        method: 'DELETE'
    }), {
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
    async () => {
      const response = await fetch(`cards/search?order=cmc&q=${query}`);
      return (await response.json()) as ScryList<ScryCard>;
    },
    {
      onSuccess: data =>
        data.data.forEach(card => {
          queryClient.setQueryData(['get', 'cards', { id: card.id }], card);
        })
    }
  );
```

## Hook form

As we discovered in task 02, handling inputs in pure HTML `<form>` kinda sucks. So let's introduce `react-hook-form` library that will help us with managing form state and values. 

```tsx
import { useForm, SubmitHandler } from "react-hook-form"

type Inputs = {
  example: string
  exampleRequired: string
}

export default function App() {
  const {
    register,
    handleSubmit,
    watch,
    formState: { errors },
  } = useForm<Inputs>()
  const onSubmit: SubmitHandler<Inputs> = (data) => console.log(data)

  console.log(watch("example")) // watch input value by passing the name of it

  return (
    /* "handleSubmit" will validate your inputs before invoking "onSubmit" */
    <form onSubmit={handleSubmit(onSubmit)}>
      {/* register your input into the hook by invoking the "register" function */}
      <input defaultValue="test" {...register("example")} />

      {/* include validation with required or other standard HTML validation rules */}
      <input {...register("exampleRequired", { required: true })} />
      {/* errors will return when field validation fails  */}
      {errors.exampleRequired && <span>This field is required</span>}

      <input type="submit" />
    </form>
  )
}
```

### Register fields

One of the key concepts in React Hook Form is to `register` your component into the hook. This will make its value available for both the form validation and submission.

**Note:** Each field is required to have a `name` as a key for the registration process.

We can also pass additional props to register, like `maxLength`.

```tsx
      <input {...register("firstName", { required: true, maxLength: 20 })} />
      <input {...register("lastName", { pattern: /^[A-Za-z]+$/i })} />
      <input type="number" {...register("age", { min: 18, max: 99 })} />
```

### Handle errors

React Hook Form provides an `errors` object to show you the errors in the form. errors' type will return given validation constraints. The following example showcases a required validation rule.

```tsx
import { useForm } from "react-hook-form"

type RegistrationData = {
  firstName: string;
  mail: string;
}

export default function App() {
  const {
    register,
    formState: { errors },
    handleSubmit,
  } = useForm<RegistrationData>()
  const onSubmit = (data: RegistrationData) => console.log(data)

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input
        {...register("firstName", { required: true })}
        aria-invalid={errors.firstName ? "true" : "false"}
      />
      {errors.firstName?.type === "required" && (
        <p role="alert">First name is required</p>
      )}

      <input
        {...register("mail", { required: "Email Address is required" })}
        aria-invalid={errors.mail ? "true" : "false"}
      />
      {errors.mail && <p role="alert">{errors.mail.message}</p>}

      <input type="submit" />
    </form>
  )
}
```

### Hooks

#### `useForm`

The `useForm` is a custom hook for managing forms with ease. It takes one object as optional argument. 

Interesting props:
- `mode` -- This option allows you to configure the validation strategy before a user submits the form. 
- `resolver` -- Validation schema
- `defaultValues` -- You should avoid providing `undefined` as a default value, as it conflicts with the default state of a controlled component.
```tsx
useForm({
  defaultValues: {
    firstName: '',
    lastName: ''
  }
})
```

#### `useController` 

Add control to uncontrolled components (e.g. from the UI library).

#### `useFormContext` 

This custom hook allows you to access the form context. `useFormContext` is intended to be used in deeply nested structures, where it would become inconvenient to pass the context as a prop.

```tsx
import React from "react"
import { useForm, FormProvider, useFormContext } from "react-hook-form"

export const App = () => {
  const methods = useForm()
  const onSubmit = (data) => console.log(data)

  return (
    // Don't forget to wrap the form in the form provider. It's context
    <FormProvider {...methods}>
      // pass all methods into the context
      <form onSubmit={methods.handleSubmit(onSubmit)}>
        <NestedInput />
        <input type="submit" />
      </form>
    </FormProvider>
  )
}

const NestedInput = () => {
  const { register } = useFormContext() // retrieve all hook methods
  return <input {...register("test")} />
}
```

#### `useWatch`

Re-renderes the component if some value in form has changed. Interesting custom hook to watch values and get data:

```tsx
const useFormValues = () => {
  const { getValues } = useFormContext()

  return {
    ...useWatch(), // subscribe to form value updates

    ...getValues(), // always merge with latest form values
  }
}
```

#### `useFormState`

Accessing form state in a nested child. 

```tsx
import * as React from "react";
import { useForm, useFormState } from "react-hook-form";

function Child({ control }) {
  const { dirtyFields } = useFormState({
    control
  });

  return dirtyFields.firstName ? <p>Field is dirty.</p> : null;
};

export default function App() {
  const { register, handleSubmit, control } = useForm({
    defaultValues: {
      firstName: "firstName"
    }
  });
  const onSubmit = (data) => console.log(data);

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("firstName")} placeholder="First Name" />
      <Child control={control} />

      <input type="submit" />
    </form>
  );
}
```

#### `useFieldArray`

Custom hook for working with Field Arrays (dynamic form). 

```tsx
function FieldArray() {
  const { control, register } = useForm();
  const { fields, append, prepend, remove, swap, move, insert } = useFieldArray({
    control, // control props comes from useForm (optional: if you are using FormContext)
    name: "test", // unique name for your Field Array
  });

  return (
    {fields.map((field, index) => (
      <input
        key={field.id} // important to include key with field's id
        {...register(`test.${index}.value`)} 
      />
    ))}
  );
}
```

### Form builder

For creating a new form, you can use [Form Builder](https://react-hook-form.com/form-builder).

## Zod 

[Zod](https://github.com/colinhacks/zod) is a library for defining the schemas of our app. With them, we can ensure that the data have the expected shape. `Zod` also provides inferring to types. Thus, we can define our type by `Zod` and then infer it to TS `type`.

```ts
import { z } from "zod";

// creating a schema for strings
const mySchema = z.string();

// parsing
mySchema.parse("tuna"); // => "tuna"
mySchema.parse(12); // => throws ZodError
```

#### Inferring type from zod schema

```ts
const User = z.object({
  username: z.string(),
});

// extract the inferred type
type User = z.infer<typeof User>;
// { username: string }
```

#### Schema examples

```ts
import { z } from "zod";

// primitive values
z.string();
z.number();
z.bigint();
z.boolean();
z.date();
z.symbol();

// empty types
z.undefined();
z.null();
z.void(); // accepts undefined

// catch-all types
// allows any value
z.any();
z.unknown();

// never type
// allows no values
z.never();

// enum
z.enum(["Salmon", "Tuna", "Trout"]);

// optional
z.string().optional() // you can also wrap something in `z.optional(z.string())`

// null -- can be null but not undefined
z.string().nullable()

// can be null and undefined
z.string().nullish()

// array
z.array(z.string()) // or z.string().array()
z.string().optional().array(); // (string | undefined)[]
z.string().array().optional(); // string[] | undefined

// map
z.map(z.string(), z.number())

// set
z.set(z.number())
```

> See full [documentation](https://github.com/colinhacks/zod) 

#### Object

```ts
const User = z.object({
  username: z.string(),
});
```

- `.shape` -- Access the schemas for a particular key.
- `.extend` -- Add additional fields to an object schema with the .extend method.
- `.merge` -- Merging two objects 
- `.pick`, `.omit`, `.partial`, `.deepPartial` -- similar to TS utility types

### Defining validation and error messages

**String**

```ts
z.string().min(5, { message: "Must be 5 or more characters long" });
z.string().max(5, { message: "Must be 5 or fewer characters long" });
z.string().length(5, { message: "Must be exactly 5 characters long" });
z.string().email({ message: "Invalid email address" });
z.string().url({ message: "Invalid url" });
// ...
```

**Number**

```ts
// error message
z.number().lte(5, { message: "this👏is👏too👏big" });

z.number().gt(5);
z.number().gte(5); // alias .min(5)
z.number().lt(5);
z.number().lte(5); // alias .max(5)

z.number().int(); // value must be an integer

z.number().positive(); //     > 0
z.number().nonnegative(); //  >= 0
z.number().negative(); //     < 0
z.number().nonpositive(); //  <= 0

z.number().multipleOf(5); // Evenly divisible by 5. Alias .step(5)
```

**Array*

```ts
z.string().array().nonempty({message: "Can't be empty!"})

z.string().array().min(5); // must contain 5 or more items
z.string().array().max(5); // must contain 5 or fewer items
z.string().array().length(5); // must contain 5 items exactly
```

### Hook form schema validation

The hook form supports schema-based validation. For resolvers, you need an extra `npm install @hookform/resolvers` library.

```tsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import * as z from 'zod';

const schema = z.object({
  name: z.string().min(1, { message: 'Required' }),
  age: z.number().min(10),
});

const App = () => {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm({
    resolver: zodResolver(schema),
  });

  return (
    <form onSubmit={handleSubmit((d) => console.log(d))}>
      <input {...register('name')} />
      {errors.name?.message && <p>{errors.name?.message}</p>}
      <input type="number" {...register('age', { valueAsNumber: true })} />
      {errors.age?.message && <p>{errors.age?.message}</p>}
      <input type="submit" />
    </form>
  );
};
```