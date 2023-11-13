## Authentication

With Auth.js (formerly known as NextAuth.js) it is pretty straightforward to set up your self hosted authentication. What's nice about Auth.js is that it also provides multiple OAuth providers (like Github/Google etc.) and also database adapters that manage users and their sessions automatically for you.

We will be using Prisma adapter and a Discord provider for this example.

### Getting started

As always, we first need to add Auth.js and all its dependencies:

```
npm install next-auth @auth/prisma-adapter
```

Then we need to add some `.env` variables and secrets

```
# Next Auth
# You can generate a new secret on the command line with:
# openssl rand -base64 32
# https://next-auth.js.org/configuration/options#secret
NEXTAUTH_SECRET="Rq7lgtIKn2ocFfxxFVn4zJxwYKDqeq4ofuJV+VirKSc="
NEXTAUTH_URL="http://localhost:3000"

# Next Auth Discord Provider
DISCORD_CLIENT_ID="1173583762488041536"
DISCORD_CLIENT_SECRET="h0fBCwHYBVxG1VEnbQznPB-qZ98ILbm_"
```

- `NEXTAUTH_SECRET` - as mentioned in the documentation, you can use `openssl rand -base64 32` to generate new secret for this key, it will be used for encryption
- `NEXTAUTH_URL` - this url should point to the url your app is deployed at so don't forget to set it, for deployment it should be localhost

