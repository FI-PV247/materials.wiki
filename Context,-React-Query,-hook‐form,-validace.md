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
