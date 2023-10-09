According to Wikipedia: Asynchrony in computer programming refers to the occurrence of events independently of the main program flow and ways to deal with such events.

In programming languages like Java or C# the "main program flow" happens on the main thread and "the occurrence of events independently of the main program flow" means that some code is running on a different thread that is executed in parallel to the "main program flow".

This is not the case with JavaScript. That is because a JavaScript program is single threaded and all code is executed in a sequence, not in parallel. In JavaScript this is handled by using what is called an "asynchronous non-blocking I/O model". What that means is that while the execution of JavaScript is blocking, I/O operations are not.

**I/O operations can be:**

1. fetching data over the internet with Ajax or over WebSocket connections,
1. querying data from a database such as MongoDB,
1. accessing the filesystem with the NodeJS "fs" module.

All these kinds of operations are done in parallel to the execution of your code and **it is not JavaScript that does these operations** to put it simply, the underlying engine does.

## Basic architecture

<center>

![The Javascript engine with it's Call Stack , Web API and Callback Queue.](./assets/async.png)

Source: [_medium.com_](https://medium.com/nerd-for-tech/essentials-of-javascript-part1-2b59bc0ec6df)

</center>

1. **Heap** - Objects are allocated in a heap which is just a name to denote a large mostly unstructured region of memory

1. **Stack** - This represents the single thread provided for JavaScript code execution. Function calls form a stack of frames (more on this below)

1. **Browser or Web APIs** are built into your web browser, and are able to expose data from the browser and surrounding computer environment and do useful complex things with it. They are not part of the JavaScript language itself, rather they are built on top of the core JavaScript language, providing you with extra tools to use in your JavaScript code. For example, the Geolocation API provides some simple JavaScript constructs for retrieving location data so you can say, plot your location on a Google Map. In the background, the browser is actually using some complex lower-level code (e.g. C++) to communicate with the device's GPS hardware (or whatever is available to determine position data), retrieve position data, and return it to the browser environment to use in your code. But again, this complexity is abstracted away from you by the API

## Non-Blocking example

```ts
function main() {
  console.log('A');
  setTimeout(function exec() {
    console.log('B');
  }, 0);
  console.log('C');
}
main();

//  Output:
//  A
//  C
//  B
```

Here we have the main function which has 2 `console.log` commands logging `A` and `C` to the console. Between them is a `setTimeout` call which logs `B` to the console with 0ms wait time.

**Function Flow:**

1. The call to the `main` function is first pushed into the stack (as a frame).
1. Then the browser pushes the first statement in the main function into the stack which is `console.log('A')`. This statement is executed and upon completion that frame is popped out. Letter `A` is logged to the console.
1. The next statement (`setTimeout()` with callback `exec()` and 0ms wait time) is pushed into the call stack and execution starts. `setTimeout` function uses a **Browser API** to delay a callback to the provided function. The frame (with `setTimeout`) is then popped out once the handover to the browser is complete (for the timer).
1. `console.log('C')` is pushed to the stack while the timer runs in the browser for the callback to the `exec()` function. In this particular case, as the delay provided was 0ms, the callback will be added to the task queue as soon as the browser receives it (ideally).
1. After the execution of the last statement in the `main` function, the `main()` frame is popped out of the call stack, thereby making it empty. For the browser to push any message from the queue to the call stack, the call stack has to be empty first. That is why even though the delay provided in the `setTimeout()` was 0ms, the callback to `exec()` has to wait till the execution of all the frames in the call stack is complete.
1. Now the callback `exec()` is pushed into the call stack and executed. The letter `B` is logged to the console. This is the event loop of javascript.

The delay argument in `setTimeout(function, delayTime)` does not stand for the precise time delay after which the function is executed. It stands for the minimum wait time after which at some point in time the function will be executed.

<center>

![Step by step call stack execution](./assets/asyncSteps.gif)

Step by step call stack execution. [Live demo](https://www.jsv9000.app/?code=ZnVuY3Rpb24gbWFpbigpIHsNCiAgY29uc29sZS5sb2coJ0EnKTsNCiAgc2V0VGltZW91dChmdW5jdGlvbiBleGVjKCkgew0KICAgIGNvbnNvbGUubG9nKCdCJyk7DQogIH0sIDApOw0KICBjb25zb2xlLmxvZygnQycpOw0KfQ0KbWFpbigpOw%3D%3D)

</center>

## Blocking example

```ts
function wait(sec: number) {
  const start = Date.now();
  while (Date.now() - start < sec * 1000) {
    continue;
  }
}

function main() {
  console.log('A');
  setTimeout(function exec() {
    console.log('B');
  }, 0);
  wait(3);
  console.log('C');
}
main();

// Output
// A
// Main thread is blocked in a while loop for 3 seconds
// C
// B
```

<center>

![Step by step blocking example](./assets/asyncBlocking.gif)

Step by step blocking example. [Live demo](https://www.jsv9000.app/?code=ZnVuY3Rpb24gd2FpdChzZWMpIHsNCiAgY29uc3Qgc3RhcnQgPSBEYXRlLm5vdygpOw0KICB3aGlsZSAoRGF0ZS5ub3coKSAtIHN0YXJ0IDwgc2VjICogMTAwMCkgew0KICAgIGNvbnRpbnVlOw0KICB9DQp9DQoNCmZ1bmN0aW9uIG1haW4oKSB7DQogIGNvbnNvbGUubG9nKCdBJyk7DQogIHNldFRpbWVvdXQoZnVuY3Rpb24gZXhlYygpIHsNCiAgICBjb25zb2xlLmxvZygnQicpOw0KICB9LCAwKTsNCiAgd2FpdCgzKTsNCiAgY29uc29sZS5sb2coJ0MnKTsNCn0NCm1haW4oKTs%3D)

</center>

1. The function `wait()` does exactly what its name describes. It constantly checks if the elapsed time from the time it was invoked is equal to the number of seconds provided as the argument to the function. The main point to remember is that while loop (like many others) is a blocking statement meaning its execution happens on the call stack and does not use the browser APIs. So it blocks all succeeding statements until it finishes execution.
1. In the above code, even though `setTimeout` has a delay of 0s and the while loop runs for 3s, the `exec()` call back is stuck in the task queue. The while loop keeps on running on the call stack (single thread) until 3s has elapsed. And after the call stack becomes empty the callback `exec()` is moved to the call stack and executed.
1. So the delay argument in `setTimeout()` does not guarantee the start of execution after the exact time elapsed. It serves as a minimum time for the delay part.

## Callbacks

For JavaScript to know when an asynchronous operation has a result (a result being either returned data or an error that occurred during the operation), it points to a function that will be executed once that result is ready.

This function is what we call a "callback function". Meanwhile, JavaScript continues its normal execution of code. This is why frameworks that do external calls of different kinds have APIs where you provide callback functions to be executed later on.

In our example with the `setTimeout` call, the callback is the `exec` function calling console log.

Here is another example, fetching data from a URL using a module named "request":

```ts
import request from 'request';

const sendRequest = request(
  'https://www.somepage.com',
  (error, response, body) => {
    if (error) {
      // Handle error.
    } else {
      // Successful, do something with the response and the body.
    }
  }
);
```

As you can see, `request` takes a function as its last argument. This function is not executed together with the code above. It is saved to be executed later once the underlying I/O operation of fetching data over HTTP(s) is done.

## Callback hell

Callbacks are a good way to declare what will happen once an I/O operation has a result, but what if you want to use that data in order to make another request? You can only handle the result of the request (if we use the example above) within the callback function provided.

```ts
import request from 'request';

const sendRequest = request(
  'https://www.somepage.com',
  (error, response, body) => {
    if (error) {
      // Handle error.
    } else {
      // Successful, do something with the response and the body.
      request(
        `https://www.somepage.com/${response}`,
        (nextError, nextResponse, nextBody) => {
          if (nextError) {
            // Handle error.
          } else {
            // Successful, do something with the response and the body.
          }
        }
      );
    }
  }
);
```

As you can see in the example, if we want to do multiple asynchronous calls in sequence we need to nest more and more callbacks into each other. This is an anti-pattern called a **callback hell**.

## Promises

To deal with the callback hell, the `Promise` was introduced in ES6.

A `Promise` is an object that wraps an asynchronous operation and notifies when it's done. This sounds exactly like callbacks, but the important difference is in the usage of promises. Instead of providing a callback, a promise has its own methods which you call to tell the promise what will happen when it is successful or when it fails.

The methods a promise provides are `then(…)` for when a successful result is available (it was **resolved**) and `catch(…)` for when something went wrong (it was **rejected**).

Using a promise looks like this:

```ts
someAsyncOperation(args)
  .then(result => {
    // Do something with the result
  })
  .catch(error => {
    // Handle error
  });