To add Discord OAuth we need to create new application on [Discord developer portal](https://discord.com/developers/applications). After creating new application, navigate to OAuth2 > General page.

- `DISCORD_CLIENT_ID` - Copy "Client ID"
- `DISCORD_CLIENT_SECRET` - You can "Reset Secret" to get a new secret. You need to then save it, since you won't be able to access it here again later.

Before you continue, on the Discord app page, you need to add a redirect URI to your website. For local development it is `http://localhost:3000/api/auth/callback/discord`. Again, don't forget to add URI to your deployed app later as well.

We also need to update our database and prisma schema, to contain all required tables for keeping users, tokens and session data.

```prisma
// Auth.js
model Account {
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String? // @db.Text
  access_token      String? // @db.Text
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String? // @db.Text
  session_state     String?

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([provider, providerAccountId])
}

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model User {
  id            String    @id @default(cuid())
  name          String?
  email         String?   @unique
  emailVerified DateTime?
  image         String?
  accounts      Account[]
  sessions      Session[]
}

model VerificationToken {
  identifier String
  token      String   @unique
  expires    DateTime

  @@unique([identifier, token])
}
```

> Don't forget to run `npx prisma db push` to rebuild your prisma client and then `npx prisma dev migrate` when you are done with your changes.

Now with env and database ready, we can initialize the NextAuth client and set up auth routes in our app. First, create the `NextAuthOptions` and some helpers.

```ts
// src/server/auth.ts

import { PrismaAdapter } from '@next-auth/prisma-adapter';
import {
  getServerSession,
  type DefaultSession,
  type NextAuthOptions
} from 'next-auth';
import DiscordProvider from 'next-auth/providers/discord';

import { db } from '@/server/db';

/**
 * Module augmentation for `next-auth` types. Allows us to add custom properties to the `session`
 * object and keep type safety.
 *
 * @see https://next-auth.js.org/getting-started/typescript#module-augmentation
 */
declare module 'next-auth' {
  interface Session extends DefaultSession {
    user: {
      id: string;
    } & DefaultSession['user'];
  }
}

/**
 * Options for NextAuth.js used to configure adapters, providers, callbacks, etc.
 *
 * @see https://next-auth.js.org/configuration/options
 */
export const authOptions: NextAuthOptions = {
  callbacks: {
    session: ({ session, user }) => ({
      ...session,
      user: {
        ...session.user,
        id: user.id
      }
    })
  },
  adapter: PrismaAdapter(db),
  providers: [
    DiscordProvider({
      clientId: process.env.DISCORD_CLIENT_ID ?? '',
      clientSecret: process.env.DISCORD_CLIENT_SECRET ?? ''
    })
    /**
     * ...add more providers here.
     *
     * Most other providers require a bit more work than the Discord provider. For example, the
     * GitHub provider requires you to add the `refresh_token_expires_in` field to the Account
     * model. Refer to the NextAuth.js docs for the provider you want to use. Example:
     *
     * @see https://next-auth.js.org/providers/github
     */
  ]
};

/**
 * Wrapper for `getServerSession` so that you don't need to import the `authOptions` in every file.
 *
 * @see https://next-auth.js.org/configuration/nextjs
 */
export const getServerAuthSession = () => getServerSession(authOptions);
```

And lastly the auth endpoint itself. Note the usage of `[...nextauth]` dynamic segment there, it servers to catch all auth requests and passes the handling of the to the `NextAuth` client.

```ts
// src/app/api/auth/[...nextauth]/route.ts

import NextAuth from 'next-auth';

import { authOptions } from '@/server/auth';

const handler = NextAuth(authOptions);
export { handler as GET, handler as POST };
```

### Using auth client side

To use our auth session client side, we need to wrap the application with `<SessionProvider>` and then we can use `useSession` to read the session info.

```tsx
// src/app/Providers.tsx

'use client';

import { SessionProvider } from 'next-auth/react';
import { PropsWithChildren } from 'react';

export const Providers = ({ children }: PropsWithChildren) => (
  <SessionProvider>{children}</SessionProvider>
);
```

```tsx
// src/app/layout.tsx

import { Providers } from './Providers';

// ...

export default function RootLayout({
  children
}: {
  children: React.ReactNode;
}) {
  // ...
  return (
    <html lang="en">
      <body className={inter.className}>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

Bellow is a basic example of "login status" component that either shows a sign in button or logged in user name with sign out button.

```tsx
// src/app/LoginStatus.tsx

'use client';

import { signIn, signOut, useSession } from 'next-auth/react';

export const LoginStatus = () => {
  const { data, status } = useSession();
  if (status === 'loading') return <div>loading...</div>;
  if (status === 'unauthenticated') {
    return (
      <div>
        <button
          onClick={() => signIn('discord')}
          className="rounded border border-white p-3"
        >
          Sign in with Discord
        </button>
      </div>
    );
  }
  return (
    <div className="flex gap-3 items-center">
      Hi, {data?.user.name}
      <button
        onClick={() => signOut()}
        className="rounded border border-white p-3"
      >
        Sign out
      </button>
    </div>
  );
};
```

### Using auth server side

If you want to have access to auth session in server code like route handlers or RSC, you can simply use `getServerAuthSession` helper and await it's result and if it returns `null`, the user is unauthenticated.

```tsx
import { redirect } from 'next/navigation';

import { getServerAuthSession } from '@/server/auth';

export default async function Profile() {
  const status = await getServerAuthSession();
  if (!status) {
    // User unauthenticated, redirect to home
    redirect('/');
  }

  return (
    <main className="flex min-h-screen flex-col items-center justify-between p-24">
      Hi, {status.user.name}
    </main>
  );
}
```

## Metadata

<!-- TODO: https://nextjs.org/docs/app/building-your-application/optimizing/metadata https://nextjs.org/docs/app/api-reference/functions/generate-metadata -->
If you want your users to be able to find your page using search engines like Google, it us really important to have metadata for your pages set up correctly. In the past, when SPAs were the go-to way of implementing React apps, this was a tricky thing to do. But now with Next.js, we can create not only static metadata, but also generate dynamic previews for our dynamic pages. And all of this is optimized by the same caching system as are all routes in our apps.

### Defining metadata

Each `layout.tsx` and `page.tsx` file can export its own metadata which will then be merged. You can export metadata in two ways.

```tsx
import { Metadata } from 'next'
 
// either Static metadata
export const metadata: Metadata = {
  title: '...',
}
 
// or Dynamic metadata
export async function generateMetadata({ params }) {
  return {
    title: '...',
  }
}
```

You can always choose only one of these options and also should prefer the static option if no dynamic data needs to be fetched from somewhere else.

When you use `fetch` in the `generateMetadata`, all the rules about response memoization and cashing also applies to it, just like in other RSC code.

### Title and description

These are the two most basic attributes. Search engines use them to display your page in search results.

```tsx
import { Metadata } from 'next'
 
export const metadata: Metadata = {
  title: 'My Site',
  description: 'Description of my amazing Next.js site.'
}
```

You can also define page title template that is then used to build the full page title.

```tsx
// src/app/layout.tsx
export const metadata: Metadata = {
  title: {
    template: '%s | My Site',
    default: 'My Site'
  },
}

// src/app/about/page.tsx
export const metadata: Metadata = {
  title: 'About',
}
 
// Result will be 'About | My Site'
```

For other metadata attributes, you can find [full documentation here](https://nextjs.org/docs/app/api-reference/functions/generate-metadata).

### Dynamic image generation

It is also possible to dynamically generate image previews from jsx code using `next/og` package. By adding `opengraph-image.tsx` we can create dynamic image preview for our pages.

```tsx
import { ImageResponse } from 'next/og'
 
// Route segment config
export const runtime = 'edge'
 
// Image metadata
export const alt = 'About Acme'
export const size = {
  width: 1200,
  height: 630,
}
 
export const contentType = 'image/png'
 
// Image generation
export default async function Image() {
  // Font
  const interSemiBold = fetch(
    new URL('./Inter-SemiBold.ttf', import.meta.url)
  ).then((res) => res.arrayBuffer())
 
  return new ImageResponse(
    (
      // ImageResponse JSX element
      <div
        style={{
          fontSize: 128,
          background: 'white',
          width: '100%',
          height: '100%',
          display: 'flex',
          alignItems: 'center',
          justifyContent: 'center',
        }}
      >
        About Acme
      </div>
    ),
    // ImageResponse options
    {
      // For convenience, we can re-use the exported opengraph-image
      // size config to also set the ImageResponse's width and height.
      ...size,
      fonts: [
        {
          name: 'Inter',
          data: await interSemiBold,
          style: 'normal',
          weight: 400,
        },
      ],
    }
  )
}
```

### Sitemap, robots.txt and icons

This remaining metadata uses file-based routing (like the above mentioned opengraph-image) but should only be present in the root of your app since it applies globally to your whole site.

Example of `src/app/robots.txt`. You can learn more about this file [here](https://en.m.wikipedia.org/wiki/Robots.txt#Standard).
```
User-Agent: *
Allow: /
Disallow: /private/

Sitemap: https://acme.com/sitemap.xml
```

Example of dynamic `src/app/sitemap.ts`. Learn more about this file [here](https://www.sitemaps.org/protocol.html).

```ts
import { MetadataRoute } from 'next'
 
export default function sitemap(): MetadataRoute.Sitemap {
  return [
    {
      url: 'https://acme.com',
      lastModified: new Date(),
      changeFrequency: 'yearly',
      priority: 1,
    },
    {
      url: 'https://acme.com/about',
      lastModified: new Date(),
      changeFrequency: 'monthly',
      priority: 0.8,
    },
    {
      url: 'https://acme.com/blog',
      lastModified: new Date(),
      changeFrequency: 'weekly',
      priority: 0.5,
    },
  ]
}
```

And a example of dynamic `src/app/icon.tsx`.

```tsx
import { ImageResponse } from 'next/og'
 
// Route segment config
export const runtime = 'edge'
 
// Image metadata
export const size = {
  width: 32,
  height: 32,
}
export const contentType = 'image/png'
 
// Image generation
export default function Icon() {
  return new ImageResponse(
    (
      // ImageResponse JSX element
      <div
        style={{
          fontSize: 24,
          background: 'black',
          width: '100%',
          height: '100%',
          display: 'flex',
          alignItems: 'center',
          justifyContent: 'center',
          color: 'white',
        }}
      >
        A
      </div>
    ),
    // ImageResponse options
    {
      // For convenience, we can re-use the exported icons size metadata
      // config to also set the ImageResponse's width and height.
      ...size,
    }
  )
}
```

> Note that icons don't have to only be in the root of your app, but you can also provide more icons for different routes.

## Deployment

Easiest way to host a Next.js project is to use [Vercel](https://vercel.com/docs/frameworks/nextjs?utm_source=next-site&utm_medium=docs&utm_campaign=next-website) since both of these products are from the same team of developers. All of Next's features are supported on Vercel, plus you can use some of Vercel only cloud services like KV/Blob storage, Cron jobs or development features such as preview builds with comments support. What's also great for personal/hobby projects (and even for medium sized projects) is that Vercel will host your site with all these features completely for free unless you use up all of the pretty generous free limits per month.

### Hosting on Vercel

To host your project on Vercel, all you need is to sign in with your Github account and choose the repository to be hosted. Vercel will automatically detect what type of project it is and set up the build and deploy steps by itself. Now any new commit to main branch will generate new production deployment and any new commit in other branches will generate new preview build.

### Self-hosting Next.js app

If you want to self-host your Next.js app or host it with some other hosting provider, all you need on the server is either support for deploying `package.json` based NodeJs apps or a Docker support.

- For Docker deployment, check out [this template repository](https://github.com/vercel/next.js/tree/canary/examples/with-docker).
- For NodeJs server, all you need is to make sure that it runs `build` and then `start` scripts.
  ```json
  {
    "scripts": {
      "dev": "next dev",
      "build": "next build",
      "start": "next start"
    }
  }
  ```
