## Single Page Application

Modern web applications are also called Single Page Applications, so what does it mean?

In the past, when browsers were much less capable than today and JS performance was poor, every page was coming from a server. Every time you clicked on some element, there was a new request created and the browser subsequently rendered the new page. Browser's main task was to serve mostly static documents (HTML) and switching between then (hyperlinks).

Single page application is an approach, where you load application code (HTML, CSS, JS) only once. When you interact with a browser, instead of a request to the server that returns a new document, the client (browser) requests some data (JSON) with a fetch or runs some JavaScript locally, but the page that you see is never completely replaced with a new document. This approach (popularized by modern front-end frameworks like React, Angular, etc.) is made possible because of JavaScript and works in the browser, but behaves more like a desktop application.

**Examples of SPAs:**

- Google
- Facebook
- Twitter

A Single Page Application feels much faster to the user, because instead of waiting for a server to rerender your page, you can have instant feedback in UI. This solution is ideal for building a complex UI with highly interactive elements.

The main negative of SPAs is how heavily they rely on JavaScript, which means that developers need to think about performance, and they can run slowly on some older devices. Also mechanisms like web crawlers and indexers don't run the page's JavaScript code so discoverability of SPAs can suffer because of that.

## Vite

If we want to create a new SPA project using React, we don't need to start from scratch. React's [documentation about this topic](https://beta.reactjs.org/learn/start-a-new-react-project) provides us with multiple options on what toolchain to use. React's recommended tool for creating new SPA is **Create React App**. It uses webpack as bundlerer, which does not scale well. It's fine for small projects, but with growing number of modules, the time needed to build project increases.

The more recommended way for building new react applications is [Vite](https://vitejs.dev/). Unlike CRA, Vite uses native ES modules, which are supported by all modern web browsers. Vite bundles modules into chunks using esbuild, which performs much better than webpack. When using CRA, on every change in a single file, all of the modules are bundled again, which takes some time. Vite uses Hot Module Replacement (HMR) mechanism - it updates only the file, which was edited, other stay cached.

### Why should we use toolchain like CRA or Vite

Creating a modern JavaScript application isn't about writing code and running it in the browser. It takes multiple steps and many technologies to think about before your code becomes a hosted website on the internet. Vite or CRA takes care of compiling and bundling your application. You don't need to take care of configuring all of these things. When using these toolchains, all you need to care about is your code. You can override some rules in webpack or esbuild config if you need, though.

### Getting started

To create a new react app using Vite, you simply need to run:

```
npm create vite@latest
```

> Select React as framework and then Typescript + SWC

### Created files

<center>

![Files created by the template](./assets/viteFiles.png)

</center>

- **public**: This folder contains all static files that should be included in your built website. All files here will be accessible on the same route as they are here in this folder, so let's say we have a file `public/documents/conditions.pdf` in our source. You can then access this file at `<<homepage>>/documents/conditions.pdf`.
- **index.html**: Contains a template for HTML document. You can find the root element here that is used by ReactDOM to render your React app into.
  ```html
  <div id="root" />
  ```
- **src**: This folder should contain all our code (ts/tsx/css etc.) and built assets (more about building assets later).
- **src/main.tsx**: Entry point to our application. This is where the build starts from, adding all the imports. It contains a call to `ReactDOM.render` that renders your React application (provided as a first argument) to the DOM element provided as a second argument.
  ```tsx
  ReactDOM.createRoot(document.getElementById('root') as HTMLElement).render(
    <React.StrictMode>
      <App />
    </React.StrictMode>
  );
  ```
- **src/App.tsx**: Contains example Vite page in a `App` function component (more on how components work in next lesson) and also few imports.

  ```tsx
  import { useState } from 'react';

  import reactLogo from './assets/react.svg';
  import './App.css';

  const App = () => {
    return <div className="App">{/* ... */}</div>;
  };

  export default App;
  ```

- **package.json**: Pre-filled package settings file. Contains default dependencies and scripts.

### Running and building

Vite provides three scripts in it's template.

- `dev`: This script will run your app in development mode with HMR (Hot Module Replacement) support that refreshes the app as you make changes to source files.
- `build`: This script will create a production ready bundle of your app in `dist` folder which can be then deployed.
- `preview`: Since Vite uses multiple optimizations and shortcuts to make development experience faster, what you see in dev mode may not be 100% same as what the final build will contain. Because of this, Vite provides the preview script which will run your production built app from `dist` locally.

## ES6 Modules

ES6 brings new options of how to split code between multiple files. Before this official approach, there were other solutions like [RequireJs](https://requirejs.org/) which allowed importing of code from other files and you can still sometimes see this approach in older code or code written for NodeJS environment.

```ts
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

You can import the `App` variable from the example above like this. It's also good to know that the name you give a default import does not need to match the name of the exported variable because the export is considered unnamed.

```ts
import App from './App';
import DefaultComponent from './App'; // Will also work
```

### Named import

To import named exports, wrap them in braces and separate them with comma. Here the name must match the name of the exported variable name. You can rename the variable locally with the keyword `as` followed by a new name.

```ts
import { a, b, c } from './App';
import { a as changedA } from './App'; // With a rename
import App, { a, b, c } from './App'; // With default import
```

### Dynamic import

One final import option is to use the `import` function. This function is used to dynamically load modules during runtime. In React apps it can be used to f.e. load different components for different page routes only when they are requested and React provides a useful `lazy` helper function together with the `Suspense` component for exactly that.

```tsx
import { lazy, Suspense } from 'react';
const LazyApp = lazy(() => import('./App'));

// Usage
<Suspense fallback={<div>Loading...</div>}>
  <LazyApp />
</Suspense>;
```

## JSX

JSX is a syntax extension to JavaScript. It is similar to HTML, but it allows you to integrate JavaScript code into it seamlessly. Most commonly, JSX is used in a return value of a function component (or render function in class component) but it can be used anywhere. Since JSX is an extension which browsers can't interpret, it has to be compiled into vanilla JavaScript. For this a JSX transform is used.

Below is an example of simple component using JSX.

```tsx
const Hello = () => <div>Hello world!</div>;
```

This code is then compiled into vanilla JavaScript.

```ts
import { jsx as _jsx } from 'react/jsx-runtime';

const Hello = () => _jsx('div', { children: 'Hello world' });
```

All the JSX code is transformed into `_jsx` calls. This means that you don't really have to use JSX at all.

In older React releases, because JSX was compiled into a `React.createElement` call, you always had to have a `import React from 'react';` at the top of your file in order for it to work. In the newer versions of React you no longer need to ([full article](https://reactjs.org/blog/2020/09/22/introducing-the-new-jsx-transform.html)).

### Differences between JSX and HTML

```tsx
<>
  // `className` instead of `class`
  <div className="box">Hello world!</div>
  // Inline styles with camelCased names
  <div style={{ display: 'flex', flexDirection: 'column' }} />
  // Shorthand for boolean props
  <a href="/foo.png" download />
  // JavaScript function as a prop
  <button onClick={() => alert('Hello!!')}>Hello world!</button>
  // JavaScript variable as a child
  <div>Hello {attr}!</div>
  // React component (must start with uppercase letter)
  <App />
</>
```

## Styles and images in Vite

Vite provides different loaders for resource files such as css stylesheets or images that you will most likely need in your apps right out of the box.

### CSS

You should already be familiar with the basics of CSS as it will not be part of this course. If you feel like your css knowledge needs some work you can [learn more about CSS here](https://www.w3schools.com/css/).

To import css into the current file simply write an import statement like the one below. This will make sure that the css will be bundled with the code and available during runtime. One such example can be seen in `App.js`.

```ts
import './App.css';
```

### Images

You can also import static image files that you want to bundle into your application. They are different from files in the `/public` folder since these files will be bundled during the build process into `/assets` folder.

```tsx
// Image from Vite template located in /src/assets/react.svg
import reactLogo from './assets/react.svg';

// Usage
<img src={reactLogo} className="logo react" alt="React logo" />

// Resulting HTML
<img src="/assets/react-b2c456b3.svg" class="logo react" alt="React logo">
```

If you want to use images from the `/public` folder you can do so by using their relative url.

```tsx
// Image from Vite template located in /public/vite.svg
<img src="/vite.svg" className="logo" alt="Vite logo" />

// Resulting HTML
<img src="/vite.svg" class="logo" alt="Vite logo">
```

### Inlining SVG images

Lastly there are SVG images that instead of being used in an `img` element can be inlined into the DOM. This mean they won't have to be fetched and also allows you to apply css styles to them.

To properly import SVGs as markup in Vite, we need to add [vite-plugin-svgr](https://www.npmjs.com/package/vite-plugin-svgr). Start by installing this dependency.

```
npm i -D vite-plugin-svgr
```

Then add it to `vite.config.ts`.

```ts
// ...
import svgr from 'vite-plugin-svgr';

export default defineConfig({
  plugins: [react(), svgr()]
});
```

And lastly we need to add it's type definitions for typescript into `src/vite-env.d.ts`.

```ts
/// <reference types="vite/client" />
/// <reference types="vite-plugin-svgr/client" />
```

Now we can use the `ReactComponent` named export when importing a svg file.

```tsx
import { ReactComponent as ReactLogo } from './assets/react.svg';

// Usage
<ReactLogo className="logo react" title="React logo" />

// Resulting HTML
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" aria-hidden="true" role="img" class="logo react" preserveAspectRatio="xMidYMid meet" viewBox="0 0 256 228" title="React logo">{/* ... */}</svg>
```

## Compilation and Bundling

Although vanilla JavaScript can be run directly (f.e. in browser console), when we are developing a larger scale application with external dependencies and features like JSX or TypeScript, we need to think about how to build our app.

What are all the steps in getting a React app from a source code to a bundled package ready for deployment?

- Compile TypeScript into JS
- Transform JSX into vanilla JS
- Convert newest ECMAScript syntax and features down to JS version that older browsers can run
- Add polyfills for features that are missing from some browsers
- Load other resource files such as fonts, styles and images
- Strip out unused code from both our source code and imported dependencies (tree shaking)
- Bundle the code into chunks that are faster to download and can also be lazily loaded on demand
- Minify all the chunks so they are as small and as easy to download as possible

All of this is taken care of by Vite and that's one of the main reasons of using it. Under the hood, it uses 2 main tools to achieve this, [SWC](https://swc.rs/) and [ESbuild](https://esbuild.github.io/) together with multiple plugins for these tools.
