# Next.JS, The React Framework for the Web

> Next.js enables you to create full-stack Web applications by extending the latest React features, and integrating powerful Rust-based JavaScript tooling for the fastest builds.

Next.JS is a powerful and versatile framework for building modern web applications with JavaScript and React. Developed by Vercel, Next.JS has quickly become one of the most popular tools in the world of web development. What sets Next.js apart is its unique approach to building web applications. It seamlessly combines the best of server-side rendering and client-side rendering, offering an exceptional developer experience while optimizing for performance.

## React vs Next.JS

React is a JavaScript library for building user interfaces. It focuses on the "view" part of the application and provides a component-based architecture for creating dynamic and interactive web applications.

Next.JS is a **framework** built on top of React. It extends React's capabilities to enable server-side rendering, routing, and other features, making it suitable for building **fullstack** web applications.

### SSR & SEO

React primarily renders components on the client-side. React Server Components (RSC) were unveiled by the React team in December 2020. However, employing them with the vanilla React library isn't straightforward, as it necessitates supplementary configurations and setup. Since React is still mostly client-side, achieving robust SEO performance remains an issue. This is because an empty HTML page is transmitted to the client initially, and it's the responsibility of JavaScript to render the content.

Next.js takes advantage of RSCs and enables server-side rendering. In fact, all components by default server components. This is a fundamentally different from React, as Next.js dispatches pre-rendered HTML, which is already populated with the correct data (fetched from the server, an API, a database, or any other source). This approach empowers the potential for achieving excellent SEO performance. Moreover, Next.js offers a metadata API that allows for configuring page-specific elements like titles, descriptions, and tags, further enhancing SEO capabilities.

### Routing

To simulate routes in SPA React application, you need to use 3rd party libraries like React router or Tankstack router. Next.js, on the other hand, comes with a built-in routing system that allows you to create multi page applications with ease. It also supports dynamic routes, which are useful for creating pages that share the same layout but have different content.

### Data fetching

In React, data retrieval usually occurs on the client side, employing tools such as Axios or the `fetch` API. In Next.js, data can be fetched from both the client and the server. With React Server Components (RSC), you gain direct access to your resources, such as databases, directly within your component. This eliminates the need to wait for data to arrive from the server before rendering your page; instead, you have immediate access to the required data right within your component.

### Different ways to render a page

We already know, how pure React application work. In NextJS, you have freedom to choose page rendering strategy per page.

**Static site generation (SSG)** - page is rendered at build time. By default, NextJS will try to pre-render all your pages at build time (even if you have some server components with data fetching).

**Server-side rendering (SSR)** - used to require the use of the getServerSideProps function for an entire page in Next.js, where all data had to be fetched on the server and then sent to the client. However, this approach had its drawbacks in terms of developer experience, as data might be required deep within the component tree, necessitating its passing down to the component. Moreover, if a server request took a significant amount of time, it could block the entire page from rendering, even if only a single component on the page needed that particular data. Starting from Next.js 13, React Server Components (RSC) provide a more granular solution, allowing data to be fetched on the component level, addressing these limitations.

**Incremental static regeneration (ISR)** - pages created using SSG are static, so their content doesn't change until you rebuild the whole application. But sometimes, you want the information on those pages to update regularly or when something specific happens. With ISR, you can set a schedule for when these updates should happen, or you can make them happen whenever you want. A good example is a blog page, where most of the content doesn't change often, but you might want to add new blog posts now and then.

## Routing fundamentals

The skeleton of every application is routing. Unlike React, NextJS has built in file based routing. With NextJS v13, it is possible to define common layout for route segments, dynamic routes etc.

### Terminology

<img width="1057" alt="image" src="https://github.com/FI-PV247/materials/assets/72815195/105f5d37-9d79-4bfd-906a-5cfbd2baa6a5">

<img width="1011" alt="image" src="https://github.com/FI-PV247/materials/assets/72815195/02baabca-831c-498d-9b2a-b6a8ababc664">

