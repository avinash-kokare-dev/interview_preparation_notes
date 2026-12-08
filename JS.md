🟢 JavaScript — Complete Covered Topics

1. JavaScript Fundamentals

What is JavaScript
JavaScript runtime
JavaScript engine
Interpreted vs compiled
Dynamic typing
Primitive vs reference values
undefined
null
boolean
number
string
bigint
symbol
Objects
Arrays
Functions
typeof
Type coercion
Truthy / falsy
== vs ===
Explicit vs implicit conversion
2. Variables & Scope

var
let
const
Function scope
Block scope
Lexical scope
Scope chain
Global scope
Local scope
Temporal Dead Zone
Hoisting
Variable creation vs initialization
3. Execution Context

What is an execution context
Global execution context
Function execution context
Creation phase
Execution phase
Variable environment
Lexical environment
Scope chain
Execution context stack
Relationship between execution context and call stack
4. Functions

Function declaration
Function expression
Anonymous functions
Named functions
Arrow functions
Parameters
Arguments
Default parameters
Rest parameters
Spread syntax
First-class functions
Higher-order functions
Callback functions
Pure functions
IIFE
5. Closures

What is a closure
Lexical environment
Function remembering outer variables
Closure after outer function finishes
Private state using closures
Closures + callbacks
Closures + async code
Common closure interview problems
Closure-related memory retention
Stale closures
6. this

What is this
Global this
this inside regular functions
this inside methods
this inside arrow functions
Lexical this
Constructor this
call()
apply()
bind()
Explicit binding
Implicit binding
Constructor binding
Arrow-function behavior
7. Objects

Object creation
Property access
Dot notation
Bracket notation
Adding properties
Updating properties
Deleting properties
Object references
Object copying
Shallow copy
Object destructuring
Spread operator
Object methods
Getters
Setters
8. Prototypes & Inheritance

Prototype
[[Prototype]]
Prototype chain
Property lookup
Object.prototype
Constructor functions
prototype property
Prototypal inheritance
Object.create()
Classes
extends
super
Method inheritance
Class vs prototype relationship
9. Arrays

Array internals conceptually
Array indexing
Mutable vs non-mutating methods
map
filter
reduce
forEach
find
findIndex
some
every
includes
indexOf
slice
splice
concat
sort
reverse
Array destructuring
Spread
Iterating arrays
10. Destructuring / Spread / Rest

Destructuring

Object destructuring
Array destructuring
Default values
Renaming properties
Nested destructuring
Spread

Array spread
Object spread
Copying
Merging
Rest

Rest parameters
Rest destructuring
11. Asynchronous JavaScript

Synchronous vs asynchronous execution
Blocking vs non-blocking
Web APIs / runtime APIs
Callbacks
Callback execution
Callback hell
Event Loop
Call Stack
Task/macrotask queue
Microtask queue
Event Loop scheduling
Microtasks priority
setTimeout
Promise callbacks
queueMicrotask
12. Event Loop

This deserves its own interview checklist:

Call Stack
Web APIs
Task queue
Microtask queue
Event Loop
When callbacks enter queues
Microtask vs macrotask
Multiple microtasks
Promise + setTimeout ordering
Nested callbacks
Async execution tracing
Output prediction
13. Promises

We went pretty deep here.

Why Promises exist
Promise states
pending
fulfilled
rejected
Promise executor
Executor executes immediately
resolve
reject
Promise state transition
Promise immutability after settlement
.then()
.catch()
.finally()
Promise chaining
Returning values from .then()
Returning promises from .then()
Promise resolution procedure
Nested promises
Error propagation
Rejected promises
Unhandled rejection concept
Promise callbacks → microtask queue
Promise memory model
Promise internal state
Promise reaction handlers
14. Promise Polyfills

We evolved a Promise implementation step-by-step.

Basic Promise constructor
Executor
Internal state
Internal value
Resolve
Reject
Callbacks storage
Callback arrays
.then()
Returning a new Promise
Promise chaining
Handling returned values
Handling returned Promises
Error handling
instanceof
Thenable concept
Promise.resolve
Promise.reject
Promise.all
Promise.race
Promise.allSettled
Promise.any
Why unresolved promises matter
Settlement happens once
Memory visualization of Promise flow
We also deliberately parked some of the extremely deep polyfill internals rather than overcomplicating them.

15. Async / Await

async function
async always returns a Promise
await
Awaiting a Promise
Awaiting non-Promise values
Async function execution
Promise relationship
await suspension
Continuation
Microtask behavior
Error handling with try/catch
Sequential await
Parallel async operations
Promise.all with async operations
16. Iterators

Iterable vs iterator
Iterator protocol
next()
{ value, done }
Manual iterator
Creating custom iterators
Iterator state
Symbol.iterator
for...of
Iterator consumption
Mental model:

Iterable
   ↓
Symbol.iterator
   ↓
Iterator
   ↓
next()
   ↓
{ value, done }
17. Generators

Generator functions
function*
yield
next()
Generator execution suspension
Generator state
Lazy execution
Generator as iterator
yield vs return
Generator + for...of
Mental model:

generator()
    ↓
paused
    ↓ next()
yield value
    ↓
