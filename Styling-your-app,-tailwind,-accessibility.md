# Styling your web application

Your web application wouldn’t be really usable without any styling. Design plays such an important role when developing web app, no matter if it is some kind of SaaS product or another basic information system. Your design decides, how your users or customers feel while using it and it might also be an important thing when deciding whether they use your service or another. Styling your application properly is also important in order to give users intuitive UI. You can have really good implementation of functionality, but if users don’t know how to interact with your app, it is unusable.

These are common approaches to style your web application:

- Traditional CSS
- Sass/Less
- CSS-in-JS

_Traditional CSS, Sass/Less, CSS-in-JS and Utility-first approach are suitable for projects that do not rely on any JavaScript framework._

- CSS modules
- Component library
- Headless libraries
- Utility-first

## Traditional css

Traditional CSS, or Cascading Style Sheets, is the foundational approach to styling web applications. With CSS, developers have the ability to define and control the visual presentation of HTML elements, from fonts and colours to layouts and animations. It offers a level of customization that allows developers to craft unique and tailored user interfaces. 

**WHY IT'S NOT A GOOD DEVELOPER EXPERIENCE**

Although it's very powerful, traditional CSS can become unwieldy in larger projects, as maintaining consistency and avoiding conflicts can be challenging. Also, thinking about suitable class names is HARD. There are some standards that developer can follow, for example [BEM](https://getbem.com/).

Nonetheless, it continues to be a foundational skill for web developers, and interestingly, all the other styling approaches ultimately rely on traditional CSS, as it is the only language browsers can interpret and render.

## Sass/Less

Sass is a dynamic stylesheet preprocessor that introduces powerful features such as variables, nesting, mixins, and functions. It enables more efficient and maintainable CSS code by allowing developers to reuse styles, create modular stylesheets, and apply logic within their stylesheets. Sass files have a ".scss" or ".sass" extension, and they need to be compiled into standard CSS for web browsers to interpret them correctly.

## CSS-in-JS

CSS-in-JS, unlike previous approaches, integrates CSS directly within JavaScript code. With CSS-in-JS libraries like styled-components and Emotion, developers can define styles using JavaScript syntax, allowing for dynamic and responsive design. This approach encapsulates styles within components, reducing the risk of conflicts.

<img width="419" alt="image" src="https://github.com/FI-PV247/materials/assets/72815195/de58f9fd-3be4-4a19-91be-eaae85bb3a70">


## CSS modules

CSS Modules aims to solve some of the challenges associated with traditional CSS. With CSS Modules, styles are scoped to specific components, preventing global scope pollution and potential style conflicts. Each CSS Module is essentially a standalone file that encapsulates styles for a particular component. Developers can import and use these styles in their JavaScript or TypeScript files, ensuring a tight coupling between styles and components. Additionally, it supports features like local scoping and composition, allowing for the creation of modular and reusable styles. This approach (should) improve maintainability and reduces the chance of unintended style side effects.

<img width="230" alt="image" src="https://github.com/FI-PV247/materials/assets/72815195/10eed185-5637-42c5-81de-d019896d7cc5">


## Component library

A component library in React is a collection of pre-designed and reusable user interface elements (components) that can be easily integrated into your React application. These components are created to maintain consistency in design and functionality across the application, saving development time and ensuring a cohesive user experience. Developers can use these pre-built components to create user interfaces more efficiently and maintain design consistency throughout their application, simplifying the development process.