**URL segment** - part of the URL path delimited by slashes,
**URL path** - Whole path that comes after the domain (composed segments)

### Pages vs App directory

Before NextJS v13, the only way to define routes was to use `pages` directory, where with NextJS 13, new `app` directory was introduced. In this course, you should use the new app directory in most cases. However, it is still possible to use pages directory alongside with app directory, mainly due to backward compatibility.

### Roles of folders and files

NextJS has router based on folder structure. Each **folder** in a route represents a route segment. Each route segment is mapped to a corresponding segment in a URL path.

<img width="599" alt="image" src="https://github.com/FI-PV247/materials/assets/72815195/bf0cc4fb-6e10-4e68-9ca3-158959c0c7d5">

In order to create nested route such as `/dashboard/settings`, you need to nest folders inside each other.

### File conventions

Next.js provides a set of special files to create UI with specific behavior in nested routes:

- **layout** - defines shared UI for a segment and its children. Every NextJS application has a root layout, which must include `<html>` and `<body>` tags. Here, you can for example define your context providers or `QueryClientProvider` for React Query.
- **page** - defines unique UI for a route. For example if you want to have `/dashboard` route, you need to create first create a folder named `dashboard` and inside this folder create `page.tsx` to define UI for this route. Optionally, you can have also `layout.tsx` file inside this folder to wrap UI defined in `page.tsx` with some shared UI.
- **loading** - your page is by default server component, that can optionally fetch some data, which can obviously take some time. In order to provide instant page for user, you can optionally define `loading.tsx` file, which will be display immediatelly, while your page is fetching data.
- **not-found** - if you want to define custom 404 page, you can create `not-found.tsx` file, which will be displayed when user navigates to non existing route.
- **error** - if you want to define custom error page, you can create `error.tsx` file, which will be displayed when error occurs during page rendering.
- **template** - similar to layout, but it does not persist state between route changes.
- **route** - inside `app/api`, you can define folders, which can then contain `route.ts` files, that defines server side API endpoint. For example you want to have GET endpoint `/api/users`, you need to create folder `users` inside `app/api` and inside this folder create `route.ts` file, which will container export function named `GET`.

### Component Hierarchy

<img width="1189" alt="image" src="https://github.com/FI-PV247/materials/assets/72815195/a497478b-ea1c-4efe-b3e9-c0e07151a142">

Example of nested routes component hierarchy

<img width="1126" alt="image" src="https://github.com/FI-PV247/materials/assets/72815195/0518db91-98db-4255-b3df-953837fb10ce">

### Colocation

Not only these specific files can occur inside app directory. You can create other files, that can be components, styles, utils, ... and colocate them with specific route. Routing system will ignore these files as long as they're not named with one of the special names. It might make sense, if you have a component, that is really specific for one route and you don't want to use it anywhere else, to not put it into shared components folder, but rather colocate it with specific route.

> This is different from the pages directory, where any file in `pages` is considered a route.

PROJECT ORGANIZATION

Apart from routing folder and file conventions, NextJS is unopinionated about how you organize and colocate your project files.

**Private folders** - inside app directory, if you define folder starting with `_`, it will be ignored by routing system (example `_components`)

**Route groups**

To organize routes without affecting the URL, create a group to keep related routes together. The folders in parenthesis will be omitted from the URL (e.g. (marketing) or (shop)).

<img width="921" alt="image" src="https://github.com/FI-PV247/materials/assets/72815195/391d0a81-0a79-4969-870c-10f596024fc0">

- You can create a folder using parenthesis `(folderName)`, which indicates that this folder is for organizational purposes and should not be considered a route segment.
- Route groups are not used only for colocation purposes. You can also use them to define shared layout for multiple routes. For example, if you want to have `/dashboard`, `/dashboard/overview` `/dashboard/settings` routes, all three routes need to share the same layout, but first two need to have another shared layout, which we don't want to be used for `settings`

<img width="589" alt="image" src="https://github.com/FI-PV247/materials/assets/72815195/d456d411-630b-481d-935c-fcc9705f0484">

