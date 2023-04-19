The goals of development and production build differ greatly. During development, we want to have a good source mapping, localhost server with live reloading, etc. On the other hand in production, our goal shifts to minified bundles, lightweight source maps, and optimized assets in order to provide the best performance.

## Build

When using Vite, a lot of things are already provided so that you can create a production build easily. You just need to run a `yarn build` command, which will create a `dist` directory, with all the necessary files. Inside the build/assets folder, there will be your JavaScript and CSS files. It may seem like an easy process, but a lot of things are happening under the hood. Vite uses esbuild and ES modules internally to build your project during development and [Rollup](https://rollupjs.org/) for bundling your application for production. Below is a simplified view of what is actually happening during the build process.

![Webpack build process diagram](https://www.vzhurudolu.cz/prirucka-content/dist/images/original/webpack-scheme.png)

## Styles and assets

There are various options for styling the application. You can, for example, include pure CSS files alongside your React components, use SASS stylesheets, or CSS modules. No matter what option you choose, the styles need to be compiled into CSS and included in your build static files or will be dynamically generated during runtime. During the build, there can be some PostCSS tools (like Autoprefixer) applied, that can optimize them, and add vendor prefixes to help you ensure cross-browser compatibility.

```css
/* Before auto-prefixing */
.example {
  transition: all 0.5s;
}

/* After auto-prefixing */
.example {
  -webkit-transition: all 0.5s;
  -o-transition: all 0.5s;
  transition: all 0.5s;
}
```

Static assets work similarly to styles. You often import these files directly into the JS modules and the underlying bundling engine will include them in the bundle. The imported file will be eventually translated into an actual path of the image.

```tsx
import React from 'react';
// Tell webpack this file uses logo img
import logo from './logo.png';

console.log(logo); // "/logo.84287d09.png"

// Import result is the URL of your image
const Header = () => <img src={logo} alt="Logo" />;

export default Header;
```

## TypeScript files

Since browsers understand only JavaScript, we again need to transform our code into a browser-understandable format. The transformation process includes compiling TypeScript into JavaScript and omitting the type annotations, converting JSX, polyfilling/transpilling the code to ensure cross-browser compatibility, and minifying the resulting code.

```tsx
// ORIGINAL CODE
const App: React.FC = () => <div>Hello world</div>;

// TRANSPILED CODE
var App = function App() {
  return /*#__PURE__*/ React.createElement('div', null, 'Hello world');
};
```

## Code splitting

Build tools like Webpack in CRA or Rollup in Vite compile your code into bundles, which allows for much greater optimizations and minification compared to keeping code in modules (each file is an ES6 module). The downside of this is that when a user wants to access your single page app, they need to download **ALL** of its bundled code even for parts they may never even go to. Code splitting is a technique that allows you to split your codebase into multiple bundles via dynamic imports that will be fetched only when necessary. This feature can have a major impact on load time when used correctly.

## Caching and hashes

Since fetching resources over the network is both slow and expensive:

- Page needs to wait for them to be loaded
- Limited mobile data plan charges money for the downloaded data

We need to provide a way of limiting unnecessary resource fetching. The solution to this issue is the browser's HTTP cache. It is effective, supported in all browsers, and does not require too much work to establish.

All HTTP requests that the browser makes are routed to the browser cache to check whether there is a valid cached response that can be used to fulfill the request. If it finds a match, the response is loaded from the cache and there is no need to fetch them over the network.

Even though the HTTP cache solved our problems of unnecessary resource fetching, it created a new problem. If we want to upload a new version of the resources, we need to make sure that the browser will use the new resource, rather than the cached one. To solve our new problem, we need to change the URL of the resource, every time we change the file, to download the version. Typically, this is done by embedding a fingerprint of the file, in its filename.

The process of providing a fingerprint is part of the build process. If we want to use the "best of both worlds" approach, we can split our code into an application code and a vendor code. Vendor code includes modules that were imported from `node_modules` and it often tends to change less frequently than our application code, and we will be able to enroll new features, without re-downloading the whole codebase.

The production build, created by Vite will have just a single js file:
- `index-[id].js`

For comparison, the production build, created by CRA will have the following JS files:

- `main.[hash].chunk.js`
  - Our core application code App.js, etc
- `[number].[hash].chunk.js`
  - Vendor code, or other code-splitting chunks
- `runtime-main.[hash].js`
  - Webpack runtime logic files

## Environment variables

There are multiple environments, where the application can be running. The environments can generally be divided into categories like Local, Testing, Staging, or Production. The actual number and types of environments can vary depending on the character of the application and internal company processes. But there will always be at least a Local/Dev and a Production environment present. If we want to use the same codebase for each of them, we need to provide a way of setting environment variables that will control the behavior of our application. Examples of things we often control can be the following:

- Redirects for API endpoints
- Turning on/off analytic data processing and error reporting
- Authentication keys

There are two ways of providing Environment variables to the application, the runtime, and build time embedding.

### Runtime variables

Runtime variables can be beneficial when you need to change a configuration during the run time. It allows you to build the application only once and deploy the same build to multiple environments, change the configuration after deployment, and load the configuration from an external source. Additionally, it will save time, since the build pipelines often take a long period of time to finish. Since Vite produces only a static bundle, it is impossible to read them at runtime. One of the approaches, to using runtime variables, is adding a placeholder to the `index.html` file and making the server replace them before sending the response. In the example below, the server that serves our application will replace the `__SERVER_DATA__` with a runtime value. This approach is not used as often as build time variables, since it is more difficult to implement and maintain.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <script>
      window.RUNTIME_ENV = __SERVER_DATA__;
    </script>
    <!-- ... -->
  </head>
  <!-- ... -->
</html>
```

### Build time variables

Most of the time, using the custom build time variables is enough for the most common use cases, since it is easier to implement. Vite provides some built-in variables and exposes them via `import.meta.env`. 

`MODE` says in what mode runs you application (development/production). If you like, you can use variables `DEV` and `PROD` (booleans) to determine app mode. To add custom env variable, you need to prefix variable name with `VITE_`. The reason is to prevent leaking variables to clients. For example, if you create variable `VITE_FOO`, you can access it in your code as `import.meta.env.VITE_FOO`.

Just with the default `MODE` variable, you can easily write code that will be conditionally run based on the value.

```ts
if (!import.meta.env.MODE || import.meta.env.MODE === 'development') {
  // dev code
} else {
  // production code
}
```

In Vite, you have two options for providing your own environment variables.

- **Temporary Environment variables in shell**

  This approach is temporary and will only live for the life of the shell session. The way of setting the variable differs, depending on the OS where you run your application. Example:

  ```
  $ VITE_NAME=value yarn start
  ```

- **Permanent Environment variables in .env file**

  In order to declare permanent variables, you need to create a file called `.env` at the root of your project. The structure of the file is simple:

  ```
  VITE_VARIABLE_NAME=value
  ```

You can also define multiple `.env` files that will be used based on the target, where your application runs. The options you will use most commonly are the following:

- `.env`: default
- `.env.development`, `.env.test`, `.env.production`: environment-specific

## Metadata and SEO

After your page is built and deployed, it may be accessed in many different ways and actual real people opening the page is just one use case. Features like preview links or indexability by search engines are expected to work and that's something that frontend developers should properly set up. Getting deep into Search Engine Optimization isn't a part of this course (since React's client-side rendering doesn't play well with indexing bots) but as an example, we can prepare at least some basics.

A nice starting point can be [metatags.io](https://metatags.io/) where you can prepare basic meta tags for various sites to use when showing preview links.

```html
<!-- Primary Meta Tags -->
<title>Meta Tags — Preview, Edit and Generate</title>
<meta name="title" content="..." />
<meta name="description" content="..." />

<!-- Open Graph / Facebook -->
<meta property="og:type" content="..." />
<meta property="og:url" content="..." />
<meta property="og:title" content="..." />
<meta property="og:description" content="..." />
<meta property="og:image" content="..." />

<!-- Twitter -->
<meta property="twitter:card" content="summary_large_image" />
<meta property="twitter:url" content="..." />
<meta property="twitter:title" content="..." />
<meta property="twitter:description" content="..." />
<meta property="twitter:image" content="..." />
```

## Progressive Web App

In short, Progressive Web Apps are websites that can behave as native apps, work offline and make use of caching techniques to load faster and be more responsive. Many websites (like Twitter) are PWAs without you even realizing it, just try to disable your internet connection and you will see that they still load without content.

### PWA in Create React App

Create React App implements everything a PWA needs to function. All you need to do is initialize the provided service worker (since CRA 4 is no longer in the default template). You can try out the template by creating a new react app:

```
yarn create react-app my-app --template cra-template-pwa-typescript
```

You will find new `src/service-worker.ts` and `src/serviceWorkerRegistration.ts` files containing the default configuration of caching and everything required to register a service worker. In order to use it, it needs to be registered in the `index.tsx` file first.

```tsx
import ReactDOM from 'react-dom/client';
import App from './App';
import { register } from './serviceWorkerRegistration';

const root = ReactDOM.createRoot(
  document.getElementById('root') as HTMLElement
);

...

register();
```

### manifest.json

The web app manifest is a JSON file that tells the browser about your Progressive Web App and how it should behave when installed on the user's desktop or mobile device. A typical manifest file includes the app name, the icons the app should use, and the URL that should be opened when the app is launched.

You can find the whole described schema on [MDN Web docs](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json) or you can read an article on [how to add a web app manifest](https://web.dev/add-manifest/).

## Hosting options

There are many free hosting services where you can host your single-page React application. We will take a look at Github's Github Pages service and Google's Firebase Hosting.

### Github Pages

This is one of the easiest options (assuming you are using GitHub for hosting of your git repository). Each repository can be published directly from your versioned source code.

Prerequisites are:

- Repository must be public (or with a Pro account you can publish private repositories)
- Select where the source files are (branch and/or specific folder)

And that's it.

You can set it up in the settings tab in the web interface of your GitHub repository. By default, the page will be hosted on `https://GITHUB_USERNAME.github.io/REPOSITORY_NAME` url.

There is also one special case where if you create a repository named `GITHUB_USERNAME.github.io` it will be hosted on `https://GITHUB_USERNAME.github.io` directly.

To redeploy the page all you need to do is push a new commit to the gh-pages branch and GitHub actions will take care of the rest.

### `gh-pages` package

To make it even easier for deploying CRA apps specifically, there is a `gh-pages` package that you can use to deploy your app with a single command.

```
yarn add -D gh-pages
```

After adding this package to the dev dependencies you need to make some changes to your `package.json`.

```jsonc
{
  // ...
  // homepage is optional with GITHUB_USERNAME.github.io special case
  "homepage": "https://GITHUB_USERNAME.github.io/REPOSITORY_NAME",
  // ...
  "scripts": {
    "predeploy": "yarn build",
    "deploy": "gh-pages -d build"
    // ...
  }
}
```

Now by running `yarn deploy` your app will get built by `react-scripts` and pushed to `gh-pages` branch in your repository.

### Conclusion

There are a few negatives to keep in mind though. Deployed site is completely static which means that in order to achieve some server-side functionality you would have to look for other solutions.

Another problem is that if you want to use client-side routing (React Router), you will need to find some workaround (`HashRouter` in React Router's case) that works around the fact that there is no way of setting up custom routes for GitHub Pages hosted sites.

## Vercel

One of the easiest ways to deploy your web application is to use [Vercel](https://vercel.com/home). It has a Hobby plan, that should be more than enough for your personal projects. Sign up to Vercel using your Github accoun. 

You'll see your (empty) dashboard of your projects. Click "Add new..." and pick "Project". You should see your repositories on github (if you don't, click on "Adjust Github's permissions"). Vercel automatically tries to detect what tool to build the repository with, so you should see a Vite logo next to the repository name. If you need any environment variables, you can add them in the next step. Here you can also optionally customize your build and deploy steps, but these are pre-configured. Now all that remains is to confirm and your project will  be created and begin to deploy.

Vercel assigns urls based on your repository name. You can adjust it to whatever name you want or add a custom domain if you own one (Vercel also sells custom domains directly, but they are usually more expensive then from other vendors). Also note that vercel automatically configures CD for your project. It also sets up [preview urls](https://vercel.com/docs/concepts/deployments/preview-deployments#preview-urls), for your pull requests, where you can preview the changes and also share them with others.

Vercel does not provide just with deployment of your app, you can set up cron jobs, edge functions and more.