```

One important side note here is that `someAsyncOperation(args)` is not a `Promise` itself but a function that returns a `Promise`.

### Chaining

The true power of promises is shown when you have several asynchronous operations that depend on each other, just like in the example above for the callback hell.

As the `Promise.prototype.then()` and `Promise.prototype.catch()` methods return promises, they can be chained.

So let's revisit the case where we have a request that depends on the result of another request. This time we are going to use a method called `fetch` that is similar to `request` but it uses promises instead of callbacks. This is also to point out that callbacks and promises are not interchangeable.

```ts
fetch('http://www.somepage.com')
  // Get the text from Response object
  // this is also async operation returning a Promise
  .then(response => response.text())
  // Now we can use the text to create new fetch Promise
  .then(text => fetch(`http://www.somepage.com/${text}`))
  .then(response => {
    // Response being the result of the second request
    // Handle response
  })
  // If any of the above promises are rejected
  // this catch will handle the error
  .catch(error => {
    // Handle error
  });
```

Instead of nesting callbacks inside callbacks inside callbacks, you chain `.then()` calls together making it more readable and easier to follow. Every `.then()` should either return a new `Promise` or just a value or object which will be passed to the next `.then()` in the chain.

Another important thing to notice is that even though we are doing two different asynchronous requests we only have one `.catch()` where we handle our errors. That's because any error that occurs in the **promise chain** will stop further execution and an error will end up in the nearest `.catch()` in the chain.

## Async/Await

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

### Error handling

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

As with promises and `.catch()` you also need only one try/catch to catch all errors from any number of awaited promises inside the block.

**An important consideration regarding async/await**

Async/await may make your asynchronous calls look more synchronous but it is still executed the same way as if it were using a callback or promise based API. The asynchronous I/O operations will still be processed in parallel and the code handling the responses in the async functions will not be executed until that asynchronous operation has a result. Also, even though you are using async/await you have to sooner or later resolve it as a Promise in the top level of your program. This is because async and await are just syntactic sugar for automatically creating, returning and resolving Promises.

## Firebase by Google

Firebase is a collection of cloud services and tools managed by Google. While these services are primarily aimed at enterprise customers, many of them have also free plans that you can use in your hobby projects. In the next assignment you will be using Firestore, which is a cloud database from Firebase.

We will be loosely following the official [Firebase setup guide](https://firebase.google.com/docs/web/setup) and follow up guides for Firestore and Auth.

### Creating a project

First you need to log in to firebase using a google account on their [homepage](https://firebase.google.com/). After you are logged in you can create a new project. Since we want to only use the Firestore, we won't be needing all the google analytics for our project.

### Registering application

[Console](https://console.firebase.google.com/) is the web interface of your firebase apps. Here you can find and manage all the tools and services. Now to use the services in our code we need to add a new app to the project. You can think of them as the frontend applications communicating with the project services. In our case it will be one ReactJS web application.

You can either add a new application in the overview or through the **Project settings** in the left panel. After we create the app, under **Firebase SDK snippet > Config** you can see a code snippet for `firebaseConfig` object that we will later use in our code.

### Firestore Database

We can now select the **Firestore Database** in the Build section in the left panel and create a new database for our app. By selecting test mode we can skip setting up request permissions for 30 days, which will speed up the setup. Next you need to select the location where the data will be physically stored, **eur3 (europe-west)** should be the best option.

Now that we have a database set up we need to create some **collections**. A **collection** represents a table of the database (although not so strict).

### Authentication

Authentication is another service provided by Firebase. There are many supported options like Google, Facebook or even Github sign in, but for demonstration purposes we will be using plain old Email/Password sign in since it doesn't require any other setup (normally I would recommend against using this method). In the console go to the **Authentication** tab and enable the **Email/Password sign in**.

## Firebase implementation

### Init

After setting everything up in the Firebase console, we can get to the implementation. Start by adding the firebase package.

```
npm install firebase
```

Now we need to initialize the firebase app. Add new file `utils/firebase.ts` where all Firebase related code will be placed. Copy `firebaseConfig` from the project settings page mentioned before.

```ts
import { initializeApp } from 'firebase/app';

