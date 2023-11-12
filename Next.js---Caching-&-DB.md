# Route Segment Config

The Route Segment options allows you configure the behavior of a Page, Layout, or Route Handler by directly exporting the following variables

```js
export const dynamic = "auto" | "force-dynamic" | "error" | "force-static";
export const dynamicParams = true | false;
export const revalidate = false | "force-cache" | 0 | number;
export const fetchCache =
  "auto" |
  "default-cache" |
  "only-cache" |
  "force-cache" |
  "force-no-store" |
  "default-no-store" |
  "only-no-store";

export const runtime = "nodejs" | "edge";
export const preferredRegion = "auto" | "global" | "home" | string | string[];
export const maxDuration = number;
```

## dynamic

Change the dynamic behavior of a layout or page to fully static or fully dynamic.

In app directory, there is more granular caching control, specifically at the `fetch` request level. Previously in pages directory, you could only define the whole page as server side rendered either statically or dynamically. `dynamic` option is the way to achieve the same behaviour as in pages directory, i.e. to define the whole page as dynamic or static.

```js
// page: /app/page.tsx

export const dynamic = "force-dynamic";

export default async function MyComponent() {
  const response = await fetch("https://api.example.com");
  const data = await response.json();

  return (
    ...
  );
}
```

is equivalent to

```js
export async function getServerSideProps() {
  const response = await fetch("https://api.example.com");
  const data = await response.json();

  return {
    props: {
      data,
    },
  };
}

export default function MyPage(props) {
  const data = props.data;

  return (
    ...
  );
}
```

## dynamicParams

Control what happens when a dynamic segment is visited that was not generated with generateStaticParams.

## revalidate

Set the default revalidation time for a layout or page. This option does not override the revalidate value set by individual fetch requests.

To see more about route segment config, see [Docs](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config)

# Fetch

Next.js extends the native Web fetch() API to allow each request on the server to set its own persistent caching semantics.

### options.cache

With fetch, you can achieve the same behaviour as you had in getStaticProps and getServerSideProps.

```js
export default async function Page() {
  const staticData = await fetch(`https://api.example.com`, {
    cache: "force-cache",
  });

  const dynamicData = await fetch(`https://api.example.com`, {
    cache: "no-store",
  });

  const revalidatedData = await fetch(`https://api.example.com`, {
    next: { revalidate: 10 },
  });

  return (
    ...
  );
}
```

You can still use any of the native fetch options available. Actually, `cache` option is a native fetch option. `next` is a Next.js specific option. To see default fetch behaviour when using `cache`, see [MDN cache property docs](https://developer.mozilla.org/en-US/docs/Web/API/Request/cache)

- **force-cache (default)** - Next.js looks for a matching request in its Data Cache.

  - If there is a match and it is fresh, it will be returned from the cache.
  - If there is no match or a stale match, Next.js will fetch the resource from the remote server and update the cache with the downloaded resource.

- **no-store** - Next.js fetches the resource from the remote server on every request without looking in the cache, and it will not update the cache with the downloaded resource.

### options.next.revalidate

```js
fetch(`https://...`, { next: { revalidate: false | 0 | number } });
```

- **false** - Next.js will not attempt to revalidate the resource. Semantically equivalent to `cache: Infinity`.

- **0** - Next.js will revalidate the resource on every request. Semantically equivalent to `cache: "no-store"`.

- **number** - Next.js will revalidate the resource after the number of seconds specified by the number.

### options.next.tags

```js
fetch(`https://...`, { next: { tags: ["collection"] } });
```

Set the cache tags of a resource. Data can then be revalidated on-demand using `revalidateTag`.

## Revalidation

There are two functions, `revalidatePath` and `revalidateTag`, that can be used to revalidate data in the cache.

### revalidateTag

```js
revalidateTag(tag: string): void;
```

`tag` is string representing the cache tag associated with the data you want to revalidate.

```js
import { NextRequest } from "next/server";
import { revalidateTag } from "next/cache";

