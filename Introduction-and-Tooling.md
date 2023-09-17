The main target of the course is to teach the basics of creating frontend applications using React framework and other related technologies. Halfway through the course, you should have enough knowledge to create your own simple React applications. To pass the course, you need to be able to create a functional website.

## Topics

1. Introduction & tooling
1. React
1. Tailwind & Accessibility
1. React - hooks
1. React - state management
1. NextJS
1. NextJS - routing and fetching
1. NextJS - backend
1. Testing
1. Deployment

## Who is a Frontend developer?

Front-end web development, also known as client-side development is the practice of producing HTML, CSS, and JavaScript for a website or a Web Application so that a user can see and interact with them directly. The challenge associated with frontend development is that the tools and techniques used to create the frontend of a website change constantly, so the developer needs to be constantly aware of how the field is developing.

The objective of designing a website is to ensure that users see the information in a format that is easy to read and relevant when they open up the website. This is further complicated by the fact that users now use a large variety of devices with varying screen sizes and resolutions thus forcing the designer to take into consideration these aspects when designing the site. They need to ensure that their site comes up correctly in different browsers (cross-browser), different operating systems (cross-platform), and different devices (cross-device), which requires careful planning on the side of the developer.

https://en.wikipedia.org/wiki/Front-end_web_development

## Frontend frameworks