// Initialize Firebase
initializeApp({
  apiKey: '{{API_KEY}}',
  authDomain: '{{PROJECT_ID}}.firebaseapp.com',
  projectId: '{{PROJECT_ID}}',
  storageBucket: '{{PROJECT_ID}}.appspot.com',
  messagingSenderId: '{{SENDER_ID}}',
  appId: '{{APP_ID}}'
});
```

### Auth

Documentation on how to implement Authentication can be found [here](https://firebase.google.com/docs/auth/web/start). Since provided examples are for general JS, we need to come up with a React solution.

All the auth methods accept an `Auth` instance as a first argument, we can create a single `auth` after the app is initialized and then provide convenience methods that no longer require the `getAuth` every time.

```ts
import { initializeApp } from 'firebase/app';
import {
  getAuth,
  createUserWithEmailAndPassword,
  signInWithEmailAndPassword,
  signOut as authSignOut,
  onAuthStateChanged,
  User
} from 'firebase/auth';

// Initialize Firebase
// ...

// Authentication
const auth = getAuth();

// Sign up handler
export const signUp = (email: string, password: string) =>
  createUserWithEmailAndPassword(auth, email, password);

// Sign in handler
export const signIn = (email: string, password: string) =>
  signInWithEmailAndPassword(auth, email, password);

