---
layout: post
title: "Rendering the Web"
date: 2026-05-24
math: false
---

# Rendering the Web

## HTML

HTML (HyperText Markup Language) "defines the meaning and structure of web content."[^1] So rather than just including the text content, or also the styling, it includes the content and the *meaning* of what the element should be understood as. For example, it will designate something as a button, rather than a box, or as a heading rather than a large text.

"Hypertext" means some of the text can be links to other web pages or else, which is the main interactivity of the web. 

An HTML document is rendered into a DOM tree structure, made up of nodes of three types:
- text
- comment
- element

Elements are created using "tags" of the form `<...>`.

Element nodes/tags can include attributes. Here is the full list of [tags][mdn-tags] and [attributes][mdn-attributes].

### DOM

The HTML DOM tree is a tree structure made up of nodes: the three types and the document node which is the root. "The DOM" is an [API][mdn-html-dom] that represents and interacts with the DOM tree representation.

Here is a practical example:

```html
<!doctype html>
<html>
  <head>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <h1 class="title">Hello</h1>
    <p id="intro">Welcome!</p>
  </body>
</html>
```

parses into the approximate DOM:
```
document
└── html
    ├── head
    │   └── link
    └── body
        ├── h1
        │   └── text
        └── p
            └── text
```

Like with programming language compilers, the HTML code gets parsed into an AST with a tokenizer and tree constructor.

## Render Tree

### CSSOM 
The CSS object model is another tree, independent of the HTML DOM, built from the imported CSS rules. It is relatively flat as a tree, mostly listing styles for selectors and occasionally increasing level with `@` rules like `@media`, `@supports`, or `@layer`. So for example:

```css
body {
  font-family: sans-serif;
}

@media (max-width: 600px) {
  h1 {
    font-size: 24px;
  }

  .title {
    color: red;
  }
}
```

approximately parses into:
```txt
CSSStyleSheet
├── CSSStyleRule: body
│   └── declarations
│       └── font-family: sans-serif
└── CSSMediaRule: @media (max-width: 600px)
    ├── CSSStyleRule: h1
    │   └── declarations
    │       └── font-size: 24px
    └── CSSStyleRule: .title
        └── declarations
            └── color: red
```

### Render Tree

The HTML DOM and CSSOM are combined into a computed render tree. Construction starts with the root and is traversed along paths to the leafs, ignoring non-visible nodes and picking up styles with most recent overwriting previous when there are conflicts. The browser then goes through further graphical steps to finally paint the pixels.

Notable libraries for manipulating the webpage into interactive apps include jQuery, which directly changes the HTML DOM with selectors and queries, and React, which tries to be more platform-agnostic by having its own "React element trees" which then a specific library `react-dom` converts to updates in the HTML DOM. Other renders can be hooked up instead of browsers, such as in React Native or a terminal renderer like in Ink.

## React

The layers in the application of React to rendering the web are approximately:
```
    Components and state
             │
             ▼
     React element tree
             │
             ▼
    React reconciliation
             │
             ▼
renderer library, e.g. react-dom
             │
             ▼
         HTML DOM
```

The CSSOM is built independently and the DOM just resolves HTML elements with existing styles.

### Elements and Components

A React element is a data type that describes something to be rendered. Often it is declared with JSX syntax, aping HTML elements with similar tags, but can also be made with `React.createElement`.

A *component* is a function that returns a React *element*.

React will attach to an existing DOM element, like the root here: 
```ts
const rootElement = document.getElementById("root")!;
const root = createRoot(rootElement);

root.render(<App />);
```
where `App` is a component. 
Note that a component wrapped in tags, like `<App />`, is itself an element. 
An element that can be handled by the renderer, like `react-dom`, without having to call components is a *host element*. 

When React starts it will recursively evaluate the components into a tree of host elements, called the **React element tree**.
That's called **rendering** in this context.

So reconciliation (comparing it to the previous tree), and based on the differences commit changes to the DOM through a renderer library is below **rendering the element tree**.

### Hooks 

So far, React creates a DOM but does not change it. 
There are special *hooks* that can be defined at the top level of components, which hold current states and their setters.

When a state setter is called, work is queued to update the internal states, a snapshot of state and props is taken sometime after doing the work to update the state. 
The snapshot is used to render a new tree.
Any changes to the React element tree, and therefore the DOM, are indirect through these hooks that queue work, not by setting values directly.

State is preserved according to the component's identity in the React element tree; if the element disappears from the element tree (called unmounting), then previous state will be lost. 
Identity can also be refreshed by changing the `key` attribute in the JSX tag.

State changes are registered through `Object.is`, and therefore to make sure a new state is registered you should set it with a brand new object.

#### useState

The most common hook, creates a state persistent with the component identity. 
Even if new inputs are given to a component in a render, the state is not refreshed when the component is called again to be expanded,

#### useEffect



#### useReducer

A useful but underappreciated hook, for when building component states with interconnected logic, `useReducer` helps to organize the logic through the reducer that takes an old state and event, and outputs a new state. 
This is a pure function, that encodes state transitions.

Note that to make combinations of states impossible, it's best to combine them into union types, to make those combinations impossible to express. 

#### useCallback

If you define a function in a component, it will be remade each render, so its identity changes.
If the function is an input to a child component, then that component will be rendered again, even if everything else is the same.

To stop this `useCallback` is a hook that caches the function between renders, as long as it's dependencies do not change identity.
Dependencies are explicitly listed for this purpose:

```tsx
const handleClick = useCallback(() => {
  console.log(count);
}, [count]);
```

will only rerender children with `handleClick` as a prop when `count` changes, not on every render. For example:
```tsx
function Parent() {
  const [count, setCount] = useState<integer>(0)
  const handleClick = useCallback(() => {
    console.log(count);
  }, [count]);

  return <Child 
    count={count}
    setCount={setCount}
    onClick={handleClick} 
  />;
}
```
would only rerender if `count` changes, instead of on every render.

[^1]: [MDN HTML](https://github.com/mdn/content/blob/82eeb8918aee4fe017a6ef1cb286bfd0a8a0ff43/files/en-us/web/html/index.md)

[mdn-tags]: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements

[mdn-attributes]: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes

[mdn-html-dom]: https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API