# Nextjs cont.

In this lecture, we will continue with loading UI and streaming, API routes and React Server Components vs Client components

## Loading UI and Streaming

We are already familiar with special file loading.js, that helps us create loading UI while our page is doing some I/O operation, that we need to await. Once this operation is finished, the new content is automatically swapped in.

![image](https://github.com/FI-PV247/materials/assets/72815195/d7756ec9-3c4d-4edd-89e9-cb5eb29fd7a2)

WHY IS IT IMPORTANT TO SHOW LOADING STATES

Providing an instant loading state, such as a spinner or skeleton UI, is crucial in web development, particularly in frameworks like Next.js, where server-side rendering and dynamic content are common. It ensures a seamless and user-friendly experience by reducing perceived latency. When a page requires time-consuming operations, like fetching data or rendering dynamic content, users might otherwise perceive the page as slow or unresponsive. By displaying an instant loading state, you communicate to users that their request is being processed, keeping them engaged and informed, which in turn enhances the overall user experience. This practice not only makes your application appear faster but also demonstrates a commitment to user-centric design, which is essential for retaining and satisfying your audience.

### Suspense boundaries

Loading states in Nextjs are implemented using Suspense boundaries. Suspense boundaries are React components that let you “wait” for some code to load asynchronously. They also allow you to specify the loading UI that should be displayed while the code is loading.

```js
<Suspense fallback={<Loading />}>
  <SomeComponent />
</Suspense>
```

Suspense component accepts `children` as props, similar as layout component. If `children` suspends while rendering, the Suspense boundary will switch to rendering fallback.

`fallback`: An alternate UI to render in place of the actual UI if it has not finished loading. Any valid React node is accepted, though in practice, a fallback is a lightweight placeholder view, such as a loading spinner or skeleton. Suspense will automatically switch to fallback when children suspends, and back to children when the data is ready. If fallback suspends while rendering, it will activate the closest parent Suspense boundary.

```js
import { Suspense } from "react";
import Albums from "./Albums.tsx";

export default function ArtistPage({ artist }) {
  return (
    <>
      <h1>{artist.name}</h1>
      <Suspense fallback={<Loading />}>
        <Albums artistId={artist.id} />
      </Suspense>
    </>
  );
}

function Loading() {
  return <h2>🌀 Loading...</h2>;
}
```

Only Suspense-enabled data sources will activate the Suspense component. They include:

- Server side data fetching
- Lazy-loading component code with `lazy`
- Reading the value of a Promise with `use`

Implementing own mechanism of suspense-enabled data fetching wihtout the use of framework like Nextjs is not supported. Regarding React's documentation, requirement for implementing it without framework is unstable and undocumented.

Within a suspense boundary, you have the flexibility to use both server and client components. Even if a client component is readily available without any waiting for server-side data, it will only become visible once all components inside the boundary are fully prepared for display. This feature allows you to load different parts of the UI together for a smoother user experience. Nonetheless, it's advisable to maintain the suspense boundary as close as possible to the specific component that truly requires it.

```js
<Suspense fallback={<Loading />}>
  <Biography />
  <Panel>
    <Albums />
  </Panel>
</Suspense>
```

Components, that load data, don't have to be direct children of the Suspense boundary. Once React reaches component, that require server side data fetcing, it will search for first suspense boundary and displays its fallback, if available.

NESTED SUSPENSE BOUNDARIES

You can give each component, that requires data, its own suspense boundaries. This also mean that you can nest them. Let's take a look on example:

```js
<Suspense fallback={<BigSpinner />}>
  <Biography />
  <Suspense fallback={<AlbumsGlimmer />}>
    <Albums />
  </Suspense>
</Suspense>
```

`Albums` component performs data fetching as well as `Bibliography`. If you don't want to wait for both `Bilbiography` and `Albums` to finish data fetching and show them at the same time, you can create nested suspense boundaries. The sequence will be:

1. If `Biography` hasn’t loaded yet, `BigSpinner` is shown in place of the entire content area.
2. Once `Biography` is ready, `BigSpinner` is replaced with the the content.
3. If `Albums` hasn’t loaded yet, `AlbumsGlimmer` is shown in place of the `Albums` component.
4. Once `Albums` is ready, `AlbumsGlimmer` is replaced with the `Albums` component.

You can easily coordinate with parts of your UI should always "pop in" together at the same time and which parts should progressively **stream in** as they load.

As a general best practice, it is not recommended to wrap each component with its own suspense boundary. Instead, it's more efficient and organized to define loading states in your application and implement suspense boundaries based on those states.

### Streaming with Suspense

With server side rendering, there's a series of steps that need to be completed before a user can see and interact with the page.

1. First, all data for a given page is fetched on the server.
2. The server then renders the HTML for the page.
3. The HTML, CSS, and JavaScript for the page are sent to the client.
4. A non-interactive user interface is shown using the generated HTML, and CSS.
5. Finally, React hydrates the user interface to make it interactive.

![image-1](https://github.com/FI-PV247/materials/assets/72815195/4c0cab5e-bd8f-47cb-8055-d15d19f71227)

These steps are sequential and blocking, meaning the server can only render the HTML for a page once all the data has been fetched. And, on the client, React can only hydrate the UI once the code for all components in the page has been downloaded.

STREAMING

Streaming allows you to break down the page's HTML into smaller chunks and progressively send those chunks from the server to the client.

![image-2](https://github.com/FI-PV247/materials/assets/72815195/8b9f6aca-6a18-4fd7-a2d0-3b899e4715b2)

This enables parts of the page to be displayed sooner, without waiting for all the data to load before any UI can be rendered.

Each component can be considered as a separate chunk. Since not all of the components requires data fetching, we can render parts of application immediately and stream it to client, while other components perform their data fetching. Once they finished their job, they render html parts and stream it into the client. This primarily reduce Time To First Byte (TTFB) First Contentful Paint (FCP). On slower devices, it also improves Time to Interactive (TTI).

![image-3](https://github.com/FI-PV247/materials/assets/72815195/306fb194-c177-4f35-ada4-82a05efc9b71)

## Route handlers (API routes)

Route Handlers allow you to create custom request handlers for a given route using the Web [Request](https://developer.mozilla.org/en-US/docs/Web/API/Response) and [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response) APIs.

Inside `app` directory, you can create folder `api`, which is dedicated folder for creating API routes.

![image-4](https://github.com/FI-PV247/materials/assets/72815195/7f1a2706-45dc-49e3-bdea-70ce8205fd9f)

```js
// app/api/route.ts

export async function GET(request: Request) {
  ...
}
```

You can HTTP methods, that are supported: `GET POST PUT PATCH DELETE HEAD OPTIONS.`

You don't need to specify endpoint for getting data from some resource (database). You can do it directly in RSC. However, when you need to submit some data (typically form), you don't have a possibility to do that. Forms are mostly client components, you don't have access to your database.

```js
export async function POST(req: Request) {
  const bodyJson = await req.json();

  try {
    const data = createEnrollmentRequestSchema.parse(bodyJson);

    const createdEnrollment = await database.enrollment.create(data);

    const responseBody: CreateEnrollmentResponseSchema = {
      enrollment: createdEnrollment,
    };

    return new Response(JSON.stringify(responseBody), { status: 201 });
  } catch (error) {
    console.log(error);

    return new Response("Something went wrong", { status: 500 });
  }
}
```

ROUTE RESOLUTION

- You cannot export function named GET, POST etc in `page.tsx`.
- You can have your home page `/` as well as your API route `/api`. Page must be located in `app/page.tsx` and API route in `app/api/route.ts`.
- Similar concept as for navigation applies for routes. In order to create `/api/user` API route, you need to create `route` file in `app/api/user/route.ts`.

WORKING WITH COOKIES AND HEADERS

Next.js provides dynamic functions like cookies and headers that can be used inside route handlers. When you use one of these functions within a route handler, Next.js automatically treats the route as a dynamic route, and as a result, it won't be cached. By default, Next.js attempts to cache all routes for performance optimization. To explicitly opt-out from caching and ensure a route is dynamic, you can employ one of these functions.

Moreover, you can use `cookies` function in RSC as well, which will automatically set whole route as dynamic, not pregenerated.

`cookies` instance is read-only. You cannot set new cookie and expect to be propagated in response. To set cookies, you need to return a new Response using `set-cookie` header.

```js
import { cookies } from "next/headers";

export async function GET(request: Request) {
  const cookieStore = cookies();
  const token = cookieStore.get("token");

  return new Response("Hello, Next.js!", {
    status: 200,
    headers: { "Set-Cookie": `token=${token.value}` },
  });
}
```

Same applies for `headers` function.

```js
import { headers } from "next/headers";

export async function GET(request: Request) {
  const headersList = headers();
  const referer = headersList.get("referer");

  return new Response("Hello, Next.js!", {
    status: 200,
    headers: { referer: referer },
  });
}
```

### Dynamic route segments

With the same convention as for routing, you can define dynamic route segments for API routes.

```js
export async function GET(request: Request, { params }: { params: { slug: string } }
) {
  const slug = params.slug;

  ...
}
```

![image-5](https://github.com/FI-PV247/materials/assets/72815195/3bfd0260-ac76-4903-88d9-395f27363c1c)

A typical use case for employing dynamic route segments in API routes in Next.js is when you have an entity that you need to update with changes submitted via a form. You can have a pre-filled form on the frontend where users can edit specific information and then submit those modifications. In this scenario, you can define an API route like /api/entity/[id] and specify the HTTP PUT method. This API route allows you to handle the update of a specific entity, identified by its [id] parameter. Users can send PUT requests to this route with the updated data, and your API route can then process and save those changes on the server.

```js
// api/enrollment/[id]/route.ts

export async function PUT(
  req: Request,
  {
    params,
  }: {
    params: Params,
  }
) {
  const enrollmentId = +params.id;
  const body = await req.json();

  try {
    const data = putEnrollmentRequestSchema.parse(body);
    const updatedEnrollment = await database.enrollment.update(
      enrollmentId,
      data
    );

    const responseBody = JSON.stringify({
      message: "Enrollment updated",
      enrollment: updatedEnrollment,
    });

    return new Response(responseBody, { status: 200 });
  } catch (error) {
    console.log(error);

    return new Response("Something went wrong", { status: 500 });
  }
}
```

URL QUERY PARAMETERS

NextJS has extended Web's `Request` type with some additional fields and called it `NextRequest`. For example, you can easily read search parameters from URL. See [API reference](https://nextjs.org/docs/app/api-reference/functions/next-request#nexturl) for more details.

```js
import { type NextRequest } from "next/server";

export function GET(request: NextRequest) {
  const searchParams = request.nextUrl.searchParams;
  const query = searchParams.get("query");
  // query is "hello" for /api/search?query=hello
}
```

## Rendering

Nextjs allows you to create hybrid applications, where parts of your code can be rendered on the server or the client. Rendering is the process when code is converted into user interface.

- The **client** refers to the browser on a user's device that sends a request to a server for your application code. It receives the code and renders the UI on the client side.
- The **server** refers to the computer in a data center that stores your application code, receives requests from a client, and sends back an appropriate response.

It used to be necessary to use different languages for client and server code. With frameworks like Nextjs, developers can use the same language, which brings a lot of benefits. Developer experience is inarguably better. You can setup your project to easily jump from client side code to server side code, write type safe API routes etc.

## Server components

React Server Components allow you to write UI that can be rendered and optionally cached on the server. There are three different server rendering strategies:

- Static rendering
- Dynamic rendering
- Streaming

WHY YOU SHOULD USE SERVER COMPONENTS, BENEFITS

- Data Fetching: Server Components allow you to move data fetching to the server, closer to your data source. This can improve performance by reducing time it takes to fetch data needed for rendering, and the amount of requests the client needs to make.
- Security: Server Components allow you to keep sensitive data and logic on the server, such as tokens and API keys, without the risk of exposing them to the client.
- Caching: By rendering on the server, the result can be cached and reused on subsequent requests and across users. This can improve performance and reduce cost by reducing the amount of rendering and data fetching done on each request.
- Bundle Sizes: Server Components allow you to keep large dependencies that previously would impact the client JavaScript bundle size on the server. This is beneficial for users with slower internet or less powerful devices, as the client does not have to download, parse and execute any JavaScript for Server Components.
- Initial Page Load and First Contentful Paint (FCP): On the server, we can generate HTML to allow users to view the page immediately, without waiting for the client to download, parse and execute the JavaScript needed to render the page.
- Search Engine Optimization and Social Network Shareability: The rendered HTML can be used by search engine bots to index your pages and social network bots to generate social card previews for your pages.
- Streaming: Server Components allow you to split the rendering work into chunks and stream them to the client as they become ready. This allows the user to see parts of the page earlier without having to wait for the entire page to be rendered on the server.

**BY DEFAULT, EACH COMPONENT IS SERVER COMPONENT**

STATIC RENDERING

Routes are rendered at build time (or in the background after data revalidation).

Static rendering is useful when a route has data that is not personalized to the user and can be known at build time, such as a static blog post or a product page.

DYNAMIC RENDERING

With Dynamic Rendering, routes are rendered for each user at request time. Dynamic rendering is useful when a route has data that is personalized to the user or has information that can only be known at request time, such as cookies or the URL's search params.

To switch to dynamic rendering, you either use some of dynamic functions (cookies, headers) or you decide not to cache your data. As a developer, you don't explicitly say what rendering strategy you want to use. Instead, you choose what data should be cached.

SEARCH PARAMS

You can read search params from URL similar way as reading dynamic route segment value.

```js
// app/blog/[slug]/page.tsx


export default function Page({
  params,
  searchParams,
}: {
  params: { slug: string }
  searchParams: { [key: string]: string | string[] | undefined }
}) {
  return <h1>My Page</h1>
}

```

If you decide to read search params, automatically your route will be treated as dynamic. In client components, you can read search params using `useSearchParams` hook, which will also skip static rendering. Therefore, Nextjs suggest to wrap components, that uses `useSearchParams` hook with `Suspense` boundary.

```js
"use client";

import { useSearchParams } from "next/navigation";

export default function SearchBar() {
  const searchParams = useSearchParams();

  const search = searchParams.get("search");

  // URL -> `/dashboard?search=my-project`
  // `search` -> 'my-project'
  return <span>Search: {search}</span>;
}
```

TODO: some graph from Teo

## Client components

In order to implement client component, you need to explicitly specify that using "use client". Client components are needed in order to integrate some interactivity such as filling forms, submitting or updating data, having some dynamic changes to UI etc.

In client components you also have access to browser APIs such as localstorage or geolocation.

HOW ARE CLIENT COMPONENTS RENDERED

It depends whether you're doing full page reload or loading component on subsequent navigation.

- Full page reload - To optimize the initial page load, Next.js will use React's APIs to render a static HTML preview on the server for both Client and Server Components. Then, this preview is converted into special data format called React Server Component Payload, which includes references to Client Components. Then on client, preview is shown and based on JS, components are hydrated to make UI interactive.
- Subsequent navigation - client component are rendered entirely on the client, without the server-rendered HTML

## Server and Client composition patterns

When building React applications, you will need to consider what parts of your application should be rendered on the server or the client.

![image-6](https://github.com/FI-PV247/materials/assets/72815195/806e4f25-bec3-4e53-a0a8-b08c3fd3256c)

### Server Component Composition

Common patterns when working with server components

- Sharing data between components
- Keeping server-only code out of the client environment
- Using third-party packages and providers
- Using state management features (context)

SHARING DATA BETWEEN COMPONENTS

It's common that many components need the same data, that you once fetched somewhere in your RSC in your component tree. In client components, you would use React's context API to share data between components, which is not available on the server.

Instead, you can use `fetch` or React's `cache` function to get the same data in your components. Next has extended `fetch` API to manage caching on your own. You don't need to worry about making duplicate requests at the same time, because they are automatically deduplicated. React's cache function can be used when `fetch` is not available (for example when working with ORM like prisma). More about meoization and caching later.

KEEPING SERVER-ONLY CODE OUT OF THE CLIENT ENVIRONMENT

You might have a function, that works with sensitive data, such as API keys.

```js
export async function getData() {
  const res = await fetch("https://external-service.com/data", {
    headers: {
      authorization: process.env.API_KEY,
    },
  });

  return res.json();
}
```

At first glance, it might seem that this function would work both on client and server environments. However, `API_KEY` env is available on server only. To prevent this sort of unintended client usage of server code, you can use package called `server-only` to give you build time error if you accidentally import one of these modules into a client component.

```js
import 'server-only'

export async function getData() {
  ...
}

```

USING THIRD-PARTY PACKAGES AND PROVIDERS

Some third-party packages are not yet compatible with RSC feature and components are not marked as `use client`. When importing third party component, for instance for Carousel, you may encounter this type of error:

```js
Error: `useState` can not be used within Server Components
```

event though this component is not meant to be server component. To fix it, you can wrap this component into your own component

```js
"use client";

import { Carousel } from "<library>";

export default Carousel;
```

USING STATE MANAGEMENT FEATURES (CONTEXT)

Context providers are typically rendered near the root of an application to share global concerns. React Context is not supported in Server components. Therefore, you need to create separate client component, which you can then import in your server component. You have already seen `QueryClientProvider` in your previous task.

```js
"use client";

import { type PropsWithChildren } from "react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";

const queryClient = new QueryClient();

export const Providers = ({ children }: PropsWithChildren) => (
  <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
);
```

`Providers` component can include multiple React context providers or any other, for example for theming. Then, you can import this component in your root layout component, which is required to be server.

```js
import { Providers } from "@/components";

const RootLayout = ({ children }: { children: React.ReactNode }) => (
  <html lang="en">
    <body>
      <Providers>{children}</Providers>
    </body>
  </html>
);

export default RootLayout;
```

With this setup, all client components in your app will have access to your contexts.

## Client components

Generally, to reduce client side JS, it is recommended moving client component down your component tree.

```js
// SearchBar is a Client Component
import SearchBar from "./searchbar";
// Logo is a Server Component
import Logo from "./logo";

// Layout is a Server Component by default
export default function Layout({ children }: { children: React.ReactNode }) {
  return (
    <>
      <nav>
        <Logo />
        <SearchBar />
      </nav>
      <main>{children}</main>
    </>
  );
}
```

PASSING PROPS TO CLIENT COMPONENTS

You can fetch data on server and pass them to client components. Data needs to be serializable by React.

## Interleaving server and client components

There are some rules that you need to follow when working with server and client components.

**Unsupported pattern: importing server components into client components**

```js
"use client";

import { type PropsWithChildren } from "react";

// You cannot import a Server Component into a Client Component.
import ServerComponent from "./Server-Component";

export default function ClientComponent({ children }: PropsWithChildren) {
  const [count, setCount] = useState(0);

  return (
    <>
      <button onClick={() => setCount(count + 1)}>{count}</button>
      <ServerComponent />
    </>
  );
}
```

**Supported pattern: Passing server components as props to client components**

```js
"use client";

import { type PropsWithChildren, useState } from "react";

export default function ClientComponent({
  children,
}: {
  children: PropsWithChildren,
}) {
  const [count, setCount] = useState(0);

  return (
    <>
      <button onClick={() => setCount(count + 1)}>{count}</button>
      {children}
    </>
  );
}
```

```js
import ClientComponent from "./client-component";
import ServerComponent from "./server-component";

export default function Page() {
  return (
    <ClientComponent>
      <ServerComponent />
    </ClientComponent>
  );
}
```