Discussion around which frontend framework to use keeps constantly evolving and changing but for the last few years, React is consistently in the lead, apart from a few contenders like Svelte and Vue. By now everyone has heard about React, and those who tried it seem to stick with it which is definitely good for the health of the community. If you are interested in how frontend trends evolve, check out (and also consider joining next time) the yearly survey by [StateOfJs](https://stateofjs.com/).

<center>

![image](https://assets.devographics.com/captures/js2022/en-US/front_end_frameworks_section_streams.png)
Source: [_stateofjs.com_](https://2022.stateofjs.com/en-US/libraries/front-end-frameworks/)

</center>

## Github

During this course, we will be using GitHub for distributing, submitting, and reviewing your assignments. Github's core functionality, hosting of repositories, is powered by Git. Git is an open-source version control system that also powers many more services like Gitlab, Bitbucket, and others. The main differences between these services are what they offer on top of base Git functionality like issue management, pull request reviews, documentation, and much more. If you feel like you could use a refresher on how Git is used you can check out, for instance, [this multi-part course](https://dev.to/ifierygod/git-and-github-the-complete-guides-chapter-1-23cp) on `dev.to`.

### Repositories

Repositories are usually used to represent a single project versioned in GitHub. They can be personally owned by a user or owned by an organization. They manage permissions, issues, pull requests, actions, and many more. Your task assignments will belong to the organization [FI-PV247](https://github.com/FI-PV247) which we created for all the resources of this course. It also contains all the assignment templates which are private to anyone not in this organization and a public repository containing the [materials](https://github.com/FI-PV247/materials).

When creating a new repository you need to choose an owner, an optional description, and whether it should be public or private. After creating an empty repository you need to populate it with a git repository from your local machine.

### Pull requests

PRs (also called merge requests in other services) are functionality that allows joining 2 branches with a common history into one. Usually, repositories have set rules that require someone to review the PR before merging it, or some automation tasks like tests or builds to succeed. Also, only select users may be allowed to merge the pull requests.

Another feature of GitHub is draft pull requests. By creating a draft pull request, you are telling others that this PR is not ready yet and is still in progress. This can be helpful by allowing other team members to see the progress and discuss it during the whole process.

### Actions

Actions make it easy to automate all software workflows with Continuous Integration & Continuous Development (CI/CD). Actions allow one to build, test, and deploy their code right from GitHub. You can hook GitHub Actions to trigger various events like new issues/PR, new comments, etc. You can read the full list [here](https://docs.github.com/en/actions/reference/events-that-trigger-workflows). You can find Actions in `.github/workflows` folder each saved in a `.yaml` file. You can find 2 actions in your assignments, one of which sets up the submission instructions and the second one runs the build and lint on submission.

## Node package manager

Npm is the world's largest software registry, similar to the NuGet in the C# world. Open-source developers from all around the world use npm to share and use packages, and many organizations use npm to manage their private development as well. The `package.json` file is a key element that serves as a manifest of an application. It contains various metadata that is relevant to the project. By creating a `package.json` file in your project, you get access to dependency management which allows you to easily install dependencies. You also get access to the `scripts` section where you can put commands you need to run from CLI like building your app, running it in dev mode, or running linter. Many packages also use custom attributes in `package.json` to save their settings.

### Example

<details>
  <summary>Example of <b>package.json</b> from one of our projects</summary>

```json
{
  "name": "web",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "start": "react-scripts start",
    "storybook": "start-storybook -p 9009 -s public",
    "build": "react-scripts build",
    "build:muni": "sh ./publicUniCopy.sh MUNI && REACT_APP_UNIVERSITY=MUNI yarn build",
    "build:plzen": "sh ./publicUniCopy.sh PLZEN && REACT_APP_UNIVERSITY=PLZEN yarn build",
    "build:liberec": "sh ./publicUniCopy.sh LIBEREC && REACT_APP_UNIVERSITY=LIBEREC yarn build",
    "build:zlin": "sh ./publicUniCopy.sh ZLIN && REACT_APP_UNIVERSITY=ZLIN yarn build",
    "lint:prettier": "./node_modules/.bin/prettier --write ./src/**/*.{ts,tsx}",
    "lint:es": "./node_modules/.bin/eslint ./src/**/*.{ts,tsx}",
    "lint:css": "./node_modules/.bin/stylelint ./src/**/*.{ts,tsx}",
    "lint:ts": "./node_modules/.bin/tsc",
    "lint:all": "yarn lint:prettier && yarn lint:es && yarn lint:ts && yarn lint:css",
    "be:start": "docker-compose up --build -d",
    "be:stop": "docker-compose down",
    "be:clear": "cd .. && ./gradlew.bat stopAllAndClear",
    "submodules:update": "git submodule update --recursive",
    "eject": "react-scripts eject"
  },
  "dependencies": {
    "@emotion/is-prop-valid": "^1.0.0",
    "@emotion/react": "^11.1.1",
    "@emotion/styled": "^11.0.0",
    "@reach/dialog": "^0.11.2",
    "@reach/menu-button": "^0.11.2",
    "@sentry/browser": "^5.29.0",
    "@stomp/stompjs": "^6.0.0",
    "body-scroll-lock": "^3.1.5",
    "bowser": "^2.11.0",
    "browser-image-compression": "^1.0.12",
    "color": "^3.1.3",
    "date-fns": "^2.16.1",
    "diff": "^4.0.2",
    "dompurify": "^2.2.2",
    "downshift": "^6.0.6",
    "formik": "^2.2.2",
    "fuse.js": "6.4.3",
    "get-orientation": "^1.1.2",
    "http-proxy-middleware": "^1.0.6",
    "i18next": "^19.8.3",
    "js-base64": "^3.6.0",
    "jwt-decode": "^3.1.1",
    "ky": "^0.24.0",
    "libreact": "^2.13.3",
    "lodash-es": "^4.17.15",
    "node-vibrant": "^3.1.5",
    "normalize-url": "4",
    "quill-blot-formatter": "^1.0.5",
    "react": "^17.0.1",
    "react-beforeunload": "^2.3.0",
    "react-countup": "^4.3.3",
    "react-datepicker": "^3.3.0",
    "react-dom": "^17.0.1",
    "react-dropzone": "^11.2.3",
    "react-easy-crop": "^3.3.0",
    "react-facebook-pixel": "^1.0.4",
    "react-flag-kit": "^0.3.1",
    "react-ga": "^3.3.0",
    "react-i18next": "^11.7.3",
    "react-icons": "^3.11.0",
    "react-multi-carousel": "^2.6.1",
    "react-query": "^2.26.2",
    "react-quill": "^1.3.5",
    "react-router-dom": "^5.2.0",
    "react-scripts": "^4.0.1",
    "react-sizeme": "^2.6.12",
    "react-textarea-autosize": "^8.3.0",
    "react-toastify": "^6.1.0",
    "react-virtualized-auto-sizer": "^1.0.2",
    "react-window": "^1.8.6",
    "sanitize.css": "^12.0.1",
    "store": "^2.0.12",
    "styled-system": "^5.1.5",
    "utf8": "^3.0.0",
    "uuid": "^8.3.1",
    "yup": "^0.29.3"
  },
  "devDependencies": {
    "@emotion/eslint-plugin": "^11.0.0",
    "@sentry/types": "^5.27.3",
    "@storybook/addon-actions": "^6.0.28",
    "@storybook/addon-essentials": "^6.0.28",
    "@storybook/addon-links": "^6.0.28",
    "@storybook/addons": "^6.0.28",
    "@storybook/preset-create-react-app": "^3.1.4",
    "@storybook/react": "^6.1.7",
    "@types/body-scroll-lock": "^2.6.1",
    "@types/browser-image-compression": "^1.0.1",
    "@types/color": "^3.0.1",
    "@types/diff": "^4.0.2",
    "@types/dompurify": "^2.0.4",
    "@types/js-base64": "^3.0.0",
    "@types/jwt-decode": "^3.1.0",
    "@types/lodash-es": "^4.17.3",
    "@types/node": "^14.14.6",
    "@types/react": "^16.9.56",
    "@types/react-beforeunload": "^2.1.0",
    "@types/react-datepicker": "^3.1.1",
    "@types/react-dom": "^16.9.9",
    "@types/react-router-dom": "^5.1.6",
    "@types/react-virtualized-auto-sizer": "^1.0.0",
    "@types/react-window": "^1.8.2",
    "@types/store": "^2.0.2",
    "@types/styled-system": "^5.1.10",
    "@types/utf8": "^2.1.6",
    "@types/uuid": "^8.3.0",
    "@types/yup": "0.29.9",
    "cra-build-watch": "^3.4.0",
    "eslint-config-prettier": "^6.15.0",
    "eslint-import-resolver-alias": "^1.1.2",
    "eslint-plugin-import": "^2.22.1",
    "eslint-plugin-jsx-a11y": "^6.4.1",
    "eslint-plugin-no-loops": "^0.3.0",
    "eslint-plugin-prettier": "^3.1.4",
    "eslint-plugin-react": "^7.21.5",
    "eslint-plugin-react-hooks": "4.2.0",
    "husky": "^4.3.0",
    "lint-staged": "^10.5.1",
    "prettier": "^2.1.2",
    "react-axe": "^3.5.4",
    "react-query-devtools": "^2.6.3",
    "shelljs": "^0.8.4",
    "stylelint": "^13.7.2",
    "stylelint-config-recommended": "^3.0.0",
    "typescript": "^4.1.2",
    "typescript-styled-plugin": "^0.15.0"
  },
  "eslintConfig": {
    "extends": ["haaxor1689s-config"]
  },
  "lint-staged": {
    "{src/**,.storybook,.}/*.{js,jsx,ts,tsx,json,md}": [
      "prettier --write",
      "eslint --fix"
    ]
  },
  "browserslist": {
    "production": [">0.2%", "not dead", "not op_mini all"],
    "development": [
      "last 1 chrome version",
      "last 1 firefox version",
      "last 1 safari version"
    ]
  }
}
```

</details>

In the above example, you can see the `scripts` section, which contains various useful commands. You can run any of them by typing `npm run <<script_name>>`. Then there are many `dependencies` and `devDependencies`. The difference is that `devDependencies` won't be included in your production build, so they are ideal for development tools like linters, storybook, and typescript typings. Near the end, there is `eslintConfig` key which contains the config for the `eslint` package, and then `lint-staged` key which is used by a package with the same name.

### Npx

From version `npm@5.2.0`, alongside **npm**, there also is installed a binary called **npx**. **npx** is a tool intended to help round out the experience of using packages from the **npm** registry. The same way npm makes it super easy to install and manage dependencies hosted on the registry, **npx** makes it easy to use CLI tools and other executables hosted on the registry. We will be using **npx** to scaffold a new project using `create-next-app` for example.

### Creating packages

While npm provides public free package hosting, they also provide the CLI tool for working with the packages locally. Every project with `package.json` is also a publishable package that you can import into other projects. You can use `npm init` to create a minimal viable `package.json` by filling out a few prompts. After that, you are ready to install dependencies and add scripts.

### Other package managers

`Yarn` is an alternative to using npm as your package manager. Historically it was created because npm had many issues but nowadays the difference is not that big and it's more of a preference. There is also `pnpm` that boasts its ability to save disk space by using singular node_modules cache and linking to it from your packages instead of making a copy for each project.

## Formatters and Linters

While at first glance similar, formatters and linters both aim to fix different problems. Formatters mainly take care of indentation, new lines, and automatic wrapping, linters take care of various coding conventions and rules you want to follow, like handling of unused variables, usage of let/var, etc. Generally, linters just provide warning messages about broken rules, but many also have autofix actions which blur the line between linters and formatters even more.

### Prettier

Popular formatter for javascript, typescript, and many other file formats commonly used in web development like JSON, HTML, and CSS (you can find the full list [here](https://prettier.io/docs/en/index.html) with an option to add a [plugin](https://prettier.io/docs/en/plugins.html) to support more file types). You can read more about their philosophy and what exactly they aim to achieve on their website. For us, the most important part is that prettier builds on having as few options as possible to make it easy to start using and provide robust and consistent formatting.

You can install it via npm and then create a `.prettierrc` file (or any other of [these options](https://prettier.io/docs/en/configuration.html)) and change [options](https://prettier.io/docs/en/options.html) you want.

### ESLint

ESLint is the most popular linting tool for javascript and typescript code. It is highly configurable, many custom plugins extend the functionality by providing custom rules and there are also many configs that you can use as-is or extend them with your own preferred rules. You can find some interesting configs [here](https://github.com/dustinspecker/awesome-eslint#configs).

Similar to Prettier, you can install it via npm and after setting it up, you will have a `.eslintrc` file in your directory, which you can then configure as desired.

### eslint-plugin-prettier

Correctly setting up your formatter and linter rules is important and will save you a lot of time in the future. When coding you don't want to be wasting time by thinking about how to indent your code or how to organize your imports. [ESlint extension](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) for VS code is especially useful since it can show linter hints and warnings directly in your code. There is also a [Prettier extension](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) which allows you to format files with prettier instead of vs code's default formatter.

If you want to use prettier and eslint together, it is recommended to add `eslint-plugin-prettier` and `eslint-config-prettier` to your eslint config so these two tools play along well. The last extension that combines the two is the [Prettier [ESLint extension](https://marketplace.visualstudio.com/items?itemName=rvest.vs-code-prettier-eslint) which runs both prettier formatting and eslint fixes.

In your assignments, one of the requirements for successful submission will be a zero warning eslint output of your code.

## Developer tools

In order to become efficient and understand what may be wrong in your code, it is essential you get to know the developer tools of your browser. We will be mainly using Chrome, so if you want to use another browser there may be some issues we won't have an answer to.
The developer tools are usually accessed by pressing F12 and contain multiple tabs of which for the start, most interesting to you will be **Elements** (Inspector in Firefox) and **Network** and later React's **Components** and **Profiler** tabs (from [the official extension](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en)).
Then there is the very helpful **inspect** button (_Ctrl + Shift + C_) that allows you to quickly find an element in a document (same for the inspect button in the React Components tab that picks React components).
By pressing **Esc** you can toggle the split-screen JS **Console** window (which will eventually contain your `console.log`s for debugging purposes). Here you can see the log of your application, access global variables, or try out some smaller JS snippets.
You should definitely explore these tools on your own and get familiar with them because you will be looking at them a lot.

## Modern Javascript

You should already be familiar with Javascript language and its features and we won't be dedicating that much time to going over the basics. If you feel like you could use a refresher, here is our full Javascript lecture from previous years: [[Modern Javascript]]

We want you to write clean and modern code so here are a few points you should keep in mind:

1. There is rarely a reason to use `var`. Always start with `const` and change it to `let` if you need to reassign the variable.
1. Always use `===` instead of `==`. This eliminates the possibility of errors caused by unexpected type coercion.
1. Prefer using arrow functions `() => x` for consistency. The only place where `function` declarations are required are class member functions which we won't be using much.
1. Familiarize yourself with how the spread operator `...` and object destructuring works. Destructuring is commonly used when accessing component props or using a state hook in React.
1. Prefer using optional chaining `?.` together with nullish coalescing `??`. Since type coercion in Javascript works the way it does, it's safer to use these operators.
1. Learn how array methods like `map`, `join`, `filter` and `reduce` work. They are great for keeping your code without side effects caused by mutating your data and are also more compact and readable than general `for` or `while` loops.

Many of the points above will also be enforced by the ESlint rules we will be using.

## Typescript

TypeScript is a statically-typed superset of JavaScript that brings a multitude of powerful features to the world of web development. It was designed to enhance the maintainability and scalability of JavaScript projects by providing a strong type system and advanced tooling. Here's a summary of TypeScript's most interesting features:

- **Static Typing**: TypeScript enforces strong typing, allowing developers to catch type-related errors during development rather than at runtime. This leads to more robust and bug-resistant code.

  ```typescript
  let name: string = 'John';
  let age: number = 30;
  ```

  Because `any` type can break out of the safety of static typing, try to use it only as a last resort.

- **Type Inference**: TypeScript can often infer types without explicit annotations, making the code concise while still being statically typed.

  ```typescript
  let message = 'Hello, TypeScript!';
  // TypeScript infers `message` as type `string`
  ```

  Only provide type declarations when necessary. An inferred type can never be wrong, a type you manually add can.

- **Interfaces and Type Aliases**: Developers can define custom types with interfaces and type aliases, facilitating code readability and reusability.

  ```typescript
  interface Person {
    name: string;
    age: number;
  }

  type Point = { x: number; y: number };
  ```

- **Union and Intersection Types**: TypeScript supports creating complex types by combining multiple types using unions and intersections.

  ```typescript
  type Status = 'active' | 'inactive';
  type Employee = { name: string } & { role: string };
  ```

- **Enums**: Enums provide a way to define a set of named constant values, improving code readability and maintainability.

  ```typescript
  enum Color {
    Red,
    Green,
    Blue
  }

  let chosenColor = Color.Red;
  ```

- **Generics**: TypeScript supports generics, allowing you to write reusable and type-safe code components.

  ```typescript
  function identity<T>(arg: T): T {
    return arg;
  }

  let result = identity<string>('TypeScript'); // result is of type string
  ```

- **Strict Null Checks**: TypeScript introduces strict null checks to prevent null and undefined runtime errors.

  ```typescript
  let user: string | null = null;
  // Error: Object is possibly 'null'
  console.log(user.length);
  ```

- **Utility Types**: TypeScript provides utility types that allow developers to easily manipulate and transform types. These utility types include `Partial`, `Required`, `Readonly`, `Pick`, and `Record`, among others. They simplify common type transformations and enhance code expressiveness and maintainability. For example:

  ```typescript
  interface User {
    name: string;
    email: string;
  }

  type PartialUser = Partial<User>; // Makes all properties in User optional
  type ReadonlyUser = Readonly<User>; // Makes all properties in User readonly
  type UserSubset = Pick<User, 'name'>; // Picks selected properties from User
  type UserDictionary = Record<string, User>; // Creates a dictionary with User objects
  ```

  These utility types empower developers to work with types in a more dynamic and expressive manner, reducing the need for redundant type definitions and improving code reuse.

- **TypeScript Definition Files**: TypeScript definition files (.d.ts) allow you to add type information to JavaScript libraries, enabling better type checking and autocompletion.

These features make TypeScript a compelling choice for developers looking to improve code quality, catch errors early in development, and enhance the overall developer experience in JavaScript-based projects. As with JavaScript, if you want more in-depth materials, you can take a look at our [[Typescript]] lecture from previous years.