To most popular component libraries belong [material-ui](https://mui.com/), [Ant design](https://ant.design/) or [Chakra UI](https://chakra-ui.com/)

**Advantages of using component libraries**

🔘 Faster development

If you're satisfied with the majority of what a specific component library offers and require minimal customization, your development speed is likely to increase. You may not need to create any new components, whether they are small or complex. Depending on your preference, you could receive fully prepared UI components and simply connect them while adding the necessary functionality.

🔘 Don't worry about styling at all

You can largely bypass the need to worry about styling, thanks to its pre-designed and well-tested components. Libraries mostly follow established design principles and best practices, offering a consistent and visually appealing user interface out of the box. This eliminates the time-consuming and error-prone process of manually crafting styles.

🔘 Consistency, Reusability, Efficiency

Using a library brings consistency, reusability, and efficiency to your web development projects. Pre-designed components ensure a consistent and uniform look and feel throughout your application, aligning with established design principles. These components are also highly reusable, reducing the need to recreate similar elements, which saves development time and minimizes code duplication. Furthermore, components come with extensive documentation, simplifying the integration process. In contrast, when creating custom components, you would need to design their interfaces and document them, which can be a time-consuming task.

**Disadvantages of using component libraries**

🔘 Customization

If you're not building your own, personal project, where you don't mind your design that much, you can decide to use pre-designed component library you like the most. At work, you often end up being forced to follow design, that your designer created in Figma. For some projects, there is needed to follow certain style advices or rules. Then, it might end up very hard to customize styling of pre-designed component library to fit your requirements.

🔘 Dependencies, Complexity

Component libraries come with a set of pre-designed components and styles, which can contribute to a larger bundle size. This can impact page load times, especially for users with slower internet connections or on mobile devices. Overall, almost 100 % you'll add unused code to your project when introducing component library.

You also must manage the library's dependencies, updates, and potential conflicts, which can add complexity to your project's maintenance.

## Headless library

A headless React component library is a collection of reusable user interface (UI) components. What sets these libraries apart is that the components are "headless," meaning they are stripped of any predefined styles. Instead, they provide the essential logic and functionality while leaving the visual styling entirely to the developer.

Headless React component libraries offer a high degree of flexibility and customization, allowing developers to integrate these components into their projects and apply their own styling and design. For styling, developers may use any approach they want.

**Accessibility**: One of the standout features of Headless libraries is their strong focus on accessibility. It provides accessible building blocks for common UI components, ensuring that your web application is usable by everyone, including individuals with disabilities. This can save a significant amount of time that would otherwise be spent implementing and testing accessibility features.

Examples: [HeadlessUI](https://headlessui.com/), [RadixUI](https://www.radix-ui.com/)

## Utility first approach - Tailwindcss

> Rapidly build modern websites without ever leaving your HTML.

Very good description of utility-first approach - https://tailwindcss.com/docs/utility-first

Utility first css framework means that you get plenty of pre-defined css classes, that you can use to create your own components. These classes look like `flex mt-2 rounded-full shadow whitespace-nowrap` etc. A lot of developers consider creating new applications with tailwind as the fastest approach. There is no doubt you can create your designs faster in any other framework than tailwind. The fact you don't need to switch among plenty of css files and see your changes immediately is incredible.

With utility first approach, you can create basically any design you want. You're not tied to one specific predefined stylesheet. Tailwind has predefined only the smallest parts that you need to apply properly. Here comes one prerequisite - **you need to understand css**. The cool thing is that you don't need to remember the specific css syntax. For example to give an element nice little shadow, it's enough to remember, that tailwind provides you class `shadow` with different "sizes" - `shadow-sm shadow shadow-md shadow-lg ...`. If you were using plain css, you would need to remeber something like this `box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);`

Here comes another advantage - Tailwind has predefined their classes based on certain standards and best practises. That means you won't see anything like `margin-top: 19.5px`. Your job is to use these classes correctly and have on your mind rules, that you need to apply - such as spacing rules, font sizes and weights, ...

**PERFORMANCE - IT'S TINY ON PRODUCTION**

When using sass or event plain css, you very likely end up having unused css classes soon. You may also very easily have duplicate classes or styling. When using component library, it's shipped with usually huge amount of styling, that you might not even need. You might think that tailwindcss is even worse, because it provides insane amount of predefined classes, but you never need them all.

Tailwind has something called JIT compiler. When building your project, tailwind scans all your source files and look for classes, that you use, so it can generate only those classes, that you need in your final css bundle, resulting in almost zero unused css.

**RESPONSIVE**

Nowadays, more than half users use mobile device to access a web. Tailwind makes responsiveness much easier than it is in other approaches. There are specified screen sizes and you can apply different classes for different screen sizes. Common example is to have elements side by side on desktop screen, but have the under each other on mobile screen. You can easily do `<div className="flex flex-col lg:flex-row">{children}</div>`. It means that the default `flex-direction` will be `column`, but once screen size is over `lg` breakpoint, it will switch to `row` direction. It uses standard css' `media query` to achieve this. 

**HOVER, FOCUS and more**

With modifiers like `hover:` `focus:` `disabled:` and others, you can have event better UX when interacting with your elements. To see all possibilities, take a look at tailwind's documentation https://tailwindcss.com/docs/hover-focus-and-other-states

**WHY NOT INLINE STYLES?**

A common reaction to utility first approach is wondering, “isn’t this just inline styles?” and in some ways it is — you’re applying styles directly to elements instead of assigning them a class name and then styling that class.

Few important advantages

🔘 Consistent design, no magic number*

Using inline styles, every value is a magic number. With tailwindcss you use predefined utilities leading to consistent design. However, you can create your own utility class if you need, even you can inline magic value `bg-[#ffffff]`

🔘 Responsive design & hover, focus and other states

You can't do media queries in inline styles, as well as defining different states

## DaisyUI - component library based on tailwindcss

Component libraries based on tailwindcss aim to make development even faster. The prerequisite is, again, you must not be tied to very specific design, then you probably shouldn't use any component library and go for Headless library together with some type of styling approach. BUT if you can use basically any design you want among various projects, it might be very good choice to pick some of component libraries based on tailwindcss.

These type of libraries does not provide you pre-built components, that you need to import, such as `import { Button } from "library"`. DaisyUI specifically provides, similarly as tailwind, utility classes, that you can apply directly to html tags.

For example, styling a button to have it look like a DaisyUI button, looks like this:

<img width="541" alt="image" src="https://github.com/FI-PV247/materials/assets/72815195/e8115936-201c-4939-b1dc-9eab0d877ab0">

DaisyUI has created a utility classes for button, such as `btn btn-primary btn-outline btn-disabled` so it is enough to assign just few utility classes and have your html cleaner.

Installation of this library is very simple. First you need to have tailwindcss already installed. Then you add DaisyUI as a dev dependency to your npm project and then add it as a plugin in `tailwind.config.js`. See https://daisyui.com/docs/install/




