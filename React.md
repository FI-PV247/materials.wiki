## What is React?
React is a **JavaScript library** for rendering **user interfaces** (UI). UI is built from **small units** like buttons, text, and images. React lets you combine them into **reusable**, **nestable** components. From web sites to phone apps, everything on the screen can be **broken down into components**.
## React component
React applications are built from **isolated pieces** of UI called **components**. A React component is a **JavaScript function** that you can sprinkle with markup. Components can be as small as a **button**, or as large as an **entire page**. Here is a `Gallery` component rendering three `Profile` components:
```tsx
function Profile() {
  return (
    <img
      src="https://i.imgur.com/MK3eW3As.jpg"
      alt="Katherine Johnson"
    />
  );
}

export default function Gallery() {
  return (
    <section>
      <h1>Amazing scientists</h1>
      <Profile />
      <Profile />
      <Profile />
    </section>
  );
}
```
![image](https://github.com/FI-PV247/materials/assets/15870876/fba68255-06f4-4cd5-9bdb-636a8302f324)
## Importing and exporting components 
You can declare many components in one file, but large files can get **difficult to navigate**. To solve this, you can **export** a component into its **own file**, and then **import** that component from **another file**:
```tsx
import Profile from './Profile.js';

export default function Gallery() {
  return (
    <section>
      <h1>Amazing scientists</h1>
      <Profile />
      <Profile />
      <Profile />
    </section>
  );
}
```