// Sign out handler
export const signOut = () => authSignOut(auth);

// Subscribe to auth state changes
export const onAuthChanged = (callback: (u: User | null) => void) =>
  onAuthStateChanged(auth, callback);
```

We can write a custom hook for the `onAuthChanged` which provides user login status, that saves this info into a state.

```ts
import { useEffect, useState } from 'react';
import { User } from 'firebase/auth';

import { onAuthChanged } from '../utils/firebase';

// Hook providing logged in user information
const useLoggedInUser = () => {
  // Hold user info in state
  const [user, setUser] = useState<User>();

  // Setup onAuthChanged once when component is mounted
  useEffect(() => {
    onAuthChanged(u => setUser(u ?? undefined));
  }, []);

  return user;
};

export default useLoggedInUser;
```

Since firebase takes care of the user session now, we no longer need the placeholder `username` state from the previous lesson. Replace that with the new hook and also update everything else related (logout button etc.).

```ts
const App: FC = () => {
  // Login state
  const user = useLoggedInUser();
  return /* ... */;
};
```

We also need to update the `Login` page. Both `signUp` and `signIn` (from `utils/firebase.ts`) are `async` functions returning a `Promise`. On success, the effect in `useLoggedInUser` will pick up the auth state change so we no longer need to provide any `onSubmit` callback. On error, we should show the cause of the error to the user (normally you want to format the error but simply showing `err.message` will suffice for now).

Here is the updated `Login` page:

```tsx
const Login = () => {
  usePageTitle('Login');

  const { push } = useHistory();

  const [isSignUp, setSignUp] = useState(false);

  const [email, usernameProps] = useField('email', true);
  const [password, passwordProps] = useField('password', true);

  const [submitError, setSubmitError] = useState<string>();

  return (
    <Paper
      component="form"
      onSubmit={async (e: FormEvent) => {
        e.preventDefault();
        try {
          isSignUp
            ? await signUp(email, password)
            : await signIn(email, password);
          push('/');
        } catch (err) {
          setSubmitError(
            (err as { message?: string })?.message ?? 'Unknown error occurred'
          );
        }
      }}
      sx={{
        display: 'flex',
        flexDirection: 'column',
        width: '100%',
        p: 4,
        gap: 2
      }}
    >
      <Typography variant="h4" component="h2" textAlign="center" mb={3}>
        Sign in
      </Typography>
      <TextField label="Email" {...usernameProps} type="email" />
      <TextField label="Password" {...passwordProps} type="password" />
      <Box
        sx={{
          display: 'flex',
          gap: 2,
          alignItems: 'center',
          alignSelf: 'flex-end',
          mt: 2
        }}
      >
        {submitError && (
          <Typography
            variant="caption"
            textAlign="right"
            sx={{ color: 'error.main' }}
          >
            {submitError}
          </Typography>
        )}
        <Button
          type="submit"
          variant="outlined"
          onClick={() => setSignUp(true)}
        >
          SignUp
        </Button>
        <Button type="submit" variant="contained">
          SignIn
        </Button>
      </Box>
    </Paper>
  );
};
```

> Also a custom hook `useField` was added since the last time. It wraps the required logic of setting up a controlled form field in a neat reusable hook. It returns a tuple and its first value is the controlled value of the input and the second value are the props for `TextField` component.

### Firestore

Last thing to implement remains the Firestore database. Similar to `getAuth()` there is also a `getFirestore()` function that provides us with the `Firestore` instance to work with. Unlike the auth though, firestore functions don't work with the `Firestore` instance itself but with a `CollectionReference` or a `DocumentReference`. You can create references with `collection` (for a whole collection) or `doc` (for specific document). Then there is also a `query` function for more complex references.

To demonstrate how to work with data in firestore, we will implement a simple review system consisting of a `/reviews` page with all the reviews pulled from the **`reviews` collection**. Then we will be able to submit a new review in a dialog opened from the `/reviews` page.

```ts
// Previous imports ...