- Multiple root layouts - with the same approach as above, you can create multiple root layouts. Normally, when you route between pages, your app is not fully reloaded, NextJS uses something called Soft navigation. However, if you use more root layouts, NextJS will need to reload whole application, since each root layout defines it's own `<html>` tag.

## Pages and layouts

You can define new page by creating `page.tsx` file inside some folder in app directory. All components (including page components) are by default server components. You can turn them into client components using `"use client"` directive at the very top of the file. As a server component, page can fetch data by simply making component `async` and awaiting some promise inside a component.

```js
// `app/page.tsx` is the UI for the `/` URL
export default function Page() {
  return <h1>Hello, Home page!</h1>;
}
```

```js
export default async function Page() {
  const response = await fetch("https://example.com/data");
  const text = await response.text();

  return <h1>Hello, {text}</h1>;
}
```

### Layouts

A layout is UI that is shared between multiple pages. On navigation, layouts preserve state, do not re-render. Layouts can also be nested. It always accepts a `children` prop, which is the page or nested layout. Layout can be either server or client component. Root layout of NextJS application is required and must be server component. Optionally, route segments or route groups can have their own layout as well.

Layouts can also fetch data, if they are server components (obviously, you can also perform client side fetching using `useQuery` hook, if you mark layout as client component). It is not possible to pass data from layout to page (or children in general). However, you can use the same `fetch` function in both layout and page or any other child component and that `fetch` will be executed just once (more on this later).

```js
export default function DashboardLayout({
  children, // will be a page or nested layout
}: {
  children: React.ReactNode,
}) {
  return (
    <section>
      {/* Include shared UI here e.g. a header or sidebar */}
      <nav></nav>

      {children}
    </section>
  );
}
```

## Linking and Navigation

By default, the browser performs a hard navigation between pages. This means the browser reloads the page and resets React state such as `useState` hooks in your app and browser state such as the user's scroll position or focused element. However, in Next.js, the App Router uses **soft navigation**. This means React only renders the segments that have changed while preserving React and browser state, and there is no full page reload.

There are two ways to navigate between routes in Next.js:

- Using the `Link` component
- Using the `useRouter` hook

### Link component

It's built-in component that extends the HTML `<a>` tag to provide prefetching and client-side navigation between routes. It is **preferred** way to navigate between routes in NextJS.

```js
import Link from "next/link";

export default function Page() {
  return <Link href="/dashboard">Dashboard</Link>;
}
```

You might need to check, on what page the user currently is and want to mark Link as active. You can do that by using `usePathname` hook. As it is a hook, it must be used inside client component only.

```js
"use client";

import { usePathname } from "next/navigation";
import Link from "next/link";

export function Navigation() {
  const pathname = usePathname();

  return (
    <nav>
      <ul>
        <li>
          <Link className={`link ${pathname === "/" ? "active" : ""}`} href="/">
            Home
          </Link>
        </li>
        <li>
          <Link
            className={`link ${pathname === "/about" ? "active" : ""}`}
            href="/about"
          >
            About
          </Link>
        </li>
      </ul>
    </nav>
  );
}
```