paused
    ↓ next()
continue
18. Symbols

What is Symbol
Unique values
Symbol keys
Avoiding property-name collisions
Well-known symbols
Symbol.iterator
Symbols and iteration
Symbols as object properties
Symbol vs string keys
19. Modules

ES Modules

export
export default
import
Named imports
Default imports
Import aliases
Module scope
Static imports
Dynamic import()
CommonJS

require
module.exports
exports
ESM vs CommonJS
Basic module-system differences
20. Memory Management

Stack
Heap
References
Object allocation
Reachability
Garbage
GC roots
Mark phase
Sweep phase
Reachable objects
Unreachable objects
Mark-and-Sweep
Generational GC
Young generation
Old generation
Object promotion
Memory reclamation
Core mental model:

GC Roots
   ↓
Reachable objects
   ↓
MARK

Unmarked objects
   ↓
SWEEP
   ↓
Memory reclaimed
21. JavaScript Engine / V8

This was our final deep runtime chapter.

JavaScript engine
V8
Parser
AST
Bytecode
Ignition
Interpreter
JIT compiler
Machine code
Hot code
Runtime profiling
Speculative optimization
Deoptimization
Hidden classes
Object shapes
Inline caching
Engine optimization
Interpreter vs compiler
JIT vs traditional compilation
Core pipeline:

JS
 ↓
Parser
 ↓
AST
 ↓
Bytecode
 ↓
Ignition
 ↓
Runtime profiling
 ↓
Hot code
 ↓
JIT
 ↓
Optimized machine code
 ↓
CPU
22. Proxy

We kept this intentionally at the basic/interview level.

What is Proxy
Proxy wrapping
Intercepting object operations
get
set
Validation
Logging
Access control
Data abstraction
Reactive behavior
Proxy vs getter/setter
Proxy + Reflect basic relationship
Core idea:

Object operation
       ↓
     Proxy
       ↓
    intercept
       ↓
 custom behavior
       ↓
     target
23. Browser JavaScript Runtime

JavaScript engine vs browser runtime
Web APIs
DOM
DOM tree
Browser events
Event listeners
Event propagation
Capturing
Target phase
Bubbling
Event delegation
Timers
fetch
Browser + Event Loop relationship
requestAnimationFrame
Rendering pipeline
DOM
CSSOM
Render tree
Layout
Paint
Composite
Web Workers
Main thread
Worker thread
postMessage
Service Workers
Cache/network interception
Rendering mental model:

HTML → DOM
CSS  → CSSOM
        ↓
    Render Tree
        ↓
      Layout
        ↓
       Paint
        ↓
    Composite
        ↓
      Screen
24. JavaScript Performance

CPU-heavy JavaScript
Main-thread blocking
Long tasks
Unnecessary computation
Memoization
Debouncing
Throttling
Memory allocation
Garbage-collection overhead
Object shape stability
Code splitting
Lazy loading
Web Workers
Layout thrashing
Batching DOM reads/writes
Performance measurement
Chrome DevTools Performance
Chrome DevTools Memory
Network performance
Lighthouse


25. JavaScript Polyfills 🛠️

We covered hands-on implementation of:

Array / Function style polyfills

map
filter
reduce
forEach
find
some
every
bind
call
apply
Promise polyfills

We went much deeper here:

Custom Promise implementation
Executor
Internal state
pending
fulfilled
rejected
resolve
reject
Callback queues
.then()
.catch()
.finally()
Promise chaining
Returning values
Returning promises
Promise resolution
Error propagation
MyPromise.resolve()
MyPromise.reject()
MyPromise.all()
MyPromise.race()
MyPromise.allSettled()
MyPromise.any()
And importantly, we visualized the memory:

new MyPromise(executor)
        │
        ▼
 ┌───────────────┐
 │ Promise object│
 │               │
 │ state         │
 │ value         │
 │ callbacks[]   │
 └───────┬───────┘
         │
         ▼
 executor(resolve, reject)
         │
         ▼
   state transition
         │
         ▼
 callback execution
         │
         ▼
    microtask queue
So Promise Polyfills = covered.

26. Hands-on JavaScript Problems 💻

This should be a separate interview category, because knowing concepts isn't enough.

We need to be able to implement them without relying on libraries.

Function problems

Implement debounce
Implement throttle
Implement once
Implement memoize
Implement curry
Implement compose
Implement pipe
Implement custom bind
Implement custom call
Implement custom apply
Array problems

Custom map
Custom filter
Custom reduce
Custom forEach
Flatten array
Deep flatten
Remove duplicates
Group by
Chunk array
Find intersection
Find difference
Object problems

Shallow clone
Deep clone
Deep equality
Flatten object
Unflatten object
Group object data
Object path getter/setter
Async problems

Run APIs in parallel
Sequential async execution
Retry failed API
Retry with exponential backoff
Concurrency limiter
Promise pool
Timeout a Promise
Cancel async operation
Execute tasks sequentially
Execute tasks with limited concurrency
Promise-focused interview problems

Especially:

Promise.all implementation
Promise.race implementation
Promise.allSettled implementation
Promise.any implementation
Retry Promise
Promise timeout
Promise queue
Concurrency control