export async function GET(request: NextRequest) {
  const tag = request.nextUrl.searchParams.get("tag");
  revalidateTag(tag);
  return Response.json({ revalidated: true, now: Date.now() });
}
```

### revalidatePath

This functions allows to purge cached data on-demand for whole path.

```js
revalidatePath(path: string, type?: 'page' | 'layout'): void;
```

# Caching

By default, Next.js will cache as much as possible to improve performance and reduce cost (which is most likely something you don't want since you're developing interactive web app). This means routes are statically rendered and data requests are cached unless you opt out. The diagram below shows the default caching behavior: when a route is statically rendered at build time and when a static route is first visited.

<img width="642" alt="image" src="https://github.com/FI-PV247/materials/assets/72815195/7611518b-88b1-4dda-afa7-3bfae1274fca">

## Request Memoization

Multiple requests, that have the same URL and options are memoized, meaning that the actual fetch is executed just once and stored into the cache.

<img width="602" alt="image-1" src="https://github.com/FI-PV247/materials/assets/72815195/ed63af1f-19ff-4052-a8fa-1c7562d87623">

For example, if you need to use the same data across a route (e.g. in a Layout, Page, and multiple components), you do not have to fetch data at the top of the tree then forward props between components. Instead, you can fetch data in the components that need it without worrying about the performance implications of making multiple requests across the network for the same data.

**Memoization does happend only for GET method in fetch request**. Does not happen for any other data fetching (eg. prisma) in your server components. For these cases you can use React cache function to memoize your data fetching.

## Data cache

Next.js has a built-in Data Cache that persists the result of data fetches across incoming server requests and deployments. This is possible because Next.js extends the native fetch API to allow each request on the server to set its own persistent caching semantics.

Opting out:

- The cache: 'no-store' is added to fetch requests.
- The revalidate: 0 option is added to individual fetch requests.
- The fetch request is inside a Router Handler that uses the POST method.
- The fetch request comes after the usage of headers or cookies.
- The const dynamic = 'force-dynamic' route segment option is used.
- The fetch request uses Authorization or Cookie headers and there's an uncached request above it in the component tree.

### Revalidating data cache

- Time-based revalidation - Revalidate data after a certain amount of time has passed and a new request is made. This is useful for data that changes infrequently and freshness is not as critical.
- On-demand revalidation - Revalidate data based on an event (e.g. form submission). On-demand revalidation can use a tag-based or path-based approach to revalidate groups of data at once. This is useful when you want to ensure the latest data is shown as soon as possible (e.g. when content from your headless CMS is updated).

```js
// Revalidate at most every hour
fetch('https://...', { next: { revalidate: 3600 } })
```

<img width="694" alt="image-2" src="https://github.com/FI-PV247/materials/assets/72815195/eb221c2b-59fd-42fc-aa3a-797f79e4ba86">

## Full route cache / Client side route cache

<img width="688" alt="image-3" src="https://github.com/FI-PV247/materials/assets/72815195/01d544e1-7e94-409e-be62-7004ea44e230">

# Using databases from Next.js server

Since Next.js is ([by default](https://nextjs.org/docs/app/building-your-application/rendering/edge-and-nodejs-runtimes)) running fully fledged Node.js environment in the server code, it can server your app as a complete backend. One of the things that backends usually take care of is a database access. Just like with any other feature, there are multiple options to pick from in javascript, that allow you to easily access your database and many of them even provide amazing tools that let you infer types from tables and use optimized type safe functions instead of writing raw SQL.

## Prisma

Prisma is one of the more popular Node to SQL ORMs out there, with support for automatically generating fully typed client object from your database, migrations and even GUI that can be used to browse and edit your database. It uses its own custom schema files for declaring you database table shapes that can also be inferred from existing database tables. It also supports wide variety of databases that it can connect to.

### Getting started

First we need to add Prisma to our project and properly initialize it

```
npm install prisma
npx prisma init --datasource-provider sqlite
```

> We will be using `sqlite` as the provider for now. It's a nice way to get started with development fast and since Prisma allows you to change your providers, we can change it later to other provider once we have some cloud database like PlanetScale set up. More on that in the deployment lecture.

This step created a new `.env` file with path to local `./dev.db` file (relative to schema) that will contain our sqlite database and a `prisma/schema.prisma` file that is set up to connect to that sqlite db referencing the env variable.

Now we can declare our database tables inside the `schema.prisma` file. This schema file uses Prisma's custom syntax. You should use the [Prisma extension](https://marketplace.visualstudio.com/items?itemName=Prisma.prisma) to get features like error checking, syntax highlighting and autoformat in this file.

```prisma
model Todo {
  id          Int     @id @default(autoincrement())
  title       String
  description String
  completed   Boolean
}
```

You can declare a `model` for each table in your database, you can then declare fields in it with primitive types or references to other models using their name. Then by using decorator-like syntax you add database properties to these fields like `@id`, `@unique` or declare relations with `@relation()`. Above mentioned extension highlights any errors in your schema, like f.e. incorrect relations between models and it also automatically updates existing models when adding relations.

Once you have your schema prepared, you need to generate the TypeScript Prisma client from it

```
npx prisma migrate dev --name init
```

This generates the `dev.db` file since it didn't exist before and a `init` migration with all the SQL code. It also adds a new `@prisma/client` dependency to your `pakcage.json` file and adds all the generated code for it into your `node_modules`.

Now we can import this prisma client in our server code and use it to access our newly created database.

```ts
// src/server/db.ts
import { PrismaClient } from '@prisma/client';

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const db =
  globalForPrisma.prisma ??
  new PrismaClient({
    log:
      process.env.NODE_ENV === 'development'
        ? ['query', 'error', 'warn']
        : ['error']
  });

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = db;
```

This example exports the `PrismaClient` as `db`. The `globalForPrisma` is there to correctly reuse existing prisma client instance while hot-reloading in development mode. We also set different log levels for production and development here.

### Using PrismaClient

Now we can set up some Next.js route handlers that access our database. Below example is an updated version of the TODO app you worked on in previous assignment.

```ts
import { db } from '@/server/db';

