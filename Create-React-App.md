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

If we want to create a new SPA project using React, we don't need to start from scratch. React's [documentation about this topic](https://reactjs.org/docs/create-a-new-react-app.html) provides us with multiple options on what toolchain to use. React's recommended tool for creating new SPA is **Create React App**. It uses webpack as bundlerer, which does not scale well. It's fine for small projects, but with growing number of modules, the time needed to build project increases.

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
- **public/index.html**: Contains a template for HTML document. You can find the root element here that is used by ReactDOM to render your React app into.
  ```html
  <div id="root" />
  ```
- **src**: This folder should contain all our code (ts/tsx/css etc.) and built assets (more about building assets later).
- **src/index.tsx**: Entry point to our application. This is where the build starts from, adding all the imports. It contains a call to `ReactDOM.render` that renders your React application (provided as a first argument) to the DOM element provided as a second argument.
  ```jsx
  ReactDOM.render(<App />, document.getElementById('root'));
  ```
- **src/App.tsx**: Contains example CRA page in a `App` function component (more on how components work in next lesson) and also few imports.

  ```tsx
  import logo from './logo.svg';
  import './App.css';

  function App() {
    return <div className="App">{/* ... */}</div>;
  }

  export default App;
  ```

  > This template is using old function syntax of JavaScript which with the linter config we are using will be transformed to use new arrow syntax (also used in examples below).

- **package.json**: Pre-filled package settings file. Contains default dependencies and scripts.
  > Since we won't be using `jest` or `web-vitals` for now, we can remove them from dependencies. Also we can move all the `@types` and `typescript` packages to `devDependencies` to better distinguish them.

### Running and building

All the CRA functionality is hidden under the `react-scripts` dependency. This package also provides few scripts that can run your app in dev mode or create a production build.

To run your code in development mode use the `start` script. This will start up a local development server for your on `localhost:3000` address in watch mode (rebuilds when it detects changes in your source code).

```
yarn start
```

To create a production build of your application use the `build` script. This will produce an optimized build ready to be deployed in `/build` folder.

```
yarn build
```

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

They export your variables under specified names. In the CRA template, there are no named exports but we can add some as can be seen below.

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
const Hello = () =>
  /*#__PURE__*/ React.createElement('div', null, 'Hello world!');
```

All the JSX code is transformed into `React.createElement` calls. This means that you don't really have to use JSX at all.

In older React releases, because JSX was compiled into a `React.createElement` call, you always had to have a `import React from 'react';` at the top of your file in order for it to work. In the newer versions of React you no longer need to ([full article](https://reactjs.org/blog/2020/09/22/introducing-the-new-jsx-transform.html)).

### Differences between JSX and HTML

```tsx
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
```

## Styles and images in Create React App

Create React App provides different loaders for resource files such as css stylesheets or images that you will most likely need in your apps right out of the box.

### CSS

You should already be familiar with the basics of CSS as it will not be part of this course. If you feel like your css knowledge needs some work you can [learn more about CSS here](https://www.w3schools.com/css/).

To import css into the current file simply write an import statement like the one below. This will make sure that the css will be bundled with the code and available during runtime. One such example can be seen in `App.js`.

```ts
import './App.css';
```

### Images

You can also import static image files that you want to bundle into your application. They are different from files in the `/public` folder since these files will be copied during the build process into `/static/media` folder.

```tsx
import logo from './logo.svg';

// Usage
<img src={logo} className="App-logo" alt="logo" />

// Resulting HTML
<img src="/static/media/logo.a7f48d81.svg" class="App-logo" alt="logo">
```

If you want to use images from the `/public` folder you can do so by using their relative url.

```tsx
// Image from CRA template located in /public/logo512.png
<img src="/logo512.png" className="App-logo" alt="logo" />

// Resulting HTML
<img src="/logo512.png" class="App-logo" alt="logo">
```

Lastly there are SVG images that instead of being used in an `img` element can be inlined into the DOM. This allows you to f.e. manipulate them with css.

```tsx
import { ReactComponent as Logo } from './logo.svg';

// Usage
<Logo style={{ color: 'red' }} className="App-logo" />

// Resulting HTML
<svg
  viewBox="0 0 841.9 595.3"
  color="#61DAFB" // Original color from SVG
  class="App-logo"
  alt="logo"
  style="color: red;" // Our provided inline color
>
  {/* ... */}
</svg>
```

> In order for this example to take effect in the CRA template, you need to make a small change in `logo.svg`. Change the `fill` of `g` node to `currentColor` and add `color` attribute to the root `svg` node with the original value `#61davb`. This ensures that when applying inline styles the svg's color will be overwritten with what we provide.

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

All of this is taken care of by Create React App and that's one of the main reasons of using it. Under the hood, it uses 2 main tools to achieve this, the [Babel compiler](https://babeljs.io/) and the [Webpack bundler](https://webpack.js.org/) together with multiple plugins for these tools.

You can see how Create React App works byt running `yarn eject` script. This is a **one way** operation that removes the `react-scripts` dependency and instead unpacks all that it does directly into your project. If you want to do something that is not supported by CRA, you can eject from the template and by giving up easy maintenance (updating `react-scripts` package) you will be able to fully customize CRA's build process.
