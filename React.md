# React Internal Mechanism — Complete Notes

## 1. What is React?

React is a **JavaScript library for building and updating user interfaces**.

The most important idea behind React is:

> **We describe what the UI should look like, and React figures out how to update the actual UI.**

This is called the **declarative programming model**.

### Imperative DOM manipulation

Without React:

```js
const h1 = document.createElement("h1");
h1.textContent = "Hello";

document.body.appendChild(h1);
```

Here, we manually tell the browser every step:

1. Create an element.
2. Update its content.
3. Append it to the DOM.

This is called **imperative programming**.

### Declarative programming with React

```jsx
<h1>Hello</h1>
```

Here we simply describe:

> The UI should contain an `h1` with the text `Hello`.

React determines how to create or update the actual browser DOM.

### Mental Model

```text
Imperative

Developer
    ↓
Directly manipulates
    ↓
Browser DOM


Declarative

Developer
    ↓
Describes desired UI
    ↓
React
    ↓
Determines required DOM changes
    ↓
Browser DOM
```

---

# 2. React vs ReactDOM

React itself is not the browser DOM.

React can theoretically render UI to different environments.

```text
                    React
                      │
                      │
              UI Rendering Engine
                      │
          ┌───────────┼────────────┐
          │           │            │
          ▼           ▼            ▼
       ReactDOM   React Native   Other Renderers
          │
          ▼
      Browser DOM
```

## React Core

React provides concepts such as:

- Components
- State
- Hooks
- Context
- React Elements
- Reconciliation
- Fiber architecture

## ReactDOM

ReactDOM acts as the renderer that connects React with the browser.

It is responsible for applying React's decisions to the browser DOM.

### Mental Model

```text
React
=
Decides what UI should exist


ReactDOM
=
Applies React UI changes to Browser DOM
```

---

# 3. Can React work without HTML?

Yes.

React does not require us to write HTML directly.

For example:

```js
const element = React.createElement("h1", null, "Hello");
```

This is valid React code.

JSX is optional.

---

# 4. What is JSX?

JSX is a syntax extension that allows us to describe UI using HTML-like syntax.

Example:

```jsx
const element = <h1>Hello</h1>;
```

The browser does not understand JSX directly.

JSX must be transformed into JavaScript.

Conceptually:

```jsx
<h1>Hello</h1>
```

becomes:

```js
React.createElement("h1", null, "Hello");
```

Modern React usually uses the **automatic JSX runtime**, so modern build tools may not literally transform JSX into `React.createElement`.

However, understanding `React.createElement()` is still extremely useful for understanding React internals.

### Mental Model

```text
JSX
 ↓
JavaScript transformation/runtime
 ↓
React Element
```

---

# 5. React.createElement()

Example:

```js
const element = React.createElement(
  "h1",
  {
    className: "title",
  },
  "Hello",
);
```

This does NOT immediately create:

```html
<h1 class="title">Hello</h1>
```

in the browser.

Instead, it creates a **React Element**.

Conceptually:

```js
{
  type: "h1",

  props: {
    className: "title",
    children: "Hello"
  }
}
```

Therefore:

```text
React.createElement()
        ↓
React Element
        ↓
UI Description
```

NOT:

```text
React.createElement()
        ↓
Actual Browser DOM
```

---

# 6. What is a React Element?

A React Element is a lightweight JavaScript object describing what UI should exist.

Example:

```jsx
<h1>Hello</h1>
```

Conceptually becomes:

```js
{
  type: "h1",
  props: {
    children: "Hello"
  }
}
```

The React Element says:

> I want an `h1` whose content is `Hello`.

It does not directly represent the actual browser DOM node.

### React Element Mental Model

```text
React Element
=
Description of UI

NOT

Actual DOM Node
```

---

# 7. React Components

Example:

```jsx
function App() {
  return <h1>Hello React</h1>;
}
```

And:

```jsx
<App />
```

`<App />` is also represented as a React Element.

Conceptually:

```js
{
  type: App,
  props: {}
}
```

Notice:

```text
HTML Element

type = "div"


React Component

type = App
```

React processes the component:

```text
<App />
   ↓
React sees App component
   ↓
App component executes
   ↓
Returns React Elements
   ↓
<h1>Hello React</h1>
```

---

# 8. Why JSX Requires a Parent Element

Example:

```jsx
return (
  <h1>Hello</h1>
  <button>Click</button>
);
```

This is invalid because a JavaScript expression must return one value.

JSX:

```jsx
return (
  <div>
    <h1>Hello</h1>
    <button>Click</button>
  </div>
);
```

Now the component returns one React Element:

```text
div
│
├── h1
│
└── button
```

React Fragments can also be used:

```jsx
return (
  <>
    <h1>Hello</h1>
    <button>Click</button>
  </>
);
```

Fragments allow grouping elements without adding an unnecessary DOM element.

---

# 9. ReactDOM and the Root

Suppose HTML contains:

```html
<div id="root"></div>
```

First, we select the actual browser DOM container:

```js
const rootElement = document.getElementById("root");
```

Then:

```js
const root = ReactDOM.createRoot(rootElement);
```

This establishes a React root associated with the DOM container.

Conceptually:

```text
Browser DOM

<div id="root"></div>
          │
          │
          ▼
ReactDOM.createRoot()
          │
          ▼
React Root
```

---

# 10. What does root.render() do?

Example:

```jsx
root.render(<App />);
```

This means:

> React should process this React tree and render it into this React root.

Conceptually:

```text
createRoot()
    ↓
Establish React Root


root.render(<App />)
    ↓
Request React to render/process UI tree
```

Important:

`root.render()` does not mean:

> Immediately create every DOM node directly.

React first processes the React tree.

---

# 11. Initial Render Flow

Suppose:

```jsx
function App() {
  return <h1>Hello React</h1>;
}

root.render(<App />);
```

Conceptual flow:

```text
<App />
   │
   ▼
React Element
   │
   ▼
React Root receives update/render request
   │
   ▼
React starts rendering work
   │
   ▼
App component is processed
   │
   ▼
App returns <h1>Hello React</h1>
   │
   ▼
React Element
   │
   ▼
React Internal Engine
   │
   ▼
ReactDOM Renderer
   │
   ▼
Actual Browser DOM
   │
   ▼
Browser displays pixels
```

---

# 12. React State

Example:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return <h1>{count}</h1>;
}
```

Initial state:

```text
count = 0
```

UI:

```html
<h1>0</h1>
```

When:

```js
setCount(1);
```

React does NOT simply do:

```js
document.querySelector("h1").textContent = "1";
```

Instead:

```text
setCount(1)
     ↓
React receives an update
     ↓
Update is queued/enqueued
     ↓
React schedules rendering work
```

---

# 13. What happens when state updates?

Example:

```js
setCount(1);
```

Complete high-level flow:

```text
User Interaction
       ↓
Event Handler
       ↓
setState()
       ↓
React Update
       ↓
Update Queue
       ↓
React Scheduling
       ↓
Render Phase
       ↓
Component processed again
       ↓
New UI Description
       ↓
Reconciliation
       ↓
Commit Phase
       ↓
Actual DOM Update
```

---

# 14. Component Re-render

When state changes, React processes the component again.

Example:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return <h1>{count}</h1>;
}
```

Initial render:

```text
count = 0

Counter executes

UI:
<h1>0</h1>
```

After:

```js
setCount(1);
```

React processes the component again.

Now:

```text
count = 1

Counter executes again

New UI:
<h1>1</h1>
```

Important:

```text
Component function executing again
≠
Actual DOM being recreated completely
```

React first determines what actually changed.

---

# 15. Virtual DOM

Virtual DOM is a broad conceptual term.

It generally refers to:

> React's in-memory JavaScript representation of the UI.

Example:

```jsx
<div>
  <h1>Hello</h1>
</div>
```

Conceptually:

```text
Virtual UI Representation

div
 │
 └── h1
      │
      └── Hello
```

This is different from the actual browser DOM.

```text
React UI Representation
          ≠
Browser DOM
```

Important:

Virtual DOM should not be treated as exactly the same thing as Fiber.

---

# 16. Why Fiber was introduced

Imagine a huge application:

```text
App
│
├── Header
│   ├── Logo
│   └── Navigation
│
├── Sidebar
│
├── Dashboard
│   ├── Chart
│   ├── Table
│   ├── Filters
│   └── Thousands of rows
│
└── Footer
```

React needs to track:

- Parent-child relationships
- Component state
- Props
- Pending updates
- Previous UI
- Next UI
- DOM references
- Rendering work

React also benefits from representing work in smaller units.

This is where Fiber comes in.

---

# 17. What is Fiber?

A Fiber is React's internal data structure representing a unit of work and tracking information about a component or UI node.

Conceptually:

```text
App Fiber
│
├── Header Fiber
│
├── Sidebar Fiber
│
└── Dashboard Fiber
    │
    ├── Chart Fiber
    │
    └── Table Fiber
```

A Fiber conceptually contains information such as:

```text
type
key
props
state
parent
child
sibling
alternate
DOM reference
flags
```

Do not memorize these fields initially.

Understand the purpose first.

### Fiber Mental Model

```text
React Element
=
What UI should exist?


Fiber
=
How React tracks and works on that UI over time
```

---

# 18. React Element vs Fiber

## React Element

Example:

```jsx
<Header title="Hello" />
```

Conceptually:

```js
{
  type: Header,
  props: {
    title: "Hello"
  }
}
```

It answers:

> What should be rendered?

---

## Fiber

A Fiber tracks:

```text
Current props
State
Parent
Children
Siblings
Previous work
Next work
DOM reference
Update information
```

It answers:

> How does React track and manage this UI node over time?

---

# 19. Current Fiber Tree

After React successfully renders UI, React has a committed Fiber tree.

Conceptually:

```text
CURRENT FIBER TREE

App
│
└── div
    │
    ├── h1
    │
    └── button
```

This represents the currently committed UI.

```text
CURRENT TREE
=
UI currently displayed/committed
```

---

# 20. Work-In-Progress Fiber Tree

Suppose state changes.

```js
setCount(1);
```

React needs to calculate the next UI.

Conceptually:

```text
CURRENT TREE

Counter
│
└── h1 → 0


          UPDATE


WORK-IN-PROGRESS TREE

Counter
│
└── h1 → 1
```

The Work-In-Progress tree represents the next version React is calculating.

```text
CURRENT
=
Currently committed UI


WORK-IN-PROGRESS
=
Next UI React is working on
```

---

# 21. What is Reconciliation?

Reconciliation is React's process of determining:

> How should the current UI change to match the new UI description?

Example:

Old UI:

```text
div
├── h1 → 0
└── button
```

New UI:

```text
div
├── h1 → 1
└── button
```

React determines:

```text
div
→ same


h1
→ same


button
→ same


h1 text
→ changed
```

Therefore:

```text
Required DOM change:

0 → 1
```

---

# 22. Diffing

Diffing refers to the comparison/matching logic used as part of reconciliation.

Example:

```text
OLD

<div>
  <h1>Hello</h1>
</div>


NEW

<div>
  <h1>Hello World</h1>
</div>
```

React determines:

```text
div
→ same type


h1
→ same type


text
→ changed
```

Therefore React does not recreate the entire DOM.

It identifies the minimal required changes based on its reconciliation rules.

---

# 23. Keys and Reconciliation

Keys provide stable identity for children among siblings.

Example:

```jsx
{
  users.map((user) => <User key={user.id} user={user} />);
}
```

Old list:

```text
key=1 → User A
key=2 → User B
key=3 → User C
```

New list:

```text
key=3 → User C
key=1 → User A
key=2 → User B
```

Even though positions changed, React understands:

```text
key=3 → same identity
key=1 → same identity
key=2 → same identity
```

Therefore:

> Keys represent identity, not position.

During reconciliation React can use identity information to preserve the correct component/Fiber state and reuse corresponding UI nodes.

---

# 24. Why Array Index as Key Can Be Dangerous

Example:

```jsx
{
  users.map((user, index) => <User key={index} user={user} />);
}
```

Initial:

```text
key=0 → A
key=1 → B
key=2 → C
```

Insert a new user at the beginning:

```text
key=0 → X
key=1 → A
key=2 → B
key=3 → C
```

React may reuse:

```text
Old key=0 identity
       ↓
New key=0 identity
```

This causes identity to follow the position rather than the actual data item.

Potential problems:

- Incorrect local component state
- Incorrect input values
- Unexpected UI behaviour
- Components preserving state belonging to another item

### Correct Mental Model

```text
Key
=
Who is this?


Index
=
Where is this?
```

---

# 25. What happens if a Key changes?

Example:

```jsx
<UserProfile key={userId} />
```

Current:

```text
key = 1
```

Next render:

```text
key = 2
```

React treats it as a different identity.

Conceptually:

```text
Old component
      ↓
Unmount


New component
      ↓
Mount
```

Therefore component state resets.

Keys can intentionally be used to reset component state.

---

# 26. Identity During Reconciliation

React does not rely only on the key.

Conceptually, identity also depends on the element/component type.

Example:

```jsx
<User key="1" />
```

becomes:

```jsx
<Admin key="1" />
```

Even with the same key:

```text
Type changed

User
↓
Admin
```

React cannot treat them as the same component identity.

Conceptually:

```text
Child identity during reconciliation
≈
Key + Element Type
```

---

# 27. Render Phase

The Render Phase does NOT mean:

```text
Browser paints pixels
```

It also does NOT primarily mean:

```text
Actual DOM mutations happen
```

The Render Phase is React's calculation and reconciliation work.

Conceptually:

```text
State Update
     ↓
Process Components
     ↓
Components produce React Elements
     ↓
Reconcile against Current Fiber Tree
     ↓
Build / Update Work-In-Progress Fiber Tree
     ↓
Determine required changes
```

### Render Phase Mental Model

```text
Render Phase
=
Calculate the next UI and determine required changes
```

---

# 28. Commit Phase

After React completes rendering work:

```text
Work-In-Progress Tree
        │
        ▼
Required changes identified
        │
        ▼
Commit Phase
        │
        ▼
ReactDOM applies changes
        │
        ▼
Actual Browser DOM changes
```

Example:

```text
<h1>0</h1>

       ↓

<h1>1</h1>
```

### Commit Phase Mental Model

```text
Commit Phase
=
Apply calculated changes to the actual environment
```

For ReactDOM:

```text
ReactDOM
    ↓
Browser DOM mutations
```

---

# 29. Complete Initial Render Architecture

```text
YOUR CODE
    │
    ▼
JSX
    │
    ▼
JSX Transformation / Runtime
    │
    ▼
React Elements
    │
    ▼
React Root
    │
    ▼
Component Processing
    │
    ▼
Fiber-based Rendering Work
    │
    ▼
Render Phase
    │
    ├── Component execution
    ├── Reconciliation
    └── Build/update Fiber work
    │
    ▼
Commit Phase
    │
    ▼
ReactDOM
    │
    ▼
Actual Browser DOM
    │
    ▼
Browser Layout / Paint
    │
    ▼
Pixels on Screen
```

---

# 30. Complete State Update Architecture

```text
USER
 │
 │ Click
 ▼
Event Handler
 │
 ▼
setState()
 │
 ▼
React Update
 │
 ▼
Update Queue
 │
 ▼
React Schedules Work
 │
 ▼
════════ RENDER PHASE ════════
 │
 ▼
Component Processes Again
 │
 ▼
New React Elements
 │
 ▼
Reconciliation
 │
 ├── Match element types
 ├── Match keys
 ├── Reuse where possible
 ├── Identify updates
 ├── Identify insertions
 └── Identify deletions
 │
 ▼
Work-In-Progress Fiber Tree
 │
 ▼
Required Changes Ready
 │
 ▼
════════ COMMIT PHASE ═════════
 │
 ▼
ReactDOM applies DOM mutations
 │
 ▼
Actual Browser DOM
 │
 ▼
Browser updates pixels
```

---

# 31. The Complete Mental Model

```text
JSX
 ↓
React Element
 ↓
Component Processing
 ↓
Fiber
 ↓
Reconciliation
 ↓
Work-In-Progress Tree
 ↓
Commit
 ↓
ReactDOM
 ↓
Browser DOM
 ↓
Pixels
```

---

# 32. Important Concepts to Keep Separate

| Concept         | Meaning                                              |
| --------------- | ---------------------------------------------------- |
| JSX             | Syntax for describing UI                             |
| React Element   | Lightweight description of UI                        |
| React Component | Function/class that produces UI                      |
| ReactDOM        | Renderer for Browser DOM                             |
| Virtual DOM     | Broad term for React's in-memory UI representation   |
| Fiber           | React's internal data structure and unit of work     |
| Reconciliation  | Determine how current UI should change               |
| Diffing         | Matching/comparison logic used during reconciliation |
| Render Phase    | Calculate next UI and required changes               |
| Commit Phase    | Apply changes to actual DOM/environment              |
| Key             | Stable identity among sibling elements               |

---

# 33. Final Correct State Update Mental Model

Incorrect mental model:

```text
State update
 ↓
New Browser DOM created
 ↓
Old DOM vs New DOM
 ↓
Diff
 ↓
Commit
```

Correct mental model:

```text
State Update
 ↓
React Update is Enqueued
 ↓
React Schedules Work
 ↓
Render Phase
 ↓
Components Produce New React Elements
 ↓
Reconciliation against Current Fiber Tree
 ↓
Work-In-Progress Fiber Tree
 ↓
Required Changes Identified
 ↓
Commit Phase
 ↓
ReactDOM Updates Actual Browser DOM
```

---

# Final Interview-Level Summary

> React is a declarative JavaScript library where developers describe the desired UI using components and React Elements. JSX is transformed into JavaScript that produces React Elements, which are lightweight descriptions of UI rather than actual DOM nodes. React uses a renderer such as ReactDOM to render this UI into the browser.
>
> Internally, React tracks the UI using the Fiber architecture. A Fiber represents a unit of work and stores information about component identity, state, props, relationships, pending work, and host instances.
>
> When state updates, React enqueues and schedules the update. During the render phase, components are processed again and produce new React Elements. React reconciles these new elements against the currently committed Fiber tree, using rules based on element type and keys to determine identity and reuse. React builds or updates the Work-In-Progress Fiber tree and identifies required insertions, updates, and deletions.
>
> Once the render work is complete, React enters the commit phase, where the renderer applies the necessary changes to the actual environment. In ReactDOM, this means updating the real browser DOM, after which the browser performs its own rendering work to display the updated pixels.

# One-Line Memory Formula

```text
Describe UI
    ↓
JSX
    ↓
React Elements
    ↓
Fiber tracks the work
    ↓
Reconciliation determines changes
    ↓
Render Phase calculates
    ↓
Commit Phase applies
    ↓
ReactDOM updates Browser DOM
```

---

# React Events — Revision Notes

## 1. Native Browser Events

The browser itself has an event system.

Example:

```js
button.addEventListener("click", (event) => {
  console.log(event);
});
```

When the user clicks the button:

```text
User clicks Button
        ↓
Browser detects the click
        ↓
Browser creates a Native Event
        ↓
Event is propagated through the DOM
```

Examples of native browser events:

```text
click
input
keydown
keyup
submit
focus
blur
```

The event object created by the browser is called a:

> **Native Event**

---

# 2. What is a Synthetic Event?

React does not expose browser events directly in the same way we work with normal DOM events.

When we write:

```jsx
<button onClick={handleClick}>Click</button>
```

```js
function handleClick(event) {
  console.log(event);
}
```

The `event` received inside the React handler is a:

> **Synthetic Event**

## Definition

> A Synthetic Event is React's wrapper/abstraction around the browser's native event.

Simple flow:

```text
User clicks Button
        ↓
Browser creates Native Event
        ↓
Browser event reaches React Event System
        ↓
React creates/provides Synthetic Event
        ↓
React Handler receives Event
```

Mental model:

```text
Native Event
      ↓
React Event System
      ↓
Synthetic Event
      ↓
Your Event Handler
```

---

# 3. Why does React use Synthetic Events?

React provides an abstraction layer over browser events.

This gives React applications a consistent event API.

We use familiar APIs such as:

```js
event.target;
event.currentTarget;

event.preventDefault();

event.stopPropagation();
```

The underlying native browser event can be accessed through:

```js
event.nativeEvent;
```

---

# 4. Event Bubbling

Event bubbling means:

> **An event travels from the child element towards its parent elements.**

Example DOM:

```text
#root
  │
  └── Parent
        │
        └── Button
```

When the button is clicked:

```text
Button
   ↑
Parent
   ↑
#root
```

This is called:

# Event Bubbling

### Simple Rule

```text
Bubbling

Child
  ↓
Event
  ↑
Parent
```

Or simply:

> **Child → Parent**

---

# 5. Event Capturing

Event capturing is the opposite direction.

The event travels from the parent side towards the target element.

Example:

```text
#root
  ↓
Parent
  ↓
Button
```

This is called:

# Event Capturing

### Simple Rule

> **Parent → Child**

---

# 6. Complete Event Direction

When an event occurs, conceptually:

```text
CAPTURING PHASE

Root
 ↓
Parent
 ↓
Child / Target


BUBBLING PHASE

Child / Target
 ↑
Parent
 ↑
Root
```

Memory trick:

```text
Capturing
Parent → Child

Bubbling
Child → Parent
```

---

# 7. What is Event Delegation?

Event delegation means:

> Instead of attaching an event listener to every child, attach one listener to a parent/root and handle events from its children.

Suppose:

```text
Parent
│
├── Button 1
├── Button 2
└── Button 3
```

## Without delegation

```text
Button 1 → Event Listener

Button 2 → Event Listener

Button 3 → Event Listener
```

Multiple listeners.

---

## With Event Delegation

```text
Parent
   │
   └── One Event Listener

        │
        ├── Handles Button 1
        ├── Handles Button 2
        └── Handles Button 3
```

When a child is clicked:

```text
Child clicked
       ↓
Event bubbles upward
       ↓
Parent listener receives event
       ↓
event.target identifies
which child triggered the event
```

Therefore:

> **Event Delegation uses a parent/root listener to handle events from multiple children.**

---

# 8. How React Uses Event Delegation

Conceptually, React has event infrastructure around the React root.

Example:

```text
#root
│
├── App
│
└── Button
```

When the user clicks the button:

```text
1. User clicks Button
        ↓

2. Browser creates Native Event
        ↓

3. Event propagates upward
        ↓

Button → Parent → #root
        ↓

4. React Event System receives the event
        ↓

5. React checks:

event.target

        ↓

6. React identifies:

Which element was clicked?
        ↓

7. React finds the corresponding
React event handler

        ↓

8. React runs:

onClick handler
```

Simple mental model:

```text
Child Event
     ↓
Browser Event Propagation
     ↓
React Root Event System
     ↓
event.target
     ↓
Find React Handler
     ↓
Run Handler
```

---

# 9. What is `event.target`?

`event.target` tells us:

> **Which element actually triggered the event.**

Example:

```text
Parent
   │
   └── Button
```

If the button is clicked:

```js
event.target;
```

will refer to:

```text
Button
```

This is useful in event delegation.

---

# 10. What is `event.stopPropagation()`?

```js
event.stopPropagation();
```

Means:

> **Stop the event from propagating further.**

Simple practical mental model:

```text
Child Handler
      ↓
STOP 🛑
      ↓
Parent Handler does not run
```

Example:

```jsx
<div onClick={() => console.log("Parent clicked")}>
  <button
    onClick={(event) => {
      event.stopPropagation();

      console.log("Button clicked");
    }}
  >
    Click
  </button>
</div>
```

When the button is clicked:

```text
Button clicked ✅

Parent clicked ❌
```

### Simple Rule

```text
stopPropagation()

=
Don't let the event continue
to other elements in the propagation path.
```

For the current mental model:

> **Child se Parent tak event mat ja.**

---

# 11. Important Confusion: How does React receive the event if propagation is stopped?

React first receives the browser event through its event infrastructure.

Conceptually:

```text
Browser Event

Button
   ↑
Parent
   ↑
#root

React receives the event
```

Then React dispatches the event through React handlers.

Example:

```text
React Event System
        ↓
Button onClick
        ↓
stopPropagation()
        🛑
Parent onClick ❌
```

Simple mental model:

```text
Event reaches React
       ↓
React identifies target
       ↓
React runs handlers
       ↓
stopPropagation()
       ↓
Stop further propagation
```

---

# 12. What is `event.preventDefault()`?

```js
event.preventDefault();
```

Means:

> **Prevent the browser's default behaviour.**

---

## Example 1: Link

```jsx
<a
  href="https://example.com"
  onClick={(event) => {
    event.preventDefault();
  }}
>
  Visit Website
</a>
```

Normally:

```text
Click Link
     ↓
Browser navigates to URL
```

With:

```js
event.preventDefault();
```

```text
Click Link
     ↓
Default navigation prevented
```

---

## Example 2: Form

```jsx
<form
  onSubmit={(event) => {
    event.preventDefault();

    console.log("Handle form using JavaScript");
  }}
>
```

Normally:

```text
Form Submit
      ↓
Browser performs default form submission
      ↓
Page navigation/reload may happen
```

With:

```js
event.preventDefault();
```

```text
Form Submit
      ↓
Default browser behaviour prevented
      ↓
JavaScript/React handles submission
```

---

# 13. `stopPropagation()` vs `preventDefault()`

This is extremely important.

## `stopPropagation()`

Controls:

```text
WHERE THE EVENT TRAVELS
```

Example:

```text
Child
  ↑
  │ STOP 🛑
  │
Parent ❌
```

Meaning:

> Stop the event from propagating further.

---

## `preventDefault()`

Controls:

```text
WHAT THE BROWSER DOES BY DEFAULT
```

Example:

```text
Click Link
    ↓
Browser wants to navigate
    ↓
preventDefault()
    ↓
Navigation ❌
```

Meaning:

> Don't perform the browser's default action.

---

# Final Difference

```text
stopPropagation()

=
Stop Event Travel


preventDefault()

=
Stop Default Browser Behaviour
```

---

# 14. Complete Event Flow in React

Example:

```jsx
<button onClick={handleClick}>Click</button>
```

When the user clicks:

```text
USER
 │
 ▼
Clicks Button
 │
 ▼
BROWSER
 │
 ▼
Creates Native Event
 │
 ▼
EVENT PROPAGATION

Capturing:
Root → Parent → Button

Bubbling:
Button → Parent → Root

 │
 ▼
React Event System
 │
 ▼
Checks:

event.target

 │
 ▼
Identifies clicked React element
 │
 ▼
Finds:

onClick handler
 │
 ▼
Creates/Provides Synthetic Event
 │
 ▼
Runs:

handleClick(event)
```

Inside the handler:

```js
event.stopPropagation();
```

can stop further event propagation.

```js
event.preventDefault();
```

can stop the browser's default behaviour.

---

# 15. Final Memory Cheat Sheet 🔒

```text
SYNTHETIC EVENT

React's wrapper/abstraction
around a Native Browser Event
```

```text
EVENT BUBBLING

Child → Parent
```

```text
EVENT CAPTURING

Parent → Child
```

```text
EVENT DELEGATION

One Parent/Root Listener
handles events from
multiple children
```

```text
event.target

Which element actually
triggered the event?
```

```text
stopPropagation()

Stop the event from
travelling further
```

```text
preventDefault()

Stop browser's default
behaviour
```

---

# One Complete Visual Mental Model

```text
                    USER
                      │
                      ▼
                Click Button
                      │
                      ▼
          Browser creates Event
                      │
                      │
         ┌────────────┴────────────┐
         │                         │
         ▼                         ▼
    CAPTURING                  BUBBLING
    Root → Child               Child → Root
                                      │
                                      ▼
                              React Event System
                                      │
                                      ▼
                                event.target
                                      │
                                      ▼
                             Find React Handler
                                      │
                                      ▼
                               Synthetic Event
                                      │
                                      ▼
                                 Your Handler
                                      │
                       ┌──────────────┴──────────────┐
                       │                             │
                       ▼                             ▼
              stopPropagation()              preventDefault()
                       │                             │
                       ▼                             ▼
             Stop Event Travel              Stop Browser Action
```

# Interview-Level Summary

> React uses a Synthetic Event system that provides an abstraction over native browser events. Browser events propagate through capturing and bubbling phases. Event delegation allows a parent or root-level listener to handle events from multiple child elements using the event target. `stopPropagation()` prevents an event from propagating further, while `preventDefault()` prevents the browser's default behaviour associated with that event.

# Ultra Short Revision

```text
Synthetic Event
= React event wrapper

Bubbling
= Child → Parent

Capturing
= Parent → Child

Delegation
= One parent listener handles children

stopPropagation()
= Stop event travel

preventDefault()
= Stop default browser behaviour
```

---

# React `useEffect` vs `useLayoutEffect`

## 1. Why do Effects Exist?

React components should primarily focus on describing the UI.

Example:

```jsx
function App() {
  return <div>Hello</div>;
}
```

But applications also need to perform work outside normal UI rendering.

Examples:

- API calls
- Event listeners
- Timers
- WebSocket connections
- Analytics
- DOM measurements
- Tooltip positioning
- Integrating external libraries

This type of work is called:

> **Side Effects**

React provides two important hooks:

```js
useEffect();
```

and

```js
useLayoutEffect();
```

---

# 2. The Most Important Difference

The core difference is **when their callbacks run relative to browser painting**.

```text
React Render
      ↓
React Commit / DOM Update
      ↓
useLayoutEffect ⚡
      ↓
Browser Paint 🎨
      ↓
useEffect 🌿
```

This is the most important diagram.

---

# 3. `useEffect`

Example:

```jsx
useEffect(() => {
  console.log("Effect");
}, []);
```

`useEffect` is generally used for **non-visual side effects**.

Examples:

```text
API calls
WebSocket connections
Event listeners
Timers
Analytics
Subscriptions
```

## Timing

Simplified lifecycle:

```text
Component renders
        ↓
React calculates UI
        ↓
React commits DOM changes
        ↓
Browser Paint 🎨
        ↓
useEffect callback runs
```

### Important

During component rendering, React does not immediately execute the callback.

Example:

```jsx
function App() {
  useEffect(() => {
    console.log("Effect");
  });

  return <div>Hello</div>;
}
```

During rendering:

```text
App() executes
      ↓
useEffect is registered
      ↓
JSX is returned
      ↓
React completes render
```

The callback:

```js
() => {
  console.log("Effect");
};
```

does not run during the render phase.

React internally remembers:

> "Run this effect after the UI has been committed."

---

# 4. `useLayoutEffect`

Example:

```jsx
useLayoutEffect(() => {
  console.log("Layout Effect");
}, []);
```

`useLayoutEffect` is used when code needs to run **after the DOM is updated but before the browser paints**.

Flow:

```text
Component Render
        ↓
React calculates UI
        ↓
Commit Phase
        ↓
Actual DOM Updated
        ↓
useLayoutEffect runs ⚡
        ↓
Browser Paint 🎨
```

## Important Correction

Incorrect:

> `useLayoutEffect` runs before the Commit Phase.

Correct:

> **`useLayoutEffect` runs after DOM mutations during the commit process, before the browser paints.**

---

# 5. Both Hooks Are Registered During Rendering

Consider:

```jsx
function App() {
  useLayoutEffect(() => {
    console.log("Layout");
  });

  useEffect(() => {
    console.log("Effect");
  });

  return <div>Hello</div>;
}
```

During component execution:

```text
App()
 │
 ├── useLayoutEffect()
 │       ↓
 │   React registers callback
 │
 ├── useEffect()
 │       ↓
 │   React registers callback
 │
 └── JSX returned
```

Neither callback runs immediately.

React runs them later.

---

# 6. Exact Mental Model

```text
COMPONENT FUNCTION EXECUTES
        │
        ▼
Hooks are called
        │
        ▼
Effects are REGISTERED
        │
        ▼
JSX returned
        │
        ▼
════════ RENDER PHASE ════════
        │
        ▼
React calculates changes
        │
        ▼
════════ COMMIT PHASE ════════
        │
        ▼
Actual DOM Updated
        │
        ▼
useLayoutEffect CALLBACK ⚡
        │
        ▼
Browser Paint 🎨
        │
        ▼
useEffect CALLBACK 🌿
```

---

# 7. Why Does `useLayoutEffect` Exist?

Suppose we have a tooltip.

Initially:

```text
Tooltip renders
```

We need to:

1. Render it
2. Measure its size
3. Calculate the correct position
4. Update the position
5. Show it to the user

Example:

```jsx
const ref = useRef();

useLayoutEffect(() => {
  const height = ref.current.offsetHeight;

  // Calculate correct position
}, []);
```

Flow:

```text
React creates Tooltip DOM
        ↓
useLayoutEffect runs
        ↓
Measure Tooltip
        ↓
Calculate correct position
        ↓
Update DOM/State
        ↓
Browser Paint 🎨
```

The user ideally sees:

```text
Correct Position
```

directly.

---

# 8. Why Can `useEffect` Cause Flickering?

Suppose layout correction happens inside `useEffect`.

```text
React updates DOM
        ↓
Browser Paint 🎨
        ↓
User sees initial/wrong position
        ↓
useEffect runs
        ↓
Measure DOM
        ↓
Update State
        ↓
React renders again
        ↓
Browser Paint 🎨
```

The user may see:

```text
Wrong Position
      ↓
Correct Position
```

This visible change is often called:

> **Flickering**

---

# 9. State Update Inside `useLayoutEffect`

This is an important concept.

Example:

```jsx
useLayoutEffect(() => {
  const width = ref.current.offsetWidth;

  setWidth(width);
}, []);
```

Flow:

```text
Initial Render
      ↓
Commit DOM
      ↓
DOM updated with initial value
      ↓
useLayoutEffect runs
      ↓
setState()
      ↓
React immediately processes update
      ↓
Render again
      ↓
Commit DOM again
      ↓
Browser Paint 🎨
```

## Important Result

The browser generally does not paint the intermediate UI between these synchronous updates.

Example:

```text
Initial DOM

Width: 0
```

Then:

```text
useLayoutEffect
      ↓
setWidth(250)
      ↓
React re-render
      ↓
DOM becomes:

Width: 250
```

Then:

```text
Browser Paint 🎨
```

The user generally sees:

```text
Width: 250
```

instead of:

```text
Width: 0
     ↓
Width: 250
```

---

# 10. Why `useLayoutEffect` Should Not Be Used Everywhere

`useLayoutEffect` runs before browser paint.

Therefore:

```text
useLayoutEffect running
        ↓
Browser waits ⏳
        ↓
Paint delayed
```

If heavy work is performed:

```js
useLayoutEffect(() => {
  // Heavy computation 😬
});
```

the UI can be delayed.

Therefore:

> **`useLayoutEffect` is not a better version of `useEffect`.**

It should only be used when timing before paint is actually required.

---

# 11. When Should I Use `useEffect`?

Use `useEffect` by default for normal side effects.

Examples:

```text
API calls
Fetching data
WebSockets
Subscriptions
Event listeners
Timers
Analytics
External system synchronization
```

Mental model:

```text
UI first 🎨
      ↓
Effect later 🌿
```

---

# 12. When Should I Use `useLayoutEffect`?

Use `useLayoutEffect` when you need to:

> **Read or synchronously modify DOM layout before the user sees the updated UI.**

Examples:

```text
Measuring element width/height
Tooltip positioning
Popover positioning
Scroll manipulation
DOM measurements
Layout calculations
Preventing visible flicker
```

Mental model:

```text
DOM Update
      ↓
Fix / Measure Layout
      ↓
THEN show UI 🎨
```

---

# 13. Comparison Table

| Feature                   | `useEffect`                                  | `useLayoutEffect`  |
| ------------------------- | -------------------------------------------- | ------------------ |
| Runs after DOM update     | ✅                                           | ✅                 |
| Runs before browser paint | ❌                                           | ✅                 |
| Runs after browser paint  | Generally yes                                | ❌                 |
| Blocks painting           | ❌ Generally                                 | ✅                 |
| Good for API calls        | ✅                                           | ❌                 |
| Good for subscriptions    | ✅                                           | ❌                 |
| Good for DOM measurement  | Usually not ideal for visual synchronization | ✅                 |
| Prevent layout flickering | ❌                                           | ✅                 |
| Default choice            | ✅                                           | Only when required |

---

# 14. The Complete Architecture

```text
STATE / PROP UPDATE
        │
        ▼
════════ RENDER PHASE ════════

Component Function Executes

        ↓

Hooks are registered

        ↓

JSX returned

        ↓

React calculates UI changes

        ↓

Reconciliation

        │
        ▼
════════ COMMIT PHASE ════════

Actual DOM Mutations

        │
        ▼
useLayoutEffect ⚡

        │
        ▼
════════ BROWSER ════════

Layout / Reflow 📐

        ↓

Paint 🎨

        ↓

Composite

        │
        ▼
useEffect 🌿
```

---

# 15. The Golden Rule 🔒

```text
useEffect

"UI can be shown first.
My work can happen afterwards."
```

```text
useLayoutEffect

"Before the user sees the UI,
I need to synchronously read or fix something."
```

---

# 16. Interview Answer

> `useEffect` and `useLayoutEffect` are both used for side effects. The main difference is their timing. `useEffect` is generally used for non-blocking side effects and runs after React commits the DOM changes, typically after the browser has painted. `useLayoutEffect` runs synchronously after the DOM has been updated but before the browser paints. It is useful when reading or modifying layout before the user sees the UI, such as measuring or positioning elements. Because it can block painting, `useEffect` should be preferred unless layout synchronization is required.

---

# Ultra-Short Revision

```text
Render
  ↓
Commit / DOM Update
  ↓
useLayoutEffect ⚡
  ↓
Browser Paint 🎨
  ↓
useEffect 🌿
```

```text
useEffect
=
Normal side effects
Do not block UI
Default choice
```

```text
useLayoutEffect
=
DOM measurement / visual corrections
Runs before paint
Can block UI
Use only when needed
```

useLayoutEffect: "Before user sees UI, mujhe ye synchronous work karna zaroori hai."

useEffect: "User ko UI dikha do, mera kaam afterwards bhi ho sakta hai."

---

# Browser Rendering: Critical Rendering Path (CRP) → Compositing

## 1. The Big Picture

A browser does not directly convert HTML into pixels.

It goes through multiple stages to convert:

```text
HTML + CSS + JavaScript
        ↓
Browser Processing
        ↓
Pixels on Screen 👀
```

This overall process is commonly understood through the **Critical Rendering Path (CRP)**.

> **Critical Rendering Path is the sequence of work the browser performs to turn page resources and rendering information into visible pixels on the screen.**

---

# 2. The Simplified Rendering Pipeline

The most important mental model:

```text
HTML
  ↓
DOM

CSS
  ↓
CSSOM

DOM + CSSOM
     ↓
Render Tree
     ↓
Style Calculation
     ↓
Layout / Reflow 📐
     ↓
Paint 🎨
     ↓
Composite ⚡
     ↓
Pixels on Screen 👀
```

JavaScript can execute during page loading and can modify the DOM and styles, which can affect this pipeline.

Do not memorize JavaScript as a fixed step like:

```text
DOM → CSSOM → JavaScript → Render Tree
```

JavaScript can execute at different points depending on how it is loaded and can block or modify rendering.

---

# 3. HTML → DOM

Suppose the browser receives:

```html
<body>
  <div class="app">
    <h1>Hello</h1>
    <button>Click</button>
  </div>
</body>
```

The browser parses HTML and creates a tree-like structure called the:

> **DOM — Document Object Model**

Conceptually:

```text
body
 └── div.app
      ├── h1
      │    └── "Hello"
      │
      └── button
           └── "Click"
```

The DOM represents the structure of the document.

---

# 4. CSS → CSSOM

Suppose:

```css
.app {
  width: 300px;
  background: blue;
}

h1 {
  color: white;
}
```

The browser parses CSS and creates:

> **CSSOM — CSS Object Model**

Conceptually:

```text
CSS Rules

.app
 ├── width: 300px
 └── background: blue

h1
 └── color: white
```

The CSSOM represents the styling rules the browser needs to apply.

---

# 5. DOM + CSSOM → Render Tree

The browser combines:

```text
DOM
 +
CSSOM
```

to create the:

> **Render Tree**

The Render Tree represents elements that need to be visually rendered.

Conceptually:

```text
DOM

body
 └── div
      ├── h1
      └── button
```

plus:

```text
CSSOM

div → width: 300px
h1 → color: white
```

becomes:

```text
Render Tree

div
 ├── size: 300px
 ├── background: blue
 │
 ├── h1
 │    └── color: white
 │
 └── button
```

### Important

Not every DOM node necessarily appears as a normal visible box in the Render Tree.

For example:

```css
display: none;
```

means the element does not generate a visible layout box.

---

# 6. Style Calculation

Before layout, the browser determines the final/computed styles for elements.

Example:

```css
.box {
  color: red;
}

.container .box {
  color: blue;
}
```

The browser resolves:

- CSS cascade
- Specificity
- Inheritance
- Matching rules

and determines the final style.

Conceptually:

```text
Element: div.box

Final computed style:

color: blue
width: 200px
font-size: 16px
```

---

# 7. Layout / Reflow 📐

Now the browser asks:

> **Where is each element and how big is it?**

The browser calculates:

```text
x position
y position
width
height
```

Example:

```html
<div>
  <h1>Hello</h1>
  <p>World</p>
</div>
```

The browser might calculate:

```text
h1

x = 0
y = 0
width = 500px
height = 50px
```

Then:

```text
p

x = 0
y = 50px
width = 500px
height = 20px
```

This process is called:

> **Layout**

Historically and commonly also called:

> **Reflow**

### Simple definition

```text
Layout / Reflow
=
Calculate or recalculate

Where is the element?
How big is the element?
```

---

# 8. Paint 🎨

After layout, the browser knows:

```text
Where elements are
How big elements are
```

Now it needs to determine their visual appearance.

Example:

```css
.box {
  background: blue;
  color: white;
  border: 1px solid black;
}
```

The browser paints visual information such as:

```text
Background
Text
Borders
Shadows
Images
```

### Simple definition

> **Paint is the process of drawing the visual pixels needed to represent elements.**

```text
Paint
=
Draw pixels 🎨
```

---

# 9. Reflow vs Repaint

These two are commonly confused.

## Reflow / Layout 📐

Triggered when a change affects geometry.

The browser may need to recalculate:

```text
Size
Position
Dimensions
Layout relationships
```

Examples:

```css
width
height
margin
padding
top
left
```

Simplified flow:

```text
Style Change
     ↓
Layout / Reflow 📐
     ↓
Paint 🎨
     ↓
Composite
```

---

## Repaint 🎨

Triggered when visual appearance changes but geometry does not need recalculation.

Example:

```css
background-color: red;
```

The element's:

```text
Position → same
Size → same
```

But visually:

```text
Blue pixels
     ↓
Red pixels
```

The browser redraws affected pixels.

This is:

> **Repaint**

### Simple definition

```text
Repaint
=
Redraw affected pixels because
the visual appearance changed
```

---

# 10. Reflow vs Repaint

| Change             | Layout / Reflow | Paint / Repaint |
| ------------------ | --------------: | --------------: |
| `width`            |              ✅ |      Usually ✅ |
| `height`           |              ✅ |      Usually ✅ |
| `margin`           |              ✅ |      Usually ✅ |
| `padding`          |              ✅ |      Usually ✅ |
| `top` / `left`     |        Often ✅ |      Usually ✅ |
| `background-color` |              ❌ |              ✅ |
| `color`            |              ❌ |              ✅ |
| `border-color`     |              ❌ |              ✅ |
| `transform`        |      Usually ❌ |   Often avoided |
| `opacity`          |      Usually ❌ |   Often avoided |

The exact work can vary depending on the browser and rendering situation.

---

# 11. Compositing ⚡

Now comes the most important performance concept.

Imagine the browser has prepared multiple visual pieces.

Conceptually:

```text
Layer 1 → Background
Layer 2 → Content
Layer 3 → Animated Box
Layer 4 → Modal
```

The browser needs to combine these pieces to produce the final screen.

This process is:

> **Compositing**

Think of Photoshop.

```text
Photoshop

Layer 1 → Background
Layer 2 → Image
Layer 3 → Text
```

The final image is created by combining the layers.

Browser compositing works conceptually in a similar way.

---

# 12. Why Compositing Can Be Fast

Suppose we have:

```text
[BOX]
```

and we want:

```text
                    [BOX]
```

Option 1:

```text
Calculate position again
        ↓
Paint the box again
        ↓
Create final screen
```

This can involve more work.

Option 2:

```text
The visual representation is already prepared
        ↓
Move/combine that prepared visual
        ↓
Generate next frame
```

This is the core idea behind compositor-friendly animations.

---

# 13. `transform`

Example:

```css
transform: translateX(200px);
```

Instead of changing the layout position using:

```css
left: 200px;
```

a `transform` can often allow the browser to move the already-rendered visual representation.

Conceptually:

```text
Visual Box already prepared
        ↓
Compositor changes its position
        ↓
New Frame ⚡
```

Simplified pipeline:

```text
transform update
        ↓
Layout usually avoided
        ↓
Paint work often avoided
        ↓
Composite ⚡
```

This is why `transform` is generally preferred for animations.

---

# 14. `opacity`

Example:

```css
opacity: 0.5;
```

Conceptually, the browser may not need to change:

```text
Width ❌
Height ❌
Position ❌
```

It can often apply transparency while compositing.

Simplified:

```text
Existing visual
       ↓
Change opacity
       ↓
Composite
       ↓
Final frame
```

Therefore:

```text
transform
opacity
```

are generally considered animation-friendly properties.

---

# 15. Important: `transform` Does Not Always Mean GPU Magic

Do not memorize:

```text
transform = always GPU
```

This is too simplistic.

Better:

> **`transform` and `opacity` are generally compositor-friendly and can often avoid expensive layout and paint work, allowing the browser to update the final frame efficiently.**

Actual behavior depends on:

- Browser implementation
- Element complexity
- Layering/compositing decisions
- Other styles
- Rendering environment

---

# 16. What Does GPU Compositing Mean?

Think again about Photoshop.

```text
Layer 1 → Background
Layer 2 → Box
Layer 3 → Text
```

Suppose the box moves:

```text
[BOX]
```

to:

```text
                 [BOX]
```

The box may already have been visually prepared.

Instead of drawing it again from scratch, the compositor can combine and position the existing visual layer differently.

Conceptually:

```text
Already Prepared Visual
        ↓
Move / Scale / Rotate / Blend
        ↓
Final Frame
```

GPUs are particularly efficient at operations such as:

```text
Translation
Scaling
Rotation
Opacity
Blending layers
```

### Interview definition

> **GPU compositing refers to efficiently combining already-rendered visual layers and applying operations such as movement, scaling, rotation, and opacity to produce the final frame, often without recalculating layout or repainting the layer's contents.**

---

# 17. Full Rendering Pipeline

```text
HTML
  ↓
DOM

CSS
  ↓
CSSOM

DOM + CSSOM
     ↓
Render Tree
     ↓
Style Calculation
     ↓
Layout / Reflow 📐
     ↓
Paint 🎨
     ↓
Compositing / Layers ⚡
     ↓
Final Frame
     ↓
Pixels on Screen 👀
```

---

# 18. Main Thread vs Compositor Mental Model

Conceptually:

```text
                 Main Thread

JavaScript
    ↓
Style Calculation
    ↓
Layout
    ↓
Paint
    ↓
Visual Representation Ready
    ↓
────────────────────────────
    ↓
Compositor / GPU
    ↓
Combine / Move / Blend Layers
    ↓
Final Frame 🎨
```

This is simplified but extremely useful for understanding frontend performance.

---

# 19. Why `left` vs `transform` Matters

## Changing `left`

```js
element.style.left = "200px";
```

Conceptually:

```text
Position changed
      ↓
Layout may need recalculation 📐
      ↓
Paint 🎨
      ↓
Composite
```

---

## Changing `transform`

```js
element.style.transform = "translateX(200px)";
```

Conceptually:

```text
Visual already prepared
      ↓
Move during compositing
      ↓
Final Frame ⚡
```

This is why:

```text
transform
```

is generally preferred for movement animations.

---

# 20. `requestAnimationFrame`

A browser screen updates frames periodically.

For a 60Hz display:

```text
60 frames per second
```

That means approximately:

```text
16.67ms per frame
```

Conceptually:

```text
Frame 1
Frame 2
Frame 3
Frame 4
...
```

To create smooth animations, JavaScript updates should ideally align with these visual frames.

---

# 21. Problem With Random Frequent Updates

Example:

```js
setInterval(() => {
  updatePosition();
}, 1);
```

This requests updates every:

```text
1ms
```

But the display might only visually show a frame roughly every:

```text
16.67ms
```

So:

```text
1ms → Update
2ms → Update
3ms → Update
4ms → Update
...
16ms → Browser renders frame
```

Multiple updates may happen before one visible frame.

Some work may be unnecessary.

---

# 22. What is `requestAnimationFrame`?

Example:

```js
requestAnimationFrame(() => {
  updatePosition();
});
```

Mental model:

> **"Browser, run this callback before your next rendering opportunity so I can update the animation for the next frame."**

Simplified:

```text
Browser prepares next frame
        ↓
requestAnimationFrame callback
        ↓
JavaScript updates
        ↓
Browser renders frame 🎨
```

---

# 23. Animation Example

```js
let position = 0;

function animate() {
  position += 5;

  box.style.transform = `translateX(${position}px)`;

  requestAnimationFrame(animate);
}

requestAnimationFrame(animate);
```

Conceptually:

```text
Frame 1
    ↓
rAF callback
    ↓
Position = 5
    ↓
transform updated
    ↓
Browser renders


Frame 2
    ↓
rAF callback
    ↓
Position = 10
    ↓
transform updated
    ↓
Browser renders


Frame 3
    ↓
rAF callback
    ↓
Position = 15
    ↓
transform updated
    ↓
Browser renders
```

The goal is:

```text
One animation update
        ↓
One visual frame
```

---

# 24. Why `requestAnimationFrame` Helps

It coordinates animation updates with the browser's rendering cycle.

```text
requestAnimationFrame
        +
transform / opacity
        ↓
Frame-aligned JavaScript update
        ↓
Often avoids Layout
        ↓
Often avoids Paint
        ↓
Composite efficiently
        ↓
Smooth animation ⚡
```

---

# 25. Important: `requestAnimationFrame` Is Not Magic

This:

```js
requestAnimationFrame(() => {
  heavyCalculation();
});
```

can still cause dropped frames.

Example:

```text
Frame budget ≈ 16.67ms

JavaScript work = 100ms 😬
```

The browser cannot maintain smooth rendering.

Therefore:

> **`requestAnimationFrame` does not make slow code fast.**

It simply:

> **Schedules animation work in coordination with the browser's rendering cycle.**

---

# 26. Complete Frame Mental Model

```text
Browser prepares next frame
        ↓
requestAnimationFrame callback
        ↓
JavaScript updates
        ↓
Style Calculation
        ↓
Layout (if required) 📐
        ↓
Paint (if required) 🎨
        ↓
Composite ⚡
        ↓
Frame displayed 👀
```

---

# 27. Performance Hierarchy for Animations

Generally:

```text
🥇 transform / opacity

Often compositor-friendly
Often avoids Layout
Often avoids Paint
```

```text
🥈 Paint-only changes

No Layout
But pixels need redrawing
```

```text
🥉 Layout-changing changes

Layout/Reflow
    ↓
Paint
    ↓
Composite
```

---

# 28. The Ultimate Mental Model 🔒

When a UI change happens, ask:

### Question 1

```text
Did the size or position change?
```

If yes:

```text
Layout / Reflow may happen 📐
```

### Question 2

```text
Did the visual appearance change?
```

If yes:

```text
Paint / Repaint may happen 🎨
```

### Question 3

```text
Can the already-prepared visual be
efficiently moved, transformed, or blended?
```

If yes:

```text
Compositing may handle the update ⚡
```

---

# 29. Final Interview Summary

> The Critical Rendering Path describes how the browser transforms HTML and CSS into visible pixels. HTML is parsed into the DOM and CSS into the CSSOM. The browser uses this information to determine what needs to be rendered, calculate styles and layout, paint visual pixels, and composite visual layers into the final frame. Layout or reflow calculates element size and position, while paint or repaint draws or redraws pixels when visual appearance changes. Properties such as `transform` and `opacity` are generally preferred for animations because they can often be handled during compositing, avoiding expensive layout and paint work. `requestAnimationFrame` schedules animation updates in coordination with the browser's rendering cycle, helping align JavaScript updates with visual frames.

---

# 30. Ultra-Short Revision 🔥

```text
HTML → DOM

CSS → CSSOM

DOM + CSSOM
      ↓
Render Tree
      ↓
Style Calculation
      ↓
Layout / Reflow 📐
      ↓
Paint 🎨
      ↓
Composite ⚡
      ↓
Pixels 👀
```

```text
Layout
=
Where is it?
How big is it?
```

```text
Paint
=
What does it look like?
Draw pixels.
```

```text
Composite
=
Take already-prepared visuals/layers
and combine/move them into the final frame.
```

```text
transform + opacity
=
Generally compositor-friendly ⚡
```

```text
requestAnimationFrame
=
Run animation update before
the browser's next rendering opportunity.
```

---

# React Component Lifecycle

## 1. What is React Component Lifecycle?

Every React component has a lifecycle.

Simple way to think about it:

```text
Component is created
        ↓
Mounting 👶
        ↓
Component changes
        ↓
Updating 🔄
        ↓
Component is removed
        ↓
Unmounting 💀
```

The three major lifecycle stages are:

```text
1. Mounting
2. Updating
3. Unmounting
```

---

# 2. The Big Mental Model

For a functional component:

```text
MOUNT
=
First Render
+
Commit
+
Effects


UPDATE
=
Re-render
+
Reconciliation
+
Commit
+
Effects


UNMOUNT
=
Cleanup
+
Remove component from React tree
```

---

# 3. Mounting 👶

## What is Mounting?

> **Mounting happens when a component is added to the React tree for the first time.**

Example:

```jsx
function App() {
  return <User />;
}
```

React tree:

```text
App
 │
 └── User
```

When `User` appears for the first time:

```text
User Component
      ↓
Mounted
```

---

# 4. Mounting Flow

Example:

```jsx
function User() {
  console.log("Component Render");

  return <h1>Hello</h1>;
}
```

When the component mounts:

```text
1. Component function executes
        ↓
2. JSX is created
        ↓
3. React enters Render Phase
        ↓
4. React reconciles the UI
        ↓
5. React enters Commit Phase
        ↓
6. Required DOM nodes are created and added
        ↓
7. Browser renders the UI
```

A more complete flow with effects:

```text
Component Function Executes
        ↓
JSX / React Elements Created
        ↓
Render Phase
        ↓
Reconciliation
        ↓
Commit Phase
        ↓
DOM Updated
        ↓
useLayoutEffect runs ⚡
        ↓
Browser Paint 🎨
        ↓
useEffect runs 🌿
```

---

# 5. Mounting Example

```jsx
function User() {
  useLayoutEffect(() => {
    console.log("Layout Effect");

    return () => {
      console.log("Layout Cleanup");
    };
  }, []);

  useEffect(() => {
    console.log("Effect");

    return () => {
      console.log("Effect Cleanup");
    };
  }, []);

  return <h1>Hello</h1>;
}
```

On initial mount:

```text
Component Function Executes
        ↓
JSX Created
        ↓
React Render Phase
        ↓
Reconciliation
        ↓
Commit DOM Changes
        ↓
useLayoutEffect runs
        ↓
Browser Paint
        ↓
useEffect runs
```

---

# 6. Updating 🔄

## What is Updating?

> **Updating happens when React needs to render the component again because the component's inputs or data have changed.**

Common causes:

```text
State changes
Props change
Consumed Context changes
Parent re-render causes the component to render
```

---

# 7. State Update Example

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <>
      <p>{count}</p>

      <button onClick={() => setCount(count + 1)}>Increase</button>
    </>
  );
}
```

Initially:

```text
count = 0
```

User clicks:

```text
setCount(1)
```

React flow:

```text
State Update
      ↓
React schedules update
      ↓
Component function executes again
      ↓
New JSX / React Elements are created
      ↓
Render Phase
      ↓
Reconciliation
      ↓
Compare previous and new UI
      ↓
Commit necessary DOM changes
      ↓
Browser renders updated UI
```

---

# 8. Very Important: Re-render Does NOT Mean DOM Recreation

Suppose:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>Counter</h1>
      <p>{count}</p>
    </div>
  );
}
```

When:

```text
count = 0
```

React creates UI.

Then:

```text
setCount(1)
```

The component function runs again.

React creates a new UI representation.

But React does not necessarily recreate the entire DOM.

React:

```text
Previous UI
      ↓
Compare
      ↓
New UI
      ↓
Find differences
      ↓
Commit only necessary DOM changes
```

Example:

```text
Before

<h1>Counter</h1>
<p>0</p>
```

After:

```text
<h1>Counter</h1>
<p>1</p>
```

React generally updates only:

```text
0 → 1
```

The `<h1>` does not need to be recreated.

---

# 9. Updating Due to Props

Example:

```jsx
function Parent() {
  const [name, setName] = useState("Avinash");

  return <User name={name} />;
}
```

```jsx
function User({ name }) {
  return <h1>{name}</h1>;
}
```

When:

```text
name = "Avinash"
```

changes to:

```text
name = "Rahul"
```

React:

```text
Parent updates
      ↓
New props passed
      ↓
User renders again
      ↓
New UI representation created
      ↓
Reconciliation
      ↓
DOM updated if necessary
```

---

# 10. Updating Due to Context

Example:

```jsx
const ThemeContext = createContext();

function App() {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={theme}>
      <Button />
    </ThemeContext.Provider>
  );
}
```

```jsx
function Button() {
  const theme = useContext(ThemeContext);

  return <button>{theme}</button>;
}
```

When:

```text
light → dark
```

The component consuming that context can update.

---

# 11. Effect Lifecycle During Updates

This is one of the most important lifecycle concepts.

Example:

```jsx
useEffect(() => {
  console.log("Subscribe");

  return () => {
    console.log("Unsubscribe");
  };
}, [userId]);
```

Initial mount:

```text
Render
   ↓
Commit
   ↓
Paint
   ↓
Effect Runs
   ↓
Subscribe
```

Now:

```text
userId changes
```

React needs to replace the old effect with a new effect.

Conceptually:

```text
Previous Effect
       ↓
Cleanup 🧹
       ↓
New Effect
```

Example:

```text
userId = 1

Subscribe to User 1
```

Then:

```text
userId = 2
```

The lifecycle is conceptually:

```text
Cleanup User 1 subscription
        ↓
Run effect with User 2
        ↓
Subscribe to User 2
```

---

# 12. Effect Lifecycle on Update

For an effect like:

```jsx
useEffect(() => {
  doSomething();

  return () => {
    cleanupSomething();
  };
}, [dependency]);
```

When dependency changes:

```text
Component Re-renders
        ↓
React commits UI changes
        ↓
Previous Effect Cleanup
        ↓
New Effect Runs
```

### Mental model

```text
Old Effect
    ↓
Cleanup
    ↓
New Effect
```

This prevents old resources from continuing unnecessarily.

---

# 13. Unmounting 💀

## What is Unmounting?

> **Unmounting happens when a component is removed from the React tree.**

Example:

```jsx
function App() {
  const [showUser, setShowUser] = useState(true);

  return (
    <>
      <button onClick={() => setShowUser(false)}>Remove User</button>

      {showUser && <User />}
    </>
  );
}
```

Initially:

```text
App
 │
 └── User
```

After:

```text
setShowUser(false)
```

React tree becomes:

```text
App
```

`User` has been:

```text
Unmounted
```

---

# 14. Why Cleanup is Important

Suppose:

```jsx
function User() {
  useEffect(() => {
    const intervalId = setInterval(() => {
      console.log("Running");
    }, 1000);

    return () => {
      clearInterval(intervalId);
    };
  }, []);

  return <h1>User</h1>;
}
```

When the component mounts:

```text
Effect Runs
     ↓
Timer Starts
```

When the component unmounts:

```text
Component Removed
     ↓
Cleanup Runs
     ↓
Timer Cleared
```

Without cleanup:

```text
Component Removed ❌
Timer still running 😬
```

This can create unnecessary work and resource leaks.

---

# 15. Common Things That Need Cleanup

Examples:

```text
setInterval
setTimeout
Event Listeners
WebSocket Connections
Subscriptions
Observers
External Library Instances
```

Example:

```jsx
useEffect(() => {
  const handleResize = () => {
    console.log(window.innerWidth);
  };

  window.addEventListener("resize", handleResize);

  return () => {
    window.removeEventListener("resize", handleResize);
  };
}, []);
```

Lifecycle:

```text
Mount
 ↓
Add event listener

Unmount
 ↓
Remove event listener
```

---

# 16. Complete React Lifecycle

```text
                    MOUNT 👶
                       │
                       ▼
             Component Function Runs
                       │
                       ▼
             JSX / React Elements
                       │
                       ▼
                 Render Phase
                       │
                       ▼
               Reconciliation
                       │
                       ▼
                Commit Phase
                       │
                       ▼
                  DOM Updated
                       │
                       ▼
             useLayoutEffect ⚡
                       │
                       ▼
                Browser Paint 🎨
                       │
                       ▼
                 useEffect 🌿
                       │
                       │
                       ▼
                  UPDATE 🔄
                       │
         ┌─────────────┼─────────────┐
         │             │             │
         ▼             ▼             ▼
       State         Props         Context
       Change        Change         Change
         │             │             │
         └─────────────┼─────────────┘
                       │
                       ▼
             Component Function Runs
                       │
                       ▼
                 New JSX
                       │
                       ▼
                 Render Phase
                       │
                       ▼
               Reconciliation
                       │
                       ▼
                Commit Changes
                       │
                       ▼
          Previous Effect Cleanup*
                       │
                       ▼
                New Effects Run*
                       │
                       ▼
                 UPDATE AGAIN
                       │
                       ▼
                 UNMOUNT 💀
                       │
                       ▼
                 Cleanup 🧹
                       │
                       ▼
            Component Removed
```

`*` Cleanup and effect re-execution depend on the dependency array and whether dependencies changed.

---

# 17. Mount vs Update vs Unmount

| Lifecycle Stage | Meaning                                                 |
| --------------- | ------------------------------------------------------- |
| Mounting        | Component enters the React tree for the first time      |
| Updating        | Component renders again because relevant inputs changed |
| Unmounting      | Component is removed from the React tree                |

---

# 18. Lifecycle Trigger Summary

## Mounting

```text
Component appears for first time
```

Example:

```jsx
<User />
```

---

## Updating

Possible triggers:

```text
State changes
Props change
Context value changes
Parent causes component to render
```

---

## Unmounting

Examples:

```jsx
{
  show && <User />;
}
```

When:

```text
show = true → false
```

Or when:

```text
Route changes
Conditional rendering removes component
Parent component unmounts
```

---

# 19. Functional Components and Lifecycle

Class components have explicit lifecycle methods such as:

```text
componentDidMount
componentDidUpdate
componentWillUnmount
```

Functional components do not use these lifecycle methods.

Instead, lifecycle behavior is handled using:

```text
Component Rendering
+
Hooks
+
Effect Cleanup
```

For example:

```jsx
useEffect(() => {
  // Run after mount/update

  return () => {
    // Cleanup
  };
}, []);
```

The dependency array determines when the effect runs again.

---

# 20. Final Mental Model 🔒

Do not think:

```text
Mount
     ↓
React Magic
     ↓
Update
     ↓
React Magic
     ↓
Unmount
```

Think:

```text
MOUNT
=
First Render
+
Commit
+
Effects
```

```text
UPDATE
=
Re-render
+
Reconciliation
+
Commit
+
Effect lifecycle
```

```text
UNMOUNT
=
Cleanup
+
Remove component
```

---

# 21. Interview Answer 🎯

> A React component has three major lifecycle stages: mounting, updating, and unmounting. Mounting occurs when a component is added to the React tree for the first time. Updating occurs when relevant inputs such as state, props, or consumed context change and React renders the component again, reconciles the new UI with the previous UI, and commits the required changes. Unmounting occurs when the component is removed from the React tree, at which point cleanup functions are used to release resources such as timers, subscriptions, event listeners, and connections.

---

# 22. Ultra-Short Revision

```text
MOUNT 👶

Component first time appears
        ↓
Render
        ↓
Commit
        ↓
DOM Update
        ↓
useLayoutEffect
        ↓
Paint
        ↓
useEffect
```

```text
UPDATE 🔄

State / Props / Context changes
        ↓
Re-render
        ↓
Reconciliation
        ↓
Commit necessary changes
        ↓
Effect Cleanup if required
        ↓
New Effect
```

```text
UNMOUNT 💀

Component removed from React tree
        ↓
Effect Cleanup
        ↓
Resources released
```

# Golden Rule 🔥

> **A component re-render means the component function runs again. It does not mean the entire DOM is recreated. React reconciles the previous and new UI and commits only the required DOM changes.**

---

# React State Updates — Complete Mental Model

## Session Goal

Understand how React state actually updates:

```text
State Snapshot
    ↓
setState()
    ↓
Update Queue
    ↓
Batching
    ↓
Process Updates
    ↓
Calculate New State
    ↓
Re-render
    ↓
New State Snapshot
```

---

# 1. State is a Snapshot 📸

Consider:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    console.log(count);
    setCount(count + 1);
    console.log(count);
  }

  return <button onClick={handleClick}>{count}</button>;
}
```

Initial render:

```text
Render #1

count = 0
```

When `handleClick` runs:

```text
Before setCount → 0
After setCount  → 0
```

Why?

Because the `count` variable belongs to the current component render.

Calling:

```js
setCount(...)
```

does not mutate:

```js
count;
```

inside the currently executing render.

Instead, React schedules a new state update.

---

## Mental Model

Think of every render as a photograph.

```text
Render #1 📸

count = 0
```

Everything created during this render uses that snapshot.

Even if:

```js
setCount(1);
```

is called, the currently running event handler still belongs to:

```text
Render #1

count = 0
```

After React processes the update:

```text
Render #2 📸

count = 1
```

The new render receives a new state snapshot.

---

# 2. `setState` Does Not Immediately Change the Current Variable

This mental model is wrong:

```text
setCount(1)
    ↓
count immediately becomes 1
```

Correct mental model:

```text
setCount(1)
    ↓
React receives an update request
    ↓
Current event handler continues
    ↓
React processes update
    ↓
Component re-renders
    ↓
New render receives updated count
```

Therefore:

```js
setCount(count + 1);

console.log(count);
```

can still log the old value.

---

# 3. Direct State Updates

Example:

```jsx
function handleClick() {
  setCount(count + 1);
  setCount(count + 1);
  setCount(count + 1);
}
```

Suppose the current render snapshot is:

```text
count = 0
```

JavaScript immediately evaluates every expression.

Therefore:

```js
setCount(count + 1);
```

becomes:

```js
setCount(0 + 1);
```

which becomes:

```js
setCount(1);
```

All three updates become:

```text
Set count to 1
Set count to 1
Set count to 1
```

Conceptually:

```text
Update Queue

Set → 1
Set → 1
Set → 1
```

React processes them:

```text
Initial state = 0

Set 1 → 1
Set 1 → 1
Set 1 → 1
```

Final state:

```text
count = 1
```

---

# 4. Why Does This Happen?

Because the `count` variable is a snapshot of the current render.

During the entire event handler:

```text
Current Render

count = 0
```

It does not become:

```text
0 → 1 → 2 → 3
```

inside the current component execution.

Therefore:

```js
setCount(count + 1);
setCount(count + 1);
setCount(count + 1);
```

is effectively calculated using:

```text
0 + 1
0 + 1
0 + 1
```

Result:

```text
Set 1
Set 1
Set 1
```

Final state:

```text
1
```

---

# 5. Functional Updates 🔥

When the next state depends on the previous state, use:

```js
setCount((previous) => previous + 1);
```

Common shorthand:

```js
setCount((c) => c + 1);
```

Example:

```js
setCount((c) => c + 1);
setCount((c) => c + 1);
setCount((c) => c + 1);
```

Here:

```js
(c) => c + 1;
```

is a JavaScript function.

Conceptually:

```js
function updater(c) {
  return c + 1;
}
```

React receives the updater function instead of a pre-calculated value.

---

# 6. Why Functional Updates Give the Expected Result

The important difference is when calculation happens.

## Direct Update

```js
setCount(count + 1);
```

JavaScript calculates the value immediately.

```text
Current snapshot

count = 0
    ↓
0 + 1
    ↓
1
    ↓
React receives: Set 1
```

---

## Functional Update

```js
setCount((c) => c + 1);
```

React receives a function.

Conceptually:

```text
React receives:

"Take the current calculated state and add 1"
```

React processes the updater functions sequentially.

```text
Initial state = 0

Updater 1:
0 → 1

Updater 2:
1 → 2

Updater 3:
2 → 3
```

Final state:

```text
count = 3
```

---

# 7. Important: What Does `c` Refer To?

In:

```js
setCount((c) => c + 1);
```

`c` is not the component's `count` variable.

The current component render may still have:

```text
count = 0
```

React conceptually processes the queue separately.

```text
Current component render:

count = 0
```

Meanwhile:

```text
React Update Queue Processing:

0 → 1 → 2 → 3
```

React passes the latest calculated state into each updater.

Finally:

```text
React re-renders the component
```

The new render receives:

```text
count = 3
```

---

# 8. Direct Updates vs Functional Updates

## Direct Value Update

```js
setCount(count + 1);
```

Meaning:

> Calculate the next value now using the current render's state snapshot.

Example:

```text
count = 0

0 + 1 = 1
```

React receives:

```text
Set → 1
```

---

## Functional Update

```js
setCount((previous) => previous + 1);
```

Meaning:

> React, when processing this update, give me the latest calculated state and I will calculate the next state from it.

Example:

```text
Current calculated state
        ↓
previous
        ↓
previous + 1
        ↓
Next calculated state
```

---

# 9. Update Queue 📦

Multiple calls to a state setter conceptually create updates that React processes in order.

Example:

```js
setCount(count + 1);
setCount((c) => c + 1);
setCount((c) => c + 1);
```

Suppose:

```text
count = 0
```

Conceptual queue:

```text
Set → 1
Updater → c => c + 1
Updater → c => c + 1
```

Processing:

```text
Initial = 0

Set 1
    ↓
1

+1
    ↓
2

+1
    ↓
3
```

Final state:

```text
3
```

The order of updates matters.

---

# 10. Batching 📦

React can group multiple state updates together.

Example:

```js
function handleClick() {
  setCount((c) => c + 1);
  setName("Avinash");
  setLoading(true);
}
```

Conceptually:

```text
Event Handler Starts
        ↓
Update count
Update name
Update loading
        ↓
React batches updates
        ↓
Processes updates
        ↓
Re-render with new state
```

Instead of rendering after every individual update, React can group them to avoid unnecessary intermediate renders.

---

# 11. Modern React Automatic Batching

In modern React applications using `createRoot`, React can batch updates in more situations, including common async callbacks.

Conceptually:

```text
Multiple Updates
       ↓
Batch
       ↓
Process Together
       ↓
One Resulting Render
```

The key idea is:

> Calling `setState` multiple times does not automatically mean React performs one separate render for every call.

---

# 12. Complete Example

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);

    setCount((c) => c + 1);
    setCount((c) => c + 1);
    setCount((c) => c + 1);
    setCount((c) => c + 1);
  }

  return <button onClick={handleClick}>{count}</button>;
}
```

Current render:

```text
count = 0
```

The first three updates become:

```text
Set 1
Set 1
Set 1
```

Then four functional updates are queued:

```text
+1
+1
+1
+1
```

React processes them in order:

```text
Initial State = 0

Set 1 → 1
Set 1 → 1
Set 1 → 1

+1 → 2
+1 → 3
+1 → 4
+1 → 5
```

Final state:

```text
count = 5
```

React then performs a new render:

```text
New Render

count = 5
```

---

# 13. The Complete State Update Flow 🔥

```text
CURRENT RENDER

count = 0
       │
       ▼
User Event
       │
       ▼
Event Handler Runs
       │
       ├── setCount(...)
       ├── setCount(...)
       └── setCount(...)
       │
       ▼
Updates are queued
       │
       ▼
React batches/processes updates
       │
       ▼
Next State Calculated
       │
       ▼
Component Re-renders
       │
       ▼
NEW STATE SNAPSHOT

count = updated value
```

---

# 14. Golden Rules 🔒

## Rule 1

State belongs to a render snapshot.

```text
Current render = current snapshot
```

---

## Rule 2

`setState()` does not mutate the state variable in the currently executing render.

---

## Rule 3

This:

```js
setCount(count + 1);
```

calculates the value immediately using the current render snapshot.

---

## Rule 4

This:

```js
setCount((previous) => previous + 1);
```

passes an updater function to React.

React executes that function while processing the update queue.

---

## Rule 5

When the next state depends on previous state, prefer:

```js
setCount((previous) => previous + 1);
```

---

# Final Mental Model 🧠

```text
CURRENT COMPONENT RENDER

count = 0

count does not mutate
during the current handler

        │
        ▼

STATE UPDATE QUEUE

0
↓
Functional updater → 1
↓
Functional updater → 2
↓
Functional updater → 3

        │
        ▼

NEW COMPONENT RENDER

count = 3
```

# Interview Answer

> React state behaves as a snapshot for a particular render. Calling a state setter does not mutate the state variable in the currently executing render. Instead, React queues the update and calculates the next state before performing a new render. Direct updates calculate values using the current render snapshot, while functional updates provide an updater function that React executes using the latest calculated state. This makes functional updates useful when the next state depends on the previous state.

---

# React Internals — Quick Revision Notes

---

# SESSION 1 — State as Snapshot, Update Queue & Functional Updates

## 1. State is a Snapshot 📸

Each component render gets its own snapshot of state.

```jsx
const [count, setCount] = useState(0);
```

```text
Render #1 → count = 0
```

Calling:

```js
setCount(...)
```

does **not mutate `count` in the currently running render**.

Instead:

```text
setState()
   ↓
Update queued
   ↓
React calculates next state
   ↓
Component re-renders
   ↓
New state snapshot
```

---

## 2. Direct Updates

```js
setCount(count + 1);
setCount(count + 1);
setCount(count + 1);
```

If current snapshot is:

```text
count = 0
```

JavaScript immediately calculates:

```text
0 + 1 = 1
0 + 1 = 1
0 + 1 = 1
```

So React receives:

```text
Set → 1
Set → 1
Set → 1
```

Final result:

```text
count = 1
```

---

## 3. Functional Updates 🔥

```js
setCount((c) => c + 1);
setCount((c) => c + 1);
setCount((c) => c + 1);
```

Here we give React an **updater function**, not a calculated value.

React processes them sequentially:

```text
0
↓
1
↓
2
↓
3
```

Each updater receives the **latest calculated state**.

---

## 4. Golden Difference

```text
setCount(count + 1)
        ↓
Calculate NOW
using current render snapshot


setCount(c => c + 1)
        ↓
Give React a function
        ↓
React calculates LATER
using latest calculated state
```

---

## 5. Batching

Multiple updates can be grouped by React:

```text
Multiple setState()
       ↓
Batch updates
       ↓
Process update queue
       ↓
Calculate final state
       ↓
Re-render
```

---

### 🔒 Session 1 Mental Model

```text
CURRENT RENDER
count = 0
     ↓
setState()
     ↓
UPDATE QUEUE
     ↓
CALCULATE NEXT STATE
     ↓
NEW RENDER
count = updated value
```

---

# SESSION 2 — When and Why Components Re-render

## 1. Re-render Meaning

```text
Re-render
=
Component function executes again
```

It does **NOT automatically mean DOM update**.

---

## 2. Main Re-render Triggers

A component can re-render when:

```text
1. Its own state changes
2. Its parent re-renders
3. Its props change
4. Context it consumes changes
```

---

## 3. Parent and Child

By default:

```text
Parent re-renders
       ↓
React processes Child
       ↓
Child may execute again
```

But:

```text
Child component execution
≠
Child DOM update
```

---

## 4. Component Re-render vs DOM Update

```text
Component function executes
        ↓
New React Elements / UI description
        ↓
React uses Fiber internally
        ↓
Reconciliation
        ↓
Compare old vs new output
        ↓
DOM changes required?
     ↙             ↘
   YES              NO
    ↓                ↓
DOM Update       No DOM mutation
```

---

## 5. Important Distinction 🔥

```text
State Update
    ≠
Component Re-render
    ≠
DOM Update
    ≠
Browser Paint
```

These are four different things.

---

## 6. Fiber vs React Elements

### React Elements

```text
Description of what UI should look like.
```

### Fiber

```text
React's internal data structure used to track
components, state, relationships and work.
```

---

### 🔒 Session 2 Mental Model

```text
STATE / PROPS / PARENT / CONTEXT
                ↓
React schedules work
                ↓
COMPONENT FUNCTION EXECUTES
                ↓
NEW UI DESCRIPTION
                ↓
RECONCILIATION
                ↓
DOM UPDATE ONLY IF REQUIRED
```

---

# 🎯 Most Important Interview Line

> **A React re-render means React executes the component again to calculate the next UI. React then reconciles the new output with the previous output and commits only the necessary changes to the DOM. Therefore, a component re-render does not necessarily mean a DOM update or browser repaint.**

---

# React Internals — Session 4

# React.memo, useMemo & useCallback

## 🎯 Session Motto

> **Understand unnecessary rendering and calculations, and know exactly where React.memo, useMemo, and useCallback fit into React's rendering process.**

These are **performance optimizations**, not features that should be used everywhere.

---

# 1. The Problem

When a Parent component re-renders:

```text
Parent State Update
        ↓
Parent Component Executes Again
        ↓
New React Elements / UI Description
        ↓
React Processes Child Components
        ↓
Children may also execute again
```

Even if a Child's output does not change:

```text
Child Function Executes
        ↓
Reconciliation
        ↓
No DOM Change
```

The DOM update may be avoided, but React still spent work executing the Child and processing its subtree.

This is where memoization can help.

---

# 2. React.memo

## Purpose

`React.memo` helps React skip executing a component when its props have not changed.

```jsx
const Child = React.memo(function Child({ name }) {
  return <h1>{name}</h1>;
});
```

---

## Without React.memo

```text
Parent Re-render
      ↓
Reconciliation reaches Child
      ↓
Child() Executes
      ↓
New Child UI Description
      ↓
Reconcile Child Subtree
      ↓
Commit DOM Changes if required
```

Even when props remain unchanged.

---

## With React.memo

```text
Parent Re-render
      ↓
Reconciliation reaches Memoized Child
      ↓
Compare Previous Props vs New Props
      ↓
Props Same?
      │
  ┌───┴────┐
  │        │
 YES       NO
  │         │
  ↓         ↓
Bailout    Execute Child()
  │
  ↓
Reuse Previous Work
```

### Important

React.memo comparison happens **before executing the memoized Child component**.

---

# 3. React.memo does NOT mean "No Re-render Ever"

A component can update because of:

```text
1. Parent renders
2. Props change
3. Own State changes
4. Consumed Context changes
```

`React.memo` mainly provides a bailout when React is processing the component and:

```text
Props are unchanged
```

It cannot prevent updates caused by:

```text
Own State Update
Context Update
```

---

# 4. React.memo and Context 🔥

```jsx
const Child = React.memo(function Child() {
  const theme = useContext(ThemeContext);

  return <div>{theme}</div>;
});
```

If:

```text
ThemeContext:

light → dark
```

Then:

```text
Context Update
      ↓
Child consumes Context
      ↓
Child Updates
```

Even if all props are unchanged.

### Why?

Because Context is also an input to the component.

React cannot skip the component because otherwise the UI could show stale data.

---

# 5. Default Props Comparison

`React.memo` performs a shallow comparison of props by default.

Primitives:

```jsx
<Child name="Avinash" age={28} />
```

```text
"Avinash" → same value
28        → same value
```

Memoization can bail out.

---

## Objects can break memoization

```jsx
<Child user={{ name: "Avinash" }} />
```

Every Parent render creates:

```text
Object A !== Object B
```

Therefore:

```text
React.memo
      ↓
Props considered changed
      ↓
Child executes
```

---

## Functions can break memoization

```jsx
<Child onClick={() => console.log("Hello")} />
```

Every render creates a new function reference:

```text
Function A !== Function B
```

Therefore:

```text
React.memo
      ↓
Props changed
      ↓
Child executes
```

This is where `useCallback` becomes useful.

---

# 6. useCallback

## Purpose

`useCallback` keeps a stable function reference until dependencies change.

```jsx
const handleClick = useCallback(() => {
  console.log("Hello");
}, []);
```

---

## Internal Mental Model

```text
Component Re-renders
       ↓
Compare Dependencies
       ↓
Dependencies Changed?
     ↙             ↘
   NO               YES
   ↓                 ↓
Return Previous      Return New
Function Reference   Function Reference
```

### Important

`useCallback` does NOT:

```text
❌ Prevent component re-render
❌ Automatically execute the function
```

It only:

```text
✅ Preserves the function reference
```

---

## Dependency Change

```jsx
const handleClick = useCallback(() => {
  console.log(count);
}, [count]);
```

When:

```text
count: 0 → 1
```

The dependency changes.

React returns a new callback function reference because the new function must use the latest `count` from the latest render.

---

# 7. React.memo + useCallback 🔥

```jsx
const Child = React.memo(function Child({ onClick }) {
  return <button onClick={onClick}>Click</button>;
});

function Parent() {
  const handleClick = useCallback(() => {
    console.log("Hello");
  }, []);

  return <Child onClick={handleClick} />;
}
```

```text
Parent Re-render
      ↓
useCallback returns same function reference
      ↓
React.memo compares props
      ↓
Same props
      ↓
Child can bailout
```

This is the common relationship:

```text
useCallback
      ↓
Stable Function Reference
      ↓
React.memo
      ↓
Stable Props
      ↓
Child Render Bailout Possible
```

---

# 8. useMemo

## Purpose

`useMemo` memoizes a **calculated value**.

```jsx
const sortedProducts = useMemo(() => {
  return expensiveSort(products);
}, [products]);
```

Without it:

```text
Component Re-render
      ↓
Expensive Calculation Runs Again
```

With `useMemo`:

```text
Component Re-render
      ↓
Compare Dependencies
      ↓
Dependencies Changed?
     ↙             ↘
   NO               YES
   ↓                 ↓
Return Cached       Recalculate
Value               New Value
```

---

# 9. Difference Between All Three

| Tool          | Memoizes                 | Main Purpose                         |
| ------------- | ------------------------ | ------------------------------------ |
| `React.memo`  | Component rendering/work | Skip unnecessary component rendering |
| `useMemo`     | Calculated value         | Avoid unnecessary recalculation      |
| `useCallback` | Function reference       | Preserve function identity           |

---

# 10. Why Excessive React.memo Can Be Bad

## 1. Props Comparison Cost

React has to compare props.

For a tiny component:

```jsx
function Label({ text }) {
  return <span>{text}</span>;
}
```

The comparison and memoization overhead may not be worth more than simply rendering the component.

---

## 2. Props Change Frequently

```text
Compare Props
     ↓
Changed
     ↓
Render Anyway
```

Now you pay:

```text
Props Comparison Cost
+
Rendering Cost
```

with little or no benefit.

---

## 3. Objects and Functions May Constantly Change

```text
New Object Reference
New Function Reference
        ↓
Memoization Bailout Fails
```

---

## 4. Code Complexity

Excessive optimization can create:

```text
React.memo
useMemo
useCallback
Dependency Arrays
Reference Bugs
```

Sometimes the optimization is more complex than the original performance problem.

---

# 11. When Should We Use These Optimizations?

Think like this:

```text
Is there an actual performance problem?
        ↓
Does the component render frequently?
        ↓
Is the component expensive to render?
        ↓
Are its props usually unchanged?
        ↓
Will stable references allow bailouts?
        ↓
YES → Consider memoization
```

---

# 🔥 Golden Architecture

```text
Parent State Update
        ↓
Parent Re-renders
        │
        ├── Expensive Calculation?
        │       ↓
        │    useMemo
        │
        └── Memoized Child?
                ↓
          React.memo checks props
                ↓
          Are function props stable?
                ↓
            useCallback
                ↓
          Same Props?
           ↙        ↘
         YES        NO
          ↓          ↓
       Bailout    Child Executes
```

---

# 🔒 Final Mental Model

> **React.memo optimizes component rendering. useMemo optimizes expensive value calculations. useCallback optimizes function references.**

The goal is not:

> "Prevent every re-render."

The goal is:

> **Avoid meaningful unnecessary work when the saved work is greater than the cost and complexity of memoization.**

---

# 🎯 Interview Answer

> React.memo performs a props-based optimization that can bail out before a component executes when its props have not changed. useMemo memoizes the result of a calculation, while useCallback memoizes a function reference. These optimizations should be used selectively because dependency checks, memory/bookkeeping, unstable references, and additional code complexity can outweigh their benefits.

---

# React Fundamentals — Session 5

# Performance Architecture, Context and Debugging Mindset

---

# 🎯 Session Goal

> **React performance optimization ka matlab har jagah `React.memo`, `useMemo`, aur `useCallback` lagana nahi hai.**

The real goal is:

```text
Avoid unnecessary work
        ↓
Before
Trying to optimize unnecessary work
```

A good React architecture naturally reduces unnecessary rendering.

---

# 1. State Placement is a Performance Decision

State update causes the component owning that state to re-render.

Example:

```jsx
function App() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      <Header />
      <ProductList />
      <Dashboard />

      <button onClick={() => setIsOpen(true)}>Open Modal</button>

      {isOpen && <Modal />}
    </>
  );
}
```

When:

```text
setIsOpen(true)
```

happens:

```text
App re-renders
   ↓
React processes its rendering output
   ↓
Header
ProductList
Dashboard
Modal
can participate in rendering work
```

Even though only the Modal state changed.

The DOM does not necessarily update for every component, but React work may still happen.

---

# 2. State Colocation

Keep state as close as possible to where it is actually required.

Instead of:

```text
App
│
├── Header
├── ProductList
├── Dashboard
└── Modal State
```

Prefer:

```text
App
│
├── Header
├── ProductList
├── Dashboard
└── ModalController
       │
       └── Modal State
```

Example:

```jsx
function App() {
  return (
    <>
      <Header />
      <ProductList />
      <Dashboard />
      <ModalController />
    </>
  );
}

function ModalController() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      <button onClick={() => setIsOpen(true)}>Open Modal</button>

      {isOpen && <Modal />}
    </>
  );
}
```

Now:

```text
Modal State Update
       ↓
ModalController re-renders
```

Instead of making the entire `App` the owner of that update.

---

# 🔒 Golden Rule

> **Keep state as low as possible, but as high as necessary.**

This means:

```text
Don't keep everything globally ❌

Don't duplicate state everywhere ❌

Keep state at the lowest common owner
of the components that need it ✅
```

---

# 3. State Sharing Decision Tree

## Case 1 — Only one component needs the state

```text
Component
   ↓
Local State
   ↓
useState
```

Example:

```jsx
function SearchInput() {
  const [isFocused, setIsFocused] = useState(false);
}
```

No Context or Redux required.

---

## Case 2 — Multiple nearby components need the state

Lift state to their lowest common parent.

```text
        Dashboard
        /       \
   Filters    ProductList
```

Both need:

```text
selectedCategory
```

So:

```text
Dashboard
│
├── selectedCategory State
│
├── Filters
└── ProductList
```

Pass data through props.

No global state is necessary.

---

## Case 3 — Multiple distant components need shared state

Example:

```text
App
│
├── Header
│     └── CartCount
│
├── ProductPage
│     └── AddToCart
│
└── Checkout
```

Now shared state may be appropriate:

```text
Context
Redux
Zustand
Other State Management Solutions
```

---

# Final State Placement Model

```text
Needed by one component?
        ↓
Local State

Needed by nearby components?
        ↓
Lift State Up

Needed by distant components?
        ↓
Context / Shared State

Large / complex / frequently changing shared state?
        ↓
Consider dedicated State Management
```

---

# 4. Component Composition as a Performance Optimization

Consider:

```jsx
function ScrollTracker() {
  const [scrollY, setScrollY] = useState(0);

  return (
    <>
      <HeavyDashboard />
      <Sidebar />
      <Analytics />
    </>
  );
}
```

When:

```text
scrollY updates
```

Then:

```text
ScrollTracker re-renders
       ↓
<HeavyDashboard />
<Sidebar />
<Analytics />
are created again in its render output
       ↓
React processes/reconciles them
       ↓
They may execute again
```

---

## Alternative: Pass expensive subtree as children

```jsx
function App() {
  return (
    <ScrollTracker>
      <HeavyDashboard />
      <Sidebar />
      <Analytics />
    </ScrollTracker>
  );
}
```

```jsx
function ScrollTracker({ children }) {
  const [scrollY, setScrollY] = useState(0);

  return (
    <>
      <p>{scrollY}</p>
      {children}
    </>
  );
}
```

Here:

```text
App creates the children

HeavyDashboard
Sidebar
Analytics

        ↓

Passes them as

props.children

        ↓

ScrollTracker
```

When only `ScrollTracker` state updates:

```text
ScrollTracker re-renders
        ↓
App does NOT re-render
        ↓
Children were not recreated by App
        ↓
Same React Element objects can be reused
        ↓
The child subtree is not automatically forced to execute again
```

---

# Important Distinction

```text
Visually nested
        ≠
Created by the currently re-rendering component
```

This:

```jsx
function ScrollTracker() {
  return <HeavyDashboard />;
}
```

means `ScrollTracker` creates:

```text
<HeavyDashboard />
```

during every render.

But:

```jsx
<App>
  <ScrollTracker>
    <HeavyDashboard />
  </ScrollTracker>
</App>
```

means the outer component creates the React Element and passes it as data.

---

# Component vs React Element

The component:

```js
HeavyDashboard;
```

is the component function.

The JSX:

```jsx
<HeavyDashboard />
```

creates a React Element object.

Conceptually:

```text
Component Function

HeavyDashboard
       ↓

JSX

<HeavyDashboard />
       ↓

React Element Object
```

When passed as children:

```text
React Element Object
        ↓
props.children
```

If the wrapper updates but the parent does not:

```text
Wrapper State Update
        ↓
Wrapper re-renders
        ↓
Parent does not re-render
        ↓
Children React Elements are not recreated
        ↓
React can reuse the subtree
```

---

# 🔒 Composition Principle

> **Instead of memoizing expensive components immediately, sometimes restructure component ownership so frequently changing state does not unnecessarily recreate expensive subtrees.**

Good architecture can remove work instead of caching work.

---

# 5. Context Performance

Context is useful for sharing data across distant parts of the component tree.

Example:

```jsx
const AppContext = createContext();

<AppContext.Provider
  value={{
    user,
    theme,
    cart
  }}
>
```

Consumers:

```jsx
function Navbar() {
  const { user } = useContext(AppContext);
}
```

```jsx
function ThemeButton() {
  const { theme } = useContext(AppContext);
}
```

```jsx
function Cart() {
  const { cart } = useContext(AppContext);
}
```

---

# The Context Problem

Suppose:

```text
cart changes
```

Provider value changes from:

```text
Object A
{
  user,
  theme,
  cart: oldCart
}
```

to:

```text
Object B
{
  user,
  theme,
  cart: newCart
}
```

Even though:

```text
user → unchanged
theme → unchanged
```

the Context value object has changed.

```text
Object A !== Object B
```

Therefore:

```text
AppContext changed
       ↓
Context consumers are notified
       ↓
Navbar may re-render
ThemeButton may re-render
Cart may re-render
```

---

# Why?

Because:

```jsx
const { user } = useContext(AppContext);
```

does NOT mean:

```text
Subscribe only to user
```

It means:

```text
Subscribe to AppContext's provided value
```

React does not automatically perform property-level subscriptions for a normal Context object.

---

# 6. Split Contexts

Instead of:

```text
AppContext

├── user
├── theme
└── cart
```

Prefer:

```text
UserContext
ThemeContext
CartContext
```

Now:

```text
Cart changes
     ↓
CartContext changes
     ↓
Only CartContext consumers update
```

While:

```text
UserContext consumers
ThemeContext consumers
```

are unaffected by that Context update.

---

# 7. Context Value Stability

This:

```jsx
<AppContext.Provider
  value={{
    user,
    login,
    logout
  }}
>
```

creates a new object whenever the Provider component renders.

Potentially:

```text
Render 1 → Object A
Render 2 → Object B

A !== B
```

Even if the actual values inside are unchanged.

We can stabilize the Provider value when appropriate:

```jsx
const value = useMemo(() => {
  return {
    user,
    login,
    logout,
  };
}, [user, login, logout]);
```

Then:

```text
Dependencies unchanged
        ↓
Same value reference
        ↓
Context value remains stable
        ↓
Avoid unnecessary Context propagation
```

---

# 8. React.memo Cannot Block Context Updates

Example:

```jsx
const Navbar = React.memo(function Navbar() {
  const { user } = useContext(AppContext);

  return <div>{user.name}</div>;
});
```

If the consumed Context changes:

```text
Context Update
       ↓
Navbar receives Context-driven update
       ↓
React.memo does not block it
```

Because:

```text
React.memo
      ↓
Props-based bailout

Context
      ↓
Independent update source
```

Similarly:

```text
Own State Update
```

can also cause a component to update despite `React.memo`.

---

# 🔒 Context Design Rule

Design Context based on:

```text
1. Data Domain
2. Who consumes it
3. Update Frequency
```

Ask:

```text
Is this state globally/shared required?

Who needs it?

How frequently does it change?
```

Example:

```text
Theme → Rare updates
Auth → Usually low frequency
Locale → Rare updates
Cart → Moderate updates
Mouse position → High-frequency updates
```

Do not automatically put everything into one giant global Context.

---

# Final Context Mental Model

> **Context consumers subscribe to the Context value. When that value changes, its consumers may update. Therefore Context boundaries should reflect meaningful data domains and update patterns.**

---

# 9. React Performance Debugging Mindset

Suppose:

```text
User says:

"The application is slow."
```

Do NOT immediately do:

```text
React.memo everywhere ❌

useMemo everywhere ❌

useCallback everywhere ❌
```

Instead:

```text
Slow UI
   ↓
1. Measure
   ↓
2. Identify the bottleneck
   ↓
3. Understand why it happens
   ↓
4. Fix the root cause
   ↓
5. Measure again
```

---

# 10. Slow UI Can Have Multiple Causes

```text
Slow UI
│
├── Too many React renders
│
├── Expensive JavaScript calculations
│
├── Too many DOM nodes
│
├── Layout/Reflow work
│
├── Paint/Repaint work
│
├── Network/API latency
│
└── Large JavaScript bundle
```

---

# 🔥 Important Rule

> **Every slow UI problem is not a React rendering problem.**

`React.memo` cannot fix:

```text
Slow API ❌
Large bundle ❌
Layout thrashing ❌
Too many DOM nodes ❌
Expensive painting ❌
```

First identify the real bottleneck.

---

# 11. Example — Too Many React Renders

```jsx
function SearchPage() {
  const [query, setQuery] = useState("");

  return (
    <>
      <SearchInput query={query} setQuery={setQuery} />

      <HugeProductList products={products} />
    </>
  );
}
```

Every keystroke:

```text
query update
      ↓
SearchPage re-renders
      ↓
HugeProductList may participate in rendering work
```

Ask:

```text
Does HugeProductList actually need query?
```

If no, restructure state ownership.

```jsx
function SearchPage() {
  return (
    <>
      <SearchInput />
      <HugeProductList products={products} />
    </>
  );
}
```

Now:

```text
Typing
   ↓
SearchInput state updates
   ↓
SearchInput re-renders
```

The expensive list is outside that state update boundary.

---

# 12. Example — Expensive Calculation

```jsx
const filteredProducts = products.filter(...);
const sortedProducts = filteredProducts.sort(...);
```

If this calculation is expensive:

```text
Component Render
      ↓
Calculation executes
```

If the component frequently renders without the relevant data changing:

```jsx
const sortedProducts = useMemo(() => {
  return products
    .filter(...)
    .sort(...);
}, [products]);
```

Then:

```text
Render
   ↓
Dependencies changed?
   │
 ┌─┴──────┐
 │        │
NO       YES
 │         │
 ↓         ↓
Reuse     Calculate
Value     Again
```

But use `useMemo` only when the calculation cost justifies it.

---

# 13. Example — Too Many DOM Nodes

Suppose:

```text
10,000 products
```

and all are rendered:

```text
10,000 DOM elements
```

The problem may be the browser itself:

```text
Layout
Paint
Memory
```

Solution:

```text
Virtualization
```

Instead of:

```text
10,000 DOM rows
```

render only:

```text
Visible rows
≈ 20–50 DOM elements
```

Example conceptually:

```text
10,000 items in data
         ↓
Viewport only shows 20
         ↓
Render only visible 20
```

---

# 14. Example — Browser Rendering Problem

Animating:

```css
top: 100px;
left: 200px;
```

may trigger more expensive browser rendering work.

Using:

```css
transform: translateX(200px);
```

often allows the browser to handle the change more efficiently through compositing.

Again:

```text
React.memo
```

cannot solve a browser rendering bottleneck.

---

# 15. Example — Network Problem

Suppose:

```text
Click
  ↓
Loading for 3 seconds
```

React might be completely fine.

Actual bottleneck:

```text
API takes 3 seconds
```

Potential solutions:

```text
Caching
Prefetching
Pagination
Backend Optimization
Database Optimization
CDN
```

Not:

```jsx
useCallback(...)
```

😂

---

# 16. Complete Performance Investigation Model

```text
                     SLOW UI
                        │
          ┌─────────────┼─────────────┐
          │             │             │
        React        Browser        Network
          │             │             │
     Render Work      Layout        API
     JS Work          Paint         Backend
     Reconciliation   Composite     Cache
          │
          ↓
      Measure First
```

---

# 17. Senior Engineer Performance Thinking

Do NOT ask:

> Which optimization hook should I use?

Ask:

> What work is expensive?

Then:

> Why is this work happening?

Then:

> Can I eliminate this work instead of memoizing it?

This is the difference between:

```text
API-driven optimization
```

and:

```text
Architecture-driven optimization
```

---

# 🔥 Final Performance Hierarchy

When optimizing a React application:

```text
1. Correct State Placement
        ↓
2. Good Component Composition
        ↓
3. Correct Context Boundaries
        ↓
4. Reduce DOM Work
        ↓
5. Optimize Expensive Calculations
        ↓
6. Memoize Selectively
        ↓
7. Measure Before and After
```

---

# 🧠 Complete Session 5 Summary

```text
React Performance

State Placement
      ↓
Controls render blast radius

Component Composition
      ↓
Can eliminate unnecessary subtree work

Context Design
      ↓
Controls shared-state update propagation

Browser Rendering
      ↓
Layout / Paint / Composite costs matter

JavaScript
      ↓
Expensive calculations may need optimization

React Memoization
      ↓
Use selectively

Profiling
      ↓
Measure → Identify → Fix → Measure
```

---

# 🔒 Final Mental Model

> **The best React performance optimization is not preventing every re-render. It is designing state ownership, component boundaries, Context boundaries, and rendering architecture so that unnecessary work does not happen in the first place.**

---

# 🎯 React Fundamentals Block Completion

After these sessions, the complete mental picture is:

```text
User Interaction
       ↓
Synthetic Event
       ↓
State Update
       ↓
Update Queue + Batching
       ↓
Component Re-render
       ↓
React Elements
       ↓
Fiber + Reconciliation
       ↓
Render Phase
       ↓
Commit Phase
       ↓
Browser Rendering Pipeline
       ↓
Layout
       ↓
Paint
       ↓
Composite
       ↓
Visible UI
```

And now you also understand where performance problems can occur in that entire pipeline.

🔥 **React fundamentals and internal rendering mental model: COMPLETE.**

Re-rendering itself is not inherently expensive. Performance problems occur when a re-render causes significant JavaScript execution, expensive calculations, large component subtree rendering/reconciliation, many DOM mutations, or expensive browser layout and paint work. React then determines what actually changed and commits only the necessary DOM updates

---

# React State Management — Complete Notes

## 1. The Core Question: Where Should State Live?

State management tools samajhne se pehle sabse important question:

> **State kis component/system ki responsibility hai, aur kitne components ko is state ki need hai?**

Basic decision tree:

```text
Does only one component need the state?
        │
        ▼
   Local State
        │
   ┌────┴────┐
   │         │
Simple    Complex transitions
   │         │
useState   useReducer


Do multiple components need the state?
        │
        ▼
How broadly is it shared?
        │
   ┌────┴───────────────┐
   │                    │
React Subtree      Application-wide /
Deep nesting       complex shared state
   │                    │
Context             Redux / External Store
```

The goal is not:

> "Which state management library is best?"

The real question is:

> **"What problem am I solving, and how widely does this state need to be shared?"**

---

# 2. `useState`

## What is `useState`?

`useState` is used to manage **local component state**.

```jsx
const [count, setCount] = useState(0);
```

Mental model:

```text
Component
   │
   │ owns
   ▼
Local State
```

Examples:

- Modal open/close
- Input values
- Selected tab
- Dropdown state
- Counter
- Loading state
- Simple UI state

Example:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

## When to use `useState`?

Use `useState` when:

- State is local to a component.
- State update logic is simple.
- Direct state updates are easy to understand.

Mental model:

> **`useState` = This component owns a simple piece of state and can directly update it.**

---

# 3. `useReducer`

## Why do we need `useReducer`?

Sometimes state is still local to a component, but updating it becomes complex.

Example:

```text
Checkout

step
shippingAddress
paymentMethod
isLoading
error
isCompleted
```

We could use multiple `useState` calls:

```jsx
const [step, setStep] = useState(1);
const [address, setAddress] = useState(null);
const [paymentMethod, setPaymentMethod] = useState(null);
const [isLoading, setIsLoading] = useState(false);
const [error, setError] = useState(null);
```

This works.

But when many related transitions exist, update logic can become scattered throughout the component.

Example transitions:

```text
NEXT_STEP
PREVIOUS_STEP
SET_ADDRESS
SELECT_PAYMENT
PAYMENT_STARTED
PAYMENT_SUCCESS
PAYMENT_FAILED
RESET_CHECKOUT
```

This is where `useReducer` becomes useful.

---

## Basic Syntax

```jsx
const [state, dispatch] = useReducer(reducer, initialState);
```

Arguments:

```text
useReducer(
    reducerFunction,
    initialState
)
```

---

## Reducer

A reducer receives:

```text
Current State
+
Action
```

and returns:

```text
Next State
```

Conceptually:

```text
(state, action)
      ↓
   Reducer
      ↓
  New State
```

Example:

```jsx
function checkoutReducer(state, action) {
  switch (action.type) {
    case "NEXT_STEP":
      return {
        ...state,
        step: state.step + 1,
      };

    case "PREVIOUS_STEP":
      return {
        ...state,
        step: Math.max(1, state.step - 1),
      };

    case "PAYMENT_STARTED":
      return {
        ...state,
        isLoading: true,
        error: null,
      };

    case "PAYMENT_SUCCESS":
      return {
        ...state,
        isLoading: false,
        isCompleted: true,
      };

    case "PAYMENT_FAILED":
      return {
        ...state,
        isLoading: false,
        error: action.payload,
      };

    default:
      return state;
  }
}
```

---

## Dispatch

The component does not need to directly describe every state update.

Instead:

```jsx
dispatch({
  type: "NEXT_STEP",
});
```

The component says:

> **"This event happened."**

The reducer decides:

> **"Based on this event, how should state change?"**

Flow:

```text
User Event
    ↓
dispatch(action)
    ↓
Reducer
    ↓
Calculate Next State
    ↓
React stores new state
    ↓
Component re-renders
```

---

## `useState` vs `useReducer`

### `useState`

```jsx
setCount((prev) => prev + 1);
```

The component directly describes the update.

### `useReducer`

```jsx
dispatch({
  type: "INCREMENT",
});
```

The component describes what happened.

The reducer contains the update logic.

---

## When should we use `useReducer`?

Use `useReducer` when:

- State transitions are complex.
- Multiple state values are related.
- Many events can change the state.
- Business rules exist around state transitions.
- You want to centralize update logic.

Examples:

```text
Multi-step forms
Checkout flows
Booking flows
Authentication flows
Complex filters
Complex UI workflows
```

Important:

> **`useReducer` is still local state.**

Using `useReducer` does not make the state global.

```text
Component
   │
   ▼
useReducer
   │
   ▼
Local State
```

---

# 4. Context

## What problem does Context solve?

Context helps share a value across a React component subtree without manually passing props through intermediate components.

Example:

```text
App
 │
 ▼
Dashboard
 │
 ▼
Sidebar
 │
 ▼
UserProfile
```

Suppose `UserProfile` needs the user.

Without Context:

```text
App
 │ user
 ▼
Dashboard
 │ user
 ▼
Sidebar
 │ user
 ▼
UserProfile
```

This is called:

> **Prop Drilling**

Even if intermediate components don't need the value, they must forward it.

---

## Context solution

```text
AuthProvider
      │
      │ Provides user
      ▼
React Component Tree
      │
      ▼
UserProfile
      │
      ▼
useContext(AuthContext)
```

Example:

```jsx
const AuthContext = createContext();

function AuthProvider({ children }) {
  const [user, setUser] = useState(null);

  return (
    <AuthContext.Provider value={{ user, setUser }}>
      {children}
    </AuthContext.Provider>
  );
}
```

Consumer:

```jsx
const { user } = useContext(AuthContext);
```

---

## Important Mental Model

> **Context itself does not own state. Context is primarily a sharing/distribution mechanism.**

The state can come from:

```text
useState
useReducer
```

For example:

```text
useState
   │
   ▼
Context Provider
   │
   ▼
Multiple Components
```

or:

```text
useReducer
   │
   ▼
Context Provider
   │
   ▼
Multiple Components
```

---

## Context Updates

A component consuming a Context subscribes to that Context.

When the Context value changes:

```text
Context Value Changed
        ↓
React notifies Context Consumers
        ↓
Consumers participate in update/render work
```

Important performance consideration:

```jsx
<AppContext.Provider
  value={{
    user,
    cart,
    products
  }}
>
```

If the Context value changes, consumers of that Context can be affected by that update even if they only need one part of the value.

Therefore, Context should be designed according to update requirements.

Example:

```text
AuthContext
CartContext
ThemeContext
ProductContext
```

Splitting contexts creates separate update boundaries.

---

## When should we use Context?

Use Context when:

- Multiple components need the same value.
- Components are deeply nested.
- You want to avoid prop drilling.
- State/value naturally belongs to a React subtree.

Examples:

```text
Theme
Authentication information
Locale
Feature flags
Configuration
Shared UI preferences
```

---

# 5. Redux

## What is Redux?

Redux is a:

> **Centralized and predictable external state management library.**

It manages application state outside individual React components.

Conceptually:

```text
              Redux Store
                   │
        ┌──────────┼──────────┐
        │          │          │
       Auth       Cart     Products
```

Components can access the state they require.

---

# Why Redux?

Redux becomes useful when applications have:

```text
Multiple Business Domains
+
Complex Shared State
+
Many Components
+
Complex State Updates
+
Need for Predictable Data Flow
+
Need for Debugging and Tooling
```

Example e-commerce application:

```text
Application State

├── auth
├── cart
├── products
├── orders
├── wishlist
└── checkout
```

These are often represented as separate domains/slices.

---

## Important: Global does not mean everything

Redux being global does NOT mean:

> Every state should go into Redux.

This is wrong:

```text
Input value → Redux
Modal open state → Redux
Single component tab → Redux
```

Unless there is a genuine reason for sharing it.

Correct principle:

> **Keep state as local as possible, but move it higher or outside the component when multiple parts of the application genuinely need it.**

---

# 6. Redux Architecture

Redux has several important concepts.

---

## 1. Store

The Redux Store is the central container that holds application state.

Mental model:

```text
Redux Store
=
Central In-Memory Application State
```

Example:

```js
{
  auth: {
    user: {}
  },

  cart: {
    items: []
  },

  products: {
    list: []
  }
}
```

Important:

Redux Store is not exactly a database.

A database is generally persistent.

Redux Store is generally:

```text
In-memory
Runtime state
```

---

# 2. Action

An action describes:

> **What happened in the application.**

Example:

```js
{
  type: "cart/addItem",
  payload: product
}
```

Important:

```text
Action
≠ Directly changes state

Action
=
Describes an event / intent
```

Examples:

```text
USER_LOGGED_IN
ITEM_ADDED
PAYMENT_STARTED
ORDER_COMPLETED
```

---

# 3. Dispatch

Dispatch sends an action into the Redux update flow.

Example:

```jsx
dispatch(addItem(product));
```

Conceptually:

```text
Component
    │
    │ dispatch(action)
    ▼
Redux Store
```

The store processes the action through reducers.

---

# 4. Reducer

A reducer is a pure function responsible for calculating the next state.

Conceptually:

```text
Current State
      +
Action
      ↓
Reducer
      ↓
Next State
```

Traditional reducer:

```jsx
function reducer(state, action) {
  switch (action.type) {
    case "ADD_ITEM":
      return {
        ...state,
        items: [...state.items, action.payload],
      };

    default:
      return state;
  }
}
```

Reducer:

```text
Receives:
State + Action

Returns:
New State
```

The payload belongs to the action:

```js
action.payload;
```

---

# 5. Subscriber

Subscribers are interested in Redux Store updates.

Conceptually:

```text
Redux Store Updated
        │
        ▼
Notify Subscribers
        │
   ┌────┼────┐
   │    │    │
   ▼    ▼    ▼
   A    B    C
```

In React applications, React-Redux connects Redux subscriptions with React components.

---

# 7. `useSelector`

`useSelector` is used to:

> **Read required data from the Redux Store and subscribe the component to changes in the selected result.**

Example:

```jsx
const count = useSelector((state) => state.cart.items.length);
```

Mental model:

```text
Redux Store
     │
     │
     ▼
useSelector
     │
     │ Select exactly required data
     ▼
Component
```

---

# How does Redux decide whether to update a component?

Conceptually:

```text
Store Updated
      ↓
Selector runs
      ↓
Previous Selected Result
      vs
New Selected Result
      ↓
Same or Different?
```

If different:

```text
Selected Result Changed
        ↓
Component re-renders
```

If same:

```text
Selected Result Same
        ↓
No re-render because of this selector update
```

---

# Primitive vs Non-Primitive Values

The important rule is NOT:

> "Primitive values are always better."

Redux does not simply ask:

```text
Primitive?
Object?
Array?
```

The important question is:

> **Did the selector return the same value/reference as before?**

Conceptually:

```js
previousSelectedValue === newSelectedValue;
```

---

## Example 1: Primitive

```jsx
const count = useSelector((state) => state.cart.items.length);
```

Before:

```text
0
```

After:

```text
1
```

Comparison:

```js
0 === 1;
// false
```

Therefore:

```text
Component re-renders
```

---

## Example 2: Array

```jsx
const items = useSelector((state) => state.cart.items);
```

If cart items change:

```text
Old Array Reference
      ≠
New Array Reference
```

Then:

```text
Selected result changed
        ↓
Component re-renders
```

---

# Why selector granularity matters

Suppose the component only needs:

```text
Cart Count
```

Best:

```jsx
const count = useSelector((state) => state.cart.items.length);
```

Instead of:

```jsx
const cart = useSelector((state) => state.cart);

const count = cart.items.length;
```

Because the component selected more state than it actually needs.

---

# Important Redux Rule

> **Select exactly the data your component needs.**

Examples:

### Component needs count

```jsx
const count = useSelector((state) => state.cart.items.length);
```

### Component needs user name

```jsx
const name = useSelector((state) => state.auth.user.name);
```

### Component needs all cart items

```jsx
const items = useSelector((state) => state.cart.items);
```

Mental model:

```text
Component Requirement
        ↓
Select Minimum Required State
        ↓
Selected Result Comparison
        ↓
Less Unnecessary Rendering
```

---

# 8. Redux Data Flow

Complete Redux flow:

```text
┌──────────────────┐
│    Component     │
└────────┬─────────┘
         │
         │ dispatch(action)
         ▼
┌──────────────────┐
│      STORE       │
└────────┬─────────┘
         │
         │ Current State + Action
         ▼
┌──────────────────┐
│     REDUCER      │
│                  │
│ Calculates       │
│ Next State       │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ STORE UPDATED    │
└────────┬─────────┘
         │
         ▼
     SUBSCRIBERS
         │
         ▼
useSelector checks
selected result
         │
         ▼
Changed?
   │             │
 YES            NO
   │             │
Render       No render
```

This is called:

> **Predictable Unidirectional Data Flow**

---

# 9. Context vs Redux

## Context

Primary purpose:

```text
Share values through React component tree
```

Useful for:

```text
Theme
Auth
Locale
Configuration
Feature flags
```

---

## Redux

Primary purpose:

```text
Centralized management of complex shared application state
```

Useful for:

```text
Cart
Orders
Products
Complex application workflows
Business domains
```

---

# Key Difference

Context sharing works based on Context boundaries.

Redux components can select specific parts of centralized state.

Redux:

```jsx
const count = useSelector((state) => state.cart.items.length);
```

Conceptually:

> "Store mein se mujhe exactly ye value chahiye."

---

# 10. `useReducer` vs Redux

They have a very similar mental model:

```text
Action/Event
      ↓
Dispatch
      ↓
Reducer
      ↓
New State
```

But scope is different.

| `useReducer`                       | Redux                                     |
| ---------------------------------- | ----------------------------------------- |
| Local state                        | Shared application state                  |
| Managed by React                   | Managed by Redux                          |
| State belongs to component         | State belongs to centralized store        |
| Local `dispatch`                   | Store dispatch                            |
| Good for complex local transitions | Good for complex shared application state |

---

# 11. Complete Mental Model

```text
                 STATE
                   │
        ┌──────────┴──────────┐
        │                     │
      LOCAL                 SHARED
        │                     │
   ┌────┴────┐         ┌──────┴──────┐
   │         │         │             │
Simple     Complex   React Tree    Application
   │         │         │             │
useState useReducer Context       Redux
```

---

# Final Cheat Sheet

```text
useState
→ Manage simple local component state


useReducer
→ Manage complex local state transitions


Context
→ Share values through a React subtree
→ Avoid prop drilling


Redux
→ Centralized external state management
→ Complex shared application state
→ Predictable state updates


useSelector
→ Read/select required Redux state
→ Subscribe to changes in selected result
```

---

# Most Important Senior-Level Principle

> **Do not choose a state management tool because it is popular. Choose it based on state ownership, sharing requirements, update complexity, and application architecture.**

Start with:

```text
Keep state local
        ↓
Lift it when multiple components need it
        ↓
Use Context when sharing through a React subtree makes sense
        ↓
Use an external store when shared application state and complexity justify it
```

# Permanent One-Line Mental Model

```text
useState     → simple local state

useReducer   → complex local state transitions

Context      → share values through React tree

Redux        → centralized shared application state

useSelector  → select and subscribe to Redux state
```

---

# React Testing — Complete Notes 🧪

Bhai, ye notes **hamare actual session ke concepts + production-level frontend testing mental model** ko combine karke hain.

---

# 1. What is Frontend Testing?

## Simple definition

> **Frontend testing means verifying that the UI and application behavior work correctly from the user's perspective.**

The core flow:

```text
User sees UI
     ↓
User performs an action
     ↓
Application logic runs
     ↓
State changes / API response comes
     ↓
UI updates
     ↓
Test verifies expected result
```

---

# 2. Golden Testing Mental Model

## GIVEN → WHEN → THEN

Almost every frontend test can be thought of like this:

```text
GIVEN
Initial UI / State / Props

WHEN
User performs an action

THEN
Expected behavior should happen
```

Example:

```text
GIVEN
Login form is rendered

WHEN
User clicks Login without entering email

THEN
"Email is required" should be visible
```

Another:

```text
GIVEN
Cart value = ₹1700

WHEN
Gamification component renders

THEN
Coupon 1 should be unlocked
AND
Coupon 2 progress message should be shown
```

---

# 3. The Core Philosophy of React Testing

Modern frontend testing focuses on:

```text
❌ How component is implemented

✅ What the user sees
✅ What the user does
✅ What behavior happens
```

For example, avoid testing implementation details such as:

```js
expect(component.state.isLoading).toBe(true);
```

Instead:

```js
expect(screen.getByText("Loading...")).toBeInTheDocument();
```

Why?

Because the user doesn't care whether you used:

```text
useState
useReducer
Redux
Context
Zustand
```

The user cares about:

```text
Did loading appear?
Did the correct data appear?
Did the error appear?
```

---

# 4. Frontend Testing Architecture

Our test environment looked like:

```text
Vitest
   ↓
Runs test

JSDOM
   ↓
Provides fake browser environment

React Testing Library
   ↓
Renders React component

userEvent
   ↓
Simulates user interaction

React
   ↓
Actual component logic runs

expect
   ↓
Verifies result
```

---

# 5. Vitest / Jest

## What are they?

Both are JavaScript testing frameworks/runners.

Their responsibilities include:

```text
Run tests
     ↓
Execute test files
     ↓
Provide assertions
     ↓
Provide mocking utilities
     ↓
Show PASS / FAIL
```

Example:

```js
test("user can login", () => {
  // test
});
```

The test runner executes this.

---

## Vitest vs Jest

Conceptually:

```text
Vitest ≈ Jest
```

Both provide similar concepts:

```text
test()
describe()
expect()
mock functions
module mocking
test lifecycle hooks
```

Examples:

### Vitest

```js
import { test, expect, vi } from "vitest";
```

Mock:

```js
vi.fn();
```

### Jest

```js
import { jest } from "@jest/globals";
```

Mock:

```js
jest.fn();
```

Mental mapping:

```text
Vitest              Jest

vi.fn()         →   jest.fn()

vi.mock()       →   jest.mock()

vi.spyOn()      →   jest.spyOn()

test()          →   test()

expect()        →   expect()
```

---

# 6. JSDOM

Node.js is not a browser.

Node normally doesn't provide:

```text
HTML UI
document
DOM
browser elements
```

But React components expect a browser-like environment.

JSDOM provides a simulated DOM.

```text
Node.js
   ↓
JSDOM
   ↓
Fake Browser Environment
   ↓
document
button
input
events
DOM tree
```

So when we write:

```js
render(<LoginForm />);
```

React renders the component into JSDOM's fake DOM.

---

# 7. React Testing Library

React Testing Library helps us test React components from the user's perspective.

Instead of:

```text
Access internal component state
Call internal functions directly
Inspect React internals
```

We do:

```text
Render component
     ↓
Find UI
     ↓
Interact like user
     ↓
Verify visible behavior
```

Core tools:

```text
render()
screen
userEvent
```

---

# 8. `render()`

## Purpose

```js
render(<LoginForm />);
```

Means:

> Render this React component inside the test DOM.

Flow:

```text
render(<LoginForm />)
        ↓
React executes component
        ↓
JSX becomes DOM
        ↓
JSDOM contains fake UI
```

After:

```js
render(<LoginForm />);
```

You can query the rendered UI.

---

# 9. `screen`

`screen` represents the rendered testing DOM.

Example:

```js
screen.getByText("Login");
```

Meaning:

> Find the element containing "Login".

Example:

```js
screen.getByRole("button", {
  name: "Login",
});
```

Meaning:

> Find the button whose accessible name is Login.

---

# 10. Queries

The most important React Testing Library concept.

---

## `getBy`

Use when the element:

> **Must exist immediately.**

```js
screen.getByText("Login");
```

If it doesn't exist:

```text
Test throws error immediately ❌
```

Use:

```text
Initial UI
Buttons
Inputs
Static text
```

Example:

```js
const button = screen.getByRole("button", {
  name: /login/i,
});
```

---

## `queryBy`

Use when the element:

> **May or may not exist.**

```js
screen.queryByText("Error");
```

If not found:

```text
Returns null
```

It does not immediately throw.

Very useful for checking that something disappeared.

```js
expect(screen.queryByText("Loading...")).not.toBeInTheDocument();
```

Mental model:

```text
getBy     → Must exist NOW
queryBy   → May not exist
```

---

## `findBy`

Use for asynchronous UI.

Example:

```text
User clicks
     ↓
API call
     ↓
Promise resolves
     ↓
UI updates later
```

Test:

```js
const userName = await screen.findByText("Avinash");
```

Mental model:

```text
findBy
   ↓
Wait for element
   ↓
Element appears
   ↓
Return element
```

```text
getBy   → NOW
queryBy → MAYBE
findBy  → WAIT
```

---

# 11. Preferred Query Order

In general, prefer queries close to how users and assistive technologies understand the UI.

A practical order:

```text
1. getByRole
2. getByLabelText
3. getByText
4. getByPlaceholderText
5. getByTestId (last resort)
```

---

## `getByRole`

Usually one of the best choices.

```js
screen.getByRole("button", {
  name: /login/i,
});
```

Examples of roles:

```text
button
textbox
heading
checkbox
alert
dialog
link
```

---

## `getByLabelText`

Excellent for forms.

```jsx
<label htmlFor="email">
  Email
</label>

<input id="email" />
```

Test:

```js
screen.getByLabelText("Email");
```

This also encourages accessible UI.

---

## `getByText`

```js
screen.getByText("Login successful");
```

Useful when visible text is the main thing being tested.

---

## `getByTestId`

```jsx
<div data-testid="cart-total">
```

Test:

```js
screen.getByTestId("cart-total");
```

Use this only when semantic queries are not practical.

Avoid making every component:

```jsx
data-testid="button"
data-testid="container"
data-testid="heading"
```

That's implementation-driven testing.

---

# 12. Assertions

Assertions verify the expected result.

Example:

```js
expect(screen.getByText("Login")).toBeInTheDocument();
```

Meaning:

```text
Expected:
Login exists

Actual:
Check DOM
```

If true:

```text
PASS ✅
```

Otherwise:

```text
FAIL ❌
```

---

## Common assertions

### Exists

```js
expect(element).toBeInTheDocument();
```

### Visible

```js
expect(element).toBeVisible();
```

### Input value

```js
expect(input).toHaveValue("avinash@test.com");
```

### Disabled

```js
expect(button).toBeDisabled();
```

### Enabled

```js
expect(button).toBeEnabled();
```

### Text content

```js
expect(element).toHaveTextContent("Welcome");
```

### Attribute

```js
expect(element).toHaveAttribute("href", "/products");
```

### Class

```js
expect(element).toHaveClass("active");
```

---

# 13. `userEvent`

Testing Library's `userEvent` simulates user interactions.

Create a user:

```js
const user = userEvent.setup();
```

Then:

```js
await user.click(button);
```

The user interaction can trigger:

```text
click
change
input
focus
blur
keyboard events
```

---

## Common interactions

### Click

```js
await user.click(button);
```

### Type

```js
await user.type(input, "avinash@test.com");
```

### Clear

```js
await user.clear(input);
```

### Keyboard

```js
await user.keyboard("{Enter}");
```

### Tab

```js
await user.tab();
```

### Select

```js
await user.selectOptions(select, "India");
```

---

# 14. Why `await user.click()`?

User interactions can involve asynchronous updates.

Example:

```text
Click
  ↓
React event
  ↓
State update
  ↓
Re-render
```

Therefore modern `userEvent` APIs are commonly awaited.

```js
await user.click(button);
```

---

# 15. The Standard Test Structure

## Arrange → Act → Assert

Very common structure.

---

### Arrange

Set up component and data.

```js
const user = userEvent.setup();

render(<LoginForm />);
```

---

### Act

User performs action.

```js
await user.click(button);
```

---

### Assert

Verify result.

```js
expect(screen.getByText("Error")).toBeInTheDocument();
```

Full structure:

```js
test("shows validation error", async () => {
  // Arrange
  const user = userEvent.setup();

  render(<LoginForm />);

  // Act
  await user.click(
    screen.getByRole("button", {
      name: /login/i,
    }),
  );

  // Assert
  expect(screen.getByText("Email is required")).toBeInTheDocument();
});
```

---

# 16. Mock Functions — `vi.fn()`

## Why?

Suppose component receives:

```jsx
<LoginForm onLogin={onLogin} />
```

Production `onLogin` may:

```text
Call API
Navigate
Update parent state
Track analytics
```

In the component test, we may not want to perform the real behavior.

We want to verify:

```text
Was it called?
How many times?
With what arguments?
```

---

## Creating a mock function

```js
const onLogin = vi.fn();
```

`vi.fn()` creates a special function that:

```text
Can be called normally
        +
Records how it was called
```

Conceptually:

```js
function mockFunction(...args) {
  calls.push(args);
}
```

---

## Example

```js
const onLogin = vi.fn();

onLogin("Avinash");
```

Vitest records:

```js
onLogin.mock.calls;
```

Conceptually:

```js
[["Avinash"]];
```

---

## Assertions

```js
expect(onLogin).toHaveBeenCalled();
```

```js
expect(onLogin).toHaveBeenCalledTimes(1);
```

```js
expect(onLogin).toHaveBeenCalledWith("avinash@test.com");
```

---

# 17. Passing Mock Functions as Props

```js
const onLogin = vi.fn();

render(<LoginForm onLogin={onLogin} />);
```

The same function reference is passed to the component.

```text
Test
 │
 │ creates
 ▼

onLogin = vi.fn()

 │
 │ same reference
 ▼

<LoginForm onLogin={onLogin} />

 │
 ▼

Component calls:

onLogin(email)

 │
 ▼

Vitest records the call
```

---

# 18. Async Testing

Real applications frequently do this:

```text
Click
 ↓
API request
 ↓
Loading
 ↓
Success OR Error
```

Example component:

```jsx
async function loadUser() {
  setLoading(true);

  const response = await fetch("/api/user");

  const data = await response.json();

  setUser(data);

  setLoading(false);
}
```

---

## Test flow

```text
Render
   ↓
Click
   ↓
Async operation starts
   ↓
Wait for UI
   ↓
Assert final result
```

Example:

```js
await user.click(button);

expect(await screen.findByText("Avinash")).toBeInTheDocument();
```

---

# 19. Why `findBy` for Async?

Immediately after:

```js
await user.click(button);
```

the API may still be resolving.

So:

```js
screen.getByText("Avinash");
```

may fail.

Because:

```text
getBy = Must exist now
```

Instead:

```js
await screen.findByText("Avinash");
```

means:

```text
Wait until Avinash appears
```

---

# 20. API Mocking

Tests should generally not depend on a real backend.

Avoid:

```text
Test
 ↓
Real Internet
 ↓
Real Backend
 ↓
Real Database
```

Problems:

```text
Network failure
Slow tests
Backend unavailable
Changing data
Flaky tests
```

Instead:

```text
Component
   ↓
Mocked API
   ↓
Controlled response
```

---

# 21. Mocking `fetch`

Application code:

```js
fetch("/api/user");
```

In a test, conceptually:

```text
Real fetch
     ↓ replace
Mock fetch
```

Example:

```js
globalThis.fetch = vi.fn();
```

Then configure:

```js
globalThis.fetch.mockResolvedValueOnce({
  ok: true,

  json: async () => ({
    name: "Avinash",
  }),
});
```

Meaning:

> The next call to fetch should resolve with this fake response.

Conceptually:

```js
fetch = () =>
  Promise.resolve({
    ok: true,
    json: async () => ({
      name: "Avinash",
    }),
  });
```

---

# 22. API Success Test

```js
test("loads user successfully", async () => {
  const user = userEvent.setup();

  globalThis.fetch = vi.fn();

  globalThis.fetch.mockResolvedValueOnce({
    ok: true,
    json: async () => ({
      name: "Avinash",
    }),
  });

  render(<UserProfile />);

  await user.click(
    screen.getByRole("button", {
      name: /load user/i,
    }),
  );

  expect(await screen.findByText("Avinash")).toBeInTheDocument();
});
```

Flow:

```text
Mock API
   ↓
Fake response

{ name: "Avinash" }

   ↓

User clicks

   ↓

Component calls fetch

   ↓

Mock fetch responds

   ↓

React updates state

   ↓

UI shows Avinash

   ↓

Test passes
```

---

# 23. API Error Testing

You should also test failure behavior.

Example:

```text
API
 ↓
Error
 ↓
UI should show error
```

Conceptually:

```js
globalThis.fetch.mockRejectedValueOnce(new Error("Failed to load user"));
```

Then:

```js
expect(await screen.findByRole("alert")).toHaveTextContent(
  "Failed to load user",
);
```

---

# 24. Context Testing

Production:

```text
Cart API
   ↓
Cart Context
   ↓
Gamification
```

A component may consume:

```js
const { cartValue, couponCode } = useCart();
```

For testing, we can provide controlled values.

```text
Production

API
 ↓
Context
 ↓
Component


Test

Controlled Context Value
 ↓
Component
```

Example:

```jsx
render(
  <CartContext.Provider
    value={{
      cartValue: 1700,
      couponCode: null,
    }}
  >
    <Gamification />
  </CartContext.Provider>,
);
```

The component receives:

```text
cartValue = 1700
```

Then its real production logic executes.

---

# 25. Custom Render Helpers

If every test needs Context/Redux/Router providers, don't repeat:

```jsx
<CartContext.Provider>
  <AuthProvider>
    <Provider store={store}>
      <Component />
    </Provider>
  </AuthProvider>
</CartContext.Provider>
```

Create a helper.

Example:

```jsx
const renderGamification = ({ cartValue, couponCode = null }) => {
  return render(
    <CartContext.Provider
      value={{
        cartValue,
        couponCode,
      }}
    >
      <Gamification />
    </CartContext.Provider>,
  );
};
```

Then:

```js
renderGamification({
  cartValue: 1700,
});
```

Cleaner and reusable.

---

# 26. Redux Testing

A Redux-connected component may have:

```text
Component
   ↓
useSelector
   ↓
Redux Store
```

In tests, provide a test store.

Conceptually:

```jsx
render(
  <Provider store={testStore}>
    <Cart />
  </Provider>,
);
```

Then test the behavior:

```text
Initial Redux state
       ↓
Render component
       ↓
User interaction
       ↓
dispatch()
       ↓
Reducer updates state
       ↓
Component receives new state
       ↓
UI updates
```

The important thing is not:

> "Did useSelector internally execute?"

Instead:

> "Did the user see the correct result after state changed?"

---

# 27. Router Testing

Applications navigate:

```text
User clicks product
       ↓
Navigate
       ↓
/products/123
```

Tests use an in-memory router rather than depending on real browser navigation.

The behavior to test:

```text
Initial route
     ↓
User action
     ↓
Expected route/page
```

---

# 28. Testing Gamification Business Logic

Your Gamification is a great example.

Input:

```text
Cart Value
+
Coupon Code
```

Output:

```text
Correct UI state
```

---

## Scenario 1

```text
Cart < ₹1649
```

Expected:

```text
Add X amount to unlock Coupon1 / Benefits1
```

---

## Scenario 2

```text
₹1649 <= Cart < ₹1899
```

Expected:

```text
Coupon1 unlocked

Add X amount to unlock Coupon2 / Benefits2
```

---

## Scenario 3

```text
Cart >= ₹1899
```

Expected:

```text
Congrats
Benefits2 unlocked
Apply coupon
```

---

## Scenario 4

```text
Coupon applied
```

Expected:

```text
Applied coupon
+
Correct benefits
```

---

# 29. Boundary Testing 🔥

This is particularly important for business rules.

Your thresholds:

```text
1649
1899
```

Test the boundaries:

```text
1648 → Tier 1 locked
1649 → Tier 1 unlocked

1898 → Tier 2 locked
1899 → Tier 2 unlocked
```

Why?

Because most bugs occur here:

```js
value > 1649;
```

vs:

```js
value >= 1649;
```

For complex pricing, discount, and e-commerce logic:

> **Boundary tests are extremely valuable.**

---

# 30. Unit Tests

Test a small isolated piece.

Examples:

```text
Utility functions
Reducers
Calculations
Formatters
Validators
```

Example:

```js
calculateDiscount(2000);
```

Test:

```js
expect(calculateDiscount(2000)).toBe(200);
```

---

# 31. Component Tests

Test a component's behavior.

```text
Render
 ↓
User action
 ↓
Expected UI
```

Example:

```text
Login Form
 ↓
Click
 ↓
Validation error
```

---

# 32. Integration Tests

Multiple pieces work together.

Example:

```text
Context
 ↓
Component
 ↓
User interaction
 ↓
API mock
 ↓
UI update
```

You are testing the integration between components/layers.

---

# 33. E2E Testing

Tests the real user journey.

```text
Open App
   ↓
Login
   ↓
Browse Products
   ↓
Add Product
   ↓
Checkout
   ↓
Payment
```

Common tools:

```text
Playwright
Cypress
```

Mental model:

```text
E2E tests = Test the actual product workflow
```

---

# 34. Testing Pyramid

Conceptually:

```text
             /\
            /  \
           / E2E \
          /______\
         /        \
        /Integration\
       /____________\
      /              \
     /   Unit Tests   \
    /__________________\
```

Generally:

```text
More Unit/Component tests
        ↓
Fewer Integration tests
        ↓
Even fewer E2E tests
```

Because E2E tests are generally more expensive and slower.

---

# 35. What Should You Test?

Test important behavior.

Examples:

```text
Authentication flow
Payment behavior
Cart calculations
Coupon logic
Form validation
Error states
Loading states
Critical navigation
Business rules
```

---

# 36. What Should You Usually Avoid Testing?

Avoid tests that only verify implementation details.

Examples:

```text
Did useState get called?
Did useEffect run?
Does component have 3 divs?
Does internal variable have a particular name?
```

Those don't represent user behavior.

---

# 37. Example of Bad vs Good Testing

## Bad

```js
expect(isLoading).toBe(true);
```

You're testing implementation.

---

## Better

```js
expect(screen.getByText("Loading...")).toBeInTheDocument();
```

You're testing user-visible behavior.

---

# 38. Mocking Philosophy

Mock:

```text
External dependencies
Unpredictable systems
Slow systems
```

Examples:

```text
API
Analytics
Payment SDK
Browser APIs when necessary
Third-party services
```

Avoid mocking everything.

If you mock every internal component:

```text
Component A → mocked
Component B → mocked
Component C → mocked
```

You may end up testing mocks instead of your application 😄

---

# 39. `vi.fn()` vs `vi.mock()`

## `vi.fn()`

Mock a function.

```js
const onLogin = vi.fn();
```

Useful for:

```text
Callbacks
Functions
Event handlers
Dependency injection
```

---

## `vi.mock()`

Mock an entire module/dependency.

Conceptually:

```text
Real module
   ↓ replace
Mock module
```

Useful for:

```text
API modules
Third-party modules
External services
```

Example conceptually:

```js
vi.mock("./api");
```

---

# 40. `waitFor`

Sometimes you need to wait for a condition.

Conceptually:

```js
await waitFor(() => {
  expect(...).toBe(...);
});
```

But practical rule:

> Prefer `findBy` when you are waiting for an element to appear.

Use `waitFor` when the thing you're waiting for isn't naturally expressed as "wait for this element to appear."

---

# 41. Loading State Testing

For async components, important states are:

```text
Idle
 ↓
Loading
 ↓
Success

OR

Loading
 ↓
Error
```

A good async component test strategy considers:

```text
Initial state
Loading state
Success state
Error state
```

Example:

```text
Click Load
    ↓
Loading... visible
    ↓
API resolves
    ↓
User visible
```

---

# 42. The State Machine Mindset 🔥

Many frontend components can be viewed as state machines.

Your Gamification:

```text
          Cart Value

               ↓

        < ₹1649
               ↓

       TIER 1 LOCKED

               │
               │ ₹1649
               ▼

      TIER 1 UNLOCKED
      TIER 2 LOCKED

               │
               │ ₹1899
               ▼

       TIER 2 UNLOCKED

               │
               │ Coupon Applied
               ▼

        BENEFITS APPLIED
```

Testing becomes easier when you ask:

```text
What are the possible states?
What causes transition?
What should the user see?
```

This is an excellent mental model for complex frontend business flows.

---

# 43. Senior Engineer Testing Mindset

Don't think:

> "How do I get 100% coverage?"

Think:

> "What failure would actually hurt the user or business?"

For your e-commerce work:

```text
Wrong price
Wrong discount
Wrong cart total
Wrong coupon eligibility
Wrong unlock threshold
Payment button behavior
Incorrect inventory state
```

These deserve strong tests.

A component with 100% line coverage can still have poor tests.

---

# 44. Coverage

Coverage tools can show:

```text
Line coverage
Branch coverage
Function coverage
Statement coverage
```

Example:

```text
if (cartValue >= 1649)
```

You should ideally test both branches.

But:

```text
100% coverage ≠ bug-free application
```

Coverage is a signal, not the goal.

---

# 45. Practical Production Testing Strategy

For a frontend application:

## Utilities

```text
Unit tests
```

## Complex component behavior

```text
React Testing Library
```

## Context / Redux flows

```text
Integration tests
```

## API-dependent components

```text
Mock network/API
```

## Critical customer journey

```text
E2E tests
```

---

# 46. Recommended Tooling

A practical modern stack:

```text
Unit / Component Tests
├── Vitest or Jest
└── React Testing Library

User Interaction
└── @testing-library/user-event

Network Mocking
└── MSW

E2E
├── Playwright
└── Cypress
```

For new projects, a common combination is:

```text
Vitest
+
React Testing Library
+
user-event
+
MSW
+
Playwright
```

---

# 47. MSW — High-Level Understanding

MSW means Mock Service Worker.

Instead of mocking:

```js
fetch
axios
api function
```

individually, MSW can intercept network requests and return controlled responses.

Concept:

```text
Component
   ↓
fetch("/api/cart")
   ↓
MSW intercepts request
   ↓
Fake response
   ↓
Component behaves normally
```

This allows the application code to remain closer to production behavior.

You don't need to master MSW immediately, but know why it exists.

---

# 48. Complete Testing Flow

The entire frontend testing philosophy:

```text
┌───────────────────────────────┐
│           ARRANGE             │
│                               │
│ Props                         │
│ Context                       │
│ Redux State                   │
│ API Mock                      │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│            RENDER             │
│                               │
│ render(<Component />)         │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│              ACT              │
│                               │
│ user.click()                  │
│ user.type()                   │
│ user.selectOptions()          │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│          COMPONENT            │
│                               │
│ Actual React logic executes   │
│ State updates                 │
│ API resolves                  │
│ Component re-renders          │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│            ASSERT             │
│                               │
│ expect()                      │
│                               │
│ Correct UI?                   │
│ Correct callback?             │
│ Correct navigation?           │
└───────────────────────────────┘
```

---

# 49. The Most Important Things to Remember 🔒

```text
Frontend Testing
=
Test what the user sees
+
Test what the user does
+
Test what behavior/results happen
```

---

## Tool responsibilities

```text
Vitest / Jest
→ Runs tests

JSDOM
→ Fake browser environment

React Testing Library
→ Render and query React UI

render()
→ Render component

screen
→ Find elements

userEvent
→ Simulate user interaction

expect()
→ Verify result

vi.fn()
→ Create trackable mock function

findBy()
→ Wait for async UI

Mock API
→ Control external dependency behavior
```

---

# 50. Final Interview Answer 🔥

If someone asks:

> **How do you approach frontend testing?**

A strong answer:

> "I primarily test components from the user's perspective rather than testing implementation details. I verify the initial UI, simulate user interactions, and assert the resulting UI or externally observable behavior. For asynchronous flows, I test loading, success, and error states while mocking external dependencies such as APIs. I use unit tests for isolated business logic, component and integration tests for UI behavior and state interactions, and E2E tests for critical user journeys. I focus especially on business-critical flows and boundary conditions rather than chasing coverage numbers."

---

## For your current revision, the practical takeaway

Bhai, **testing mein abhi aur rabbit hole mein ghusne ki zarurat nahi**. Tere level ke liye ye lock kar:

```text
1. GIVEN → WHEN → THEN

2. Render component

3. Find UI using screen

4. Simulate user using userEvent

5. Assert behavior using expect

6. getBy = exists now
   queryBy = may not exist
   findBy = wait for async

7. vi.fn() = mock/track a function

8. Mock external dependencies

9. Test user-visible behavior

10. Test critical business logic and boundaries

11. Unit → isolated logic
    Component/Integration → UI behavior
    E2E → complete user journey
```

**Bas ye intuition solid hai toh React testing ka foundation tere liye done hai.** Next time actual production feature—jaise tera Gamification component—test karega toh ye concepts automatically connect honge.

---

Yes bhai. Since you want to **finish React Testing in one shot**, let's make this a proper **8+ YOE frontend interview + production-level chapter**.

The goal is not memorizing Testing Library APIs. The goal is:

> **Given a frontend feature, know what to test, how to test it, what to mock, what not to mock, and how to design maintainable tests.**

---

# React Testing — Complete Deep Dive

## 0. The Core Mental Model

Everything starts here:

```text
              Component
                  │
                  ▼
             Initial UI
                  │
                  ▼
             User Action
                  │
                  ▼
          Component Behavior
                  │
                  ▼
              UI Update
                  │
                  ▼
             Assertion
```

Or:

```text
ARRANGE
   ↓
ACT
   ↓
ASSERT
```

Example:

```text
Arrange → Render LoginForm

Act → User types email + clicks Login

Assert → onLogin receives correct email
```

---

# 1. What Are We Actually Testing?

Consider:

```jsx
function LoginForm({ onLogin }) {
  const [email, setEmail] = useState("");

  return (
    <form>
      <input />
      <button>Login</button>
    </form>
  );
}
```

We **don't primarily care** that:

```text
useState was called
handleSubmit exists
email variable exists
```

We care that:

```text
User enters email
       ↓
User clicks Login
       ↓
Login happens
```

So:

### ❌ Implementation-oriented

```text
Did handleSubmit execute?
Did setEmail execute?
How many times did useState run?
```

### ✅ Behavior-oriented

```text
Can user enter email?
Can user submit?
Does validation appear?
Does login callback receive email?
Does loading state appear?
Does error appear?
```

This distinction becomes **very important at 8+ YOE**.

---

# 2. Testing Stack

Our stack:

```text
Vitest
   +
JSDOM
   +
React Testing Library
   +
user-event
   +
jest-dom
```

Think:

```text
Vitest
→ Runs tests

JSDOM
→ Fake browser

React Testing Library
→ Render + query UI

user-event
→ Simulate user

jest-dom
→ DOM assertions
```

---

# 3. Test Runner — Vitest

Example:

```js
describe("LoginForm", () => {
  test("shows validation error", () => {});
});
```

Vitest handles:

```text
Finding tests
Executing tests
Mocks
Assertions
Setup/cleanup
Watch mode
Reporting
```

Useful APIs:

```js
describe();
test();
it();

beforeEach();
afterEach();

beforeAll();
afterAll();

expect();

vi.fn();
vi.mock();
```

---

# 4. JSDOM

Node doesn't naturally have:

```js
window;
document;
HTMLElement;
button;
input;
```

JSDOM provides a browser-like environment.

```text
Node
 ↓
JSDOM
 ↓
window
document
DOM
events
```

So:

```jsx
render(<LoginForm />);
```

creates the component's DOM inside JSDOM.

---

# 5. `render()`

```js
render(<LoginForm />);
```

Conceptually:

```text
React component
      ↓
React rendering
      ↓
JSDOM DOM
```

You can also render with props:

```jsx
render(<LoginForm onLogin={mockLogin} />);
```

And providers:

```jsx
render(
  <AuthProvider>
    <LoginForm />
  </AuthProvider>,
);
```

or:

```jsx
render(
  <Provider store={store}>
    <Checkout />
  </Provider>,
);
```

---

# 6. `screen`

After rendering:

```jsx
render(<LoginForm />);
```

you need to find elements.

That's where:

```js
screen;
```

comes in.

Example:

```js
screen.getByRole("button", {
  name: /login/i,
});
```

Think:

```text
JSDOM
  ↓
Rendered UI
  ↓
screen
  ↓
Find element
```

---

# 7. Queries — VERY IMPORTANT 🔥

There are three major query families:

```text
getBy
queryBy
findBy
```

The difference is **when you expect the element to exist**.

---

## `getBy`

Use when:

> **Element should already exist.**

```js
screen.getByRole("button", {
  name: /login/i,
});
```

If found:

```text
Element returned
```

If missing:

```text
TEST FAILS
```

---

## `queryBy`

Use when:

> **Element may not exist.**

Example:

```js
expect(screen.queryByText("Invalid email")).not.toBeInTheDocument();
```

If element doesn't exist:

```text
queryBy → null
```

Perfect for testing absence.

---

## `findBy`

Use when:

> **Element will appear asynchronously.**

Example:

```js
const successMessage = await screen.findByText("Login successful");
```

Conceptually:

```text
Search
 ↓
Not there yet
 ↓
Wait
 ↓
Search again
 ↓
Appears
 ↓
Return element
```

---

# 8. The Query Decision Tree

Lock this:

```text
Should element exist immediately?
       │
      YES
       ↓
     getBy


Should element NOT exist?
       │
      YES
       ↓
    queryBy


Will element appear later?
       │
      YES
       ↓
    findBy
```

That's the basic intuition.

---

# 9. Which Query Should You Prefer?

Preferred order is generally based on how users/accessibility semantics perceive the UI.

### First preference

```js
getByRole();
```

Example:

```js
screen.getByRole("button", {
  name: /login/i,
});
```

### Then

```js
getByLabelText();
```

For form fields:

```js
screen.getByLabelText("Email");
```

### Then

```js
getByText();
```

```js
screen.getByText("Welcome");
```

### Other useful queries

```js
getByPlaceholderText();
getByDisplayValue();
getByAltText();
```

### Last resort

```js
getByTestId();
```

Example:

```js
screen.getByTestId("checkout-button");
```

Don't make `data-testid` your default strategy.

---

# 10. Why `getByRole()` Is Powerful

Suppose:

```jsx
<button>Login</button>
```

Test:

```js
screen.getByRole("button", {
  name: /login/i,
});
```

You're testing it approximately the way an accessible user interface exposes it:

```text
Role = button
Accessible name = Login
```

This gives you an additional benefit:

> Your tests can expose accessibility problems.

---

# 11. `user-event`

Import:

```js
import userEvent from "@testing-library/user-event";
```

Setup:

```js
const user = userEvent.setup();
```

Then:

```js
await user.click(button);
```

Typing:

```js
await user.type(input, "avinash@test.com");
```

Keyboard:

```js
await user.keyboard("{Enter}");
```

Tab:

```js
await user.tab();
```

Select:

```js
await user.selectOptions(select, "india");
```

---

# 12. `fireEvent` vs `userEvent`

You'll see both.

### `fireEvent`

Directly fires an event:

```js
fireEvent.click(button);
```

### `userEvent`

Models user interaction more realistically:

```js
await user.click(button);
```

Generally prefer:

```text
userEvent
```

for user interactions.

Mental model:

```text
fireEvent
→ "Fire this event"

userEvent
→ "Behave like a user"
```

---

# 13. Assertions

Vitest:

```js
expect(value);
```

jest-dom gives useful DOM matchers.

### Exists

```js
expect(element).toBeInTheDocument();
```

### Visible

```js
expect(element).toBeVisible();
```

### Disabled

```js
expect(button).toBeDisabled();
```

### Text

```js
expect(element).toHaveTextContent("Login");
```

### Input value

```js
expect(input).toHaveValue("avinash@test.com");
```

### Attribute

```js
expect(input).toHaveAttribute("type", "email");
```

---

# 14. Our Login Component

Let's keep this as our running production-style example.

```jsx
import { useState } from "react";

export default function LoginForm({ onLogin }) {
  const [email, setEmail] = useState("");
  const [error, setError] = useState("");

  function handleSubmit(event) {
    event.preventDefault();

    if (!email) {
      setError("Email is required");
      return;
    }

    onLogin(email);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="email">Email</label>

      <input
        id="email"
        type="email"
        value={email}
        onChange={(event) => {
          setEmail(event.target.value);
          setError("");
        }}
      />

      {error && <p role="alert">{error}</p>}

      <button type="submit">Login</button>
    </form>
  );
}
```

---

# 15. Test: Validation

```jsx
test("shows error when email is empty", async () => {
  const user = userEvent.setup();

  render(<LoginForm onLogin={() => {}} />);

  const button = screen.getByRole("button", { name: /login/i });

  await user.click(button);

  expect(screen.getByRole("alert")).toHaveTextContent("Email is required");
});
```

Flow:

```text
Render
 ↓
Find button
 ↓
Click
 ↓
React validation runs
 ↓
State changes
 ↓
UI updates
 ↓
Find alert
 ↓
Assert text
```

---

# 16. `vi.fn()` — Mock Function

We already covered this deeply.

```js
const onLogin = vi.fn();
```

This creates a function that tracks usage.

```text
call?
arguments?
number of calls?
```

Example:

```js
onLogin("avinash@test.com");
```

Conceptually:

```js
onLogin.mock.calls;
```

becomes:

```js
[["avinash@test.com"]];
```

---

# 17. Testing Callback Props

```js
test("calls onLogin with entered email", async () => {
  const user = userEvent.setup();

  const onLogin = vi.fn();

  render(<LoginForm onLogin={onLogin} />);

  const input = screen.getByLabelText("Email");

  await user.type(input, "avinash@test.com");

  await user.click(
    screen.getByRole("button", {
      name: /login/i,
    }),
  );

  expect(onLogin).toHaveBeenCalledWith("avinash@test.com");
});
```

---

# 18. What Exactly Are We Testing Here?

Not:

```text
handleSubmit()
```

Not:

```text
setEmail()
```

Not:

```text
useState()
```

We're testing:

```text
User behavior
      ↓
Application behavior
      ↓
External observable result
```

That's the philosophy.

---

# 19. Async Testing

Real application:

```jsx
async function handleSubmit() {
  setLoading(true);

  try {
    await login(email);

    setSuccess(true);
  } catch {
    setError("Login failed");
  } finally {
    setLoading(false);
  }
}
```

Now UI:

```text
Normal
 ↓
Loading
 ↓
Success
```

or:

```text
Normal
 ↓
Loading
 ↓
Error
```

We need asynchronous tests.

---

# 20. Example Async Test

Suppose after API success:

```text
Welcome back!
```

appears.

Test:

```js
await user.click(button);

expect(await screen.findByText("Welcome back!")).toBeInTheDocument();
```

Why `findBy`?

Because:

```text
Immediately after click:

Welcome back ❌

API completes:

Welcome back ✅
```

So:

```text
getBy
→ immediately

findBy
→ eventually
```

---

# 21. `waitFor`

Sometimes you need to wait for a more complex condition.

```js
await waitFor(() => {
  expect(onLogin).toHaveBeenCalled();
});
```

Mental model:

```text
waitFor(callback)
       ↓
Run assertion
       ↓
Doesn't pass?
       ↓
Wait
       ↓
Retry
       ↓
Pass / timeout
```

Don't use `waitFor` everywhere.

If you're simply waiting for an element to appear:

```js
findBy*
```

is often clearer.

---

# 22. Mocking APIs

Suppose:

```js
await fetch("/api/login");
```

You don't want your test to hit the real backend.

Why?

```text
Slow
Unstable
Network dependency
Data dependency
Production side effects
```

So we mock the network boundary.

For modern frontend testing, **Mock Service Worker (MSW)** is a strong approach.

Conceptually:

```text
Component
   ↓
fetch("/api/login")
   ↓
MSW intercepts
   ↓
Fake response
   ↓
Component receives response
```

This is often better than mocking every internal API function because you're testing more of the real application flow.

---

# 23. Mocking a Module

Vitest:

```js
vi.mock("./api", () => ({
  login: vi.fn(),
}));
```

Now imported `login()` can be controlled.

But don't blindly mock everything.

That's a senior-level point.

---

# 24. Mocking Philosophy

Bad:

```text
Mock everything
 ↓
Test passes
 ↓
Production breaks
```

Because your test isn't exercising enough real behavior.

Better:

```text
Mock external boundaries
Keep internal behavior real
```

For example:

```text
Database
External API
Browser-specific APIs
Third-party service
Time
Randomness
```

can often be controlled.

But don't mock:

```text
Every React hook
Every component
Every internal function
```

just to make tests easier.

---

# 25. Component + Context

Suppose:

```jsx
const { user } = useContext(AuthContext);
```

You cannot simply:

```js
render(<Profile />);
```

if the component requires a provider.

Create a test wrapper:

```jsx
function renderWithAuth(ui, user) {
  return render(
    <AuthContext.Provider value={{ user }}>{ui}</AuthContext.Provider>,
  );
}
```

Then:

```js
renderWithAuth(<Profile />, {
  name: "Avinash",
});
```

Mental model:

```text
Production:

Provider
   ↓
Component


Test:

Fake Provider
   ↓
Controlled test state
   ↓
Component
```

---

# 26. Redux Testing

Same idea.

Production:

```jsx
<Provider store={store}>
  <App />
</Provider>
```

Test:

```jsx
render(
  <Provider store={testStore}>
    <Cart />
  </Provider>,
);
```

Then:

```js
const count = screen.getByText("Cart (2)");
```

For Redux-connected components, you generally want to test **observable behavior**, not Redux internals.

---

# 27. Don't Test Redux Itself

Avoid tests like:

```text
Did Redux reducer run?
Did useSelector subscribe?
Did dispatch internally call listener?
```

Those are library implementation details.

Instead:

```text
User adds product
 ↓
Cart updates
 ↓
UI shows Cart (1)
```

That's your application behavior.

---

# 28. Custom Hooks

Suppose:

```js
function useCartTotal(items) {
  return items.reduce((total, item) => total + item.price, 0);
}
```

A custom hook can be tested directly when its behavior is sufficiently complex or valuable independently.

But ask:

> Does it have meaningful independent behavior?

If it's trivial:

```js
const value = useSomething();
return value;
```

you may get more value from testing the component that consumes it.

---

# 29. Unit vs Integration vs E2E

This is **very important for 8+ YOE**.

## Unit Test

Small isolated piece.

```text
utility function
pure transformation
complex hook logic
```

Example:

```js
calculateCartTotal(items);
```

---

## Component / Integration Test

Multiple pieces work together.

```text
Component
+
Context
+
Redux
+
Mock API
```

Example:

```text
Checkout
 ↓
User clicks Pay
 ↓
API mocked
 ↓
Success UI
```

---

## E2E

Real browser + real application flow.

Example:

```text
Open website
 ↓
Login
 ↓
Search product
 ↓
Add to cart
 ↓
Checkout
 ↓
Payment
```

Tools might include:

```text
Playwright
Cypress
```

---

# 30. Testing Pyramid

Conceptually:

```text
             /\
            /  \
           / E2E\
          /------\
         /        \
        /Integration\
       /------------\
      /              \
     /      Unit      \
    /__________________\
```

Generally:

```text
Many unit tests
↓
Good number of integration tests
↓
Fewer E2E tests
```

Why?

E2E tests are typically:

```text
Slower
More expensive
More brittle
More environment-dependent
```

But don't interpret the pyramid as:

> "E2E is bad."

It isn't.

Critical user journeys absolutely deserve E2E coverage.

---

# 31. What Should a Frontend Team Test?

For a production component:

### User-visible states

```text
Initial
Loading
Success
Error
Empty
Disabled
```

### User interactions

```text
Click
Type
Select
Keyboard
Submit
Navigation
```

### Business rules

```text
Discount calculation
Validation
Permissions
Conditional UI
```

### Integration boundaries

```text
API
Context
Redux
Router
Browser APIs
```

---

# 32. Example Production Component Test Matrix

Imagine Checkout:

```text
Checkout
```

Tests:

```text
✓ renders cart items

✓ displays total

✓ disables Pay button when cart empty

✓ shows validation error for invalid address

✓ shows loading state during payment

✓ prevents duplicate submission

✓ shows success after payment

✓ shows API error

✓ redirects after successful payment
```

This is far more useful than:

```text
✓ useState called
✓ handleSubmit called
✓ calculateTotal called
```

---

# 33. Testing Loading State

Suppose:

```jsx
{
  loading && <span>Processing...</span>;
}
```

Test:

```js
expect(screen.getByText("Processing...")).toBeInTheDocument();
```

You can also verify:

```js
expect(button).toBeDisabled();
```

This is valuable because loading state is a real user-visible behavior.

---

# 34. Testing Error State

```js
expect(await screen.findByRole("alert")).toHaveTextContent("Payment failed");
```

Again:

```text
User experience
        ↓
Assertion
```

---

# 35. Testing Absence

Suppose initially there is no error:

```js
expect(screen.queryByRole("alert")).not.toBeInTheDocument();
```

Notice:

```text
queryBy
```

because we're testing:

> "This element should NOT exist."

---

# 36. `getBy` vs `queryBy` vs `findBy` — Interview Answer

If interviewer asks:

> Explain the difference.

Say:

> "`getBy` is for elements expected to exist synchronously and throws if they don't. `queryBy` is useful when the element may not exist, especially for asserting absence. `findBy` is asynchronous and waits for an element to appear."

That's a clean senior answer.

---

# 37. `beforeEach`

Suppose multiple tests need the same setup:

```js
let user;

beforeEach(() => {
  user = userEvent.setup();
});
```

Then:

```js
test(...);
test(...);
test(...);
```

But don't overuse global setup.

Keep tests easy to understand.

---

# 38. Test Isolation

Each test should be independent.

Bad:

```text
Test 1 modifies global state
       ↓
Test 2 relies on Test 1
```

Good:

```text
Test 1
Independent

Test 2
Independent

Test 3
Independent
```

If tests depend on execution order, your test suite becomes fragile.

---

# 39. Cleanup

React Testing Library generally handles cleanup integration in modern setups, but understand the principle:

```text
Test
 ↓
Render
 ↓
Test finishes
 ↓
DOM cleaned
 ↓
Next test starts clean
```

You don't want:

```text
Test 1 DOM
+
Test 2 DOM
```

interfering with each other.

---

# 40. Fake Timers

Useful when component uses:

```js
setTimeout();
setInterval();
```

Vitest:

```js
vi.useFakeTimers();
```

Then:

```js
vi.advanceTimersByTime(1000);
```

Useful for:

```text
Debounce
Throttle
Countdown
Auto-dismiss notification
Polling
```

Don't use fake timers unless the behavior requires them.

---

# 41. Testing Debounced Search

Real application:

```text
User types
 ↓
wait 300ms
 ↓
API search
```

Test can control time:

```js
vi.useFakeTimers();

await user.type(input, "iphone");

vi.advanceTimersByTime(300);
```

Then assert API/search behavior.

This is a classic production testing scenario.

---

# 42. Testing Accessibility

Good tests naturally help with accessibility.

Example:

```js
screen.getByRole("button", {
  name: "Submit",
});
```

If the button has no accessible name, the test may expose the problem.

For forms:

```js
screen.getByLabelText("Email");
```

encourages correctly associated labels.

This is a nice side benefit of behavior-oriented testing.

---

# 43. Common Testing Mistakes

### Mistake 1

Testing implementation:

```js
expect(setState).toHaveBeenCalled();
```

Avoid.

---

### Mistake 2

Using test IDs everywhere:

```js
getByTestId();
```

Prefer semantic queries.

---

### Mistake 3

Mocking everything.

```text
Mock component
Mock hook
Mock context
Mock API
Mock utility
```

Now you're barely testing anything.

---

### Mistake 4

Testing library internals.

```text
Did useSelector subscribe?
Did Context notify?
Did React reconcile?
```

No.

---

### Mistake 5

Huge tests.

```text
One test
 ↓
Login
 ↓
Search
 ↓
Cart
 ↓
Checkout
 ↓
Payment
```

Hard to debug.

Break behavior into focused tests.

---

# 44. A Good Production Test

Good test:

```jsx
test("shows payment error when payment fails", async () => {
  const user = userEvent.setup();

  render(<Checkout />);

  await user.click(
    screen.getByRole("button", {
      name: /pay now/i,
    }),
  );

  expect(await screen.findByRole("alert")).toHaveTextContent("Payment failed");
});
```

Read it like a user:

```text
Render checkout
 ↓
User clicks Pay Now
 ↓
Payment fails
 ↓
Error appears
```

That's a strong test.

---

# 45. Senior Engineer Testing Strategy

At 8+ YOE, interviewer may ask:

> "How would you test a complex feature?"

Don't immediately start writing tests.

First identify the behavior matrix.

For example:

```text
             Initial
                │
        ┌───────┼────────┐
        ↓       ↓        ↓
      Empty   Loading   Loaded
                │
             ┌──┴──┐
             ↓     ↓
          Success Error
```

Then:

```text
Happy paths
Edge cases
Error states
Permissions
Accessibility
Async behavior
Concurrency / duplicate actions
```

Then decide:

```text
Unit?
Integration?
E2E?
```

---

# 46. Example: E-commerce Product Page

A senior test strategy might be:

### Unit

```text
calculateDiscount()
calculateFinalPrice()
validateCoupon()
```

### Component/Integration

```text
Product renders

Size selection works

Quantity changes

Add to cart updates UI

Out-of-stock state appears

Coupon error appears
```

### E2E

```text
Search product
 ↓
Open product
 ↓
Select size
 ↓
Add to cart
 ↓
Checkout
```

This is how you avoid both extremes:

```text
Testing nothing
```

and

```text
Testing every line
```

---

# 47. Test Coverage

Coverage tells you:

```text
Which code executed during tests?
```

Common metrics:

```text
Statements
Branches
Functions
Lines
```

But:

> **100% coverage does NOT mean 100% confidence.**

You can have:

```text
100% code coverage
+
terrible tests
```

Example:

```js
function calculateDiscount(price) {
  if (price > 1000) {
    return 100;
  }

  return 0;
}
```

You need tests for:

```text
price > 1000
price <= 1000
```

That's **branch thinking**, not just line coverage.

---

# 48. Testing vs Debugging

Testing gives:

```text
Regression protection
```

Debugging gives:

```text
Root cause investigation
```

If a test fails:

```text
Don't blindly change test
```

Ask:

```text
Did behavior change intentionally?
Did implementation break?
Is test incorrect?
Is mock stale?
Is timing wrong?
Is environment wrong?
```

Senior engineers treat failing tests as **signals**, not annoyances.

---

# 49. The Golden Rule 🔒

Whenever writing a frontend test, ask:

> **"If I completely rewrite the internal implementation but preserve the same user behavior, should this test still pass?"**

If:

### Yes

Probably a good behavior-oriented test.

### No

Maybe you're testing implementation details.

Example:

```text
useState → useReducer
```

If UI behavior stays the same:

```text
Good test → should still pass.
```

If your test breaks:

```text
expect(useState).toHaveBeenCalled()
```

that's a smell.

---

# 50. Final React Testing Architecture

Lock this:

```text
                    TEST RUNNER
                      Vitest
                        │
                        ▼
                  TEST ENVIRONMENT
                      JSDOM
                        │
                        ▼
                  RENDER COMPONENT
                        │
                        ▼
                React Testing Library
                        │
               ┌────────┴────────┐
               ▼                 ▼
            screen          user-event
               │                 │
               │                 │
          Find UI           User action
               │                 │
               └────────┬────────┘
                        ▼
                 React behavior
                        │
                        ▼
                  UI changes
                        │
                        ▼
                     expect()
                        │
                        ▼
                    PASS / FAIL
```

---

# 🔥 The entire chapter in 15 lines

```text
1. Test behavior, not implementation.

2. Arrange → Act → Assert.

3. Vitest runs the tests.

4. JSDOM provides a fake browser.

5. render() renders React into that environment.

6. screen queries the rendered UI.

7. userEvent simulates realistic user interactions.

8. getBy = expected immediately.

9. queryBy = may not exist / absence.

10. findBy = appears asynchronously.

11. expect() verifies behavior.

12. vi.fn() creates observable mock functions.

13. Mock external boundaries, not everything.

14. Use unit + integration + E2E strategically.

15. At senior level, design the test strategy before writing tests.
```

---

# 🎯 What I'd consider "React Testing DONE" for you

Given your **8+ YOE target**, you don't need to memorize 50 Testing Library methods.

You should be able to take a production component and reason:

```text
What behavior does this component have?
        ↓
What are its states?
        ↓
What can the user do?
        ↓
What can go wrong?
        ↓
What dependencies does it have?
        ↓
What should I mock?
        ↓
What should I keep real?
        ↓
Should this be unit/integration/E2E?
        ↓
How do I make the test resilient?
```

That's the **senior-level testing intuition** we're after. 🔥

And importantly, your next React topics can now cleanly be:

```text
React 19
   ↓
Component Architecture
   ↓
Design Patterns
   ↓
React Performance
   ↓
Bundle Splitting
   ↓
Webpack
   ↓
Tree Shaking
   ↓
Deep Frontend Performance
```

**React Testing can be considered conceptually complete after this.**

---

Absolutely bhai. 🔥
I’ll make this as a **single master revision sheet** of everything we’ve covered in the Frontend journey so far — from the beginning of this chat/project up to **React Testing**.

I’ll keep it **interview-oriented + production-oriented**, not just definitions.

# 🚀 Frontend Master Revision Sheet

### React → State Management → Redux → Testing

---

# 1. React Rendering — Core Mental Model

## 1.1 Re-render ≠ DOM update

This is one of the most important React concepts.

When a component re-renders:

```jsx
function App() {
  return <h1>Hello</h1>;
}
```

React does roughly:

```text
State/Props/Context update
        ↓
Component function executes
        ↓
New React element tree
        ↓
Reconciliation
        ↓
Compare with previous tree
        ↓
If required → Commit
        ↓
Actual DOM changes
```

### Important

A component function executing does **NOT** mean:

> Browser DOM was changed.

Example:

```jsx
const [count, setCount] = useState(0);

setCount(1);
```

React may execute:

```jsx
<App />
```

again, but if resulting DOM is equivalent, React doesn't need to modify the DOM.

---

# 2. Parent Re-render → Child Re-render

Consider:

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  return (
    <>
      <button onClick={() => setCount(count + 1)}>{count}</button>

      <Child />
    </>
  );
}
```

When `count` changes:

```text
Parent state changes
      ↓
Parent re-renders
      ↓
Child participates in reconciliation
```

Without optimization, `Child` can execute again even though it has no changed props.

---

# 3. React.memo

`React.memo()` allows React to skip rendering a component when its props haven't changed.

```jsx
const Child = React.memo(function Child({ name }) {
  return <div>{name}</div>;
});
```

If:

```jsx
<Child name="Avinash" />
```

remains the same:

```text
Parent re-render
      ↓
Child props comparison
      ↓
Same props
      ↓
Skip Child render
```

### But remember

`React.memo` primarily protects against **parent-driven prop updates**.

It doesn't mean:

> This component can never re-render.

A component can still update because of:

- its own state
- context
- external store subscription
- other React update mechanisms

---

# 4. React.memo and Context

Important interview trap.

```jsx
const Child = React.memo(() => {
  const theme = useContext(ThemeContext);

  return <div>{theme}</div>;
});
```

Even though `Child` is memoized:

```text
Context changes
      ↓
Context consumer is affected
      ↓
Child can re-render
```

So:

> `React.memo` does not block context updates.

---

# 5. useCallback

`useCallback()` memoizes a **function reference**.

```jsx
const handleClick = useCallback(() => {
  console.log("clicked");
}, []);
```

Without:

```jsx
const handleClick = () => {};
```

Every render creates a new function:

```text
render 1 → function A
render 2 → function B
render 3 → function C
```

With `useCallback`:

```text
render 1 → function A
render 2 → same A
render 3 → same A
```

until dependencies change.

```jsx
const handleClick = useCallback(() => {
  doSomething(userId);
}, [userId]);
```

When `userId` changes:

```text
new function reference
```

---

# 6. React.memo + useCallback

Classic combination:

```jsx
const Child = React.memo(({ onClick }) => {
  return <button onClick={onClick}>Click</button>;
});
```

Parent:

```jsx
const handleClick = useCallback(() => {
  console.log("clicked");
}, []);
```

Why?

Without `useCallback`:

```text
Parent re-render
   ↓
new function reference
   ↓
Child receives different prop
   ↓
React.memo can't bail out
```

With `useCallback`:

```text
Parent re-render
   ↓
same function reference
   ↓
same props
   ↓
React.memo can bail out
```

### But don't blindly use it.

`useCallback` itself has:

- dependency tracking
- comparison overhead
- complexity
- readability cost

Use it when it actually helps.

---

# 7. children Wrapper Pattern

We discussed an interesting optimization.

Instead of:

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  return (
    <Wrapper>
      <Child />
    </Wrapper>
  );
}
```

The idea is that `Child` can already exist as a React element passed through `children`.

Conceptually:

```text
Parent creates Child element
        ↓
Wrapper receives it as children
        ↓
Wrapper re-renders
        ↓
Same children reference can be reused
```

This can help avoid unnecessary child work in certain component structures.

### Mental model

Think:

> **Pass already-created UI down instead of forcing a component to be recreated from inside the updating wrapper.**

---

# 8. State Placement

A major architecture principle:

> **Keep state as close as possible to where it is needed.**

### Case 1 — One component needs it

```jsx
function SearchBox() {
  const [query, setQuery] = useState("");
}
```

Use:

```text
useState
```

---

### Case 2 — Multiple nearby components need it

Lift state:

```text
        Parent
       /      \
   Search     Results
```

State belongs in:

```text
Parent
```

---

### Case 3 — Many distant components need it

Use something like:

```text
Context
Redux
Zustand
etc.
```

depending on the problem.

### Core principle

Don't globally store everything.

Bad:

```text
Every state → Redux
```

Better:

```text
Local state → local
Shared subtree state → Context
Complex shared business state → external store
```

---

# 9. useReducer

`useReducer` is useful when state transitions become complex.

Instead of:

```jsx
const [name, setName] = useState("");
const [email, setEmail] = useState("");
const [loading, setLoading] = useState(false);
const [error, setError] = useState(null);
```

You can model transitions:

```jsx
const [state, dispatch] = useReducer(reducer, initialState);
```

Reducer:

```js
function reducer(state, action) {
  switch (action.type) {
    case "LOGIN_START":
      return {
        ...state,
        loading: true,
      };

    case "LOGIN_SUCCESS":
      return {
        ...state,
        loading: false,
        user: action.payload,
      };

    case "LOGIN_ERROR":
      return {
        ...state,
        loading: false,
        error: action.payload,
      };

    default:
      return state;
  }
}
```

### Mental model

`useState`:

> "Change this value."

`useReducer`:

> "Given this event/action, what should the new state be?"

---

# 10. useTransition

`useTransition` allows React to mark updates as non-urgent.

Example:

```jsx
const [isPending, startTransition] = useTransition();

function handleSearch(value) {
  setInput(value);

  startTransition(() => {
    setSearchQuery(value);
  });
}
```

Conceptually:

```text
User typing
   ↓
Urgent update
   ↓
Input stays responsive

Search results
   ↓
Non-urgent update
   ↓
React can prioritize appropriately
```

### Important

It doesn't make the operation itself magically faster.

It changes **update priority**.

---

# 11. State Management Ladder

This became one of our key mental models.

```text
useState
   ↓
useReducer
   ↓
Context
   ↓
Redux / External Store
```

Not necessarily:

> "Higher = better."

Instead:

### useState

Simple local state.

### useReducer

Complex local state transitions.

### Context

Share values/state across a React subtree.

### Redux

Centralized external application state with predictable updates and selective subscriptions.

---

# 12. Context

Context solves the problem of passing data through many intermediate components.

Without Context:

```text
App
 ↓
Layout
 ↓
Page
 ↓
Section
 ↓
Button
```

Props may have to travel through components that don't actually need the value.

That's prop drilling.

Context:

```jsx
<ThemeContext.Provider value={theme}>...</ThemeContext.Provider>
```

Consumer:

```jsx
const theme = useContext(ThemeContext);
```

---

# 13. Context Mental Model

The analogy we used:

### Water pipeline 🚰

Suppose one pipeline supplies water to an entire building.

```text
Pipeline
 ├── Room A
 ├── Room B
 ├── Room C
 └── Room D
```

Having access to the pipeline doesn't mean every room fills a bucket.

Only consumers that actually consume the value matter.

But:

> Context updates have their own subscription/update semantics.

Don't oversimplify Context as "everyone re-renders no matter what."

---

# 14. Redux

Redux is an **external centralized state management system**.

Basic architecture:

```text
             ┌────────────┐
             │   Store    │
             └─────┬──────┘
                   │
              getState()
                   │
          ┌────────▼────────┐
          │     React       │
          │   Components    │
          └────────┬────────┘
                   │
                dispatch
                   │
          ┌────────▼────────┐
          │    Reducer      │
          └────────┬────────┘
                   │
              New State
                   ↓
                 Store
```

---

# 15. Redux Store

Store holds application state in memory.

Example:

```js
{
  user: {...},
  cart: {...},
  products: {...}
}
```

### Important

Redux Store ≠ Database.

Database:

```text
persistent storage
```

Redux:

```text
runtime application state
```

Page refresh generally destroys the in-memory Redux state unless persistence is explicitly added.

---

# 16. Redux Action

An action describes:

> What happened?

Example:

```js
{
  type: "cart/addItem",
  payload: product
}
```

Action isn't supposed to directly modify state.

It describes an event/state transition request.

---

# 17. dispatch()

`dispatch()` sends the action into Redux.

```js
dispatch(addItem(product));
```

Flow:

```text
dispatch(action)
      ↓
Redux store
      ↓
reducer
      ↓
new state
      ↓
listeners notified
```

---

# 18. Reducer

Reducer:

```js
(state, action) => newState;
```

It should be predictable/pure.

Example:

```js
function counterReducer(state, action) {
  switch (action.type) {
    case "increment":
      return {
        ...state,
        count: state.count + 1,
      };

    default:
      return state;
  }
}
```

### Reducer should not:

- call APIs
- modify external variables
- perform random side effects
- mutate state directly in traditional Redux

---

# 19. Redux Subscriber

One thing we went deep into:

Redux does **not** use:

```js
addEventListener();
```

for its store.

Instead:

```js
store.subscribe(listener);
```

Redux internally keeps listener references.

Conceptually:

```js
const listeners = [];

function subscribe(listener) {
  listeners.push(listener);
}
```

After dispatch:

```js
listeners.forEach((listener) => listener());
```

So:

> Subscriber is basically a callback/function registered with the store.

---

# 20. Redux Under the Hood

Simplified:

```js
function createStore(reducer, initialState) {
  let state = initialState;
  const listeners = [];

  function getState() {
    return state;
  }

  function dispatch(action) {
    state = reducer(state, action);

    listeners.forEach((listener) => {
      listener();
    });

    return action;
  }

  function subscribe(listener) {
    listeners.push(listener);

    return function unsubscribe() {
      const index = listeners.indexOf(listener);

      if (index !== -1) {
        listeners.splice(index, 1);
      }
    };
  }

  return {
    getState,
    dispatch,
    subscribe,
  };
}
```

### Key insight

The store doesn't magically detect changes.

`dispatch()` causes:

```text
reducer
 ↓
state replacement
 ↓
notify subscribers
```

---

# 21. React-Redux

React itself doesn't understand Redux.

React-Redux connects them.

Important APIs:

```jsx
<Provider store={store}>
  <App />
</Provider>
```

Then:

```jsx
const dispatch = useDispatch();

const items = useSelector((state) => state.cart.items);
```

---

# 22. useSelector()

This was an important discussion.

```jsx
const items = useSelector((state) => state.cart.items);
```

It means:

> Subscribe to the Redux store and select the piece of state this component cares about.

Flow:

```text
Redux dispatch
      ↓
Store state changes
      ↓
React-Redux notification
      ↓
selector runs
      ↓
compare previous selected value
      ↓
changed?
   ├── NO → don't update component
   └── YES → React update
```

---

# 23. Why Select Only What You Need?

Prefer:

```jsx
const items = useSelector((state) => state.cart.items);
```

instead of:

```jsx
const cart = useSelector((state) => state.cart);
```

if the component only needs `items`.

Why?

Because you want the component's subscription to be as precise as possible.

---

# 24. Referential Equality

Redux selectors commonly rely on reference equality.

Example:

```js
const items = state.cart.items;
```

If reference stays:

```text
old === new
```

then selector result is considered unchanged.

But:

```js
const data = {
  items: state.cart.items,
};
```

creates a new object:

```text
old object !== new object
```

even if the contents are identical.

Therefore:

```jsx
useSelector((state) => ({
  items: state.cart.items,
}));
```

can cause unnecessary updates unless handled with appropriate equality/memoization.

---

# 25. Redux Toolkit

Modern Redux generally uses **Redux Toolkit (RTK)**.

RTK doesn't replace Redux architecture.

It makes Redux easier and safer to write.

Core APIs:

```text
configureStore
createSlice
createAsyncThunk
```

---

# 26. createSlice()

Instead of manually writing:

```text
action types
action creators
reducers
```

RTK lets you define them together.

Example:

```js
const cartSlice = createSlice({
  name: "cart",

  initialState: {
    items: [],
  },

  reducers: {
    addItem(state, action) {
      state.items.push(action.payload);
    },

    removeItem(state, action) {
      state.items = state.items.filter((item) => item.id !== action.payload);
    },
  },
});
```

Then:

```js
export const { addItem, removeItem } = cartSlice.actions;
```

---

# 27. Immer

This looks like mutation:

```js
state.items.push(item);
```

But Redux Toolkit uses **Immer**.

Immer tracks the mutation-like operations and produces an immutable next state.

Mental model:

```text
You write mutation-like code
          ↓
Immer tracks changes
          ↓
New immutable state produced
```

---

# 28. configureStore()

Example:

```js
const store = configureStore({
  reducer: {
    cart: cartReducer,
    user: userReducer,
  },
});
```

Then:

```jsx
<Provider store={store}>
  <App />
</Provider>
```

---

# 29. Complete Redux Flow

Example:

```jsx
dispatch(addItem(product));
```

Flow:

```text
Component
   ↓
dispatch(addItem(product))
   ↓
Action
{
  type: "cart/addItem",
  payload: product
}
   ↓
Reducer
   ↓
Immer
   ↓
New immutable state
   ↓
Redux Store updated
   ↓
Subscribers notified
   ↓
useSelector() runs
   ↓
Selected value comparison
   ↓
If changed → component re-renders
```

🔥 This is the complete mental model.

---

# 30. React Testing — Big Picture

We then moved into testing.

The main philosophy:

> **Test what the user sees and does, not how the component is internally implemented.**

Bad mindset:

```text
Did useState execute?
Did handleSubmit execute?
Was this exact internal function called?
```

Better:

```text
User submits form
        ↓
Error appears
```

or:

```text
User enters email
        ↓
User clicks Login
        ↓
Login callback receives email
```

---

# 31. Testing Stack

We covered:

| Tool                      | Responsibility                |
| ------------------------- | ----------------------------- |
| Vitest                    | Test runner/assertion/mocking |
| JSDOM                     | Fake browser DOM              |
| React Testing Library     | Render/query React UI         |
| @testing-library/jest-dom | DOM assertions                |
| user-event                | Realistic user interactions   |

Setup:

```bash
yarn add -D vitest jsdom@29 @testing-library/react @testing-library/dom @testing-library/jest-dom @testing-library/user-event
```

---

# 32. Vitest

Vitest:

```text
Find tests
   ↓
Execute tests
   ↓
Provide assertions
   ↓
Report pass/fail
```

Example:

```js
test("adds numbers", () => {
  expect(1 + 2).toBe(3);
});
```

---

# 33. JSDOM

Node.js doesn't have a real browser DOM.

Normally:

```js
document;
window;
input;
button;
```

don't exist like they do in a browser.

JSDOM provides a simulated DOM.

```text
Node.js
   +
JSDOM
   ↓
Browser-like DOM environment
```

---

# 34. React Testing Library

RTL lets us render the actual React component.

```jsx
render(<LoginForm />);
```

Conceptually:

```text
React component
       ↓
React renders
       ↓
JSDOM DOM
```

---

# 35. screen

`screen` provides queries against the rendered DOM.

Example:

```js
screen.getByRole("button");
```

Think:

> "Find something currently visible in the rendered UI."

---

# 36. Arrange → Act → Assert

Our fundamental testing pattern:

### Arrange

Prepare the test.

```js
const user = userEvent.setup();

render(<LoginForm />);
```

### Act

Perform user action.

```js
await user.click(loginButton);
```

### Assert

Verify result.

```js
expect(screen.getByText("Email is required")).toBeInTheDocument();
```

Mental model:

```text
Arrange
   ↓
Act
   ↓
Assert
```

---

# 37. Current LoginForm Example

Component:

```jsx
function LoginForm({ onLogin }) {
  const [email, setEmail] = useState("");
  const [error, setError] = useState("");

  function handleSubmit(event) {
    event.preventDefault();

    if (!email) {
      setError("Email is required");
      return;
    }

    onLogin(email);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="email">Email</label>

      <input
        id="email"
        type="email"
        value={email}
        onChange={(event) => {
          setEmail(event.target.value);
          setError("");
        }}
      />

      {error && <p role="alert">{error}</p>}

      <button type="submit">Login</button>
    </form>
  );
}
```

---

# 38. First Test

```jsx
test("shows error when user submits without email", async () => {
  const user = userEvent.setup();

  render(<LoginForm onLogin={() => {}} />);

  const loginButton = screen.getByRole("button", {
    name: /login/i,
  });

  await user.click(loginButton);

  expect(screen.getByText("Email is required")).toBeInTheDocument();
});
```

Flow:

```text
render()
 ↓
Actual LoginForm executes
 ↓
JSDOM contains form
 ↓
screen finds Login button
 ↓
user.click()
 ↓
handleSubmit()
 ↓
setError()
 ↓
React re-renders
 ↓
Error appears
 ↓
expect()
```

🔥 This is a **real component behavior test**.

---

# 39. Testing Library Queries

Important query families:

```text
getBy...
queryBy...
findBy...
```

---

## getBy

Use when element **should exist immediately**.

```js
screen.getByRole("button");
```

If not found:

```text
test fails immediately
```

---

## queryBy

Use when element **may not exist**.

Example:

```js
expect(screen.queryByText("Email is required")).not.toBeInTheDocument();
```

If element doesn't exist:

```text
returns null
```

---

## findBy

Use when element appears asynchronously.

```js
const message = await screen.findByText("Login successful");
```

Conceptually:

```text
wait for element
      ↓
find it
```

---

# 40. Query Priority

Prefer queries that represent how users/accessibility tools identify UI.

Typical preference:

```text
getByRole
   ↓
getByLabelText
   ↓
getByText
   ↓
getByPlaceholderText
   ↓
getByDisplayValue
   ↓
getByTestId
```

### Example

Best:

```js
screen.getByRole("button", {
  name: /login/i,
});
```

For input:

```js
screen.getByLabelText("Email");
```

Avoid unnecessarily relying on:

```js
getByTestId();
```

unless there isn't a better user-facing query.

---

# 41. getByRole

Very important for senior frontend testing.

```js
screen.getByRole("button", {
  name: /login/i,
});
```

Other examples:

```js
getByRole("textbox");
getByRole("heading");
getByRole("link");
getByRole("checkbox");
getByRole("dialog");
getByRole("alert");
```

It encourages accessible UI.

---

# 42. getByLabelText

For form inputs:

```jsx
<label htmlFor="email">
  Email
</label>

<input id="email" />
```

Test:

```js
screen.getByLabelText("Email");
```

This is excellent because it tests the actual user-facing relationship between label and input.

---

# 43. userEvent

We chose:

```js
userEvent;
```

instead of blindly using `fireEvent`.

Example:

```js
const user = userEvent.setup();

await user.type(emailInput, "avinash@test.com");

await user.click(loginButton);
```

`userEvent` models user interaction more realistically.

---

# 44. fireEvent vs userEvent

### fireEvent

Low-level event dispatch:

```js
fireEvent.click(button);
```

### userEvent

Higher-level interaction:

```js
await user.click(button);
```

For normal user behavior:

> Prefer `userEvent`.

Use `fireEvent` when you specifically need lower-level event behavior.

---

# 45. Async user interactions

With `userEvent`:

```js
const user = userEvent.setup();

await user.type(input, "hello");
await user.click(button);
```

We use `await` because user-event interactions can involve multiple underlying browser-like events.

---

# 46. Assertions

Common:

```js
expect(value).toBe(...)
expect(value).toEqual(...)
expect(value).toBeTruthy()
expect(value).toBeFalsy()
```

DOM-specific:

```js
expect(element).toBeInTheDocument();

expect(element).toBeVisible();

expect(element).toBeDisabled();

expect(element).toHaveTextContent("Hello");

expect(input).toHaveValue("abc");
```

These come from:

```js
import "@testing-library/jest-dom";
```

---

# 47. vi.fn()

This was another concept we went deep into.

```js
const onLogin = vi.fn();
```

This creates a **mock function**.

It behaves like a function but also records calls.

Example:

```js
onLogin("avinash@test.com");
```

Then:

```js
onLogin.mock.calls;
```

contains:

```js
[["avinash@test.com"]];
```

---

# 48. Callback Testing

Component:

```jsx
<LoginForm onLogin={onLogin} />
```

Test:

```js
const onLogin = vi.fn();

render(<LoginForm onLogin={onLogin} />);
```

User:

```js
await user.type(emailInput, "avinash@test.com");

await user.click(loginButton);
```

Assertion:

```js
expect(onLogin).toHaveBeenCalledWith("avinash@test.com");
```

Mental model:

```text
vi.fn()
   ↓
mock function
   ↓
pass as prop
   ↓
component calls it
   ↓
mock records call
   ↓
test checks call
```

---

# 49. Complete Valid Login Test

```jsx
test("calls onLogin with email when user submits valid email", async () => {
  const user = userEvent.setup();

  const onLogin = vi.fn();

  render(<LoginForm onLogin={onLogin} />);

  const emailInput = screen.getByLabelText("Email");

  await user.type(emailInput, "avinash@test.com");

  const loginButton = screen.getByRole("button", {
    name: /login/i,
  });

  await user.click(loginButton);

  expect(onLogin).toHaveBeenCalledWith("avinash@test.com");
});
```

---

# 50. Async Testing

Suppose API response comes later.

```text
User clicks
   ↓
loading
   ↓
API request
   ↓
response
   ↓
UI changes
```

You shouldn't immediately assert the final UI.

Use:

```js
await screen.findByText("Success");
```

or:

```js
await waitFor(() => {
  expect(...).toBe(...);
});
```

---

# 51. waitFor

Use `waitFor` when you need to wait for a condition.

```js
await waitFor(() => {
  expect(mockApi).toHaveBeenCalled();
});
```

Mental model:

```text
Try assertion
   ↓
not ready?
   ↓
wait
   ↓
try again
   ↓
success / timeout
```

Don't use `waitFor` everywhere unnecessarily.

If `findBy...` directly expresses what you're waiting for, prefer that.

---

# 52. API Mocking

We discussed that real tests shouldn't generally hit production APIs.

Instead:

```text
Test
 ↓
Mock network layer
 ↓
Controlled response
 ↓
Component behavior
```

A common production approach:

### MSW — Mock Service Worker

It allows API-level mocking without tightly coupling tests to implementation details.

Conceptually:

```text
Component
   ↓
fetch("/api/login")
   ↓
MSW intercepts
   ↓
fake response
   ↓
Component handles response
```

This gives more realistic integration tests than mocking every internal function.

---

# 53. vi.mock()

Vitest can mock modules.

Example concept:

```js
vi.mock("./api", () => ({
  login: vi.fn(),
}));
```

Useful when you specifically need to replace a module dependency.

But don't turn every test into a giant mock setup.

---

# 54. Mocking Philosophy

Bad:

```text
Mock everything
 ↓
Test passes
 ↓
Production breaks
```

Better:

```text
Mock external boundaries
Keep internal behavior real
```

For example:

```text
Database → mock
Network → mock
Third-party payment → mock
Internal component logic → real
```

---

# 55. Testing Context

If component uses:

```jsx
useContext(AuthContext);
```

the test should generally render it inside the required provider:

```jsx
render(
  <AuthProvider>
    <Component />
  </AuthProvider>,
);
```

Don't necessarily mock `useContext()` itself.

Test the component in an environment similar to real usage.

---

# 56. Testing Redux

For Redux-connected components:

```jsx
render(
  <Provider store={store}>
    <Cart />
  </Provider>,
);
```

Then interact with UI:

```text
render
 ↓
user action
 ↓
dispatch
 ↓
reducer
 ↓
store
 ↓
selector
 ↓
UI update
```

This can test the entire Redux integration.

---

# 57. Custom Hook Testing

For a custom hook:

```js
function useCounter() {
  const [count, setCount] = useState(0);

  return {
    count,
    increment: () => setCount((c) => c + 1),
  };
}
```

The focus is:

```text
initial behavior
state transitions
returned values
```

Modern RTL provides utilities for rendering hooks when direct hook testing is appropriate.

But if the hook's behavior is already covered naturally through a component, don't automatically create a separate test just because a hook exists.

---

# 58. Unit vs Integration vs E2E

### Unit Test

Tests a small isolated piece.

```text
function
small component behavior
utility
```

---

### Integration Test

Tests multiple pieces working together.

Example:

```text
Component
 +
Redux
 +
API mocking
```

---

### E2E

Tests the complete application through a real browser-like environment.

Example:

```text
Open website
 ↓
Login
 ↓
Search product
 ↓
Add cart
 ↓
Checkout
```

---

# 59. Testing Pyramid

Conceptually:

```text
          /\
         /  \
        / E2E\
       /------\
      /Integration\
     /--------------\
    /   Unit Tests   \
   /------------------\
```

Usually:

```text
Many unit tests
Some integration tests
Few E2E tests
```

Why?

Unit tests are:

- faster
- cheaper
- easier to debug

E2E tests are:

- slower
- more expensive
- more fragile

But E2E validates critical user journeys.

---

# 60. Production Test Matrix

For a real frontend application, think in terms of **user behavior**.

Example login page:

### Initial state

```text
Input empty
Button available
No error
```

### Invalid submit

```text
Click Login
 ↓
Error appears
```

### Valid submit

```text
Enter email
 ↓
Click Login
 ↓
callback/API invoked
```

### Loading

```text
Submit
 ↓
Loading indicator
 ↓
Button disabled
```

### Success

```text
API success
 ↓
Success UI/navigation
```

### Failure

```text
API failure
 ↓
Error UI
```

### Accessibility

```text
Input has label
Button has accessible name
Error has appropriate semantics
```

---

# 61. beforeEach

Useful for common setup:

```js
beforeEach(() => {
  // reset setup
});
```

For example:

```text
Each test
 ↓
fresh mock
fresh state
fresh environment
```

The goal:

> Tests should be isolated.

---

# 62. Test Isolation

This is important.

Test A shouldn't affect Test B.

Bad:

```text
Test A modifies global state
        ↓
Test B depends on that state
```

Then test order changes behavior.

Good:

```text
Test A → independent
Test B → independent
Test C → independent
```

---

# 63. Fake Timers

For code involving:

```js
setTimeout();
setInterval();
Date;
```

Vitest provides fake timers.

Conceptually:

```text
Real clock
   ↓
slow/unpredictable

Fake clock
   ↓
test controls time
```

Useful for:

- debounce
- throttle
- polling
- timers
- delayed UI

---

# 64. Accessibility and Testing

RTL's philosophy naturally pushes us toward accessible UI.

Instead of:

```js
getByTestId("login-button");
```

prefer:

```js
getByRole("button", {
  name: /login/i,
});
```

That means the test is checking something closer to what:

- a user sees
- assistive technology understands

This is a huge benefit.

---

# 65. Common Testing Mistakes

### Mistake 1

Testing implementation details.

```text
Did setState run?
```

instead of:

```text
Did UI update?
```

---

### Mistake 2

Using test IDs everywhere.

```js
getByTestId();
```

should generally not be your first choice.

---

### Mistake 3

Using `waitFor` everywhere.

If you need:

```js
await screen.findByText(...)
```

use that.

---

### Mistake 4

Mocking everything.

Your test becomes disconnected from reality.

---

### Mistake 5

Testing React itself.

Don't test:

> "React correctly executes useState."

Test your application's behavior.

---

# 66. Coverage

Coverage can tell you how much code was exercised.

Common metrics:

```text
Statement coverage
Branch coverage
Function coverage
Line coverage
```

But:

> 100% coverage ≠ 100% correctness.

You can execute every line and still test the wrong behavior.

Example:

```js
if (paymentFailed) {
  showError();
}
```

Executing that branch once doesn't prove the correct error appears.

---

# 67. Testing vs Debugging

Testing:

> "Does the system behave correctly?"

Debugging:

> "Why isn't the system behaving correctly?"

Testing gives you confidence.

Debugging finds the cause of failure.

---

# 68. Golden Rule of Testing

🔥 **The most important testing principle we discussed:**

> **Test behavior, not implementation.**

Suppose today your component uses:

```jsx
useState();
```

Tomorrow you rewrite it using:

```jsx
useReducer();
```

If behavior remains:

```text
User enters email
 ↓
User submits
 ↓
Correct result appears
```

a good test should still pass.

That's a strong test.

---

# 69. Senior-Level Mental Model

At your level, don't think:

> "How do I write 500 tests?"

Think:

> "What are the important behaviors and failure modes of this system?"

For every feature ask:

```text
What does the user do?
        ↓
What should happen?
        ↓
What can fail?
        ↓
What should the UI show?
        ↓
What external dependency exists?
        ↓
What should I mock?
```

---

# 70. One Complete Example

For our `LoginForm`:

```text
                  LOGIN FORM
                      │
          ┌───────────┴───────────┐
          │                       │
       Empty                   Valid
          │                       │
      Submit                   Type email
          │                       │
          ↓                       ↓
    Error appears              Submit
                                  │
                                  ↓
                              onLogin()
```

Tests:

```text
Test 1
Empty submit
   ↓
Error appears
```

```text
Test 2
Valid email
   ↓
Submit
   ↓
onLogin called with email
```

Then production-grade expansion:

```text
Test 3 → loading
Test 4 → API success
Test 5 → API failure
Test 6 → button disabled
Test 7 → accessibility
Test 8 → server validation error
```

---

# 🧠 FINAL MASTER CHEAT SHEET

```text
REACT RENDERING
────────────────────────────────

Re-render ≠ DOM update

State/props/context update
        ↓
Component executes
        ↓
Reconciliation
        ↓
Commit only if needed


React.memo
→ memoizes component result based on props
→ can skip parent-driven re-render
→ does NOT block context/state updates


useCallback
→ memoizes function reference
→ useful with React.memo
→ dependencies changing = new function


children pattern
→ can preserve already-created child element
→ useful for avoiding unnecessary work in wrapper patterns


STATE
────────────────────────────────

useState
→ simple local state

useReducer
→ complex local transitions

Context
→ shared state/value in subtree

Redux
→ centralized external application state


REDUX
────────────────────────────────

Store
→ runtime centralized state

Action
→ describes what happened

dispatch()
→ sends action

Reducer
→ calculates next state

subscribe()
→ registers listener callback

dispatch
→ reducer
→ state update
→ listeners notified


React-Redux
────────────────────────────────

Provider
→ makes store available

useDispatch()
→ dispatch actions

useSelector()
→ select required state

selector result comparison
→ changed → component update
→ same → skip update


Redux Toolkit
────────────────────────────────

configureStore()
→ store setup

createSlice()
→ state + reducers + actions

Immer
→ mutation-looking syntax
→ immutable state internally


TESTING
────────────────────────────────

Vitest
→ test runner

JSDOM
→ fake browser DOM

RTL
→ render/query UI

jest-dom
→ DOM assertions

userEvent
→ realistic user interactions


TEST FLOW
────────────────────────────────

Arrange
   ↓
Act
   ↓
Assert


QUERIES
────────────────────────────────

getBy
→ should exist now

queryBy
→ may not exist

findBy
→ appears asynchronously


QUERY PRIORITY
────────────────────────────────

getByRole
↓
getByLabelText
↓
getByText
↓
getByPlaceholderText
↓
getByDisplayValue
↓
getByTestId


MOCKS
────────────────────────────────

vi.fn()
→ mock function
→ records calls

vi.mock()
→ mock module

MSW
→ mock network/API boundary


TEST TYPES
────────────────────────────────

Unit
→ isolated piece

Integration
→ multiple pieces together

E2E
→ complete user journey


TEST PHILOSOPHY
────────────────────────────────

Test behavior
NOT implementation

Mock boundaries
NOT everything

Test user journeys
NOT React internals


SENIOR MINDSET
────────────────────────────────

What can user do?
        ↓
What should happen?
        ↓
What can fail?
        ↓
What external dependency exists?
        ↓
What should be tested?
```

## 🔥 Where we stand right now

Our frontend learning so far has essentially built this foundation:

```text
React Rendering
      ↓
Re-render / Reconciliation
      ↓
React.memo
      ↓
useCallback
      ↓
Context
      ↓
State Architecture
      ↓
useReducer
      ↓
Redux
      ↓
useSelector / Subscription Model
      ↓
Redux Toolkit / Immer
      ↓
React Testing
      ↓
Vitest + RTL + JSDOM
      ↓
userEvent
      ↓
Mocking
      ↓
Async Testing
      ↓
Unit / Integration / E2E
```

**Next major frontend blocks** in our planned sequence are:

```text
React 19
   ↓
Component Architecture & Design Patterns
   ↓
Performance Optimization
   ↓
Code/Bundler Splitting
   ↓
Webpack Optimization
   ↓
Tree Shaking
   ↓
Deep Frontend Performance
   ↓
Next.js
```

This sheet is the **revision baseline** for everything we've covered so far.

---

Bilkul bhai. 🔥 Ab ek **proper end-to-end Frontend Performance master note** bana dete hain — **user request se lekar browser ke pixels tak**, aur uske baad React/JS/CSS/images/fonts/network/caching/CDN/Core Web Vitals/DevTools + final production checklist.

Ek correction bhi pehle: **`async` image ka attribute nahi hai.** `async` primarily `<script>` ke liye hota hai. Images mein `loading="lazy"`, `fetchpriority="high"`, `decoding="async"` jaise attributes milte hain.

---

# Frontend Performance — End-to-End Deep Dive

```text
USER
  ↓
DNS
  ↓
TCP / TLS
  ↓
HTTP Request
  ↓
CDN / Edge
  ↓
Server / Next.js / Backend
  ↓
HTML Response
  ↓
Browser receives HTML progressively
  ↓
HTML Parsing
  ↓
DOM
  +
CSS → CSSOM
  +
JS
  ↓
Style Calculation
  ↓
Render Tree
  ↓
Layout
  ↓
Paint
  ↓
Composite
  ↓
Pixels
  ↓
USER SEES PAGE
```

Parallel to this:

```text
JavaScript
   ↓
Parse
   ↓
Compile
   ↓
Execute
   ↓
DOM mutations
   ↓
React render/reconciliation
   ↓
Commit
   ↓
Browser rendering
```

And throughout the process:

```text
Network
Caching
CDN
Compression
Prioritization
Preload
Prefetch
Lazy loading
Code splitting
Image optimization
Font optimization
```

---

# 1. User Enters URL

Suppose user enters:

```text
https://example.com/products
```

The browser needs to find the server.

---

# 2. DNS

Browser needs:

```text
example.com
      ↓
IP address
```

For example:

```text
example.com
    ↓
93.x.x.x
```

DNS translates domain → IP.

### Performance concern

DNS lookup adds latency.

Browsers and operating systems cache DNS results.

You can also use:

```html
<link rel="dns-prefetch" href="//cdn.example.com" />
```

This tells the browser:

> "You will probably need this domain. Start DNS resolution early."

---

# 3. TCP Connection

For HTTPS, traditionally:

```text
DNS
 ↓
TCP connection
 ↓
TLS handshake
 ↓
HTTP
```

Modern HTTP/3 uses QUIC over UDP instead of TCP, so don't memorize TCP as the only transport.

For performance interviews, understand the concept:

> **Establishing a connection has latency.**

---

# 4. TLS

HTTPS requires encryption negotiation.

Conceptually:

```text
Client
  ↕
TLS handshake
  ↕
Server
```

After that:

```text
Encrypted HTTP traffic
```

Modern TLS is highly optimized, but connection establishment still matters.

---

# 5. HTTP Request

Browser sends something like:

```http
GET /products HTTP/2
Host: example.com
```

Now request reaches:

```text
Internet
 ↓
CDN / Load Balancer
 ↓
Application server
```

---

# 6. CDN

Suppose request is:

```text
Mumbai user
     ↓
CDN edge
```

If resource is cached:

```text
CDN
 ↓
Cached response
```

No trip to origin server.

For static resources:

```text
JS
CSS
Images
Fonts
Videos
```

CDN is extremely useful.

---

# 7. Cache Hierarchy

There can be multiple caches:

```text
Browser Cache
     ↓
CDN Cache
     ↓
Reverse Proxy Cache
     ↓
Application Cache
     ↓
Database
```

The further down you go, generally the more work/network latency may be involved.

---

# 8. Server Processing

For a Next.js SSR page:

```text
Request
 ↓
Next.js server
 ↓
Execute server code
 ↓
Fetch data
 ↓
Render HTML
 ↓
Send response
```

This contributes to:

**TTFB — Time to First Byte**

TTFB roughly represents how long it takes before the browser receives the first byte of the response.

High TTFB can hurt the entire loading timeline.

Possible causes:

```text
Slow server
Slow database
Slow API
Cold start
No caching
Network latency
Heavy server-side rendering
```

---

# 9. HTML Response

Now browser starts receiving:

```html
<html>
  <head>
    ...
  </head>

  <body>
    ...
  </body>
</html>
```

Important:

> Browser can process HTML progressively as bytes arrive.

It doesn't necessarily wait for the entire HTML document before starting work.

---

# 10. HTML Parsing

Conceptually:

```text
HTML bytes
   ↓
Tokenizer
   ↓
Tokens
   ↓
Tree builder
   ↓
DOM
```

Example:

```html
<div>
  <h1>Hello</h1>
</div>
```

becomes a DOM tree:

```text
document
 └── div
      └── h1
           └── "Hello"
```

---

# 11. DOM

DOM answers:

> **What elements exist?**

Example:

```text
HTML
 ↓
DOM

document
 └── body
      ├── header
      ├── main
      │    ├── h1
      │    └── img
      └── footer
```

Large DOM trees can increase rendering work.

So:

> Don't create thousands of unnecessary DOM nodes.

This is where virtualization becomes useful.

---

# 12. CSS Discovery

Browser sees:

```html
<link rel="stylesheet" href="/styles.css" />
```

It requests CSS.

Then:

```text
CSS bytes
 ↓
CSS parser
 ↓
CSSOM
```

---

# 13. CSSOM

CSSOM represents CSS rules.

Conceptually:

```text
CSS
 ↓
CSSOM
```

DOM:

> What exists?

CSSOM:

> How should it be styled?

---

# 14. Render Tree

Conceptually:

```text
DOM
 +
CSSOM
 ↓
Render Tree
```

Not everything in DOM participates visually.

Example:

```css
.hidden {
  display: none;
}
```

That element exists in DOM but doesn't participate in the rendered visual tree.

---

# 15. CSS — `preload`

Now your question about preload.

```html
<link rel="preload" href="/hero.webp" as="image" />
```

`preload` means:

> **This resource is important for the current page. Start fetching it early.**

Typical uses:

```text
Critical font
LCP image
Critical resource
```

Example:

```html
<link
  rel="preload"
  href="/font.woff2"
  as="font"
  type="font/woff2"
  crossorigin
/>
```

### Important

Don't preload everything.

If you preload 20 resources:

```text
Browser:
"Bro, which one do you actually want me to prioritize?" 😭
```

Preload is a **priority hint**, not a generic speed button.

---

# 16. `prefetch`

```html
<link rel="prefetch" href="/checkout.js" />
```

Conceptually:

> "I probably need this resource later."

Difference:

```text
preload
→ needed NOW

prefetch
→ probably needed LATER
```

Example:

User is on:

```text
/products
```

and likely to navigate to:

```text
/checkout
```

You might prefetch checkout-related resources.

But prefetch should not compete aggressively with critical current-page resources.

---

# 17. `preconnect`

```html
<link rel="preconnect" href="https://cdn.example.com" />
```

Means:

> "We'll probably communicate with this origin soon, so establish connection-related work early."

Useful for important third-party origins.

Conceptually:

```text
DNS
+
connection
+
TLS
```

can be initiated earlier.

Again: use selectively.

---

# 18. `dns-prefetch`

```html
<link rel="dns-prefetch" href="//cdn.example.com" />
```

Only helps with DNS resolution.

Compare:

```text
dns-prefetch
→ DNS

preconnect
→ connection setup as applicable

preload
→ fetch specific resource NOW

prefetch
→ fetch likely future resource
```

This distinction is **very interview-worthy**.

---

# 19. `<script>` Performance

Classic:

```html
<script src="/app.js"></script>
```

HTML parser can encounter it and pause while the script is handled.

Conceptually:

```text
HTML parsing
 ↓
<script>
 ↓
parser pauses
 ↓
download
 ↓
execute
 ↓
HTML parsing resumes
```

---

# 20. `async`

```html
<script src="/analytics.js" async></script>
```

Download happens while HTML parsing continues.

When ready:

```text
download complete
 ↓
execute
 ↓
parser may be interrupted
```

Important:

> Async script execution order is not guaranteed.

Good candidates:

```text
Analytics
Independent third-party scripts
Scripts that don't depend on DOM ordering
```

---

# 21. `defer`

```html
<script src="/app.js" defer></script>
```

Download while parsing.

Execution happens after HTML parsing completes.

Deferred scripts maintain document order relative to one another.

So:

```html
<script src="a.js" defer></script>
<script src="b.js" defer></script>
```

generally executes:

```text
a.js
 ↓
b.js
```

after parsing.

---

# 22. `async` vs `defer`

Remember this:

|                                        | async | defer |
| -------------------------------------- | ----- | ----- |
| Download while HTML parses             | ✅    | ✅    |
| Wait for HTML parsing                  | ❌    | ✅    |
| Preserve order                         | ❌    | ✅    |
| Good for independent scripts           | ✅    |       |
| Good for app scripts with dependencies |       | ✅    |

---

# 23. Images

Now images. 🖼️

A basic image:

```html
<img src="/shoe.webp" alt="Shoe" />
```

But production performance gives us several tools.

---

# 24. `loading`

```html
<img src="/product.webp" loading="lazy" />
```

Means:

> Don't eagerly load this image if it's not needed immediately.

Great for:

```text
Below-the-fold images
Long product lists
Gallery images
```

Don't blindly lazy-load:

```text
LCP image
Hero image
Critical above-the-fold content
```

---

# 25. `decoding`

```html
<img src="/image.webp" decoding="async" />
```

This provides a hint about image decoding behavior.

Common values:

```text
sync
async
auto
```

`async` indicates the browser can decode without making the image decode block other rendering work unnecessarily.

It's a **hint**, not a promise that decoding happens on some particular thread.

---

# 26. `fetchpriority`

Very useful:

```html
<img src="/hero.webp" fetchpriority="high" />
```

This tells the browser:

> This image is important; prioritize its fetch.

Potential LCP image candidate:

```html
<img
  src="/hero.webp"
  fetchpriority="high"
  width="1200"
  height="600"
  alt="Hero"
/>
```

Don't set `high` on every image.

---

# 27. Width & Height

Always think about:

```html
<img src="/hero.webp" width="1200" height="600" />
```

Why?

Browser can reserve space.

Without dimensions:

```text
Page
 ↓
image hasn't loaded
 ↓
height unknown
 ↓
image loads
 ↓
content moves
```

💥 CLS.

With dimensions:

```text
Image space reserved
 ↓
Image arrives
 ↓
No major layout movement
```

---

# 28. Responsive Images

Don't serve:

```text
4000px image
```

to a mobile phone that displays:

```text
400px
```

Use:

```html
<img
  src="shoe-800.webp"
  srcset="shoe-400.webp 400w, shoe-800.webp 800w, shoe-1200.webp 1200w"
  sizes="100vw"
  alt="Shoe"
/>
```

Browser selects an appropriate candidate.

---

# 29. `<picture>`

Useful for art direction or format selection:

```html
<picture>
  <source srcset="/hero.avif" type="image/avif" />

  <source srcset="/hero.webp" type="image/webp" />

  <img src="/hero.jpg" alt="Hero" />
</picture>
```

---

# 30. Image Format

General choices:

```text
JPEG
PNG
WebP
AVIF
SVG
```

Rough mental model:

```text
Photographs
→ WebP / AVIF

Vector icons/logos
→ SVG

Transparency / special cases
→ PNG/WebP/AVIF depending on requirements
```

AVIF can provide excellent compression, but always validate real-world decoding/support/performance for your use case.

---

# 31. Image Optimization Pipeline

Production:

```text
Original image
 ↓
Resize
 ↓
Compress
 ↓
Modern format
 ↓
CDN
 ↓
Responsive variants
 ↓
Browser selects appropriate size
```

---

# 32. Fonts

Fonts are often forgotten.

Imagine:

```text
HTML
 ↓
CSS
 ↓
Font discovered
 ↓
Font request
 ↓
Font download
 ↓
Font decode
 ↓
Text rendering
```

Bad:

```text
10 font families
×
8 weights
×
multiple variants
```

That's a lot of resources.

Prefer:

```text
Required fonts
+
required weights
+
subset where appropriate
+
WOFF2
```

---

# 33. `font-display`

Example:

```css
@font-face {
  font-family: "Inter";
  src: url("/inter.woff2") format("woff2");
  font-display: swap;
}
```

`swap` allows fallback text to appear while the web font loads.

This can improve perceived text availability, though font swapping can contribute to layout changes if metrics differ substantially.

---

# 34. Critical CSS

Imagine:

```text
10,000 lines CSS
```

but above-the-fold content only needs:

```text
500 lines
```

Critical CSS concept:

```text
Critical above-the-fold CSS
          ↓
render quickly

Remaining CSS
          ↓
load/process later as appropriate
```

Modern frameworks/bundlers often optimize CSS delivery, but understanding the concept is important.

---

# 35. CSS Optimization

Watch for:

```text
Huge stylesheets
Unused CSS
Expensive selectors
Excessive animations
Large third-party CSS
```

Don't optimize selectors obsessively before measurement. Usually **payload size, blocking behavior, style/layout work, and unnecessary complexity** matter more.

---

# 36. Layout

Once style information is ready:

```text
Style calculation
 ↓
Layout
```

Browser calculates:

```text
x
y
width
height
```

for relevant elements.

---

# 37. Reflow

If geometry changes:

```js
element.style.width = "500px";
```

layout may need recalculation.

Potential causes:

```text
width
height
margin
padding
font-size
line-height
display
position
```

---

# 38. Forced Layout

Dangerous pattern:

```js
element.style.width = "500px";

const width = element.offsetWidth;
```

The read:

```js
offsetWidth;
```

can force the browser to resolve pending layout work synchronously.

Other layout-related reads include things such as:

```text
offsetWidth
offsetHeight
offsetTop
offsetLeft
getBoundingClientRect()
getComputedStyle()
```

under circumstances where up-to-date style/layout information is required.

---

# 39. Layout Thrashing

Bad:

```js
for (...) {
  element.style.width = "...";
  console.log(element.offsetWidth);
}
```

Pattern:

```text
WRITE
READ
WRITE
READ
WRITE
READ
```

Better:

```text
READ
READ
READ

WRITE
WRITE
WRITE
```

Batch operations where practical.

---

# 40. Paint

After geometry:

```text
Layout
 ↓
Paint
```

Browser creates visual output for things like:

```text
Text
Background
Borders
Shadows
Images
Gradients
```

---

# 41. Composite

Then compositor combines rendered layers/content.

Certain changes can often be handled more efficiently at compositing time.

Common animation candidates:

```css
transform
opacity
```

This is why:

```css
transform: translateX(...);
```

is generally preferable for movement animations to:

```css
left: ...;
```

because the latter can require layout.

---

# 42. Main Thread

A huge amount of frontend work happens on/through the main rendering path.

Heavy JS:

```text
JS
 ↓
50ms+
```

can block responsiveness.

Example:

```js
for (let i = 0; i < hugeNumber; i++) {
  expensiveWork();
}
```

User:

```text
click
type
scroll
```

Browser:

```text
"Wait bhai, JS khatam hone de." 😭
```

---

# 43. Long Tasks

A task taking over roughly **50ms** is considered a long task for responsiveness diagnostics.

Break heavy work into smaller chunks where possible.

Techniques:

```text
Web Workers
requestIdleCallback (where appropriate)
scheduler APIs / yielding
chunking
debouncing
throttling
```

---

# 44. Web Worker

CPU-heavy work doesn't necessarily belong on the main thread.

Example:

```text
Large JSON processing
Image processing
Complex calculations
Parsing huge datasets
```

Could move to:

```text
Main Thread
     ↓
Web Worker
```

Worker performs computation.

Main thread remains more responsive.

---

# 45. React Performance

Now browser performance + React meet.

React update:

```text
State update
 ↓
React render
 ↓
Reconciliation
 ↓
Commit
 ↓
DOM mutation
 ↓
Browser rendering
```

Optimize:

```text
State placement
Component boundaries
Memoization
Selectors
Virtualization
Code splitting
```

---

# 46. `React.memo`

If a component receives same props:

```jsx
const Product = React.memo(ProductComponent);
```

React can skip re-rendering the component when props are unchanged according to its comparison behavior.

But:

```text
React.memo ≠ automatically faster
```

If component is cheap, memoization overhead may not be worth it.

---

# 47. `useMemo`

Useful for expensive derived calculations:

```jsx
const filteredProducts = useMemo(
  () => expensiveFilter(products, query),
  [products, query],
);
```

Not:

```jsx
useMemo(() => a + b, [a, b]);
```

for every trivial calculation.

---

# 48. `useCallback`

Useful when function identity matters, often in combination with memoized children or dependency arrays:

```jsx
const handleClick = useCallback(() => {
  ...
}, []);
```

Again:

> Don't use it everywhere blindly.

---

# 49. State Colocation

Bad:

```text
Everything
 ↓
Global Redux
 ↓
Everything subscribes
```

Better:

```text
Local UI state
→ local

Shared subtree state
→ Context

Business/application state
→ Redux/external store
```

State placement is itself a performance decision.

---

# 50. Virtualization

10,000 rows:

```text
10,000 React components
+
10,000 DOM nodes
```

Bad.

Virtualized:

```text
10,000 logical records
 ↓
20–50 visible DOM nodes
```

Great for:

```text
Tables
Feeds
Chat
Huge lists
```

---

# 51. Bundle Size

Your app:

```text
main.js = 4MB
```

Browser has to:

```text
Download
 ↓
Parse
 ↓
Compile
 ↓
Execute
```

So bundle optimization isn't only bandwidth optimization.

It also reduces CPU work.

---

# 52. Tree Shaking

Bundler can remove unused exports/code when the module system and build configuration allow it.

Example:

```js
import { usedFunction } from "library";
```

Modern ESM tooling can often eliminate unused code.

But a poorly packaged dependency can prevent effective tree-shaking.

---

# 53. Code Splitting

Instead of:

```text
main.js
 ├── Home
 ├── Dashboard
 ├── Admin
 ├── Checkout
 ├── Charts
 └── Editor
```

split:

```text
main.js
home.js
dashboard.js
admin.js
checkout.js
charts.js
editor.js
```

Only load what's needed.

---

# 54. Dynamic Import

```js
const Chart = lazy(() => import("./Chart"));
```

or:

```js
const module = await import("./heavy-module");
```

This creates a separate chunk when supported by the build system.

---

# 55. Route-Level Code Splitting

One of the best ROI optimizations.

```text
/
 ↓
home chunk

/dashboard
 ↓
dashboard chunk

/admin
 ↓
admin chunk
```

User shouldn't download admin functionality while visiting the homepage.

---

# 56. Network Payload

Suppose API sends:

```json
{
  "id": 123,
  "name": "...",
  "description": "...",
  "reviews": [...],
  "analytics": [...],
  "metadata": [...]
}
```

but UI only needs:

```json
{
  "id": 123,
  "name": "..."
}
```

You're wasting:

```text
Bandwidth
Parsing
Memory
Serialization/deserialization
```

Optimize payloads.

---

# 57. Compression

HTTP responses can be compressed:

```text
gzip
Brotli
```

Especially:

```text
HTML
CSS
JS
JSON
SVG
```

The browser decompresses before using the content.

---

# 58. HTTP/2

HTTP/2 provides capabilities such as:

```text
Multiplexing
Header compression
Single connection handling for many streams
```

Instead of thinking:

```text
request 1 finishes
request 2 starts
```

multiple requests can be transferred concurrently over the connection.

---

# 59. HTTP/3

HTTP/3 uses:

```text
QUIC
 ↓
UDP-based transport
```

Benefits can include improved connection establishment and better behavior under packet loss compared with traditional TCP-based transport.

As a frontend engineer, your important point is:

> Modern transport protocols reduce network overhead, but application-level request waterfalls can still be a major bottleneck.

---

# 60. Request Waterfall

Bad:

```text
HTML
 ↓
JS
 ↓
JS discovers API
 ↓
API
 ↓
API discovers image
 ↓
Image
```

This is a dependency chain.

Better:

```text
HTML
 ├── JS
 ├── CSS
 ├── API
 └── Image
```

where dependencies genuinely allow parallel work.

---

# 61. Resource Prioritization

Browser has its own resource scheduling/prioritization.

You can provide hints:

```text
preload
prefetch
preconnect
fetchpriority
```

But browser ultimately controls scheduling.

Think:

> **Hints, not commands.**

---

# 62. Browser Cache

Example:

```text
app.abc123.js
```

Browser downloads it.

Next visit:

```text
same URL
 ↓
Cache hit
```

No network download if cache is still valid.

---

# 63. Cache-Control

Typical production static asset strategy:

```http
Cache-Control: public, max-age=31536000, immutable
```

for content-hashed assets.

Why safe?

```text
app.abc123.js
```

If content changes:

```text
app.def456.js
```

New URL.

So old cached file can remain safely cached.

---

# 64. CDN Caching

Ideal:

```text
User
 ↓
CDN
 ↓
Cache HIT
```

instead of:

```text
User
 ↓
CDN MISS
 ↓
Origin
 ↓
Server
 ↓
Database
```

CDN can dramatically reduce latency for cacheable content.

---

# 65. API Caching

Not only static files.

Application can use:

```text
Browser cache
CDN cache
Redis
Server-side cache
React Query cache
```

depending on architecture and freshness requirements.

---

# 66. Stale-While-Revalidate

Mental model:

```text
Cached response
 ↓
Return immediately
 ↓
Refresh in background
```

Great for data where slightly stale content is acceptable.

---

# 67. Service Worker

Service Worker sits between browser and network for supported requests:

```text
Page
 ↓
Service Worker
 ↓
Cache / Network
```

Can enable:

```text
Offline support
Caching strategies
PWA
Background operations
```

But service workers add complexity; don't introduce one purely because "performance".

---

# 68. Third-Party Scripts

Huge performance killer.

Examples:

```text
Analytics
Chat widgets
Ads
Heatmaps
A/B testing
Social widgets
```

Every third-party script can add:

```text
Network
JS download
Parse
Execution
Main-thread work
```

Audit them.

Ask:

> **Does this third-party script provide enough business value to justify its performance cost?**

That's a very senior question.

---

# 69. Third-Party Script Strategy

Potential strategies:

```text
Remove unnecessary scripts
 ↓
Delay non-critical scripts
 ↓
Load after interaction
 ↓
Load after page becomes usable
 ↓
Use async/defer appropriately
```

Don't sacrifice critical UX for analytics that can wait.

---

# 70. Core Web Vitals

Now the user experience layer:

```text
LCP
CLS
INP
```

---

## LCP

Question:

> How quickly does the main content become visible?

Typical culprit:

```text
Hero image
Large heading
Large content block
```

Investigate:

```text
TTFB
resource discovery
image size
render delay
CSS/JS blocking
```

---

## CLS

Question:

> Does the page unexpectedly move?

Causes:

```text
Images without dimensions
Ads without reserved space
Dynamic content
Font swapping
Late injected UI
```

Fix:

```text
Reserve dimensions
Stable layout
Predictable content
```

---

## INP

Question:

> How responsive is the page to interaction?

Causes:

```text
Long JS
Expensive React renders
Large DOM work
Synchronous computation
Heavy event handlers
```

Fix:

```text
Reduce JS
Break long tasks
Optimize rendering
Debounce/throttle
Virtualize
Move heavy computation to workers where appropriate
```

---

# 71. TTFB

Important even though it isn't one of the three Core Web Vitals.

```text
Request
 ↓
Server processing
 ↓
First byte
```

High TTFB can delay everything downstream.

Improve:

```text
CDN
Caching
Faster server
Database optimization
Reduced server work
Edge/server rendering strategies
```

---

# 72. Performance Metrics Mental Model

```text
TTFB
 ↓
HTML arrives
 ↓
Critical resources discovered
 ↓
Resources download
 ↓
Browser processes
 ↓
LCP

Meanwhile:

User interaction
 ↓
JS
 ↓
React
 ↓
DOM
 ↓
Paint
 ↓
INP

And throughout:

Layout movement
 ↓
CLS
```

---

# 73. DevTools — Network

Check:

```text
Size
Transferred
Time
Waterfall
Status
Priority
Initiator
Cache
Timing
```

Especially:

### Initiator

This is GOLD.

It can tell you:

> **Who caused this request?**

If hero image is initiated by:

```text
JavaScript
```

instead of being discoverable early from HTML, investigate why.

---

# 74. DevTools — Performance

Record page interaction.

Look for:

```text
Long Tasks
JavaScript
Recalculate Style
Layout
Paint
Rendering
Frames
```

You're trying to answer:

> **Where did the main thread spend time?**

---

# 75. DevTools — Coverage

Coverage can show:

```text
Downloaded JS/CSS
vs
Actually used
```

If:

```text
1MB JS
800KB unused
```

you have a strong optimization candidate.

---

# 76. React DevTools Profiler

Useful for finding:

```text
Which components rendered?
Why did they render?
How long did rendering take?
```

Then investigate:

```text
State
Props
Context
Selectors
Memoization
Component structure
```

---

# 77. Lighthouse

Good for audits:

```text
Performance
Accessibility
Best Practices
SEO
```

But don't treat Lighthouse as production truth.

Real users may have:

```text
Different devices
Different networks
Different geography
Different CPU
Different interactions
```

That's why field data/RUM matters.

---

# 78. RUM — Real User Monitoring

Production measurement:

```text
Real users
 ↓
Real devices
 ↓
Real networks
 ↓
Real metrics
```

Track things like:

```text
LCP
CLS
INP
TTFB
errors
route transitions
API latency
```

This tells you what users actually experience.

---

# 79. Performance Budget

Set explicit limits.

Example:

```text
Initial JS < X KB
Hero image < X KB
LCP < target
CLS < target
INP < target
```

Then CI/build process can detect regressions.

Performance becomes:

> **an engineering constraint**

rather than a last-minute optimization exercise.

---

# 80. Production Performance Architecture

For your typical e-commerce Next.js application:

```text
                     USER
                       │
                       ▼
                    DNS
                       │
                       ▼
                    CDN/EDGE
                       │
             ┌─────────┴─────────┐
             │                   │
          CACHE HIT          CACHE MISS
             │                   │
             │                   ▼
             │                ORIGIN
             │                   │
             │              Next.js Server
             │                   │
             │            ┌──────┴──────┐
             │            │             │
             │          Cache          API
             │                          │
             │                         DB
             │
             └────────────┬─────────────
                          ▼
                       HTML
                          │
              ┌───────────┼───────────┐
              ▼           ▼           ▼
             CSS         JS         Images
              │           │           │
             CSSOM      React       CDN
                          │
                       Render
                          │
                         DOM
                          │
                  Style / Layout
                          │
                        Paint
                          │
                      Composite
                          │
                        PIXELS
```

---

# 81. The Most Important Resource Hints — Cheat Sheet

```text
<link rel="dns-prefetch">
```

**Only DNS lookup early.**

---

```text
<link rel="preconnect">
```

**Prepare connection to important origin.**

---

```text
<link rel="preload">
```

**This current-page resource is important; fetch early.**

---

```text
<link rel="prefetch">
```

**Probably needed in the future.**

---

```html
<script async>
```

**Download parallel; execute as soon as ready; order not guaranteed.**

---

```html
<script defer>
```

**Download parallel; execute after HTML parsing; order preserved.**

---

```html
<img loading="lazy" />
```

**Delay non-critical image loading.**

---

```html
<img decoding="async" />
```

**Hint that image decoding need not block other work.**

---

```html
<img fetchpriority="high" />
```

**Tell browser this image is high priority.**

---

```html
<img width="" height="" />
```

**Reserve layout space → helps CLS.**

---

# 82. One Critical Distinction

Don't confuse these:

```text
preload
≠
prefetch
≠
lazy loading
```

### Preload

```text
Need NOW
```

### Prefetch

```text
Probably need LATER
```

### Lazy

```text
Don't load until necessary
```

---

# 83. Complete Request-to-Pixel Timeline

This is the **one diagram I want you to remember**:

```text
USER ENTERS URL
       │
       ▼
      DNS
       │
       ▼
Connection / TLS
       │
       ▼
HTTP Request
       │
       ▼
 CDN / EDGE
       │
       ├──── Cache HIT ──────────┐
       │                         │
       └──── Cache MISS          │
                 │               │
                 ▼               │
              ORIGIN             │
                 │               │
          Server / Next.js       │
                 │               │
          API / DB / Cache       │
                 │               │
                 ▼               │
              HTML               │
                 │               │
                 └──────┬────────┘
                        ▼
                 Browser receives
                        │
                        ▼
                  HTML Parsing
                        │
                        ▼
                       DOM
                        │
             ┌──────────┴──────────┐
             │                     │
             ▼                     ▼
           CSS                   JS
             │                     │
           CSSOM              Parse/Compile
             │                     │
             │                  Execute
             │                     │
             │                  React
             │                     │
             │             Render/Reconcile
             │                     │
             │                  Commit
             │                     │
             └──────────┬──────────┘
                        ▼
                Style Calculation
                        │
                        ▼
                   Render Tree
                        │
                        ▼
                     Layout
                        │
                        ▼
                      Paint
                        │
                        ▼
                   Composite
                        │
                        ▼
                    PIXELS
                        │
                        ▼
                       USER
```

And resources throughout:

```text
        ┌─────────────────────────────────┐
        │                                 │
        ▼                                 ▼
    preload                          prefetch
    preconnect                       lazy-load
    caching                          CDN
    compression                      priority
    responsive images               code splitting
    font optimization               third-party control
        │                                 │
        └──────────── PERFORMANCE ────────┘
```

---

# 🔥 Final Frontend Performance Checklist

Use this whenever you're auditing a real application.

## 1. Network

```text
[ ] DNS latency
[ ] TTFB
[ ] HTTP/2 or HTTP/3
[ ] CDN
[ ] Compression
[ ] Request waterfall
[ ] Request count
[ ] Payload size
[ ] API latency
[ ] Cache hit ratio
```

## 2. Resource Discovery

```text
[ ] Critical CSS discovered early
[ ] LCP resource discovered early
[ ] Correct preload usage
[ ] Correct preconnect usage
[ ] Prefetch only future resources
[ ] No unnecessary priority hints
```

## 3. JavaScript

```text
[ ] Initial JS bundle size
[ ] Tree shaking
[ ] Code splitting
[ ] Route-level splitting
[ ] Dynamic imports
[ ] Unused dependencies
[ ] Long tasks
[ ] Heavy synchronous work
[ ] Third-party scripts
```

## 4. React

```text
[ ] Unnecessary re-renders
[ ] State placement
[ ] Component boundaries
[ ] React.memo where justified
[ ] useMemo where justified
[ ] useCallback where justified
[ ] Efficient selectors
[ ] Context update scope
[ ] Large component trees
[ ] Virtualization
```

## 5. DOM / Rendering

```text
[ ] DOM size
[ ] Layout/reflow
[ ] Forced synchronous layout
[ ] Layout thrashing
[ ] Expensive paint
[ ] Animation properties
[ ] Composite-friendly animations
[ ] Excessive shadows/filters
```

## 6. Images

```text
[ ] Correct dimensions
[ ] Responsive images
[ ] srcset
[ ] sizes
[ ] WebP/AVIF where appropriate
[ ] Compression
[ ] CDN
[ ] loading="lazy" for non-critical images
[ ] Don't lazy-load LCP blindly
[ ] fetchpriority for genuinely critical image
[ ] decoding strategy where useful
```

## 7. Fonts

```text
[ ] WOFF2
[ ] Limited font families
[ ] Limited weights
[ ] Font subsetting
[ ] font-display
[ ] Critical font preload only when justified
[ ] Avoid unnecessary third-party fonts
[ ] Check font-induced layout shifts
```

## 8. CSS

```text
[ ] CSS payload
[ ] Unused CSS
[ ] Critical CSS
[ ] Render-blocking CSS
[ ] Expensive visual effects
[ ] Animation properties
[ ] Avoid unnecessary layout-triggering changes
```

## 9. Caching

```text
[ ] Browser cache
[ ] Cache-Control
[ ] Content hashing
[ ] CDN cache
[ ] API caching
[ ] Server-side caching
[ ] Redis where justified
[ ] stale-while-revalidate where appropriate
[ ] Cache invalidation strategy
```

## 10. Core Web Vitals

```text
[ ] LCP
[ ] CLS
[ ] INP
[ ] TTFB
```

When one is bad:

```text
LCP
→ critical resource / server / image / rendering

CLS
→ unstable layout / dimensions / dynamic content / fonts

INP
→ JS / long tasks / React / DOM work
```

## 11. Measurement

```text
[ ] Chrome Network
[ ] Chrome Performance
[ ] React Profiler
[ ] Lighthouse
[ ] Coverage
[ ] Web Vitals
[ ] Real User Monitoring
[ ] Performance budgets
```

---

# 🧠 The Senior Engineer Rule

When someone says:

> **"Frontend is slow."**

Never start with:

```text
useMemo
useCallback
React.memo
lazy()
CDN
```

Start with:

```text
                 WHAT IS SLOW?
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
     Network           JS          Rendering
        │              │              │
       API           Bundle          Layout
       CDN           Long Task        Paint
       TTFB          React            Composite
       Cache         DOM
        │              │              │
        └──────────────┼──────────────┘
                       ▼
                    MEASURE
                       ↓
                  FIND BOTTLENECK
                       ↓
                  FORM HYPOTHESIS
                       ↓
                    OPTIMIZE
                       ↓
                    MEASURE
                       ↓
                 VERIFY IMPROVEMENT
```

**That's frontend performance.**

Not a bag of tricks — it's understanding the **entire critical path from request → resource discovery → JS/CSS → React → DOM → layout → paint → pixels**, then removing the actual bottleneck. 🔥

---

😂 Haan bhai, **meri galti — phase/phase bolke unnecessarily roadmap bana diya.** Tu clearly bol raha hai **end-to-end complete deep revision ek shot mein**.

Toh seedha **Frontend Architecture + Component Design + Design Patterns** ka master revision karte hain. No artificial phases.

# Frontend Architecture — Complete Deep Revision

---

# 1. Architecture Actually Kya Solve Karti Hai?

Large frontend ka real problem React nahi hai.

Problem hai:

```text
Codebase grows
   ↓
Features grow
   ↓
Developers grow
   ↓
Dependencies grow
   ↓
Changes become risky
   ↓
Maintenance becomes expensive
```

Architecture ka objective:

> **Complexity ko control karna while allowing the application to change and scale.**

Architecture decide karti hai:

- responsibilities kahan hongi
- dependencies ka direction kya hoga
- state kahan rahega
- business logic kahan rahega
- API interaction kahan rahega
- components kaise communicate karenge
- features ek dusre se kaise interact karenge
- shared code kya hoga
- testing boundaries kya hongi
- performance/security/observability concerns kahan handle honge

---

# 2. Architecture vs Design vs Implementation

### Architecture

Large-scale boundaries:

```text
Product
 ├── Auth
 ├── Cart
 ├── Checkout
 ├── Payment
 └── Orders
```

### Design

Inside Checkout:

```text
Checkout
 ├── Address
 ├── Delivery
 ├── Coupon
 ├── Summary
 └── Payment
```

### Implementation

Actual:

```jsx
function CheckoutSummary() {
   ...
}
```

So:

```text
Architecture
   ↓
System boundaries

Design
   ↓
Structure inside boundaries

Implementation
   ↓
Actual code
```

---

# 3. Coupling

**Coupling = ek module kitna dependent hai doosre module par.**

High coupling:

```text
Cart
 ├── directly knows Payment
 ├── directly knows API implementation
 ├── directly knows Redux
 └── directly knows analytics
```

Cart change karo → 5 places break.

Low coupling:

```text
Cart
 ↓
Contract / abstraction
 ↓
Implementation
```

Now implementation change ho sakti hai without changing Cart.

### Goal

> **Reduce unnecessary coupling.**

But zero coupling impossible and often undesirable.

---

# 4. Cohesion

**Cohesion = ek module ke andar ki cheezein kitni logically related hain.**

Good:

```text
features/cart/

CartItem
CartService
useCart
cartStore
```

All related to Cart.

High cohesion = good.

Bad:

```text
utils/
  formatPrice
  cartLogic
  paymentLogic
  randomValidation
  productCalculation
```

Everything mixed.

---

# 5. Coupling + Cohesion

Ideal:

```text
LOW unnecessary coupling
+
HIGH cohesion
```

This is one of the most important architecture principles.

---

# 6. Separation of Concerns

Don't mix:

```text
UI
Business Logic
Data Access
Infrastructure
```

Bad:

```jsx
function Checkout() {

   // UI

   // validate address

   // calculate tax

   // call payment API

   // save analytics

   // localStorage

   // error handling

   return ...
}
```

Better:

```text
Checkout UI
    ↓
useCheckout()
    ↓
checkoutService
    ↓
paymentService
    ↓
API Client
```

---

# 7. SRP in Frontend

Single Responsibility:

> A module should have one meaningful reason to change.

Example:

```text
ProductCard
```

should primarily deal with presenting product information / interactions.

Not:

```text
ProductCard
 ├── payment
 ├── analytics engine
 ├── API networking
 ├── authentication
 ├── inventory algorithm
 └── UI
```

---

# 8. Feature-Based Architecture

Large app:

```text
src/
├── features/
│   ├── auth/
│   ├── products/
│   ├── cart/
│   ├── checkout/
│   ├── payment/
│   └── orders/
│
├── shared/
│
└── app/
```

Inside Cart:

```text
cart/
├── components/
├── hooks/
├── services/
├── store/
├── utils/
└── types/
```

This gives **high cohesion**.

---

# 9. Shared Layer

Shared should contain genuinely generic things:

```text
shared/
├── ui/
│   ├── Button
│   ├── Modal
│   ├── Input
│   └── Spinner
│
├── hooks/
│   ├── useDebounce
│   └── useMediaQuery
│
└── utils/
```

But:

```text
AddToCartButton
```

is probably not shared.

Because it's business-specific.

---

# 10. Dependency Direction

We establish rules.

For example:

```text
Feature
   ↓
Shared
```

Allowed:

```text
Cart → Shared
Checkout → Shared
Products → Shared
```

Not:

```text
Shared → Cart ❌
Shared → Checkout ❌
```

Because shared code shouldn't know about business features.

---

# 11. Circular Dependencies

Bad:

```text
Cart → Checkout
  ↑       ↓
  └───────┘
```

Now changes can propagate unpredictably.

Architecture should prevent such cycles.

Tools can enforce this with linting/module-boundary rules.

---

# 12. Layered Architecture

Another common model:

```text
Presentation
     ↓
Application
     ↓
Domain
     ↓
Infrastructure
```

### Presentation

```text
React Components
```

### Application

```text
Use cases
Orchestration
```

### Domain

```text
Business rules
```

### Infrastructure

```text
HTTP
Storage
Analytics
External SDKs
```

Example:

```text
CheckoutButton
      ↓
checkoutUseCase()
      ↓
CheckoutDomainLogic
      ↓
PaymentGateway
      ↓
Razorpay / Stripe
```

---

# 13. Clean Architecture in Frontend

Clean Architecture says:

> **Inner business logic shouldn't depend directly on outer infrastructure.**

Conceptually:

```text
          UI
           ↓
      Application
           ↓
         Domain
           ↑
    Infrastructure
```

Instead of domain saying:

```js
import axios from "axios";
```

domain ideally doesn't care whether data comes from Axios, fetch, GraphQL, local storage, etc.

---

# 14. Is Clean Architecture Always Necessary?

**No.**

For a small application:

```text
components/
hooks/
services/
```

may be perfectly fine.

For a massive application with:

- complex business rules
- multiple data sources
- large teams
- long lifespan
- heavy testing requirements

strong boundaries can be valuable.

Architecture itself has a cost.

> **Don't introduce abstraction merely to demonstrate architecture.**

---

# 15. Dependency Inversion

Suppose:

```text
Checkout
   ↓
Razorpay
```

Bad because Checkout is tightly coupled to Razorpay.

Instead:

```text
Checkout
   ↓
PaymentGateway interface
   ↑
RazorpayPayment
StripePayment
```

Now:

```text
Checkout
```

depends on abstraction, not concrete implementation.

This is the same LLD concept you're already studying.

---

# 16. State Architecture

Not all state is the same.

```text
STATE
│
├── Local UI State
│   └── useState
│
├── Complex Local State
│   └── useReducer
│
├── Shared Client State
│   └── Context / Redux / external store
│
└── Server State
    └── Query/cache layer
```

This classification prevents the classic:

> "Sab Redux mein daal do."

---

# 17. Server State vs Client State

Products fetched from backend:

```text
products
orders
profile
```

are **server state**.

Characteristics:

```text
remote
async
cacheable
stale
refetchable
shared
```

Local modal:

```text
isOpen
```

is client/UI state.

They have different lifecycle and consistency requirements.

---

# 18. Data Flow Architecture

A clean frontend data flow could be:

```text
Component
   ↓
Hook / Use Case
   ↓
Feature Service
   ↓
API Client
   ↓
HTTP
   ↓
Backend
```

Response:

```text
Backend
   ↓
API Client
   ↓
Cache / State
   ↓
Hook
   ↓
Component
```

---

# 19. API Client

Centralized HTTP concerns:

```text
Base URL
Headers
Authentication
Serialization
Error normalization
Logging
Retry policy
```

Example:

```js
apiClient.get("/products");
apiClient.post("/cart", payload);
```

Feature service:

```js
export function getProducts() {
  return apiClient.get("/products");
}
```

Component doesn't need to know HTTP implementation details.

---

# 20. Error Architecture

Don't handle errors randomly.

Possible hierarchy:

```text
Network Error
      ↓
API Layer
      ↓
Normalized Error
      ↓
Feature Layer
      ↓
UI
```

At UI level:

```text
Loading
Success
Error
Empty
```

Every async feature should consciously handle these states.

---

# 21. Error Boundaries

React Error Boundary handles **rendering errors in descendants**.

Conceptually:

```text
App
 │
 ├── Header
 │
 ├── ProductSection
 │
 └── Checkout
       ↓
    Error Boundary
```

If Checkout crashes, you can prevent the entire application UI from disappearing.

Important:

> Error Boundaries don't catch every kind of error, such as arbitrary async/event-handler errors.

---

# 22. Authentication Architecture

Typical:

```text
Login
 ↓
Authentication API
 ↓
Session / Token
 ↓
Auth State
 ↓
Protected Routes
```

Frontend responsibilities:

```text
session handling
route protection
auth state
logout
refresh flow
UI permissions
```

But:

> **Authorization must ultimately be enforced by the backend.**

Frontend route guards are UX/security layers, not the final security boundary.

---

# 23. Routing Architecture

Large app:

```text
/
├── products
├── products/:id
├── cart
├── checkout
├── orders
└── profile
```

Think about:

```text
route ownership
lazy loading
nested routes
protected routes
loading states
error states
prefetching
```

Route boundaries are also natural code-splitting boundaries.

---

# 24. Performance Architecture

Architecture itself affects performance.

Example:

```text
Feature
 ↓
Route
 ↓
Code split
 ↓
Load only when required
```

Also:

```text
CDN
Caching
Server rendering
Streaming
Image optimization
Virtualization
State boundaries
```

Performance isn't something you sprinkle at the end.

---

# 25. Component Design

Now component boundaries.

Suppose:

```jsx
<Checkout />
```

Initially:

```text
Checkout = 1500 lines
```

We identify responsibilities:

```text
Checkout
├── Address
├── Delivery
├── Coupon
├── OrderSummary
└── Payment
```

Now each component has a meaningful responsibility.

---

# 26. When Should You Split a Component?

Split when:

### 1. Different responsibility

```text
Checkout
→ PaymentSection
```

### 2. Independent state

```text
Search
→ SearchInput
```

### 3. Reuse

Same component needed in multiple places.

### 4. Independent rendering optimization

A large expensive section can become a useful rendering boundary.

### 5. Readability

If parent becomes difficult to understand.

But don't split:

```text
<div>Hello</div>
```

into:

```text
HelloDiv
```

😂

---

# 27. Component API Design

Think of props as an API.

Bad:

```jsx
<Button blue large rounded showBorder disabled />
```

Better:

```jsx
<Button variant="primary" size="large" disabled />
```

Good component API:

```text
predictable
small
composable
meaningful
stable
```

---

# 28. Composition

Instead of creating a mega-component:

```jsx
<Card
  title=""
  image=""
  footer=""
  showBadge=""
  ...
/>
```

use composition:

```jsx
<Card>
  <Card.Image />
  <Card.Content />
  <Card.Footer />
</Card>
```

or:

```jsx
<Card>
  <ProductImage />
  <ProductInfo />
  <AddToCartButton />
</Card>
```

Parent controls composition.

---

# 29. Composition > Configuration

A component with:

```text
30 boolean props
```

is often a smell.

Instead of:

```jsx
<Card showImage showFooter showBadge showPrice showButton />
```

consider:

```jsx
<Card>
  <Image />
  <Price />
  <Badge />
  <Button />
</Card>
```

Composition gives consumers control without exploding the prop API.

---

# 30. Controlled Component

Parent owns state:

```jsx
<Input value={value} onChange={setValue} />
```

Flow:

```text
Parent state
   ↓
value
   ↓
Input

Input event
   ↓
onChange
   ↓
Parent
```

Useful when parent needs control.

---

# 31. Uncontrolled Component

Component/DOM owns state:

```jsx
<input ref={inputRef} />
```

Parent doesn't control every keystroke.

Useful for:

```text
simple forms
integration with DOM APIs
certain performance-sensitive cases
```

---

# 32. Container / Presentational

Older but still useful concept.

```text
Container
 ↓
Data / state / logic
 ↓
Presentational
 ↓
UI
```

Modern React often accomplishes the same separation using:

```text
Custom hooks
+
presentational components
+
services
```

So don't blindly force the old pattern.

---

# 33. Custom Hooks

Custom hook extracts reusable **stateful behavior**.

Example:

```js
function useCart() {
   const cart = ...
   const addItem = ...
   const removeItem = ...

   return {
      cart,
      addItem,
      removeItem
   };
}
```

Component:

```jsx
function CartPage() {
   const {
      cart,
      addItem
   } = useCart();

   return ...
}
```

Hook is not a replacement for every service.

It is especially useful for **React lifecycle/state behavior**.

---

# 34. Service vs Hook

Important distinction.

### Service

```text
Business/data operation
```

Example:

```js
cartService.addItem();
```

doesn't inherently need React.

### Hook

```text
React state/lifecycle/subscription
```

Example:

```js
useCart();
```

uses React functionality.

So:

```text
Service
→ framework-independent logic

Hook
→ React-specific behavior
```

---

# 35. Design Patterns

Now actual patterns.

---

# Strategy Pattern

Problem:

```text
Multiple algorithms/implementations
```

Payment:

```text
PaymentStrategy
├── Razorpay
├── Stripe
└── PayPal
```

Client:

```js
paymentStrategy.pay(amount);
```

Client doesn't care which implementation.

Use when behavior can vary independently.

---

# Factory Pattern

Problem:

> Object creation logic is becoming complex.

```text
PaymentFactory
      ↓
 ┌────┼────┐
 ↓    ↓    ↓
Razor Stripe PayPal
```

Instead of:

```js
if (...) new Razorpay()
else if (...) new Stripe()
```

everywhere.

Factory centralizes creation.

---

# Adapter Pattern

Problem:

Two interfaces don't match.

Your application expects:

```js
payment.pay(amount);
```

Razorpay gives:

```js
razorpay.createOrder(...)
```

Adapter:

```text
Application
    ↓
PaymentAdapter
    ↓
Razorpay
```

Adapter translates one interface into another.

---

# Facade Pattern

Problem:

Subsystem is complicated.

Instead of component doing:

```text
Auth
Cart
Inventory
Payment
Analytics
```

Facade:

```text
CheckoutFacade
       ↓
┌──────┼──────┬───────┐
Auth   Cart Inventory Payment
```

Component calls:

```js
checkoutFacade.checkout();
```

Facade hides complexity.

---

# Observer Pattern

One event → many subscribers.

```text
OrderPlaced
    ↓
 ┌──┼────┬──────┐
 ↓  ↓    ↓      ↓
Email Analytics Notification Logging
```

Useful for:

```text
events
notifications
analytics
subscriptions
```

Browser events and many state/event systems use observer-like ideas.

---

# Singleton

One shared instance.

Example:

```text
API Client
Logger
Configuration
```

But don't use Singleton just because you can.

It introduces global/shared state and can make testing harder.

---

# Decorator

Add behavior without changing the original object.

Conceptually:

```text
API
 ↓
Caching Decorator
 ↓
Logging Decorator
 ↓
Retry Decorator
 ↓
Actual API
```

Useful when behavior can be layered.

---

# Command

Represent an operation as an object/function.

```text
AddToCartCommand
RemoveFromCartCommand
UndoCommand
```

Useful for:

```text
undo/redo
queues
actions
history
```

---

# State Pattern

Behavior changes based on current state.

Example:

```text
Payment
│
├── Idle
├── Processing
├── Success
└── Failed
```

Instead of giant conditional logic everywhere.

This is especially useful for UI state machines.

---

# React-Specific Patterns

---

# Compound Components

Example:

```jsx
<Tabs>
  <Tabs.List>
    <Tabs.Tab />
  </Tabs.List>

  <Tabs.Panel />
</Tabs>
```

Components share implicit state through Context.

Useful when consumers need flexible composition.

---

# Render Props

Component receives a function that determines what to render.

```jsx
<DataProvider render={(data) => <ProductList data={data} />} />
```

Historically important.

Today custom hooks/composition often provide cleaner alternatives.

---

# Higher-Order Component

Function:

```text
Component
   ↓
HOC
   ↓
Enhanced Component
```

Example conceptually:

```js
withAuth(Component);
```

HOC adds cross-cutting behavior.

Still appears in older codebases/libraries, but hooks are often preferred for new code.

---

# Provider Pattern

Context provider:

```text
Provider
   ↓
Shared state/config
   ↓
Consumers
```

Examples:

```text
ThemeProvider
AuthProvider
QueryClientProvider
```

Useful for dependency/context propagation.

But huge global providers can cause broad updates if state changes frequently.

---

# Dependency Injection

Instead of:

```js
function Checkout() {
  const payment = new Razorpay();
}
```

inject:

```js
function Checkout(paymentGateway) {
   ...
}
```

Now testing becomes easy:

```text
Checkout
 ↓
FakePaymentGateway
```

and production:

```text
Checkout
 ↓
RazorpayGateway
```

This is extremely useful for testability and loose coupling.

---

# Component Architecture — Final Mental Model

A well-designed component should look roughly like:

```text
Component
│
├── Receives props
├── Owns only necessary UI state
├── Uses hooks for React behavior
├── Calls domain/service layer where appropriate
└── Renders UI
```

Not:

```text
Component
├── API
├── Database logic
├── payment SDK
├── business rules
├── analytics implementation
├── caching
├── formatting
├── everything else
└── UI
```

---

# 🏗️ Full Production Frontend Architecture

Now put everything together.

```text
                         APPLICATION
                              │
                ┌─────────────┼─────────────┐
                │             │             │
              Auth          Products       Cart
                │             │             │
                │             │             │
              Checkout       Search        Orders
                │             │             │
                └─────────────┼─────────────┘
                              │
                       Feature Layer
                              │
                  ┌───────────┴───────────┐
                  │                       │
             UI Components           Custom Hooks
                  │                       │
                  └───────────┬───────────┘
                              │
                       Application /
                       Business Logic
                              │
                         Services
                              │
                         API Client
                              │
                  ┌───────────┼───────────┐
                  │           │           │
                Cache       Auth       Analytics
                  │
                  ▼
                 API
                  │
                  ▼
               Backend
```

Shared:

```text
UI primitives
Utilities
Hooks
Types
Configuration
```

sit at the appropriate lower/shared boundary.

---

# 🔥 Architecture Decision-Making Framework

When designing any frontend, ask:

### 1. What are the business domains?

```text
Cart
Payment
Orders
...
```

### 2. What are the boundaries?

```text
Who owns what?
```

### 3. What are the dependencies?

```text
Who can import whom?
```

### 4. What kind of state?

```text
Local?
Shared?
Server?
URL?
Persistent?
```

### 5. Where is business logic?

```text
Component?
Hook?
Service?
Domain?
```

### 6. How does data flow?

```text
UI → Hook → Service → API
```

### 7. How does failure propagate?

```text
API → normalized error → feature → UI
```

### 8. How does the system scale?

```text
More users?
More features?
More developers?
More deployments?
```

### 9. Where are performance boundaries?

```text
Route
Component
Network
Cache
Rendering
```

### 10. What abstraction is actually justified?

This last one is **very important**.

> **Abstraction should solve complexity, not create complexity.**

---

# 🧠 Final Interview-Level Summary

If interviewer asks:

> **"How would you architect a large React application?"**

A strong answer can start:

> "I would first identify business domains and establish clear module boundaries. I'd organize the application primarily around features, keep shared primitives genuinely generic, define explicit dependency directions, and separate presentation, application/business logic, and infrastructure concerns where the complexity justifies it. I'd distinguish local UI state, shared client state, and server state rather than putting everything into one global store. Components would be designed around meaningful responsibilities and composition, with hooks handling React-specific stateful behavior and services handling framework-independent operations. Cross-cutting concerns such as authentication, analytics, error handling, caching, and observability would have dedicated boundaries. Finally, I'd establish performance, testing, and dependency rules so the architecture can scale with both the codebase and the engineering team."

**Ye architecture ka actual essence hai.**

Not:

> "Sir, hum `components`, `hooks`, `utils` folders bana denge." 😂

---

# ✅ Final Architecture + Component + Patterns Checklist

```text
ARCHITECTURE
[ ] Architecture vs design vs implementation
[ ] Separation of concerns
[ ] SRP
[ ] Coupling
[ ] Cohesion
[ ] Abstraction
[ ] Encapsulation
[ ] Dependency direction
[ ] Dependency inversion
[ ] Feature-based architecture
[ ] Layered architecture
[ ] Clean architecture
[ ] Shared modules
[ ] Module boundaries
[ ] Circular dependencies
[ ] Scalability

STATE
[ ] Local state
[ ] Complex local state
[ ] Shared client state
[ ] Server state
[ ] URL state
[ ] Persistent state
[ ] State ownership
[ ] Cache architecture

DATA
[ ] API client
[ ] Service layer
[ ] Data transformation
[ ] Error normalization
[ ] Loading/error/empty states
[ ] Retry
[ ] Caching
[ ] Authentication

COMPONENT DESIGN
[ ] Component responsibility
[ ] Component boundaries
[ ] Props API
[ ] Composition
[ ] Controlled components
[ ] Uncontrolled components
[ ] Reusability
[ ] Custom hooks
[ ] Container/presentational
[ ] Component API stability
[ ] Avoid prop explosion
[ ] Avoid mega-components

DESIGN PATTERNS
[ ] Strategy
[ ] Factory
[ ] Adapter
[ ] Facade
[ ] Observer
[ ] Singleton
[ ] Decorator
[ ] Command
[ ] State
[ ] Dependency Injection

REACT PATTERNS
[ ] Composition
[ ] Compound Components
[ ] Render Props
[ ] HOC
[ ] Provider
[ ] Custom Hooks
[ ] Controlled/Uncontrolled

PRODUCTION
[ ] Routing architecture
[ ] Authentication
[ ] Authorization boundaries
[ ] Error boundaries
[ ] Analytics
[ ] Observability
[ ] Feature flags
[ ] Performance boundaries
[ ] Code splitting
[ ] Testing boundaries
[ ] Security boundaries
[ ] CI/CD considerations
```

**Ab architecture + component design + patterns ka conceptual revision ek baar mein cover ho gaya.** Ab isko genuinely interview-ready banane ke liye next best move hai **ek complete real-world e-commerce frontend ko zero se architect karna**, jahan har decision pe hum bolenge **“ye boundary kyun, ye service kyun, ye state yahan kyun, ye pattern kyun?”** — wahi part tumhari senior-level thinking ko solid karega. 🔥

---

Bilkul bhai. **Complete in-depth revision notes**, but practical rakhenge — sirf definitions ka dump nahi. Isko tu interview se pehle revise bhi kar sakta hai.

Neeche **12 component design patterns** cover kar raha hoon: 7 core + 5 additional useful ones.

```md
# React Component Design Patterns — Complete Revision Notes

## Patterns Covered

### Core

1. Composition
2. Compound Components
3. Controlled Components
4. Uncontrolled Components
5. Custom Hooks
6. Render Props
7. Provider Pattern

### Additional / Senior-Level

8. Container / Presentational
9. Higher-Order Components (HOC)
10. Headless Components
11. Slot Pattern
12. State Reducer Pattern
```

---

# 1. Composition Pattern

## Problem

Suppose we build a reusable `Card`.

Naive approach:

```jsx
function ProductCard({
  image,
  title,
  price,
  showRating,
  showDiscount,
  showWishlist,
  showAddToCart,
  showDelivery,
}) {
  return (
    <div>
      <img src={image} />

      <h3>{title}</h3>

      <p>{price}</p>

      {showRating && <Rating />}
      {showDiscount && <Discount />}
      {showWishlist && <Wishlist />}
      {showAddToCart && <AddToCart />}
      {showDelivery && <Delivery />}
    </div>
  );
}
```

Problem:

```text
More requirements
      ↓
More boolean props
      ↓
More conditions
      ↓
Prop explosion
      ↓
Hard to maintain
```

---

## Solution

Let the consumer decide what's inside.

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}
```

Usage:

```jsx
<Card>
  <img src="/shoe.png" />

  <h3>Nike Shoes</h3>

  <Rating />

  <Discount />

  <AddToCart />
</Card>
```

Another consumer:

```jsx
<Card>
  <img src="/phone.png" />

  <h3>iPhone</h3>

  <Wishlist />

  <p>₹79,999</p>
</Card>
```

Same `Card`, different structure.

---

## Better composition

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

function CardImage({ children }) {
  return <div className="card-image">{children}</div>;
}

function CardContent({ children }) {
  return <div className="card-content">{children}</div>;
}

function CardActions({ children }) {
  return <div className="card-actions">{children}</div>;
}
```

Usage:

```jsx
<Card>
  <CardImage>
    <img src="/shoe.png" />
  </CardImage>

  <CardContent>
    <h3>Nike Shoes</h3>
    <Rating />
    <p>₹4999</p>
  </CardContent>

  <CardActions>
    <Wishlist />
    <AddToCart />
  </CardActions>
</Card>
```

## Mental Model

```text
Composition
    ↓
Consumer controls structure
    ↓
children / nested components
    ↓
Flexible component
```

## Interview

> "I prefer composition when a component has many possible variations. Instead of adding boolean/configuration props, I let consumers compose the required UI."

---

# 2. Compound Components

Composition alone doesn't imply shared state.

Compound components are **related components that work together using shared state/behavior**.

Classic example:

```jsx
<Tabs>
  <Tabs.List>
    <Tabs.Tab value="profile">Profile</Tabs.Tab>

    <Tabs.Tab value="orders">Orders</Tabs.Tab>
  </Tabs.List>

  <Tabs.Panel value="profile">Profile Content</Tabs.Panel>

  <Tabs.Panel value="orders">Orders Content</Tabs.Panel>
</Tabs>
```

We want all these components to know:

```text
activeTab
```

---

## Implementation

```jsx
const TabsContext = createContext(null);

function Tabs({ children }) {
  const [activeTab, setActiveTab] = useState("profile");

  return (
    <TabsContext.Provider
      value={{
        activeTab,
        setActiveTab,
      }}
    >
      {children}
    </TabsContext.Provider>
  );
}
```

### Tab

```jsx
function Tab({ value, children }) {
  const { activeTab, setActiveTab } = useContext(TabsContext);

  return (
    <button
      onClick={() => setActiveTab(value)}
      className={activeTab === value ? "active" : ""}
    >
      {children}
    </button>
  );
}
```

### Panel

```jsx
function Panel({ value, children }) {
  const { activeTab } = useContext(TabsContext);

  if (activeTab !== value) {
    return null;
  }

  return <div>{children}</div>;
}
```

Attach them:

```jsx
Tabs.List = List;
Tabs.Tab = Tab;
Tabs.Panel = Panel;
```

Usage:

```jsx
<Tabs>
  <Tabs.List>
    <Tabs.Tab value="profile">Profile</Tabs.Tab>

    <Tabs.Tab value="orders">Orders</Tabs.Tab>
  </Tabs.List>

  <Tabs.Panel value="profile">Profile Content</Tabs.Panel>

  <Tabs.Panel value="orders">Orders Content</Tabs.Panel>
</Tabs>
```

## Composition vs Compound

```text
Composition
    ↓
"What goes inside?"

Compound
    ↓
"How do related components coordinate?"
```

Compound Components commonly use:

```text
Parent
  ↓
Context
  ↓
Child components
```

---

# 3. Controlled Components

React owns the state.

```jsx
function SearchBox() {
  const [value, setValue] = useState("");

  return <input value={value} onChange={(e) => setValue(e.target.value)} />;
}
```

Flow:

```text
User types
    ↓
onChange
    ↓
setValue
    ↓
React state
    ↓
render
    ↓
value
    ↓
input
```

React is the source of truth.

---

## Why controlled?

Because we can react to every change.

```jsx
function SearchBox() {
  const [value, setValue] = useState("");

  const isValid = value.length >= 3;

  return (
    <>
      <input value={value} onChange={(e) => setValue(e.target.value)} />

      {value && !isValid && <p>Minimum 3 characters</p>}
    </>
  );
}
```

Useful for:

- validation
- formatting
- conditional UI
- live search
- disabling buttons
- synchronizing state

---

## Controlled component API

Typical pattern:

```jsx
<Component value={value} onChange={setValue} />
```

The component becomes reusable because parent owns state.

---

# 4. Uncontrolled Components

DOM owns the value.

```jsx
function LoginForm() {
  const emailRef = useRef();

  const handleSubmit = () => {
    console.log(emailRef.current.value);
  };

  return (
    <>
      <input ref={emailRef} />

      <button onClick={handleSubmit}>Submit</button>
    </>
  );
}
```

Flow:

```text
User types
    ↓
DOM maintains value
    ↓
ref points to DOM
    ↓
React reads value when required
```

Important:

> `ref` isn't state. It gives you access to the DOM/component instance.

---

## `defaultValue`

```jsx
<input defaultValue="Avinash" />
```

This sets the initial value.

After that, DOM owns it.

---

## Controlled vs Uncontrolled

```text
CONTROLLED

React state
    ↓
 value
    ↓
 input


UNCONTROLLED

 input
   ↓
 DOM state
   ↓
 ref
   ↓
 React reads
```

Interview:

> "Controlled components use React state as the source of truth, while uncontrolled components let the DOM maintain the value."

---

# 5. Custom Hooks

Custom hooks allow reusable **stateful logic**.

Suppose many components need online/offline status.

Instead of duplicating:

```jsx
useState();
useEffect();
addEventListener();
removeEventListener();
```

create:

```jsx
function useOnlineStatus() {
  const [isOnline, setIsOnline] = useState(navigator.onLine);

  useEffect(() => {
    const handleOnline = () => setIsOnline(true);
    const handleOffline = () => setIsOnline(false);

    window.addEventListener("online", handleOnline);

    window.addEventListener("offline", handleOffline);

    return () => {
      window.removeEventListener("online", handleOnline);

      window.removeEventListener("offline", handleOffline);
    };
  }, []);

  return isOnline;
}
```

Now:

```jsx
function Profile() {
  const isOnline = useOnlineStatus();

  return <p>{isOnline ? "Online" : "Offline"}</p>;
}
```

And:

```jsx
function Checkout() {
  const isOnline = useOnlineStatus();

  return <button disabled={!isOnline}>Pay</button>;
}
```

Same behavior, different components.

---

## Important

Custom Hook:

```text
does NOT reuse UI
```

It reuses:

```text
state
effects
subscriptions
event handling
browser APIs
reusable behavior
```

Mental model:

```text
Custom Hook
     ↓
Reusable behavior
     ↓
Multiple components
```

---

# 6. Render Props

Render Props means:

> Pass a function to a component, and that function decides what UI should be rendered.

Example:

```jsx
function MouseTracker({ render }) {
  const [position, setPosition] = useState({
    x: 0,
    y: 0,
  });

  useEffect(() => {
    const handleMove = (e) => {
      setPosition({
        x: e.clientX,
        y: e.clientY,
      });
    };

    window.addEventListener("mousemove", handleMove);

    return () => {
      window.removeEventListener("mousemove", handleMove);
    };
  }, []);

  return render(position);
}
```

Consumer:

```jsx
<MouseTracker
  render={({ x, y }) => (
    <p>
      Mouse: {x}, {y}
    </p>
  )}
/>
```

Another:

```jsx
<MouseTracker
  render={({ x, y }) => (
    <div>
      Position: {x} / {y}
    </div>
  )}
/>
```

Same behavior:

```text
Mouse tracking
```

Different UI.

---

## Custom Hook vs Render Props

```text
Custom Hook
→ Reuse behavior

Render Props
→ Reuse behavior
→ Consumer controls rendering
```

Modern React:

```text
Custom Hooks
+
Composition
```

are generally preferred for new code.

Render Props is still useful to understand, especially in existing codebases.

---

# 7. Provider Pattern

Used when some state/config/dependency needs to be available deeply in a component tree.

Without Provider:

```text
App
 ↓
Layout
 ↓
Navbar
 ↓
UserMenu
 ↓
Profile
 ↓
user
```

Props have to travel through components that don't actually need them.

---

## Provider

```jsx
const AuthContext = createContext(null);

function AuthProvider({ children }) {
  const [user, setUser] = useState(null);

  const login = (user) => {
    setUser(user);
  };

  const logout = () => {
    setUser(null);
  };

  return (
    <AuthContext.Provider
      value={{
        user,
        login,
        logout,
      }}
    >
      {children}
    </AuthContext.Provider>
  );
}
```

Wrap application:

```jsx
<AuthProvider>
  <App />
</AuthProvider>
```

Consume:

```jsx
function Profile() {
  const { user, logout } = useContext(AuthContext);

  return (
    <>
      <p>{user?.name}</p>

      <button onClick={logout}>Logout</button>
    </>
  );
}
```

Mental model:

```text
Provider
   ↓
Context
   ↓
Deep descendants
```

Common uses:

- Auth
- Theme
- Locale
- Feature flags
- Shared configuration
- Dependency injection

---

# 8. Container / Presentational

Older but important architecture pattern.

Split:

```text
Container
    ↓
logic/data/state
    ↓
Presentational Component
    ↓
UI
```

Example:

```jsx
function ProductContainer() {
  const [products, setProducts] = useState([]);

  useEffect(() => {
    fetch("/api/products")
      .then((res) => res.json())
      .then(setProducts);
  }, []);

  return <ProductList products={products} />;
}
```

Presentational:

```jsx
function ProductList({ products }) {
  return (
    <div>
      {products.map((product) => (
        <div key={product.id}>{product.name}</div>
      ))}
    </div>
  );
}
```

Modern React often replaces explicit containers with:

```text
Custom Hook
+
Presentational Component
```

Example:

```jsx
function useProducts() {
  // fetching/state
}
```

Then:

```jsx
function ProductList() {
  const { products } = useProducts();

  // UI
}
```

So understand the **principle**, not necessarily the old folder structure.

---

# 9. Higher-Order Component — HOC

A HOC is a function that:

> takes a component and returns an enhanced component.

```jsx
function withAuth(Component) {
  return function AuthenticatedComponent(props) {
    const user = getCurrentUser();

    if (!user) {
      return <Login />;
    }

    return <Component {...props} />;
  };
}
```

Usage:

```jsx
function Dashboard() {
  return <h1>Dashboard</h1>;
}

const ProtectedDashboard = withAuth(Dashboard);
```

Now:

```jsx
<ProtectedDashboard />
```

Mental model:

```text
Component
    ↓
withAuth()
    ↓
Enhanced Component
```

Common historical uses:

- authentication
- permissions
- subscriptions
- logging
- feature flags

---

## HOC problems

Multiple HOCs can become:

```jsx
withAuth(withTheme(withAnalytics(withPermissions(Component))));
```

This can make debugging and prop flow painful.

Modern React often prefers:

```text
Custom Hooks
Composition
Provider
```

But HOCs remain important when working with older React code/libraries.

---

# 10. Headless Components

This is a **very useful modern component architecture concept**.

A headless component provides:

```text
behavior
+
state
+
accessibility
```

but doesn't impose visual design.

Example:

```jsx
function useDropdown() {
  const [open, setOpen] = useState(false);

  return {
    open,
    toggle: () => setOpen((value) => !value),
  };
}
```

Consumer controls UI:

```jsx
function MyDropdown() {
  const { open, toggle } = useDropdown();

  return (
    <div>
      <button onClick={toggle}>Select</button>

      {open && <div className="my-design">Options</div>}
    </div>
  );
}
```

The reusable part doesn't dictate:

```text
colors
padding
border
layout
visual design
```

---

## Headless mental model

```text
Headless Component
        ↓
Behavior + State + Accessibility
        ↓
Consumer
        ↓
Own UI / Styling
```

Very useful for design systems.

---

# 11. Slot Pattern

Slots provide **named places** where consumers can inject UI.

Instead of only:

```jsx
<Card>...</Card>
```

we can do:

```jsx
function Modal({ header, children, footer }) {
  return (
    <div className="modal">
      <header>{header}</header>

      <main>{children}</main>

      <footer>{footer}</footer>
    </div>
  );
}
```

Usage:

```jsx
<Modal
  header={<h2>Delete Account</h2>}
  footer={
    <>
      <button>Cancel</button>
      <button>Delete</button>
    </>
  }
>
  Are you sure?
</Modal>
```

Mental model:

```text
Modal
 ├── header slot
 ├── content slot
 └── footer slot
```

---

## Composition vs Slot

Slot is essentially a **more structured form of composition**.

```text
Composition
→ arbitrary children

Slot
→ named/defined insertion points
```

---

# 12. State Reducer Pattern

Advanced pattern.

Suppose a component owns internal state:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

What if consumer wants to customize how state changes?

We expose a reducer:

```jsx
function Counter({ reducer = defaultReducer }) {
  const [state, dispatch] = useReducer(reducer, { count: 0 });

  return (
    <button onClick={() => dispatch({ type: "increment" })}>
      {state.count}
    </button>
  );
}
```

Default:

```jsx
function defaultReducer(state, action) {
  switch (action.type) {
    case "increment":
      return {
        count: state.count + 1,
      };

    default:
      return state;
  }
}
```

Consumer can customize:

```jsx
function customReducer(state, action) {
  if (action.type === "increment") {
    return {
      count: state.count + 2,
    };
  }

  return state;
}
```

Usage:

```jsx
<Counter reducer={customReducer} />
```

The component owns the state management infrastructure, while the consumer gets control over **state transitions**.

---

# 🔥 Final Component Pattern Map

This is the part I want you to actually remember.

```text
COMPONENT DESIGN
│
├── STRUCTURE
│   ├── Composition
│   ├── Compound Components
│   └── Slot Pattern
│
├── STATE OWNERSHIP
│   ├── Controlled
│   └── Uncontrolled
│
├── LOGIC / BEHAVIOR REUSE
│   ├── Custom Hooks
│   ├── Render Props
│   └── HOC
│
├── SHARED STATE / DEPENDENCY
│   └── Provider Pattern
│
├── UI / BEHAVIOR SEPARATION
│   └── Headless Components
│
└── ADVANCED CUSTOMIZATION
    └── State Reducer
```

# 🎯 Interview Decision Tree

```text
Component has many variations?
        ↓
   Composition


Related components need shared state?
        ↓
   Compound Components


Parent should own component state?
        ↓
   Controlled


DOM should own simple form state?
        ↓
   Uncontrolled


Same stateful logic across components?
        ↓
   Custom Hook


Reuse behavior but consumer chooses UI?
        ↓
   Render Props


Need to share state/config deep in tree?
        ↓
   Provider


Need to enhance an existing component?
        ↓
   HOC


Need behavior without prescribing UI/design?
        ↓
   Headless Component


Need named insertion points?
        ↓
   Slots


Need consumer-customizable state transitions?
        ↓
   State Reducer
```

## Priority for your senior frontend interviews

```text
🔥🔥🔥 MUST KNOW

Composition
Compound Components
Controlled / Uncontrolled
Custom Hooks
Provider
Headless Components


🔥 IMPORTANT TO RECOGNIZE

HOC
Container / Presentational
Render Props
Slot Pattern


🟡 ADVANCED

State Reducer Pattern
```

**Ye component-design section complete hai.** Iske baad hum **Design Patterns** mein jayenge, jahan same approach rakhenge: **problem → bad code → pattern → production code → trade-offs → interview extraction**.

---

Bilkul bhai. 🔥 Ab ek **proper SOLID revision note** bana dete hain — aisa ki 2–3 din baad definition bhool bhi gaya toh **problem dekh ke principle identify kar sake**.

# SOLID Principles — Frontend / TypeScript

> **SOLID ka goal:** code ko **maintainable, extensible, loosely coupled aur predictable** banana.

SOLID ke 5 principles:

```text
S → Single Responsibility Principle
O → Open/Closed Principle
L → Liskov Substitution Principle
I → Interface Segregation Principle
D → Dependency Inversion Principle
```

---

# 1. S — Single Responsibility Principle

### Definition

> **A module/class/component should have one responsibility and one reason to change.**

Important:

❌ "Class mein sirf ek function hona chahiye."

❌ "Component chhota hona chahiye."

✅ **Ek cohesive responsibility honi chahiye.**

---

## ❌ Bad Example

Suppose checkout component:

```ts
class Checkout {
  fetchCart() {
    // API call
  }

  calculateTotal() {
    // business logic
  }

  applyCoupon() {
    // coupon logic
  }

  makePayment() {
    // payment API
  }

  sendEmail() {
    // notification
  }

  render() {
    // UI
  }
}
```

Problem?

Is class ke bahut saare reasons to change hain:

```text
Cart API change
     ↓
Checkout change

Coupon logic change
     ↓
Checkout change

Payment provider change
     ↓
Checkout change

Email provider change
     ↓
Checkout change

UI change
     ↓
Checkout change
```

Ye **SRP violation** hai.

---

## ✅ Better

Responsibilities separate:

```ts
class CartService {
  fetchCart() {}
}

class CouponService {
  applyCoupon() {}
}

class PaymentService {
  pay() {}
}

class NotificationService {
  sendEmail() {}
}

function calculateTotal(cart) {
  // calculation
}
```

Ab:

```text
Checkout
 ├── CartService
 ├── CouponService
 ├── PaymentService
 ├── NotificationService
 └── calculateTotal()
```

Each module has a clearer responsibility.

### Frontend mein SRP

Ye separation commonly useful hai:

```text
Component
    ↓
UI

Hook
    ↓
Stateful behavior

Service/API
    ↓
Network communication

Utility
    ↓
Pure calculation

Store
    ↓
Application/domain state
```

### 🧠 Remember

> **SRP = "Ek module ke kitne reasons to change hain?"**

Agar answer bahut saare hain → probably SRP issue.

---

# 2. O — Open/Closed Principle

### Definition

> **Software should be open for extension but closed for modification.**

Simple:

> **Naya behavior add karne ke liye existing stable code ko baar-baar modify nahi karna pade.**

---

## ❌ Bad Example

Payment system:

```ts
class Payment {
  pay(method: string, amount: number) {
    if (method === "razorpay") {
      // Razorpay payment
    }

    if (method === "stripe") {
      // Stripe payment
    }

    if (method === "paypal") {
      // PayPal payment
    }
  }
}
```

Kal:

```text
UPI
Apple Pay
PayPal
PhonePe
Cashfree
```

add karna hai.

Har baar:

```ts
Payment;
```

modify karni padegi.

That's the problem.

---

## ✅ Better

Create abstraction:

```ts
interface PaymentGateway {
  pay(amount: number): void;
}
```

Implementations:

```ts
class Razorpay implements PaymentGateway {
  pay(amount: number) {
    console.log("Razorpay payment");
  }
}

class Stripe implements PaymentGateway {
  pay(amount: number) {
    console.log("Stripe payment");
  }
}
```

Core service:

```ts
class PaymentService {
  constructor(private gateway: PaymentGateway) {}

  pay(amount: number) {
    this.gateway.pay(amount);
  }
}
```

Now new gateway:

```ts
class PayPal implements PaymentGateway {
  pay(amount: number) {
    console.log("PayPal payment");
  }
}
```

`PaymentService` ko modify nahi karna pada.

### 🧠 Remember

> **OCP = "Naya behavior add karne ke liye existing code ko repeatedly modify mat karo."**

---

# 3. L — Liskov Substitution Principle

Ye thoda tricky hota hai, isliye **payment example hi yaad rakh.**

### Definition

> **Any implementation of a contract should be safely replaceable without breaking the expected behavior.**

Simplest line:

> **Jo contract promise karta hai, implementation ko woh promise todna nahi chahiye.**

---

## Contract

```ts
interface PaymentGateway {
  pay(amount: number): void;
}
```

Razorpay:

```ts
class Razorpay implements PaymentGateway {
  pay(amount: number) {
    console.log("Payment successful");
  }
}
```

Stripe:

```ts
class Stripe implements PaymentGateway {
  pay(amount: number) {
    console.log("Payment successful");
  }
}
```

Consumer:

```ts
function checkout(gateway: PaymentGateway) {
  gateway.pay(1000);
}
```

Both work:

```ts
checkout(new Razorpay());
checkout(new Stripe());
```

Because both honor the contract.

---

## ❌ LSP Violation

```ts
class COD implements PaymentGateway {
  pay(amount: number) {
    throw new Error("COD doesn't support online payment");
  }
}
```

Then:

```ts
checkout(new COD());
```

💥 Consumer expected:

```text
PaymentGateway
    ↓
pay()
    ↓
works
```

But implementation says:

```text
pay()
 ↓
ERROR
```

So COD isn't a valid substitute **for this particular `PaymentGateway` contract**.

Better contract:

```ts
interface PaymentMethod {
  processPayment(): void;
}

interface OnlinePaymentGateway extends PaymentMethod {
  payOnline(amount: number): void;
}
```

Now COD doesn't falsely claim to support online payment.

### 🧠 Remember

> **LSP = Replacement without breaking expected behavior.**

Or:

> **"Contract ka promise todna nahi hai."**

---

# 4. I — Interface Segregation Principle

### Definition

> **Clients should not be forced to depend on methods they don't need.**

Simple:

> **Interface utna hi rakho jitna consumer ko actually useful hai.**

---

## ❌ Bad

```ts
interface UserService {
  login(): void;
  logout(): void;
  getProfile(): void;
  updateProfile(): void;
  getOrders(): void;
  getPayments(): void;
}
```

Suppose Navbar ko sirf:

```ts
logout();
```

chahiye.

But usko entire:

```text
login
logout
profile
orders
payments
...
```

contract ke saath deal karna pad raha hai.

Fat interface.

---

## ❌ Optional methods bhi solution nahi

```ts
interface UserService {
  login?: () => void;
  logout?: () => void;
  getOrders?: () => void;
}
```

Ye ISP solve nahi karta.

Bas fat interface ko hide karta hai.

---

## ✅ Better

Split contracts:

```ts
interface AuthService {
  login(): void;
  logout(): void;
}

interface ProfileService {
  getProfile(): void;
  updateProfile(): void;
}

interface OrderService {
  getOrders(): void;
}

interface PaymentService {
  getPayments(): void;
}
```

Now consumers depend only on what they need.

```text
Navbar
  ↓
AuthService

ProfilePage
  ↓
ProfileService

OrdersPage
  ↓
OrderService
```

### 🧠 Remember

> **ISP = Don't force consumers to depend on unnecessary methods.**

---

# 5. D — Dependency Inversion Principle

### Definition

> **High-level modules should not depend directly on low-level concrete implementations. Both should depend on abstractions.**

Ye OCP se similar lagta hai, so difference important hai.

---

## ❌ Bad

```ts
class PaymentService {
  private razorpay = new Razorpay();

  pay(amount: number) {
    this.razorpay.pay(amount);
  }
}
```

Architecture:

```text
PaymentService
      ↓
   Razorpay
```

`PaymentService` directly Razorpay pe dependent hai.

Kal Stripe chahiye:

```ts
this.stripe = new Stripe();
```

Core business code ko change karna padega.

---

## ✅ DIP

Abstraction:

```ts
interface PaymentGateway {
  pay(amount: number): void;
}
```

Concrete implementations:

```ts
class Razorpay implements PaymentGateway {
  pay(amount: number) {
    console.log("Razorpay");
  }
}

class Stripe implements PaymentGateway {
  pay(amount: number) {
    console.log("Stripe");
  }
}
```

High-level service:

```ts
class PaymentService {
  constructor(private gateway: PaymentGateway) {}

  pay(amount: number) {
    this.gateway.pay(amount);
  }
}
```

Now:

```ts
const payment = new PaymentService(new Razorpay());
```

or:

```ts
const payment = new PaymentService(new Stripe());
```

Architecture:

```text
              PaymentGateway
               (abstraction)
                ↑       ↑
                │       │
            Razorpay   Stripe
                ↑
                │
         PaymentService
```

PaymentService doesn't care about the concrete provider.

---

# DIP vs Dependency Injection

Very important distinction.

### DIP

**Principle:**

> Depend on abstraction, not concrete implementation.

### Dependency Injection

**Technique:**

> Give the dependency from outside instead of creating it internally.

Example:

```ts
class PaymentService {
  constructor(private gateway: PaymentGateway) {}
}
```

Then:

```ts
new PaymentService(new Razorpay());
```

That's **Dependency Injection**.

So:

```text
DIP
 ↓
Design principle

DI
 ↓
Common technique to achieve it
```

---

# 🔥 SOLID — One Real-World Example

Imagine our entire checkout:

```text
Checkout
   │
   ├── Cart
   ├── Coupon
   ├── Payment
   └── Notification
```

Bad architecture:

```ts
class Checkout {
  razorpay = new Razorpay();

  checkout(cart, coupon) {
    // fetch cart

    // calculate total

    // coupon logic

    if (paymentMethod === "razorpay") {
      this.razorpay.pay();
    }

    // send email

    // update UI
  }
}
```

Problems:

### S

`Checkout` is doing too many things.

### O

Adding payment methods requires modifying `Checkout`.

### L

An implementation claiming to be a payment gateway must honor its payment contract.

### I

Don't create giant interfaces containing every possible capability.

### D

`Checkout` shouldn't directly depend on `Razorpay`.

---

# 🧠 SOLID Recognition Cheat Sheet

Interview mein code dekhte hi ye questions maar:

```text
S
↓
"Is module ke multiple reasons to change hain?"

O
↓
"Naya behavior add karne ke liye existing code modify karna pad raha hai?"

L
↓
"Is implementation ko replace karunga toh expected behavior tootega?"

I
↓
"Kya consumer unnecessary methods pe depend kar raha hai?"

D
↓
"Kya high-level code concrete implementation se directly coupled hai?"
```

---

# ⭐ Final Memory Map

```text
SOLID

S → Responsibility
    "Ek module kitna kaam kar raha hai?"

O → Extension
    "Naya behavior add karne ke liye modify kyun karna pade?"

L → Replacement
    "Implementation replace karne pe behavior tootega?"

I → Interface
    "Consumer ko unnecessary methods kyun mil rahe hain?"

D → Dependency
    "Main code concrete implementation pe kyun dependent hai?"
```

### Sabse important:

**SOLID ko definitions ki tarah yaad mat kar.**

Code dekh aur problem identify kar:

```text
Too many responsibilities → S

Too many if/else / modification
for new behavior → O

Replacement breaks behavior → L

Fat interface → I

Direct concrete dependency → D
```

Ye **5 patterns of bad code** dimaag mein baith gaye, toh SOLID automatically yaad rahega. 🔥

---

Bilkul bhai. 🔥 Since **Frontend Architecture** hamara ek major senior-level topic hai, main isko proper revision notes mein de raha hoon — **React-centric + production-oriented + interview-focused**.

# Frontend Architecture — In-Depth Notes

## 1. What is Frontend Architecture?

Frontend architecture is basically:

> **How we structure, organize, communicate between, and scale frontend code as the application grows.**

Small app:

```text
src/
├── App.jsx
├── components/
└── utils/
```

Works perfectly fine.

But large application:

```text
100+ pages
500+ components
50+ APIs
multiple teams
authentication
payments
analytics
feature flags
caching
state management
testing
```

Ab random files create karna dangerous hai.

Architecture ka goal:

```text
Feature Growth
     ↓
Complexity Growth
     ↓
Architecture controls complexity
```

---

# 2. Main Goals of Good Frontend Architecture

Good architecture should provide:

### 1. Maintainability

Code easily change ho.

### 2. Scalability

Application grow kare toh architecture collapse na ho.

### 3. Reusability

Common logic repeatedly implement na karna pade.

### 4. Testability

Business logic independently test ho sake.

### 5. Separation of Concerns

UI, business logic, API, state etc. unnecessarily mix na hon.

### 6. Loose Coupling

Ek module change karne se poora application na toot jaaye.

### 7. High Cohesion

Related code ek jagah logically grouped ho.

---

# 3. Separation of Concerns

Frontend architecture ka fundamental principle.

Instead of:

```text
Component
 ├── UI
 ├── API
 ├── business logic
 ├── validation
 ├── analytics
 ├── state
 └── formatting
```

Prefer:

```text
UI
 ↓
Hooks / State
 ↓
Business Logic
 ↓
Services / API
 ↓
Backend
```

Example:

```jsx
function Checkout() {
  const { cart, total, checkout } = useCheckout();

  return <CheckoutUI cart={cart} total={total} onCheckout={checkout} />;
}
```

Now:

```text
Checkout
   ↓
useCheckout
   ↓
checkoutService
   ↓
API
```

Component ka primary job:

> **UI render karna.**

---

# 4. Feature-Based Architecture

Large React applications mein one of the most useful architectural approaches.

### ❌ Layer-based structure

```text
src/
├── components/
├── hooks/
├── services/
├── utils/
├── pages/
└── store/
```

Problem:

Suppose checkout feature hai.

Code spread:

```text
components/Checkout.jsx
hooks/useCheckout.js
services/checkout.js
utils/checkoutUtils.js
```

Feature ka code multiple folders mein scattered hai.

---

## ✅ Feature-based

```text
src/
├── features/
│   ├── auth/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── api/
│   │   └── types/
│   │
│   ├── checkout/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── api/
│   │
│   └── products/
│       ├── components/
│       ├── hooks/
│       ├── services/
│       └── api/
│
├── shared/
├── app/
└── routes/
```

Now:

```text
checkout/
    ↓
Everything related to checkout
```

### Why?

High cohesion.

> **Related code should stay close together.**

---

# 5. Shared vs Feature Code

Important distinction.

### Feature-specific

```text
features/cart/
features/checkout/
features/auth/
```

Only that feature uses it.

### Shared

```text
shared/
├── Button
├── Modal
├── Input
├── DatePicker
└── formatCurrency
```

Multiple features use it.

---

## ⚠️ Don't create shared code too early

Suppose:

```text
CheckoutButton
```

is used only once.

Don't immediately create:

```text
shared/components/CheckoutButton
```

Because abstraction itself has a maintenance cost.

### Rule:

> **Reuse first, abstract when reuse is real.**

---

# 6. Dependency Direction

This is a **very important senior-level architecture concept.**

Try to keep dependencies moving in a predictable direction.

For example:

```text
UI
 ↓
Hook / Controller
 ↓
Business Logic
 ↓
Service
 ↓
API
```

Avoid:

```text
API → UI
UI → random database logic
Component → payment SDK directly
Component → analytics SDK directly
```

Why?

Because coupling increases.

---

# 7. UI Layer

Responsible mainly for:

```text
Rendering
User interaction
Presentation
```

Example:

```jsx
function ProductCard({ product, onAddToCart }) {
  return (
    <article>
      <h2>{product.name}</h2>
      <p>₹{product.price}</p>

      <button onClick={() => onAddToCart(product.id)}>Add to cart</button>
    </article>
  );
}
```

UI shouldn't know:

```text
How API works
How authentication works
How Redis works
How payment provider works
```

---

# 8. Custom Hooks as Logic Layer

Custom hooks are excellent for separating stateful behavior.

Example:

```jsx
function useProducts() {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(false);

  async function fetchProducts() {
    setLoading(true);

    const data = await productApi.getProducts();

    setProducts(data);
    setLoading(false);
  }

  return {
    products,
    loading,
    fetchProducts,
  };
}
```

Component:

```jsx
function ProductList() {
  const { products, loading, fetchProducts } = useProducts();

  // UI only
}
```

Mental model:

```text
Component
    ↓
useProducts()
    ↓
productApi
```

---

# 9. Service Layer

Service layer handles application communication with external systems.

Example:

```ts
const productApi = {
  async getProducts() {
    const response = await fetch("/api/products");

    if (!response.ok) {
      throw new Error("Failed to fetch products");
    }

    return response.json();
  },
};
```

Component shouldn't repeatedly do:

```js
fetch(...)
```

everywhere.

Instead:

```text
Component
    ↓
Hook
    ↓
Service/API
    ↓
Backend
```

---

# 10. Business Logic Separation

This is especially important.

Suppose:

```js
function calculateDiscount(price, coupon) {
  if (coupon.type === "PERCENTAGE") {
    return price - (price * coupon.value) / 100;
  }

  return price - coupon.value;
}
```

This is **business logic**, not UI logic.

So don't do:

```jsx
function Checkout() {
  // 100 lines of pricing logic
}
```

Instead:

```text
business/
 └── pricing.ts
```

Then:

```ts
const finalPrice = calculateDiscount(price, coupon);
```

### Why?

Business logic becomes:

- reusable
- testable
- framework-independent

You could theoretically use the same function outside React.

---

# 11. State Architecture

Not all state should go into Redux.

We discussed this already, but architecture perspective:

### Local UI state

```js
useState();
```

Examples:

```text
modal open
dropdown open
input value
selected tab
```

### Complex local state

```js
useReducer();
```

### Shared tree state

```text
Context
```

Examples:

```text
theme
locale
auth context
```

### Global/domain state

```text
Redux / Zustand / other state manager
```

Examples:

```text
cart
user
orders
application-wide business state
```

### Server state

This is an important distinction.

Data coming from backend:

```text
products
orders
user profile
```

is **server state**, not necessarily client state.

Tools like React Query/TanStack Query are designed specifically for server-state concerns:

```text
fetching
caching
refetching
stale data
loading
error
pagination
```

So:

```text
UI state
    ↓
useState / Context / Redux etc.

Server state
    ↓
Query/cache layer
```

---

# 12. API Architecture

Avoid this:

```jsx
function ProductPage() {
  fetch("/api/products");
  fetch("/api/categories");
  fetch("/api/recommendations");
}
```

Scattered API calls become difficult to manage.

Better:

```text
api/
├── productApi.ts
├── categoryApi.ts
├── recommendationApi.ts
└── client.ts
```

Central API client:

```ts
const apiClient = {
  async get(url: string) {
    const response = await fetch(url);

    if (!response.ok) {
      throw new Error("API error");
    }

    return response.json();
  },
};
```

Then:

```ts
const productApi = {
  getProducts() {
    return apiClient.get("/products");
  },
};
```

---

# 13. API Client / HTTP Abstraction

Imagine 50 APIs.

If every component contains:

```js
fetch(...)
```

you'll repeat:

```text
headers
auth token
error handling
base URL
logging
retry
timeout
```

Instead:

```text
Component
    ↓
Hook
    ↓
Service
    ↓
API Client
    ↓
HTTP
```

API client can centralize:

```text
base URL
authentication
headers
error normalization
logging
request configuration
```

---

# 14. Error Handling Architecture

Don't handle errors randomly in every component.

Define consistent error strategy.

Example:

```ts
class ApiError extends Error {
  constructor(
    public status: number,
    message: string,
  ) {
    super(message);
  }
}
```

API layer:

```ts
async function getProducts() {
  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new ApiError(response.status, "Unable to fetch products");
  }

  return response.json();
}
```

UI decides how to present:

```text
API error
    ↓
Hook
    ↓
UI
    ↓
"Unable to load products"
```

---

# 15. Authentication Architecture

Authentication should not be scattered throughout components.

Instead:

```text
Auth
├── authApi
├── AuthProvider
├── useAuth
├── protected routes
└── auth utilities
```

Component:

```jsx
const { user, logout } = useAuth();
```

Instead of:

```jsx
// every component manually checks token
```

---

# 16. Authorization vs Authentication

Important distinction.

### Authentication

> **Who are you?**

```text
Login
Token
Session
```

### Authorization

> **What are you allowed to do?**

```text
Admin
Customer
Manager
```

Frontend can hide UI based on permissions:

```jsx
{
  user.permissions.includes("DELETE_PRODUCT") && <DeleteButton />;
}
```

But:

> **Frontend authorization is not security.**

Backend must enforce permissions.

---

# 17. Component Boundaries

Architecture also means deciding **where components should be split**.

Bad:

```text
HugeComponent
  2000 lines
```

But blindly splitting everything is also bad.

Good boundary usually exists when:

```text
Different responsibility
Different reuse
Different state
Different rendering complexity
Different reason to change
```

Example:

```text
CheckoutPage
├── OrderSummary
├── AddressSection
├── PaymentSection
└── CouponSection
```

Each has meaningful responsibility.

---

# 18. Container / Presentational Architecture

Classic pattern:

```text
Container
 ↓
Logic/data
 ↓
Presentational Component
 ↓
UI
```

Example:

```jsx
function ProductContainer() {
  const { products } = useProducts();

  return <ProductList products={products} />;
}
```

```jsx
function ProductList({ products }) {
  return (
    <div>
      {products.map((product) => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  );
}
```

Modern React often uses:

```text
Hooks + Composition
```

instead of strict container/presentational separation.

But the **separation idea remains valuable.**

---

# 19. Dependency Injection

Architecture mein DIP ke context mein useful.

Instead of:

```ts
class PaymentService {
  gateway = new Razorpay();
}
```

Use:

```ts
class PaymentService {
  constructor(private gateway: PaymentGateway) {}

  pay(amount: number) {
    return this.gateway.pay(amount);
  }
}
```

Now:

```text
PaymentService
      ↓
PaymentGateway
      ↑
 ┌────┴─────┐
Razorpay   Stripe
```

Benefits:

```text
Loose coupling
Testability
Replaceability
Extensibility
```

---

# 20. Adapter Layer

Third-party APIs often have different interfaces.

Our application:

```ts
interface PaymentGateway {
  pay(amount: number): Promise<void>;
}
```

Razorpay:

```ts
class RazorpayAdapter implements PaymentGateway {
  pay(amount: number) {
    return razorpay.createPayment({
      amount,
    });
  }
}
```

Stripe:

```ts
class StripeAdapter implements PaymentGateway {
  pay(amount: number) {
    return stripe.createCharge({
      amount,
    });
  }
}
```

Architecture:

```text
Application
     ↓
PaymentGateway
     ↓
Adapter
     ↓
Third-party SDK
```

Now external SDK details don't leak throughout your application.

---

# 21. Environment Configuration

Don't scatter:

```js
"https://api.production.com";
```

throughout the code.

Use configuration:

```text
config/
 ├── development
 ├── staging
 └── production
```

Example:

```ts
const API_URL = import.meta.env.VITE_API_URL;
```

Then:

```ts
fetch(`${API_URL}/products`);
```

This makes environments easier to manage.

---

# 22. Routing Architecture

Large applications should organize routes logically.

```text
routes/
├── publicRoutes
├── protectedRoutes
└── adminRoutes
```

Example:

```text
/
 /products
 /login

 /account
 /orders
 /checkout

 /admin
 /admin/products
```

Protected route:

```jsx
<ProtectedRoute>
  <Account />
</ProtectedRoute>
```

But again:

> Frontend route protection improves UX; backend must enforce authorization.

---

# 23. Code Splitting

Large application ka biggest architecture/performance concern.

Instead of loading everything:

```text
Application
 ↓
5MB JS
```

Split by route/feature:

```text
Initial JS
   ↓
Home

Later:
   ↓
Checkout chunk

Later:
   ↓
Admin chunk
```

React:

```jsx
const AdminPage = lazy(() => import("./pages/AdminPage"));
```

With:

```jsx
<Suspense fallback={<Loader />}>
  <AdminPage />
</Suspense>
```

This connects architecture directly with performance.

---

# 24. Feature Flags

Large production applications mein useful.

```ts
if (featureFlags.newCheckout) {
  return <NewCheckout />;
}

return <OldCheckout />;
```

Allows:

```text
Development
 ↓
Testing
 ↓
5% users
 ↓
50%
 ↓
100%
```

without immediately deleting the old implementation.

---

# 25. Analytics Architecture

Don't put analytics implementation everywhere.

Bad:

```jsx
button.onClick(() => {
  window.gtag(...)
  window.mixpanel(...)
  window.dataLayer.push(...)
});
```

everywhere.

Better:

```ts
analytics.track("ADD_TO_CART", {
  productId,
});
```

Then:

```text
Application
    ↓
Analytics abstraction
    ↓
 ┌─────────────┬──────────────┐
GA4          Mixpanel       GTM
```

This keeps third-party details isolated.

---

# 26. Design System

Large frontend mein reusable UI primitives:

```text
Design System
├── Button
├── Input
├── Modal
├── Dropdown
├── Typography
├── Colors
├── Spacing
└── Form components
```

Benefits:

```text
Consistency
Accessibility
Reusability
Development speed
```

But don't turn every component into a generic component.

---

# 27. Monolith vs Microfrontend

### Frontend Monolith

```text
One application
   ↓
All features
```

Usually best starting point.

### Microfrontend

```text
Shell
 ├── Checkout app
 ├── Account app
 ├── Product app
 └── Admin app
```

Useful when:

```text
Very large organization
Independent teams
Independent deployments
Strong domain boundaries
```

But:

> **Microfrontend is not automatically better architecture.**

It adds:

```text
deployment complexity
dependency management
runtime integration
shared state complexity
performance concerns
```

So don't introduce it just because application is large.

---

# 28. Monorepo Architecture

Large teams may use:

```text
apps/
├── web
├── admin
└── mobile

packages/
├── ui
├── auth
├── api-client
├── eslint-config
└── utils
```

Benefits:

```text
Shared packages
Consistent tooling
Code reuse
Independent apps
```

Common tooling includes:

```text
Nx
Turborepo
pnpm workspaces
```

---

# 29. Circular Dependencies

Avoid:

```text
A → B
↑   ↓
└── C
```

Example:

```text
Checkout → Cart
Cart → Checkout
```

This creates coupling and can make initialization/build/test behavior harder to reason about.

Prefer one-directional dependencies.

---

# 30. Barrel Files

Example:

```ts
components / index.ts;
```

```ts
export { Button } from "./Button";
export { Modal } from "./Modal";
export { Input } from "./Input";
```

Then:

```ts
import { Button, Modal } from "@/components";
```

Useful, but huge barrel files can sometimes:

- hide dependency relationships
- increase accidental coupling
- affect bundling/tree-shaking depending on setup

So use deliberately.

---

# 31. Testing Architecture

Architecture should make testing easy.

Ideal:

```text
UI
 ↓
Hook
 ↓
Business Logic
 ↓
Service
```

Then business logic:

```ts
calculateDiscount();
```

can be unit tested without rendering React.

UI:

```text
React Testing Library
```

can test behavior.

Integration tests can test:

```text
Component
 ↓
Hook
 ↓
API mock
```

Architecture and testing are therefore connected.

---

# 32. Performance Architecture

Performance isn't just optimization at the end.

Architecture decisions affect:

```text
Bundle size
Rendering
Network requests
Caching
State updates
Code splitting
```

Examples:

### Bad

One giant bundle:

```text
App → Everything
```

### Better

```text
App
├── Home chunk
├── Product chunk
├── Checkout chunk
└── Admin chunk
```

Similarly, state placement:

```text
Global state
     ↓
Many consumers
     ↓
More potential re-renders
```

Keep state as local as possible when global sharing isn't required.

---

# 33. Caching Architecture

Different layers can cache data:

```text
Browser
   ↓
Service Worker
   ↓
CDN
   ↓
Frontend query cache
   ↓
Backend cache
   ↓
Database
```

Don't blindly cache everything.

Ask:

```text
What data?
How fresh?
Who owns invalidation?
How long?
What happens when stale?
```

Caching is fundamentally an **invalidation problem**.

---

# 34. Frontend Architecture — Production Structure

A practical React/TypeScript structure:

```text
src/
│
├── app/
│   ├── App.tsx
│   ├── providers/
│   ├── routes/
│   └── config/
│
├── features/
│   ├── auth/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── api/
│   │   ├── services/
│   │   └── types/
│   │
│   ├── cart/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── api/
│   │   └── store/
│   │
│   ├── checkout/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── api/
│   │   └── types/
│   │
│   └── products/
│       ├── components/
│       ├── hooks/
│       ├── api/
│       └── types/
│
├── shared/
│   ├── components/
│   ├── hooks/
│   ├── utils/
│   ├── constants/
│   └── types/
│
├── lib/
│   ├── apiClient.ts
│   ├── analytics.ts
│   └── logger.ts
│
└── styles/
```

Ye **ek possible scalable structure** hai, universal rule nahi.

---

# 35. How Everything Connects

Ek real checkout flow imagine kar:

```text
                 USER
                   ↓
             CheckoutPage
                   ↓
             useCheckout()
                   ↓
          Checkout Business Logic
                   ↓
          ┌────────┴─────────┐
          ↓                  ↓
      cartService       paymentService
          ↓                  ↓
       cart API        PaymentGateway
                             ↓
                       RazorpayAdapter
                             ↓
                         Razorpay SDK
```

Aur parallel:

```text
Checkout
   ↓
analytics.track()
   ↓
Analytics abstraction
   ↓
GA4 / Mixpanel / GTM
```

State:

```text
UI state
   ↓
useState

Checkout shared state
   ↓
Context / store

Server data
   ↓
Query/cache layer
```

Testing:

```text
Business logic
   ↓
Unit tests

Components
   ↓
RTL

Feature flow
   ↓
Integration tests
```

Performance:

```text
Route
 ↓
Code splitting
 ↓
Lazy loading
 ↓
Smaller initial bundle
```

This is what **frontend architecture** actually looks like in a real application.

---

# 36. Architecture Principles You Should Remember

### 1. High Cohesion

> Related things should stay together.

```text
checkout/
   ↓
checkout-related code
```

### 2. Low Coupling

> One module shouldn't unnecessarily know about another module's internal implementation.

### 3. Separation of Concerns

```text
UI ≠ Business Logic ≠ API ≠ Infrastructure
```

### 4. Dependency Direction

Keep dependencies predictable.

```text
UI
 ↓
Logic
 ↓
Services
 ↓
Infrastructure
```

### 5. Encapsulation

Hide implementation details.

```text
PaymentService
```

should expose:

```ts
pay();
```

not:

```text
Razorpay SDK internals
```

### 6. Composition over unnecessary inheritance

React naturally favors:

```jsx
<Component>
  <Child />
</Component>
```

rather than deep class inheritance.

### 7. Don't over-engineer

> **Architecture should solve today's real complexity, not imaginary future complexity.**

---

# 🔥 Senior Frontend Architecture Mental Model

Interview mein architecture design karte waqt ye flow follow kar:

```text
1. Identify domains/features
          ↓
2. Define component boundaries
          ↓
3. Decide state ownership
          ↓
4. Separate UI from business logic
          ↓
5. Create service/API boundaries
          ↓
6. Define dependency direction
          ↓
7. Handle errors/auth/analytics centrally
          ↓
8. Add caching/code splitting where needed
          ↓
9. Make it testable
          ↓
10. Scale only when actual complexity demands it
```

## The biggest takeaway

**Frontend architecture ka matlab folder structure nahi hai.**

Folder structure is only the **visible result**.

Actual architecture is:

```text
Who owns state?
Who talks to API?
Who owns business logic?
Who can depend on whom?
How do features communicate?
How are dependencies replaced?
How does the system scale?
How do we test it?
How do we deploy and optimize it?
```

Agar ye questions tu confidently answer kar sakta hai, **tab tu frontend architecture samjha hai** — sirf `features/`, `components/`, `hooks/` folders bana lena architecture nahi hai. 🔥

---

Bilkul bhai. 😎 **Ab isko final Design Patterns notes maan.** Main sirf woh patterns rakh raha hoon jo **Senior/Lead Frontend Engineer** ke liye genuinely useful hain — na ki Java ki 23-pattern wali museum tour 😂.

# Design Patterns — Frontend Engineer Notes

> **Goal:** Patterns ko ratna nahi hai. Problem dekh ke recognize karna hai ki kaunsa pattern naturally fit hota hai.

---

# 0. Design Pattern kya hota hai?

A **design pattern** is a reusable solution structure for a **recurring software design problem**.

Pattern koi ready-made code/library nahi hai.

It is a **design approach**.

For example:

```text
Problem:
Payment ke multiple implementations hain.

Possible solution:
Strategy Pattern
```

---

# Design Patterns vs SOLID

Ye distinction important hai.

### SOLID

Batata hai:

> **Code ko kis direction mein design karna chahiye?**

### Design Patterns

Batata hai:

> **Common design problem ko solve karne ke liye structure kya ho sakta hai?**

Example:

```text
DIP:
"Concrete implementation pe directly depend mat karo."

Strategy:
"Different behaviors ko interchangeable strategies mein rakho."
```

Patterns aur SOLID ek dusre ko complement karte hain.

---

# Patterns We Care About

For your frontend/senior interview preparation, these are the high-value ones:

```text
1. Strategy
2. Adapter
3. Observer
4. Factory
5. Singleton
6. Provider
7. Facade
8. Decorator
```

---

# 1. Strategy Pattern ⭐⭐⭐⭐⭐

## Problem

Same task ko **different ways** se perform karna hai.

Example:

```text
Payment
 ├── Razorpay
 ├── Stripe
 └── PayPal
```

Ya:

```text
Discount
 ├── Festival Discount
 ├── Premium Discount
 └── Coupon Discount
```

Ya:

```text
Sorting
 ├── Quick Sort
 ├── Merge Sort
 └── Heap Sort
```

---

## Without Strategy

```ts
class PaymentService {
  pay(method: string, amount: number) {
    if (method === "razorpay") {
      // Razorpay
    } else if (method === "stripe") {
      // Stripe
    } else if (method === "paypal") {
      // PayPal
    }
  }
}
```

Problem:

```text
New payment method
       ↓
Modify PaymentService
       ↓
More conditions
       ↓
Growing complexity
```

---

## Strategy Solution

Create a common contract:

```ts
interface PaymentStrategy {
  pay(amount: number): void;
}
```

Implement different strategies:

```ts
class RazorpayStrategy implements PaymentStrategy {
  pay(amount: number) {
    console.log(`Razorpay payment: ₹${amount}`);
  }
}

class StripeStrategy implements PaymentStrategy {
  pay(amount: number) {
    console.log(`Stripe payment: ₹${amount}`);
  }
}

class PayPalStrategy implements PaymentStrategy {
  pay(amount: number) {
    console.log(`PayPal payment: ₹${amount}`);
  }
}
```

Context:

```ts
class PaymentService {
  constructor(private strategy: PaymentStrategy) {}

  pay(amount: number) {
    this.strategy.pay(amount);
  }
}
```

Usage:

```ts
const payment = new PaymentService(new RazorpayStrategy());

payment.pay(1000);
```

Change behavior:

```ts
const payment = new PaymentService(new StripeStrategy());

payment.pay(1000);
```

---

## Architecture

```text
                 PaymentStrategy
                 /      |      \
                /       |       \
        Razorpay      Stripe    PayPal
                \       |       /
                 \      |      /
                  PaymentService
```

### Key idea

> **Same job, different ways of doing it.**

### SOLID connection

Strongly related to:

```text
OCP
DIP
SRP
```

### Interview recognition

If you see:

```ts
if (type === "A")
if (type === "B")
if (type === "C")
```

and each branch represents a **different algorithm/behavior**, think:

> **Strategy**

---

# 2. Adapter Pattern ⭐⭐⭐⭐⭐

This one is **extremely useful in frontend**.

## Problem

Two interfaces don't match.

Our application expects:

```ts
interface PaymentGateway {
  pay(amount: number): void;
}
```

But Razorpay gives:

```ts
razorpay.createPayment({
  amount,
});
```

Stripe:

```ts
stripe.createCharge({
  amount,
});
```

Our application shouldn't need to understand every external API.

---

## Adapter

```ts
interface PaymentGateway {
  pay(amount: number): void;
}
```

Razorpay adapter:

```ts
class RazorpayAdapter implements PaymentGateway {
  pay(amount: number) {
    razorpay.createPayment({
      amount,
    });
  }
}
```

Stripe adapter:

```ts
class StripeAdapter implements PaymentGateway {
  pay(amount: number) {
    stripe.createCharge({
      amount,
    });
  }
}
```

Application:

```ts
class PaymentService {
  constructor(private gateway: PaymentGateway) {}

  pay(amount: number) {
    this.gateway.pay(amount);
  }
}
```

Application only knows:

```ts
gateway.pay();
```

It doesn't know:

```text
createPayment()
createCharge()
```

---

## Architecture

```text
Your Application
       ↓
PaymentGateway
       ↓
   Adapter
       ↓
Third-party SDK
```

### Real frontend use cases

```text
Payment SDK
Analytics SDK
Maps SDK
Authentication SDK
Storage provider
External API
```

### Key idea

> **Adapter = interface translator.**

### Interview recognition

If:

```text
Your interface ≠ Third-party interface
```

Think:

> **Adapter**

---

# 3. Observer Pattern ⭐⭐⭐⭐⭐

## Problem

One event happens, and **multiple things need to react**.

Example:

```text
USER_LOGGED_IN
```

Need:

```text
Analytics
Notification
Audit Log
UI
```

Without Observer:

```ts
login();

analytics.track();

notification.send();

audit.log();
```

Now login logic knows about everyone.

---

## Observer

Subject maintains subscribers.

```ts
interface Observer {
  update(event: string): void;
}
```

Subject:

```ts
class EventEmitter {
  private observers: Observer[] = [];

  subscribe(observer: Observer) {
    this.observers.push(observer);
  }

  notify(event: string) {
    this.observers.forEach((observer) => {
      observer.update(event);
    });
  }
}
```

Observers:

```ts
class Analytics implements Observer {
  update(event: string) {
    console.log("Analytics:", event);
  }
}

class Notification implements Observer {
  update(event: string) {
    console.log("Notification:", event);
  }
}
```

Usage:

```ts
const events = new EventEmitter();

events.subscribe(new Analytics());
events.subscribe(new Notification());

events.notify("USER_LOGGED_IN");
```

---

## Architecture

```text
                 Event
                   ↓
                Subject
              ↙    ↓    ↘
       Analytics   UI   Notification
```

### Frontend examples

Similar concepts appear in:

```text
Event listeners
Pub/Sub
Redux subscriptions
WebSocket subscriptions
RxJS
```

### Key idea

> **One event → many subscribers react.**

### Interview recognition

If problem says:

> "Whenever X happens, multiple independent modules should react."

Think:

> **Observer / Pub-Sub**

---

# 4. Factory Pattern ⭐⭐⭐⭐

## Problem

Object creation logic is becoming complex or repeated.

Example:

```ts
if (type === "razorpay") {
  return new Razorpay();
}

if (type === "stripe") {
  return new Stripe();
}

if (type === "paypal") {
  return new PayPal();
}
```

If this creation logic exists everywhere, architecture becomes messy.

---

## Factory

Centralize object creation:

```ts
class PaymentFactory {
  static create(type: string): PaymentGateway {
    switch (type) {
      case "razorpay":
        return new Razorpay();

      case "stripe":
        return new Stripe();

      case "paypal":
        return new PayPal();

      default:
        throw new Error("Unsupported payment method");
    }
  }
}
```

Usage:

```ts
const gateway = PaymentFactory.create("razorpay");

gateway.pay(1000);
```

Consumer doesn't care about:

```text
new Razorpay()
new Stripe()
new PayPal()
```

---

## Key distinction

### Factory

> **Which object should I create?**

### Strategy

> **Which behavior should I use?**

```text
Factory
   ↓
Creates object

Strategy
   ↓
Provides behavior
```

### Interview recognition

If the primary problem is:

> "Object creation is complex/repeated."

Think:

> **Factory**

---

# 5. Singleton Pattern ⭐⭐⭐⭐

## Problem

Application mein kisi class ka **only one instance** chahiye.

Examples:

```text
Logger
Configuration
Analytics
Cache Manager
Some API client
```

---

## Implementation

```ts
class Logger {
  private static instance: Logger;

  private constructor() {}

  static getInstance() {
    if (!Logger.instance) {
      Logger.instance = new Logger();
    }

    return Logger.instance;
  }

  log(message: string) {
    console.log(message);
  }
}
```

Usage:

```ts
const logger1 = Logger.getInstance();
const logger2 = Logger.getInstance();

console.log(logger1 === logger2);

// true
```

---

## Why private constructor?

```ts
private constructor() {}
```

prevents:

```ts
new Logger();
```

from outside.

So creation happens through:

```ts
Logger.getInstance();
```

---

## Key idea

> **One class → one shared instance.**

### ⚠️ Don't overuse

Singleton can become effectively global state.

Problems:

```text
Hidden dependencies
Testing difficulty
Global coupling
Hard-to-control state
```

So don't make every service a Singleton.

### Interview recognition

If requirement says:

> "There must be exactly one instance."

Think:

> **Singleton**

---

# 6. Provider Pattern ⭐⭐⭐⭐⭐ React-specific

This is especially relevant for you because we're doing frontend architecture.

## Problem

Deep React component tree mein same dependency/state/config chahiye.

Without Provider:

```text
App
 ↓
Layout
 ↓
Page
 ↓
Section
 ↓
Card
 ↓
Button
```

and props:

```text
user
 ↓
user
 ↓
user
 ↓
user
```

This is **prop drilling**.

---

## Provider

Context:

```tsx
const AuthContext = createContext(null);
```

Provider:

```tsx
function AuthProvider({ children }) {
  const [user, setUser] = useState(null);

  return (
    <AuthContext.Provider value={{ user, setUser }}>
      {children}
    </AuthContext.Provider>
  );
}
```

App:

```tsx
<AuthProvider>
  <App />
</AuthProvider>
```

Deep component:

```tsx
function Profile() {
  const { user } = useContext(AuthContext);

  return <h1>{user.name}</h1>;
}
```

---

## Architecture

```text
AuthProvider
      ↓
   App tree
      ↓
Any descendant
      ↓
useContext(AuthContext)
```

### Common use cases

```text
Authentication
Theme
Locale
Feature Flags
Configuration
Shared dependencies
```

### Key idea

> **Provider = dependency/configuration ko component tree mein provide karna.**

### Important nuance

Provider doesn't automatically mean:

> "Everything becomes globally available."

It's available to the **descendants of that provider**.

---

# 7. Facade Pattern ⭐⭐⭐⭐

## Problem

A subsystem has many complex APIs.

Example checkout:

```text
Cart
Inventory
Coupon
Payment
Shipping
Notification
```

Without Facade:

```ts
cart.validate();

inventory.check();

coupon.apply();

payment.pay();

shipping.create();

notification.send();
```

Consumer ko poora subsystem samajhna pad raha hai.

---

## Facade

Create one simple API:

```ts
class CheckoutFacade {
  constructor(
    private cart: CartService,
    private inventory: InventoryService,
    private payment: PaymentService,
    private shipping: ShippingService,
  ) {}

  async checkout() {
    this.cart.validate();

    await this.inventory.check();

    await this.payment.pay();

    await this.shipping.create();
  }
}
```

Consumer:

```ts
await checkoutFacade.checkout();
```

That's it.

---

## Architecture

```text
                  CheckoutFacade
                        ↓
             ┌──────────┼──────────┐
             ↓          ↓          ↓
           Cart     Inventory    Payment
                                      ↓
                                  Shipping
```

### Key idea

> **Complex subsystem → simple interface.**

### Interview recognition

If requirement says:

> "Hide complexity and expose one simple API."

Think:

> **Facade**

---

# 8. Decorator Pattern ⭐⭐⭐⭐

## Problem

Existing object ka behavior modify kiye bina **additional behavior add** karna hai.

Example:

Base API client:

```ts
interface ApiClient {
  request(): Promise<any>;
}
```

Basic implementation:

```ts
class BasicApiClient implements ApiClient {
  request() {
    return fetch("/api");
  }
}
```

Now logging add karna hai.

---

## Logging Decorator

```ts
class LoggingApiClient implements ApiClient {
  constructor(private client: ApiClient) {}

  request() {
    console.log("Request started");

    return this.client.request();
  }
}
```

Caching:

```ts
class CachedApiClient implements ApiClient {
  constructor(private client: ApiClient) {}

  request() {
    // cache logic

    return this.client.request();
  }
}
```

Combine:

```ts
const client = new CachedApiClient(new LoggingApiClient(new BasicApiClient()));
```

---

## Architecture

```text
CachedApiClient
       ↓
LoggingApiClient
       ↓
BasicApiClient
```

Each wrapper adds behavior.

### Real-world examples

```text
API client
 ↓
Logging
 ↓
Caching
 ↓
Retry
 ↓
Metrics
```

### Key idea

> **Decorator = existing behavior ko wrap karke additional behavior add karo.**

### Interview recognition

If requirement says:

> "Existing functionality ko modify kiye bina optional behavior add karna hai."

Think:

> **Decorator**

---

# 🔥 Most Important Comparison

Ye table **save kar lena**:

| Pattern       | Main Question                                                  |
| ------------- | -------------------------------------------------------------- |
| **Strategy**  | Different behavior/algorithm kaise swap karun?                 |
| **Adapter**   | Incompatible interface ko compatible kaise banaun?             |
| **Observer**  | Ek event par multiple objects ko kaise notify karun?           |
| **Factory**   | Object creation ko kaise centralize karun?                     |
| **Singleton** | Exactly one instance kaise maintain karun?                     |
| **Provider**  | React tree mein dependency/config kaise provide karun?         |
| **Facade**    | Complex subsystem ko simple API kaise doon?                    |
| **Decorator** | Existing behavior ko wrap karke functionality kaise add karun? |

---

# 🔥 Strategy vs Adapter vs Factory

Ye teen frequently confuse hote hain.

### Strategy

```text
"Different ways of doing the same thing."
```

Example:

```text
PaymentStrategy
 ├── Razorpay
 ├── Stripe
 └── PayPal
```

### Adapter

```text
"Different interface ko translate karna."
```

Example:

```text
PaymentGateway
      ↓
RazorpayAdapter
      ↓
Razorpay SDK
```

### Factory

```text
"Object kaise create karna hai?"
```

Example:

```ts
PaymentFactory.create("razorpay");
```

---

# 🔥 Adapter vs Facade

Very common interview confusion.

### Adapter

**Interface mismatch**

```text
A interface
    ↓
Adapter
    ↓
B interface
```

### Facade

**Complexity reduction**

```text
Simple API
    ↓
Facade
    ↓
Complex subsystem
```

Memory:

> **Adapter changes the interface.**
> **Facade hides the complexity.**

---

# 🔥 Observer vs Provider

Dono sharing jaisa feel ho sakte hain.

### Observer

```text
Event happens
    ↓
Subscribers react
```

### Provider

```text
Dependency/state/config exists
    ↓
Descendants consume it
```

So:

```text
Observer → Event communication

Provider → Dependency/context sharing
```

---

# 🔥 Decorator vs Adapter

### Adapter

```text
"I need this interface."
```

Adapter:

```text
Existing thing
     ↓
Translate
     ↓
Required interface
```

### Decorator

```text
"I already have the interface.
I just want extra behavior."
```

Decorator:

```text
Existing object
     ↓
Wrap
     ↓
Extra behavior
```

---

# SOLID + Patterns

Patterns aur SOLID ka relationship roughly:

```text
SOLID
 │
 ├── OCP
 │    ├── Strategy
 │    └── Decorator
 │
 ├── DIP
 │    ├── Strategy
 │    └── Adapter
 │
 ├── SRP
 │    ├── Strategy
 │    ├── Factory
 │    └── Facade
 │
 └── LSP / ISP
      └── Often supported through
          good contracts/interfaces
```

But **don't memorize "Pattern X = Principle Y."**

One pattern can help satisfy multiple principles.

---

# 🧠 Final Pattern Recognition Map

Ye tera **actual interview cheat sheet** hai:

```text
IF-ELSE with interchangeable algorithms
            ↓
         STRATEGY


Third-party / incompatible API
            ↓
         ADAPTER


One event → many listeners
            ↓
         OBSERVER


Complex object creation
            ↓
         FACTORY


Only one instance required
            ↓
        SINGLETON


React descendants need shared dependency/config
            ↓
         PROVIDER


Complex subsystem needs simple interface
            ↓
         FACADE


Need to add behavior by wrapping existing object
            ↓
       DECORATOR
```

---

# 🎯 What You Can Now Say in an Interview

After covering:

```text
React
State Management
Performance
Testing
Frontend Architecture
Component Design Patterns
SOLID
Design Patterns
```

you can reasonably say:

> **"I've worked through the major frontend engineering concepts including React internals, state management, performance optimization, testing, scalable frontend architecture, component design patterns, SOLID principles, and commonly used software design patterns."**

And that's a **much more credible statement** than saying _"I know all frontend."_ 😄

The important thing now is **not to keep collecting topics endlessly**. Your next value comes from **applying these concepts to real production-style problems and interview questions**.

```text
interface DiscountCalculation{
    calculate: (amount: number) => number;
}

class PercentageDiscount implements DiscountCalculation {
  constructor(private percentage: number) {}

  calculate(amount: number): number {
    const discount = (this.percentage / 100) * amount;

    return amount - discount;
  }
}

class FlatgeDiscount implements DiscountCalculation{

    constructor(private flatDiscount: number){
        this.flatDiscount = flatDiscount;
    }
    calculate(amount: number){
        return amount - this.flatDiscount;
    }
}

class PremiumDiscount implements DiscountCalculation {
  constructor(private discount: number) {}

  calculate(amount: number): number {
    return amount - this.discount;
  }
}

class DiscountService {
    constructor(private discountStrategy: DiscountCalculation){
        this.discountStrategy = discountStrategy;
    }

    discountCalculate(number: number): number{
        return this.discountStrategy.calculate(number);
    }
}


const discountPercentage = new PercentageDiscount(10);
const discountService = new DiscountService(discountPercentage);

console.log(
  discountService.discountCalculate(1000)
);

// ------------------------------------------------------------------------------------------------

// 1. Our application's expected contract
interface PaymentGateway {
    pay(amount: number): void;
}


// 2. Third-party Razorpay SDK
// Assume we cannot modify this class.
class Razorpay {
    createPayment(amount: number): void {
        console.log("Razorpay payment:", amount);
    }
}


// 3. Adapter
// Converts PaymentGateway.pay()
// into Razorpay.createPayment()
class RazorpayAdapter implements PaymentGateway {

    private razorpay: Razorpay;

    constructor() {
        this.razorpay = new Razorpay();
    }

    pay(amount: number): void {
        this.razorpay.createPayment(amount);
    }
}


// 4. Application doesn't know about Razorpay's API
class PaymentAdapterService {

    constructor(private paymentGateway: PaymentGateway) {}

    makePayment(amount: number): void {
        this.paymentGateway.pay(amount);
    }
}


// 5. Inject Adapter
const razorpayAdapter = new RazorpayAdapter();

const paymentService = new PaymentAdapterService(razorpayAdapter);


// 6. Make payment
paymentService.makePayment(500);

```
 
---------------------------------------------------------------------------------------------------

Haan bhai. 😎 Abhi tak jo Next.js mein padha hai uska **proper depth notes** bana dete hain — but ek important correction bhi notes mein rakhunga so that future mein wrong mental model carry na ho.

````md
# Next.js — Foundations & App Router

## 1. Why Next.js?

### React kya provide karta hai?

React primarily ek **UI library** hai.

React hume deta hai:

- Components
- Props
- State
- Event handling
- Rendering model
- Hooks
- Component composition

But production application mein UI ke bahar bhi bahut saari requirements hoti hain:

- Routing
- Server-side rendering
- Static generation
- Data fetching
- Code splitting
- SEO
- Caching
- Server-side capabilities
- Error/loading boundaries
- Streaming
- Deployment-oriented optimizations

React khud in sab ke liye ek complete application architecture prescribe nahi karta.

---

# 2. Why did Next.js become useful?

Traditional React application ka common model:

Browser
   ↓
React SPA
   ↓
API Server
   ↓
Data
   ↓
React renders UI

Initial page load mein browser ko potentially:

1. HTML download karna
2. JavaScript download karna
3. JavaScript parse/compile/execute karna
4. React boot karna
5. API request karna
6. Data receive karna
7. UI render karna

pad sakta hai.

Large applications mein isse:

- Initial JS cost
- SEO concerns
- Rendering complexity
- Routing setup
- Data-fetching architecture
- Performance optimization

complex ho sakte hain.

Next.js React ke upar ek **application framework** provide karta hai.

Conceptually:

React
  ↓
UI / Components

Next.js
  ↓
React
  +
Routing
  +
Rendering
  +
Data fetching
  +
Caching
  +
Code splitting
  +
Server capabilities
  +
Optimization

---

# 3. Important: Next.js ≠ React replacement

Next.js React ko replace nahi karta.

Next.js ka relationship:

    Next.js
       ↓
     React
       ↓
    Components/UI

React application ka UI layer provide karta hai.

Next.js application-level architecture provide karta hai.

---

# 4. Tradeoff of Next.js

Next.js powerful hai, but power ke saath complexity bhi aati hai.

React-only application mein relatively simple mental model ho sakta hai:

Component
State
Props
Effects

Modern Next.js application mein additional concepts aa sakte hain:

- Server Components
- Client Components
- SSR
- SSG
- ISR
- Streaming
- Suspense
- Caching
- Revalidation
- Server Actions
- Route Handlers
- Layouts
- Loading/Error boundaries

So:

    More framework capabilities
             ↓
    More architectural concepts

Next.js automatically application ko simple nahi banata.

It gives you **more built-in architecture and conventions**.

---

# 5. Pages Router

Next.js historically `pages/` based routing use karta tha.

Example:

pages/
├── index.tsx
├── products.tsx
└── cart.tsx

Routes:

    pages/index.tsx
        ↓
        /

    pages/products.tsx
        ↓
        /products

    pages/cart.tsx
        ↓
        /cart

This is called the **Pages Router**.

---

# 6. Was Pages Router bad?

NO.

Pages Router already supported important capabilities such as:

- File-based routing
- SSR
- SSG
- ISR
- API routes
- Code splitting

So App Router was NOT introduced because Pages Router was simply "broken".

---

# 7. Why App Router?

This is the important nuanced answer.

React evolved with capabilities such as:

- Server Components
- Suspense
- Streaming

Next.js wanted an application architecture that could take advantage of these capabilities more naturally.

App Router introduced a newer route-tree-oriented architecture based around:

- Nested route segments
- Layouts
- Server Components
- Client Components
- Streaming
- Loading boundaries
- Error boundaries
- New data fetching/caching model

Therefore:

    Pages Router
        ↓
    Older page-oriented architecture

    App Router
        ↓
    Newer route-segment-oriented architecture

IMPORTANT:

Do NOT remember:

    Pages Router = cannot use server/client rendering
    App Router = can use server/client rendering

That is WRONG.

Pages Router can absolutely have:

- Server-rendered pages
- Client-side interactive React components

The major difference is the **architecture and how modern React capabilities are modeled**, not simply whether server/client rendering is possible.

---

# 8. Pages Router vs App Router

## Pages Router

Mental model:

    pages/
       ↓
    Pages
       ↓
    Rendering/data-fetching APIs

Historically things such as:

- `getServerSideProps`
- `getStaticProps`

were important parts of the architecture.

---

## App Router

Mental model:

    app/
       ↓
    Route tree
       ↓
    Layouts + Pages + Components

Modern App Router makes concepts such as:

- Server Components
- Client Components
- Nested layouts
- Streaming
- Loading boundaries
- Error boundaries

first-class parts of the architecture.

---

# 9. App Router

Modern Next.js routing architecture uses the `app/` directory.

Example:

app/
├── page.tsx
├── products/
│   └── page.tsx
└── cart/
    └── page.tsx

Routes:

    app/page.tsx
        ↓
        /

    app/products/page.tsx
        ↓
        /products

    app/cart/page.tsx
        ↓
        /cart

This is called **file-system based routing**.

The filesystem structure helps define the URL structure.

---

# 10. Important: Folder alone does NOT create a page

This:

app/
└── products/

does not automatically mean `/products`.

You need:

app/
└── products/
    └── page.tsx

`page.tsx` is the special file that defines the UI for that route.

---

# 11. `page.tsx`

`page.tsx` represents the UI for a route.

Example:

```tsx
export default function ProductsPage() {
  return (
    <div>
      <h1>Products</h1>
    </div>
  );
}
````

Location:

app/products/page.tsx

URL:

/products

Mental model:

```
page.tsx
   ↓
Actual route UI
```

---

# 12. `layout.tsx`

`layout.tsx` defines shared UI around child routes.

Example:

```tsx
export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html>
      <body>
        <header>
          My Store
        </header>

        {children}

        <footer>
          Footer
        </footer>
      </body>
    </html>
  );
}
```

Conceptually:

```
RootLayout
    ↓
┌─────────────┐
│   Header    │
│             │
│   Page      │
│             │
│   Footer    │
└─────────────┘
```

`children` represents the child route UI.

---

# 13. Page vs Layout

Very important:

```
page.tsx
    ↓
Actual route content

layout.tsx
    ↓
Shared UI/shell around child routes
```

Example:

```
layout.tsx
    ↓
Header
Sidebar
{children}
Footer

    +

page.tsx
    ↓
Product listing
```

Result:

```
Header
Sidebar
Product listing
Footer
```

---

# 14. Nested Layouts

Layouts can exist at different route levels.

Example:

app/
├── layout.tsx
│
└── dashboard/
├── layout.tsx
├── page.tsx
└── settings/
└── page.tsx

Conceptually:

/dashboard

```
RootLayout
    ↓
DashboardLayout
    ↓
DashboardPage
```

/dashboard/settings

```
RootLayout
    ↓
DashboardLayout
    ↓
SettingsPage
```

This allows route sections to have their own shared UI.

Example:

```
Root Layout
    ↓
Header
    ↓
Dashboard Layout
    ↓
Sidebar
    ↓
Dashboard Page
```

Very useful for:

* Admin dashboards
* Account sections
* E-commerce sections
* Settings areas
* Different application areas

---

# 15. Route Groups

Route groups are folders written using parentheses.

Example:

app/
├── (auth)/
│   ├── login/
│   │   └── page.tsx
│   └── register/
│       └── page.tsx
│
└── (shop)/
├── products/
│   └── page.tsx
└── cart/
└── page.tsx

The parentheses folder does NOT become part of the URL.

Therefore:

```
app/(auth)/login/page.tsx
    ↓
    /login
```

NOT:

```
/(auth)/login
```

---

# 16. Why Route Groups?

Two main reasons:

## 1. Organization

You can logically group routes.

Example:

```
(auth)
    ├── login
    └── register

(shop)
    ├── products
    └── cart
```

without changing URLs.

## 2. Different layouts

Example:

app/
├── (auth)/
│   ├── layout.tsx
│   ├── login/
│   └── register/
│
└── (shop)/
├── layout.tsx
├── products/
└── cart/

Now authentication pages can have one layout while shopping pages can have another.

---

# 17. Dynamic Routes

Sometimes URLs contain values that change.

Example:

```
/products/123
/products/456
/products/789
```

You don't want to create:

```
products/123/page.tsx
products/456/page.tsx
products/789/page.tsx
```

Instead use a dynamic segment.

app/
└── products/
└── [id]/
└── page.tsx

`[id]` means:

```
id = dynamic URL segment
```

So:

```
/products/123
    ↓
id = 123

/products/456
    ↓
id = 456
```

Same page handles both.

---

# 18. Dynamic Route Example

```tsx
export default async function ProductPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;

  return (
    <h1>
      Product: {id}
    </h1>
  );
}
```

For:

```
/products/123
```

`id` will represent:

```
"123"
```

You can then use it to fetch the corresponding product.

---

# 19. Complete App Router Example

```text
app/
│
├── layout.tsx
├── page.tsx
│
├── (auth)/
│   ├── login/
│   │   └── page.tsx
│   └── register/
│       └── page.tsx
│
├── dashboard/
│   ├── layout.tsx
│   ├── page.tsx
│   └── settings/
│       └── page.tsx
│
└── products/
    ├── page.tsx
    └── [id]/
        └── page.tsx
```

Routes:

```
app/page.tsx
    ↓
    /

app/(auth)/login/page.tsx
    ↓
    /login

app/(auth)/register/page.tsx
    ↓
    /register

app/dashboard/page.tsx
    ↓
    /dashboard

app/dashboard/settings/page.tsx
    ↓
    /dashboard/settings

app/products/page.tsx
    ↓
    /products

app/products/[id]/page.tsx
    ↓
    /products/:id
```

---

# 20. Core Mental Model

```text
app/
 │
 ├── page.tsx
 │      ↓
 │   Route UI
 │
 ├── layout.tsx
 │      ↓
 │   Shared UI
 │
 ├── (group)/
 │      ↓
 │   Organize routes
 │   without affecting URL
 │
 └── [id]/
        ↓
     Dynamic segment
```

---

# 21. Interview Cheat Sheet

### What is Next.js?

Next.js is a React-based application framework that provides routing, rendering, data-fetching patterns, caching, optimization, and server-side capabilities around React.

### What is App Router?

The App Router is Next.js's modern routing architecture based on the `app/` directory and route segments.

### What is `page.tsx`?

It defines the UI for a route.

### What is `layout.tsx`?

It defines shared UI around child routes and can be nested.

### What are Route Groups?

Folders wrapped in parentheses that organize routes without adding that folder name to the URL.

### What are Dynamic Routes?

Routes containing dynamic segments such as `[id]`.

Example:

```text
products/[id]/page.tsx
```

matches:

```text
/products/123
/products/456
```

---

# 22. Most Important Distinction

Don't memorize 20 definitions.

Remember:

```text
page.tsx
    =
route ka actual UI


layout.tsx
    =
shared UI around routes


(group)
    =
organization without URL segment


[id]
    =
dynamic URL segment
```

And:

```text
Pages Router
    =
older page-oriented architecture


App Router
    =
modern route-segment-oriented architecture
    +
nested layouts
    +
modern React capabilities
```

---

# 23. Important Nuance About App Router

App Router is NOT simply:

```
"Pages Router but better"
```

And it is NOT:

```
"Pages Router couldn't do SSR/client components"
```

Correct mental model:

```
Pages Router
    ↓
Existing mature Next.js architecture

App Router
    ↓
Newer architecture designed around
modern React + route segments + layouts +
Server/Client Components + streaming +
newer data/caching model
```

Both are/were capable of production applications.

---

# Final Mental Picture

React:

```
"How do I build UI?"
```

Next.js:

```
"How do I build a complete React application?"
```

App Router:

```
"How do I structure that application as a
 route tree with layouts, pages and
 modern React rendering capabilities?"
```

```

**Bas bhai — ye foundation notes save kar.** Next ka next major chapter **Server Components vs Client Components** hoga; wahi pe App Router ka actual architecture aur `use client` ka reason properly click karega. 🔥
```

---------------------------------------------------------------------------------------------------

Bilkul bhai. 🔥 Main notes **exam-type definitions ka dump nahi**, balki **senior engineer ke mental models + production + interview perspective** mein bana raha hoon.

# Next.js — In-Depth Notes

### Senior Frontend / Full-Stack Engineer Revision

---

# 1. What is Next.js?

> **Next.js is a React-based full-stack application framework.**

React primarily gives you:

```text
Components
State
Hooks
UI
```

Next.js adds application-level capabilities:

```text
Routing
Rendering
Server Components
Data Fetching
Caching
Streaming
API / Route Handlers
SEO
Image optimization
Code splitting
Deployment
Server-side execution
```

### Mental model

```text
React
  ↓
UI library / component model

Next.js
  ↓
Application framework
  ├── Routing
  ├── Rendering
  ├── Server
  ├── Caching
  ├── Streaming
  ├── Optimization
  └── Deployment model
```

---

# 2. Why did Next.js become necessary?

Traditional React SPA:

```text
Browser
 ↓
HTML shell
 ↓
Download JS
 ↓
Parse/execute JS
 ↓
React boot
 ↓
API call
 ↓
Data
 ↓
UI
```

Problems that applications commonly had to solve themselves:

* Routing
* SSR/SSG
* SEO
* Data fetching architecture
* Code splitting
* Performance
* Server/client boundaries
* Deployment
* Backend integration

Next.js provides an integrated framework around React.

### Important

Don't say:

> "React can't do SSR."

That's wrong.

React can participate in server rendering.

Better:

> **Next.js provides an integrated production architecture around React, including routing, rendering, server capabilities, caching and optimization.**

---

# 3. App Router

Modern Next.js uses the `app/` router.

Example:

```text
app/
├── layout.tsx
├── page.tsx
│
├── products/
│   ├── page.tsx
│   └── [id]/
│       └── page.tsx
│
├── dashboard/
│   ├── layout.tsx
│   ├── page.tsx
│   └── settings/
│       └── page.tsx
│
└── (auth)/
    ├── login/
    │   └── page.tsx
    └── register/
        └── page.tsx
```

---

# 4. `page.tsx`

`page.tsx` represents the UI for a route.

```text
app/products/page.tsx
        ↓
/products
```

```text
app/products/[id]/page.tsx
        ↓
/products/123
```

### Important

Folder alone doesn't create a page.

```text
products/
```

doesn't necessarily create `/products`.

You need:

```text
products/page.tsx
```

---

# 5. `layout.tsx`

Layout is shared UI around child routes.

Example:

```text
app/
├── layout.tsx
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    └── settings/
        └── page.tsx
```

Conceptually:

```text
Root Layout
    ↓
Dashboard Layout
    ↓
Dashboard Page
```

Nested layouts allow sections of the application to have their own persistent UI.

Example:

```text
Root Layout
└── Dashboard Layout
    ├── Sidebar
    ├── Header
    └── Page
```

---

# 6. Route Groups

Folder wrapped in parentheses:

```text
(auth)
```

doesn't become part of URL.

```text
app/
└── (auth)/
    ├── login/
    │   └── page.tsx
    └── register/
        └── page.tsx
```

URLs:

```text
/login
/register
```

NOT:

```text
/(auth)/login
```

### Why?

Organization and layout separation without changing URL structure.

---

# 7. Dynamic Routes

```text
app/products/[id]/page.tsx
```

matches:

```text
/products/1
/products/123
/products/iphone
```

`id` becomes route parameter.

```tsx
export default async function ProductPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;

  return <h1>Product {id}</h1>;
}
```

---

# 8. Rendering Strategies

Rendering asks:

> **Where and when is the UI generated?**

Main mental models:

```text
CSR
SSR / Dynamic Rendering
SSG
ISR
```

---

## CSR

Browser generates the UI.

```text
Request
 ↓
HTML shell
 ↓
JS
 ↓
React
 ↓
API
 ↓
UI
```

Useful for:

* Highly interactive apps
* User-specific dashboards
* Client-heavy applications

Tradeoffs:

* More client JS
* Initial content can be delayed
* SEO can require more care

### Important

CSR does **not automatically mean higher TTFB**.

---

# 9. SSR / Dynamic Rendering

Server generates output at request time.

```text
Request
 ↓
Server
 ↓
Data
 ↓
Render
 ↓
HTML
 ↓
Browser
```

Useful for:

* Fresh data
* Personalized pages
* Request-specific content

Example:

```tsx
export default async function ProductPage() {
  const response = await fetch(url, {
    cache: "no-store",
  });

  const product = await response.json();

  return <h1>{product.title}</h1>;
}
```

---

# 10. SSG

Static Site Generation:

> **Generate the page ahead of time and serve the generated result.**

```text
BUILD
 ↓
Generate page
 ↓
Store generated output
 ↓
User request
 ↓
Serve it
```

Good for:

* Blogs
* Documentation
* Marketing pages
* Content that changes infrequently

Benefits:

* Fast
* CDN-friendly
* Less runtime work

Tradeoff:

> Generated output can become stale.

---

# 11. ISR

ISR = static generation + revalidation/regeneration.

Mental model:

```text
Generate
 ↓
Serve cached/static result
 ↓
Revalidation
 ↓
Generate fresh version
```

Example:

```ts
fetch(url, {
  next: {
    revalidate: 60,
  },
});
```

Meaning:

> Cached data has a time-based revalidation policy.

### Important distinction

Don't say:

> `revalidate` = automatically "ISR"

without context.

There is a difference between:

```text
Data revalidation
```

and:

```text
Route/output regeneration
```

---

# 12. Rendering Strategy Cheat Sheet

| Strategy    | Generation                                          |
| ----------- | --------------------------------------------------- |
| CSR         | Browser                                             |
| SSR/Dynamic | Request time                                        |
| SSG         | Build/pre-generation                                |
| ISR         | Static generation + later regeneration/revalidation |

### Production example

```text
Homepage
→ SSG / ISR

Product page
→ ISR / Dynamic depending on freshness

Checkout
→ Dynamic / client-heavy

Dashboard
→ Personalized dynamic/client UI
```

You don't need one strategy for the whole application.

---

# 13. Data Fetching

Server Component:

```tsx
export default async function ProductsPage() {
  const response = await fetch(
    "https://api.example.com/products"
  );

  const products = await response.json();

  return (
    <div>
      {products.map(product => (
        <p key={product.id}>
          {product.name}
        </p>
      ))}
    </div>
  );
}
```

Mental model:

```text
Browser
 ↓
Next.js Server
 ↓
API / DB
 ↓
Data
 ↓
Server Component
 ↓
UI
```

Server-side fetching can avoid making the browser perform every initial data request itself.

---

# 14. Caching

Three terms:

> **Caching = reuse previous result**

> **Revalidation = decide when cached result should become stale/fresh**

> **Rendering = decide where/when UI is generated**

Don't mix them.

---

## `force-cache`

Conceptually:

```ts
fetch(url, {
  cache: "force-cache",
});
```

Reuse cache according to Next.js caching semantics.

---

## `no-store`

```ts
fetch(url, {
  cache: "no-store",
});
```

Don't reuse that fetch result as a cached response.

Useful when freshness is important.

---

## Time-based revalidation

```ts
fetch(url, {
  next: {
    revalidate: 60,
  },
});
```

Conceptually:

```text
Cache
 ↓
Fresh period
 ↓
Revalidation
 ↓
Fresh data
```

---

# 15. Caching vs ISR

This distinction is VERY important.

### Caching

```text
API result
 ↓
CACHE
```

### ISR

```text
Route output
 ↓
static/cached representation
 ↓
regeneration
```

Therefore:

> **ISR is not a synonym for all caching.**

---

# 16. Production Cache Layers

A real application can have multiple layers:

```text
Browser
   ↓
CDN
   ↓
Next.js caching
   ↓
API
   ↓
Database
```

Within Next.js, important concepts include:

```text
Data Cache
Full Route Cache
Router Cache
```

They solve different problems.

### Data Cache

Think:

```text
API/database result
```

### Full Route Cache

Think:

```text
Rendered route output
```

### Router Cache

Think:

```text
Client-side Next.js navigation/cache behavior
```

Don't treat all three as the same cache.

---

# 17. Cache HIT vs Cache MISS

### HIT

```text
User
 ↓
Cache
 ↓
Response
```

No need for the corresponding origin rendering/data work.

### MISS

```text
User
 ↓
Cache
 ↓
Server
 ↓
API/DB
 ↓
Generate response
 ↓
Cache
 ↓
User
```

This affects:

* Performance
* Server compute
* Database load
* Infrastructure cost

---

# 18. Server Components

In App Router, components are **Server Components by default** unless placed in a client boundary.

Example:

```tsx
export default async function Product() {
  const product = await getProduct();

  return <h1>{product.name}</h1>;
}
```

Mental model:

```text
Server
 ↓
execute/render component
 ↓
send result to client
```

Server Components are useful for:

* Server-side data access
* Reducing client JS
* Keeping server-only implementation on server
* Rendering content close to data

---

# 19. Client Components

Use:

```tsx
"use client";
```

when you need client-side React/browser capabilities.

Examples:

```text
useState
useEffect
event handlers
browser APIs
interactive UI
```

Example:

```tsx
"use client";

import { useState } from "react";

export default function AddToCart() {
  const [added, setAdded] = useState(false);

  return (
    <button onClick={() => setAdded(true)}>
      {added ? "Added" : "Add to cart"}
    </button>
  );
}
```

---

# 20. Server vs Client Architecture

Bad:

```text
ProductPage
   ↓
"use client"
   ↓
everything client
```

Better:

```text
ProductPage             Server
│
├── ProductInfo         Server
├── Description         Server
├── Reviews             Server
└── AddToCart           Client
```

### Rule

> **Server by default. Client only where client capabilities are actually required.**

---

# 21. `"use client"` does NOT mean "this file can never participate in server rendering"

This is a common misunderstanding.

`"use client"` establishes a **client boundary**.

The important idea is:

```text
Server-rendered initial output
+
Client JavaScript/React behavior
```

can work together.

---

# 22. Hydration

Definition:

> **Hydration is React attaching/reconciling client-side React behavior with server-rendered markup so it becomes interactive.**

Example:

Server:

```html
<button>Buy Now</button>
```

Browser sees it.

Then client JS loads:

```tsx
<button onClick={handleBuy}>
  Buy Now
</button>
```

React establishes the client-side behavior.

```text
Server HTML
 ↓
Browser
 ↓
Client JS
 ↓
React hydration
 ↓
Interactive UI
```

### Interview line

> **Hydration makes server-rendered UI interactive by establishing client-side React behavior.**

---

# 23. Server Component ≠ SSR

Very important.

```text
Server Component
=
component architecture/execution model

SSR
=
rendering strategy/timing
```

Therefore:

> **Server Component and SSR are related but not synonymous.**

Likewise:

```text
Client Component ≠ CSR
```

---

# 24. Streaming

Streaming means:

> **Don't wait for the complete page to be ready before sending useful UI.**

Without streaming:

```text
Product       100ms
Reviews       5 sec
Recommendations 3 sec

Wait for everything
 ↓
Response
```

With streaming:

```text
Product ready
 ↓
Browser

Reviews pending
 ↓
later

Recommendations ready
 ↓
Browser
```

---

# 25. Suspense

```tsx
<Suspense fallback={<ReviewsSkeleton />}>
  <Reviews />
</Suspense>
```

Meaning:

> **This section can be pending independently; show this fallback while it is waiting.**

Architecture:

```text
Product
   ↓
ready
   ↓
browser

Reviews
   ↓
pending
   ↓
Skeleton
   ↓
ready later
```

---

# 26. Streaming + Suspense

This is the important relationship:

```text
Suspense
   ↓
defines boundary
"What can wait?"

Streaming
   ↓
progressively delivers ready UI
```

Example:

```tsx
export default function ProductPage() {
  return (
    <>
      <ProductInfo />

      <Suspense fallback={<ReviewsSkeleton />}>
        <Reviews />
      </Suspense>
    </>
  );
}
```

### Important

Suspense does **not make an API faster**.

```text
5 sec API
```

is still:

```text
5 sec API
```

It simply prevents that slow section from unnecessarily blocking the rest of the UI.

---

# 27. Node.js Streaming vs Next.js Streaming

Node:

```js
res.write("chunk 1");
res.write("chunk 2");
res.end();
```

You manually control response chunks.

Next.js/React:

```tsx
<Suspense fallback={...}>
   <SlowComponent />
</Suspense>
```

You define boundaries.

React/Next.js handles the underlying progressive rendering/streaming.

### Mental model

```text
Node:
You control chunks

Next:
You define Suspense boundaries
        ↓
React/Next manages streaming
```

Next.js can also use framework-level loading states such as `loading.tsx`.

---

# 28. `loading.tsx`

Example:

```text
app/
└── products/
    ├── loading.tsx
    └── page.tsx
```

```tsx
export default function Loading() {
  return <p>Loading...</p>;
}
```

Next.js can use this as route-level loading UI.

---

# 29. Route Handlers

Next.js can also provide server-side HTTP endpoints.

```text
app/api/products/route.ts
```

Example:

```ts
export async function GET() {
  const products = await getProducts();

  return Response.json(products);
}
```

Supports HTTP methods such as:

```text
GET
POST
PUT
PATCH
DELETE
```

---

# 30. Route Handler vs Separate Node.js Backend

This is an important architecture decision.

### Route Handler

```text
Browser
 ↓
Next.js
 ↓
Route Handler
 ↓
DB/API
```

Useful for:

* Small backend needs
* BFF layer
* Authentication/session endpoints
* Thin API layer
* Next-specific server operations

### Separate backend

```text
Browser
 ↓
Next.js
 ↓
Node.js API
 ↓
DB
```

Useful when:

* Large backend domain
* Multiple clients
* Mobile + web + third parties
* Complex business logic
* Independent scaling/deployment
* Microservices

---

# 31. BFF — Backend for Frontend

Sometimes Next.js acts as a thin backend layer:

```text
Browser
 ↓
Next.js BFF
 ↓
Multiple services
```

Instead of browser calling:

```text
Product API
User API
Recommendation API
Pricing API
```

Next.js can aggregate them:

```text
Browser
 ↓
/api/product-page
 ↓
Product service
User service
Recommendation service
 ↓
Combined response
```

Useful for:

* Aggregation
* Hiding internal APIs
* Auth/session handling
* Adapting backend responses for UI

---

# 32. Middleware / Proxy

Request processing can happen before the request reaches the final route.

Common use cases:

```text
Authentication checks
Redirects
Locale handling
Feature flags
Request manipulation
```

Example mental model:

```text
Request
 ↓
Middleware / Proxy layer
 ↓
Allow / Redirect / Rewrite
 ↓
Route
```

Don't put heavy business logic there by default.

---

# 33. Authentication vs Authorization

Authentication:

> **Who are you?**

Authorization:

> **What are you allowed to do?**

Example:

```text
Login
 ↓
Authentication
 ↓
User = Avinash
 ↓
Authorization
 ↓
Can this user access /admin?
```

### Critical security rule

Frontend route protection:

```text
if (!user) redirect(...)
```

is useful for UX.

But:

> **It is not your security boundary.**

Backend/API must enforce authorization.

---

# 34. Metadata / SEO

Next.js provides structured metadata APIs.

Typical SEO concerns:

```text
title
description
canonical
Open Graph
robots
sitemap
structured data
```

Dynamic metadata can be generated with:

```tsx
generateMetadata()
```

Useful for:

* Product pages
* Blogs
* Marketing pages
* Social sharing

---

# 35. Image Optimization

Next.js provides:

```tsx
import Image from "next/image";
```

Useful capabilities include:

* Responsive image sizing
* Optimization
* Lazy loading where appropriate
* Image dimensions
* Better loading behavior

But don't blindly optimize every image.

The important question is:

> **What image is critical to the initial viewport?**

---

# 36. Performance Architecture

Next-specific performance principles:

### Keep client boundaries small

```text
Less unnecessary client JS
```

### Use Server Components where appropriate

```text
Less client-side JavaScript
```

### Stream slow sections

```text
Suspense + streaming
```

### Cache expensive/reusable data

```text
Cache → reduce repeated work
```

### Optimize images

```text
Reduce payload
```

### Code split

```text
Load feature when needed
```

---

# 37. Environment Variables

Typical distinction:

```text
SERVER_SECRET=value
```

Server-only.

Whereas:

```text
NEXT_PUBLIC_API_URL=value
```

can be exposed to the client.

### Rule

> **Anything shipped to the browser should be treated as public.**

Never put:

```text
DB password
Private API key
Secret token
```

behind `NEXT_PUBLIC_*`.

---

# 38. Error Handling

Next.js provides route-level patterns such as:

```text
error.tsx
not-found.tsx
loading.tsx
```

And APIs such as:

```text
notFound()
redirect()
```

Mental model:

```text
Loading
   ↓
Success

or

Error
   ↓
error.tsx

or

Not found
   ↓
not-found.tsx
```

---

# 39. Deployment Architecture

Typical production architecture:

```text
                    USER
                      ↓
                    CDN
                      ↓
                  Next.js
                 /       \
                /         \
        Server Render     Static
             ↓              ↓
           API             CDN
             ↓
            DB
```

With a separate backend:

```text
Browser
   ↓
Vercel / Next.js
   ↓
Node.js API
   ↓
Postgres / Redis
```

---

# 40. Vercel Cost Mental Model

Don't think:

> "₹X per page."

Think:

```text
Requests
+
Data Transfer
+
Compute
+
Other applicable services
```

---

## Cache HIT

```text
User
 ↓
Vercel/CDN
 ↓
Cache
 ↓
User
```

The corresponding origin rendering/function work can be avoided.

---

## Cache MISS

```text
User
 ↓
Vercel
 ↓
Server-side execution
 ↓
API/DB
 ↓
Response
 ↓
Cache
 ↓
User
```

Now server-side compute may be involved.

### Function

> **Function = server-side code execution environment/workload.**

Function execution consumes resources such as:

```text
Active CPU
Memory
```

Current Vercel billing details can change, so production cost estimates should always use current Vercel pricing and your actual traffic/usage.

---

# 41. Deployment + Cache Problem

Deployment:

```text
V1
 ↓
V2 deployed
```

doesn't necessarily mean:

```text
every cached response
 ↓
immediately V2
```

Old cache can remain depending on the caching layer and configuration.

So:

```text
Deployment ≠ Cache Invalidation
```

---

# 42. Old JS Chunk Problem

V1:

```text
HTML
 ↓
abc123.js
```

V2:

```text
HTML
 ↓
xyz789.js
```

If an old client still needs:

```text
abc123.js
```

but deployment has already removed it:

```text
abc123.js
 ↓
404
 ↓
ChunkLoadError
```

Production solution:

```text
Immutable/versioned assets
+
content hashing
+
safe retention
+
controlled cleanup
```

Don't immediately delete old assets during every deployment.

---

# 43. Page vs Document

### Page

Next.js route UI:

```text
app/products/page.tsx
```

### Document

The actual HTML document/output delivered to the browser.

Mental model:

```text
page.tsx
   ↓
render
   ↓
HTML/document output
   ↓
browser
```

Don't treat "document" as a separate Next.js caching category.

---

# 44. Critical Content vs Everything Server-rendered

Wrong:

> "Server se jitna zyada HTML bhejo utna better."

Correct:

> **Critical initial content should be available as early as practical; unnecessary HTML is not automatically better.**

Example:

```text
Server:
Product name
Price
Main image
Description

Client/later:
Interactive cart
Filters
Non-critical recommendations
```

---

# 45. Production Decision Framework

When designing a page, ask:

### 1. Is content public?

```text
Yes → SSR/SSG/ISR possibilities
No → personalized/dynamic considerations
```

### 2. Does it need browser interaction?

```text
Yes → Client Component
No → Server Component candidate
```

### 3. Is data expensive?

```text
Yes → caching
```

### 4. Does data need freshness?

```text
High freshness → short/no cache strategy
Low freshness → cache/revalidate
```

### 5. Is one section slow?

```text
Yes → Suspense + streaming
```

### 6. Does browser need lots of JS?

```text
No → keep server-side
Yes → client boundary where needed
```

---

# 46. The Ultimate Next.js Mental Model 🔥

```text
                         NEXT.JS
                            │
        ┌───────────────────┼──────────────────┐
        ↓                   ↓                  ↓
     ROUTING            RENDERING           SERVER
        │                   │                  │
 app/ page             CSR/SSR/SSG/ISR    Route Handlers
 layout                    │              Server Components
 dynamic                    │
 groups                      │
        └───────────────────┼──────────────────┘
                            ↓
                         DATA
                            │
                      Fetch + Cache
                            │
                            ↓
                     SUSPENSE / STREAM
                            │
                            ↓
                       BROWSER
                            │
                      Client Components
                            │
                         Hydration
                            ↓
                       Interaction
```

---

# 🧠 20-Second Interview Revision

If interviewer asks **"Explain Next.js"**:

> **Next.js is a React-based full-stack framework that provides routing, server/client component architecture, multiple rendering strategies, data fetching and caching, streaming, server-side capabilities, SEO and production optimizations. In the App Router, components are Server Components by default, while Client Components are introduced where browser-side interactivity or APIs are required. Rendering strategy and caching are separate concerns: pages can be statically generated, dynamically rendered, or incrementally revalidated depending on freshness and product requirements. Suspense and streaming allow slow sections to load progressively instead of blocking the entire UI.**

---

## 🔥 Final Cheat Sheet

```text
page.tsx
→ route UI

layout.tsx
→ shared/nested UI

(id)
→ route organization, no URL segment

[id]
→ dynamic route

CSR
→ browser renders

SSR/Dynamic
→ request-time rendering

SSG
→ pre-generated

ISR
→ static + regeneration/revalidation

Server Component
→ server-oriented component

Client Component
→ browser-side React capabilities

"use client"
→ client boundary

Hydration
→ establish client React behavior on server-rendered markup

Suspense
→ define pending/independent UI boundary

Streaming
→ progressively deliver ready UI

Caching
→ reuse result

Revalidation
→ refresh/stale policy

Route Handler
→ server-side HTTP endpoint

BFF
→ frontend-specific backend aggregation layer

Authentication
→ who are you?

Authorization
→ what can you do?

Vercel cost
→ requests + transfer + compute + applicable services
```

**Ye Next.js ka solid senior-level foundation hai.** Iske baad tumhe random APIs ya 50 special files ratne ki zarurat nahi—ab next step **production architecture + hands-on implementation** hona chahiye.

---------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------------