import { addDoc, collection, getFirestore } from 'firebase/firestore';

// Initialize Firebase
// ...

// Authentication
// ...

// Firestore
const db = getFirestore();

// Collections
export type Review = {
  by: string;
  stars: number;
  description?: string;
};

export const reviewsCollection = collection(
  db,
  'reviews'
) as CollectionReference<Review>;

export const reviewsDocument = (id: string) =>
  doc(db, 'reviews', id) as DocumentReference<Review>;
```

> We can simply cast the `reviewsCollection` type to narrow our collection to the `Review` type. Safer way would be to use `.withConverter()` method.

Now we can add the `Reviews` page and add a `ReviewPreview` component that renders a single review (you can find code for these in the next assignment). In the `Reviews` page we need to add code that fetches all reviews from the firestore db. Since we want to subscribe to changes only once, we wrap the function in `useEffect` that runs when component mounts and saves the response inside component's state.

```tsx
import { reviewsCollection, Review } from '../utils/firebase';

const Reviews: FC = () => {
  const [reviews, setReviews] = useState<Review[]>([]);
  const [error, setError] = useState<string>();

  useEffect(() => {
    // Call onSnapshot() to listen to changes
    const unsubscribe = onSnapshot(reviewsCollection, snapshot => {
      // Access .docs property of snapshot
      setReviews(snapshot.docs.map(doc => doc.data()));
    });
    // Don't forget to unsubscribe from listening to changes
    return () => {
      unsubscribe();
    };
  }, []);

  return /* ... */;
};
```

The data from state can be used just like any other value.

```tsx
reviews.map((r, i) => <ReviewPreview key={i} {...r} />);
```

Lastly, onto the `AddReview` dialog. Again complete code can be found in the assignment, example below shows how to add a new document to a collection.

```ts
// Submit handler
const handleSubmit = async () => {
  if (!user?.email) {
    setSubmitError('You are not signed in');
    return;
  }

  try {
    await addDoc(reviewsCollection, {
      by: user.email,
      stars,
      description
    });
    closeDialog();
  } catch (err) {
    setSubmitError(
      (err as { message?: string })?.message ?? 'Unknown error occurred'
    );
  }
};
```

There are many more methods for managing the data which you can find nicely explained in [the firebase documentation](https://firebase.google.com/docs/firestore/quickstart).