There are other optional props you can pass to `<Link>`. See the [API reference](https://nextjs.org/docs/app/api-reference/components/link) for more.

### useRouter hook

This hook proves useful in various scenarios. You can use `useRouter` to programmatically navigate to different pages in response to user actions or other events. For example, when a user clicks a button and you want to take them to a new page after a certain action is completed.

```js
"use client";

import { useRouter } from "next/navigation";

export default function Page() {
  const router = useRouter();

  return (
    <button type="button" onClick={() => router.push("/dashboard")}>
      Dashboard
    </button>
  );
}
```

### How does navigation and routing work

PREFETCHING

Prefetching involves preloading a route in advance, behind the scenes, before the user actually accesses it. This offers the advantage that when a user clicks on a link, the page loads instantly because it was already prefetched. If the page is a server component that involves data fetching, the data is already retrieved in the background, making it instantly accessible when the user clicks the link.

Both Link component and useRouter hook allow to perform route prefetching. Link is prefetched, once page containing a Link is loaded and Link is visible in viewport. With useRouter hook, you can prefetch route using `router.prefetch` method.

NextJS prefetches every Link by default. You can turn it off by passing `prefetch={false}` prop to Link component. Prefetching behaviour is different based on route type:

- Static route - page is prefetched and cached.
- Dynamic route - only first `loading.tsx` file is prefetched and cached (if it exists).

CACHING

NextJS has in-memory client-side cache called the Router cache. Once user visited some page, whole route is cached (payload of RSC with data fetching). This is supposed to improve performance and reduce number of request and data transfer. We will talk about all of the caching layers later. For more information about router cache, see [documentation](https://nextjs.org/docs/app/building-your-application/caching#router-cache).

> It's not possible to opt out of the Router Cache.

... which is big problem and a lot of developers are complaining about it. Basically if you visited a page, where you have list of items and then you go to another page, where you're able to add a new item and after adding it, you navigate back to page, where you see list of items, you will get cached route, without new item (even that the page listing all items is server component and has setup fetching data per-request).

PARTIAL RENDERING

Partial rendering means only the route segments that change on navigation re-render on the client, and any shared segments are preserved.

## Dynamic routes

When you don't know the exact segment names ahead of time and want to create routes from dynamic data, you can use Dynamic Segments that are filled in at request time or prerendered at build time.

A Dynamic Segment can be created by wrapping a folder's name in square brackets: `[folderName]`. For example, `[id]` or `[slug]`

Dynamic segments are passed as the `params` prop to layout, page, route and generateMetadata functions.

Think about a blog website. You want a separate page for each blog post. The layout of each page is the same, except for the actual blog content. So, you can set up a dynamic route for these pages to handle different blog posts.

<img width="881" alt="image" src="https://github.com/FI-PV247/materials/assets/72815195/d9875822-4c9f-45e5-9441-60b5d16befc1">

```js
type BlogPostPageProps = {
  params: {
    slug: string,
  },
};

export default async function BlogPostPage({ params }: BlogPostPageProps) {
  const response = await fetch(`https://example.com/posts/${params.slug}`);
  const post = await response.json();

  return (
    <div>
      <h1>{post.title}</h1>
    </div>
  );
}
```

### Generate Static Params

The `generateStaticParams` function can be used in combination with dynamic route segments to statically generate routes at build time instead of on-demand at request time.

In certain situations, you might need to utilize dynamic route segments while having advance knowledge of the routes you want to define. For instance, if you have five distinct posts and intend to create a unique page for each of them, you can employ the `generateStaticParams` function to precompute and generate these routes during the build process.

```js
export async function generateStaticParams() {
  const response = await fetch("https://.../posts");
  const posts = await response.json();

  return posts.map((post) => ({
    slug: post.slug,
  }));
}
```

Using `dynamicSegments` property, you can specify, what should happen if unknown slug is provided:

- **true**: (default) Dynamic segments not included in generateStaticParams are generated on demand.
- **false**: Dynamic segments not included in generateStaticParams will return a 404

```js
export const dynamicParams = true;

export async function generateStaticParams() {
  return [...]
}
```

### Catch-all Segments

Dynamic Segments can be extended to catch-all subsequent segments by adding an ellipsis inside the brackets `[...folderName]`.

<img width="936" alt="image" src="https://github.com/FI-PV247/materials/assets/72815195/9971734b-c49b-4bae-be52-775d0f14ab5a">

This is a common approach when working with authentication using the NextAuth library. More specifically, NextAuth relies on numerous API routes that you must incorporate into your application. While the library already includes these API routes, you must instruct your application to direct any requests to NextAuth's API routes to be processed by the NextAuth library. You can achieve this by establishing a catch-all route.

<img width="1186" alt="image" src="https://github.com/FI-PV247/materials/assets/72815195/b708b5af-88eb-4c62-9892-a94d242da382">

## Metadata