export const GET = async () => {
  // List all TODOs
  const todos = await db.todo.findMany();
  return Response.json(todos);
};

export const POST = async (request: Request) => {
  const { searchParams } = new URL(request.url);

  // Add new TODO with auto-incremented id and title/description read from search params
  const newTodo = await db.todo.create({
    data: {
      title: searchParams.get('title') ?? 'New TODO',
      description: searchParams.get('description') ?? 'No description',
      completed: false
    }
  });

  return Response.json(newTodo);
};

export const DELETE = async (request: Request) => {
  const { searchParams } = new URL(request.url);
  const id = Number(searchParams.get('id'));

  // Wrong id error handling
  if (isNaN(id))
    return Response.json({ error: 'Provide valid Id number' }, { status: 400 });

  try {
    // Delete todo by id
    const deletedTodo = await db.todo.delete({
      where: { id }
    });

    return Response.json(deletedTodo);
  } catch (e) {
    // Not found error handling
    return Response.json(
      { error: `TODO with Id "${id}" not found` },
      { status: 404 }
    );
  }
};
```

### Updating schema

There are 2 ways to update your schema when using prisma. You can either use the `db push` command or the before mentioned `migrate dev`. When to use which command:

- `db push`: Use this command while prototyping database changes locally. This command detects if new changes are compatible with the old database, and if not asks you to wipe your database so it can be created from scratch.
- `migrate dev`: Once you are done with your changes, use this command to generate a migration file that can be pushed to your repository. If you made some incompatible changes that would require a database wipe, you can use the `--create-only` flag and manually update the SQL script to properly migrate existing data.

We can try this out by adding new field to the `Todo` model from our example.

```prisma
model Todo {
  id          Int     @id @default(autoincrement())
  title       String
  description String
  completed   Boolean
  notes       Note[]
}

model Note {
  id   Int    @id @default(autoincrement())
  text String

  Todo   Todo? @relation(fields: [todoId], references: [id])
  todoId Int?
}
```

Now we need to run the push command

```
npx prisma db push
```

And add notes to our create endpoint

```ts
export const POST = async (request: Request) => {
  const { searchParams } = new URL(request.url);

  // Add new TODO with auto-incremented id and title/description read from search params
  const newTodo = await db.todo.create({
    data: {
      title: searchParams.get('title') ?? 'New TODO',
      description: searchParams.get('description') ?? 'No description',
      completed: false,
      notes: { create: [{ text: 'Note 1' }, { text: 'Note 2' }] }
    },
    include: { notes: true }
  });

  return Response.json(newTodo);
};
```

After we are done with the changes, we can generate the migration and push to the repository

```
npx prisma migrate dev --name added-todo
```
