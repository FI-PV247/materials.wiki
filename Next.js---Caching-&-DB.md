## Using databases from Next.js server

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
