Day 1 — Network → Backend

Browser → DNS → IP
TCP / TLS
HTTP/HTTPS
Request/response
Headers, body, status codes
HTTP methods
Keep-alive
Ports
Server / process / connection mental model
Load balancer & reverse proxy basics

Day 2 — API Engineering

API vs REST
REST principles
Resources & endpoints
Statelessness
HTTP semantics
Idempotency
Authentication vs authorization
Cookies / sessions / JWT
API versioning
Validation
Error responses

Day 3 — Node.js Internals

Why Node.js
V8
Node runtime
libuv
Event loop
Call stack
Async I/O
Thread pool
Blocking vs non-blocking
CPU-bound vs I/O-bound
Node's actual request lifecycle

Day 4 — Express.js

Why Express exists
Node HTTP vs Express
Middleware
Routing
req / res
Middleware execution
Error handling
Async errors
Router architecture
Request lifecycle
Production project structure

Day 5 — Backend Production Engineering

Authentication architecture
Authorization
Input validation
Rate limiting
CORS
Security fundamentals
Logging
Configuration / environment variables
Graceful shutdown
Timeouts
Retries
Idempotency
Health checks
Observability basics

Day 6 — Senior Backend Mental Model
We'll connect everything:

Client
  ↓
DNS
  ↓
Network
  ↓
Load Balancer
  ↓
Reverse Proxy
  ↓
Node.js
  ↓
Express
  ↓
Middleware
  ↓
Router
  ↓
Controller
  ↓
Business Logic
  ↓
External Services / DB [only conceptually]
  ↓
Response

---------

# Backend Request Lifecycle — Client → Server

```text
Client / Browser
      ↓
HTTP Request
      ↓
DNS — Domain → IP Address
      ↓
TCP Connection
      ↓
TLS Handshake — HTTPS
      ↓
Internet / Network Routing
      ↓
Destination Server / Network
      ↓
Server Port (e.g. 443)
      ↓
Node.js Process
      ↓
Receive HTTP Request
      ↓
Route / Process the Request
      ↓
Execute Business Logic
      ↓
Produce HTTP Response
      ↓
Return Response
      ↓
TCP / TLS / Network
      ↓
Client / Browser
      ↓
React / Frontend receives the response
```

### Simple Mental Model

**Request:**

`Client → DNS → TCP → TLS → Network → Destination Server → Port → Node Process → Process Request`

**Response:**

`Node Process → Produce Response → Network → Client → Frontend`


# Backend Request Lifecycle — Client → Node.js → Response

## 1. Client
fetch("https://api.example.com/users")

Browser wants to communicate with api.example.com.

        ↓

## 2. DNS
Domain → IP Address

api.example.com → 93.184.216.34

DNS tells the client which machine to contact.

        ↓

## 3. TCP
Client establishes a reliable connection with:

93.184.216.34:443

TCP provides reliable, ordered delivery of bytes.

        ↓

## 4. TLS
Because this is HTTPS:

HTTP
 ↓
TLS
 ↓
TCP
 ↓
IP

TLS encrypts the communication.
TCP does NOT encrypt HTTPS.

        ↓

## 5. Internet
Encrypted network packets travel through routers/ISP/Internet
until they reach the destination machine.

        ↓

# SERVER

## 6. NIC
NIC = Network Interface Card/Controller

NIC is the machine's network interface that receives network
data from the outside network and brings it into the machine.

        ↓

## 7. Kernel
The Linux Kernel receives the network data.

Kernel Networking Stack handles things like:

Ethernet → IP → TCP

The Kernel is responsible for low-level networking.

        ↓

## 8. Socket
The server is listening on a port:

HTTPS → 443
HTTP  → 80

A socket is an OS-managed communication endpoint.

Important:
Port ≠ Socket

443 is the port.
The socket is the OS-managed endpoint associated with it.

        ↓

## 9. epoll
Node/libuv asks the Linux Kernel to monitor sockets.

epoll tells libuv:

"Socket/file descriptor X is ready for I/O."

Important:
epoll does NOT understand HTTP.
It only reports I/O readiness.

        ↓

## 10. libuv
libuv is Node.js's native layer for coordinating
asynchronous I/O with the operating system.

Linux   → epoll
macOS   → kqueue
Windows → IOCP

libuv can also use a Thread Pool for certain operations
such as applicable filesystem, DNS and crypto work.

        ↓

## 11. Node.js Networking Layer
Node receives the network data.

For HTTPS:

Encrypted Data
      ↓
TLS Processing
      ↓
HTTP Data

Now Node can understand:

GET /users
Headers
Body
etc.

        ↓

## 12. Event Loop
The Event Loop coordinates when ready JavaScript callbacks
can execute.

        ↓

## 13. V8 + Call Stack
V8 executes JavaScript.

The current JavaScript execution happens on the Call Stack.

Example:

app.get("/users", async (req, res) => {
    const users = await getUsers();
    res.json(users);
});

        ↓

## 14. Express
Express handles application-level concerns such as:

- Routing
- Middleware
- Request processing
- Response construction

Express runs inside the Node.js process.

        ↓

# ASYNC OPERATION

If the handler starts asynchronous work:

JavaScript
    ↓
Start async operation
    ↓
libuv / OS
    ↓
Main JS thread is free
    ↓
Other JavaScript can execute
    ↓
Operation completes
    ↓
Event Loop
    ↓
Callback / Promise continuation
    ↓
Call Stack
    ↓
JavaScript continues

Important:
Async operation does NOT always mean Thread Pool.

Network I/O → OS async I/O / epoll
Some filesystem/crypto/DNS → libuv Thread Pool

        ↓

# SYNC OPERATION

Example:

const data = fs.readFileSync("file.txt");

JavaScript
    ↓
Synchronous operation
    ↓
Main JS thread waits
    ↓
Operation completes
    ↓
JavaScript continues

Important:
Synchronous blocking work prevents the main JavaScript
thread from executing other JavaScript.

        ↓

## 15. Response

Application generates the response:

HTTP/1.1 200 OK
Content-Type: application/json

{
    "users": [...]
}

        ↓

## 16. Response travels back

Node.js
   ↓
libuv / Socket
   ↓
Kernel Networking Stack
   ↓
NIC
   ↓
Internet
   ↓
Client

For HTTPS, TLS protects the communication on the network.

        ↓

## 17. Browser

Browser receives the response.

TLS
 ↓
HTTP
 ↓
fetch()
 ↓
JavaScript

const response = await fetch(...);
const data = await response.json();


============================================================

# COMPLETE MENTAL MODEL

CLIENT
  ↓
DNS
  ↓
TCP
  ↓
TLS
  ↓
Internet
  ↓
NIC
  ↓
Kernel Networking Stack
  ↓
Socket
  ↓
epoll
  ↓
libuv
  ↓
Node.js Networking Layer
  ↓
Event Loop
  ↓
V8 / Call Stack
  ↓
Express
  ↓
Business Logic
  ↓
Response
  ↓
Socket
  ↓
Kernel
  ↓
NIC
  ↓
Internet
  ↓
Client


============================================================

# NODE.JS INTERNAL MENTAL MODEL

                    NODE.JS PROCESS
                          │
             ┌────────────┴────────────┐
             │                         │
            V8                       libuv
             │                         │
        Executes JS              Async I/O
             │                         │
        Call Stack              ┌──────┴──────┐
                                │             │
                              epoll       Thread Pool
                                │
                              Kernel
                                │
                               NIC


============================================================

# ONE-SENTENCE SUMMARY

NIC receives → Kernel processes networking → Socket represents
the communication endpoint → epoll detects I/O readiness →
libuv coordinates OS-level async work → Event Loop schedules
JavaScript execution → V8 executes JavaScript on the Call Stack →
Express processes the request → Node generates the response →
response travels back to the client.


============================================================

# MOST IMPORTANT DISTINCTIONS

V8
→ Executes JavaScript.

Call Stack
→ Executes the currently running JavaScript functions.

Event Loop
→ Coordinates when JavaScript callbacks/continuations can run.

libuv
→ Connects Node.js with OS asynchronous I/O and manages its
  worker pool for certain operations.

epoll
→ Linux mechanism that reports when monitored I/O is ready.

Kernel
→ Handles low-level OS/networking operations.

NIC
→ Hardware network interface that receives/sends network data.

Socket
→ OS-managed communication endpoint.

Port
→ Identifies a network service endpoint (e.g. 443).

TCP
→ Reliable, ordered byte-stream transport.

TLS
→ Encryption/authentication layer used by HTTPS.

# Node.js Request → Response: Final Mental Model

1. Browser sends an HTTP/HTTPS request to a server.
2. DNS resolves the domain → IP address.
3. TCP establishes a reliable connection with the server.
4. TLS establishes encryption when using HTTPS.
5. Network packets travel through the Internet to the server.
6. NIC receives the network frames on the server machine.
7. Linux Kernel's networking stack processes the packets.
8. The data reaches the appropriate OS-managed socket.
9. epoll monitors sockets and reports when I/O is ready.
10. libuv connects Node.js with these OS-level I/O events.
11. Node's networking layer processes the incoming HTTP data.
12. The Event Loop coordinates ready work for JavaScript execution.
13. V8 executes JavaScript on Node's main Call Stack.
14. Express routing/middleware processes the request.
15. If code performs synchronous work → the JS thread blocks until it finishes.
16. If code starts asynchronous work → JS doesn't wait for completion.
17. Async network I/O is handled through OS networking mechanisms.
18. Certain async operations use libuv's Thread Pool.
19. While async work is pending, the main JS thread can process other work.
20. When async work completes → its callback/Promise continuation becomes ready.
21. Event Loop coordinates that ready work back to JavaScript.
22. V8 executes the callback/continuation on the Call Stack.
23. Application generates the HTTP response.
24. Node/libuv → Socket → Kernel → NIC → Internet → Client.
25. Browser receives the response and resolves the fetch/Promise.

# CORE MODEL

V8          → Executes JavaScript
Call Stack  → Executes current JS
Event Loop  → Coordinates ready JS work
libuv       → Node ↔ OS async I/O + Thread Pool
epoll       → Linux reports ready I/O
Kernel      → Handles low-level networking
Socket      → OS communication endpoint
NIC         → Network interface

# ONE-LINE MODEL

NIC → Kernel → Socket → epoll → libuv → Node → Event Loop
→ V8/Call Stack → Express → async/sync work → Response → reverse path

---------------------------------------------------------------------------------------------------

REST = Representational State Transfer

REST is an architectural style for designing networked
applications around resources.

REST is NOT a protocol.
HTTP is the commonly used protocol for REST APIs.

A resource is identified by a URI.

Example:
GET /users/42

/users/42
    ↓
identifies the User resource

GET
    ↓
defines what we want to do with that resource

JSON response
    ↓
is a representation of that resource.

REST APIs are stateless.

Stateless means each request contains enough information
for the server to understand and process it independently.

Stateless does NOT mean the server stores no state.

Server can still store resource state:
users, orders, products, payments, etc.

The important thing is that the server should not depend
on client-session state from previous requests.

Common HTTP methods:

GET    → retrieve
POST   → create/process
PUT    → replace
PATCH  → partially modify
DELETE → delete

HTTP methods have defined semantics and should be used
according to their intended meaning.

Core REST mental model:

CLIENT
  ↓
URI identifies RESOURCE
  ↓
HTTP METHOD expresses operation
  ↓
SERVER processes request
  ↓
REPRESENTATION travels back
  ↓
CLIENT

REST is an architectural style for designing network APIs around resources. Resources are identified using URIs, and HTTP methods such as GET, POST, PUT, PATCH and DELETE define the intended operation. REST APIs are stateless, meaning each request should contain all information required to process it rather than depending on client-session state stored from previous requests. REST itself is not a protocol; HTTP is commonly used to implement RESTful APIs.

TCP connection = communication channel

Keep-Alive = keep that channel open for reuse

HTTP/1.1:
same TCP connection → multiple requests/responses

---------------------------------------------------------------------------------------------------

# HTTP — MENTAL MODEL

HTTP is a request-response protocol used for communication between
client and server.

Client
  ↓
HTTP Request
  ↓
Server
  ↓
Process Request
  ↓
HTTP Response
  ↓
Client

HTTP Request contains:
→ Method (GET, POST, PUT, PATCH, DELETE)
→ URL
→ Headers
→ Optional Body

HTTP Response contains:
→ Status Code
→ Headers
→ Response Body

HTTP Versions:

HTTP/1.1
→ Multiple requests generally require/reuse TCP connections,
  but no true multiplexing.

HTTP/2
→ Multiple streams/requests can be multiplexed over one TCP connection.

HTTP/3
→ Uses QUIC over UDP and provides multiplexed streams without
  TCP-level head-of-line blocking.

Keep-Alive
→ Keeps an established connection open so it can be reused
  for multiple HTTP requests/responses.

REST
→ Architectural style for designing APIs around resources.
→ URI identifies the resource.
→ HTTP method expresses the intended operation.
→ REST is not a protocol.
→ REST APIs are stateless: each request contains the information
  required to process it independently.


# POLLING — MENTAL MODEL

Client repeatedly asks the server:

"Anything new?"

Client
  ↓
Request
  ↓
Server
  ↓
Response
  ↓
Wait
  ↓
Request again
  ↓
Server
  ↓
Response
  ↓
...

Mental model:
→ Client periodically asks for updates.
→ Communication remains normal HTTP request/response.
→ Simple, but can create unnecessary requests.


# SSE — SERVER-SENT EVENTS — MENTAL MODEL

Client connects once and asks the server:

"Keep this connection open and send me updates."

Client
  ↓
HTTP connection
  ↓
Server
  ↓
Connection remains OPEN
  ↓
Server → Event → Client
  ↓
Server → Event → Client
  ↓
Server → Event → Client
  ↓
...

Mental model:
→ Persistent HTTP connection.
→ Server continuously sends events.
→ Communication is primarily SERVER → CLIENT.
→ Client does not use the same SSE connection for arbitrary
  bidirectional messaging.

Example:
→ Live notifications
→ Stock prices
→ Live scores
→ Progress updates


# WEBSOCKET — MENTAL MODEL

Client establishes a WebSocket connection with the server.

HTTP Upgrade
  ↓
WebSocket Connection
  ↓
Persistent + Bidirectional communication

Client ←────────────────→ Server
        Message
Client ─────────────────→ Server
        Message
Client ←───────────────── Server
        Message
Client ─────────────────→ Server

Mental model:
→ Long-lived connection.
→ Both client and server can send messages whenever they want.
→ Full-duplex / bidirectional communication.

Example:
→ Chat
→ Multiplayer games
→ Collaborative editing
→ Real-time bidirectional applications


# FINAL COMPARISON

Polling:
Client → Ask → Server
Client ← Answer ← Server
(wait)
Client → Ask again


SSE:
Client → Connect → Server
Client ←──── Event
Client ←──── Event
Client ←──── Event

SERVER → CLIENT


WebSocket:
Client ←────────────→ Server
      Bidirectional


ONE-LINE MODEL:

Polling    → Client repeatedly asks for updates.
SSE        → Server continuously sends updates over an open HTTP connection.
WebSocket  → Client and server continuously communicate in both directions.
Webhook   → They call you when something happens (server to server communication)

EVENT-DRIVEN ARCHITECTURE

Something happens
      ↓
Event is produced
      ↓
Event is delivered through
a communication mechanism
      ↓
Interested consumers receive it
      ↓
Each consumer performs its own work

Event-driven architecture is a design pattern where components communicate through events representing things that have happened, allowing interested consumers to independently react and perform their work.

Node.js is event-driven because its runtime uses an event loop to coordinate asynchronous operations and execute their callbacks or continuations when events become ready, rather than blocking the main JavaScript thread while waiting for I/O.

---------------------------------------------------------------------------------------------------

Day 2 — Exactly 10 Topics
Node.js Runtime
Node.js Process & Memory
Node.js Module System
Node.js HTTP Server — Before Express
Why Express.js Exists
Express Request Lifecycle
Middleware
Async Express & Error Handling
Controller / Service Architecture
Node.js Production Fundamentals


---------------------------------------------------------------------------------------------------


DAY 2 — TOPIC 1
WHAT ACTUALLY IS NODE.JS?

1. JavaScript
→ JavaScript is a programming language.
→ It needs a runtime environment to execute.

2. V8
→ V8 is Google's JavaScript engine.
→ Its primary job is to execute JavaScript code.
→ V8 itself is NOT Node.js.

3. Node.js
→ Node.js is a JavaScript runtime that allows JavaScript to run
  outside the browser.
→ It is built around the V8 engine.
→ Node adds server/system capabilities that JavaScript itself
  does not provide.

4. What does Node.js provide?

Node.js
├── V8
│   └── Executes JavaScript
│
├── Node APIs
│   ├── HTTP
│   ├── File System
│   ├── Timers
│   ├── Crypto
│   ├── Streams
│   ├── Process
│   └── Networking
│
├── libuv
│   ├── Event Loop
│   ├── Async I/O coordination
│   └── Thread Pool
│
└── OS interaction

5. Browser vs Node.js

Browser:
JavaScript
   ↓
V8
   ↓
Browser Runtime
   ├── DOM
   ├── Fetch
   ├── Web APIs
   └── Browser features

Node.js:
JavaScript
   ↓
V8
   ↓
Node.js Runtime
   ├── Node APIs
   ├── libuv
   └── OS capabilities

→ Same JavaScript language.
→ Different runtime environments.

6. V8 vs Node.js

V8:
→ Executes JavaScript.

Node.js:
→ Provides the runtime environment around V8.
→ Gives JavaScript access to server-side capabilities.
→ Uses libuv for asynchronous I/O and event-loop functionality.

7. Node.js is NOT:

→ Node.js is NOT a programming language.
   JavaScript is the language.

→ Node.js is NOT V8.
   V8 is the JavaScript engine used by Node.

→ Node.js is NOT libuv.
   libuv is an underlying library used by Node.

→ Node.js is NOT Express.
   Express is a framework built on Node.js.

8. Express sits above Node.js

Application
    ↓
Express
    ↓
Node.js
    ↓
V8 + libuv
    ↓
Operating System


9. Why Node.js is useful for backend?

→ It allows JavaScript to run outside the browser.
→ It provides networking and server-side APIs.
→ Its event-driven, non-blocking I/O model makes it effective
  for I/O-heavy and highly concurrent workloads.


10. FINAL MENTAL MODEL

JavaScript
    ↓
V8
    ↓
Node.js Runtime
    ├── Node APIs
    ├── libuv
    └── OS interaction
    ↓
Operating System


ONE-LINE INTERVIEW ANSWER:

"Node.js is a JavaScript runtime built around Google's V8 engine
that allows JavaScript to run outside the browser and provides
server-side capabilities such as networking, filesystem access,
HTTP, processes and asynchronous I/O."


---------------------------------------------------------------------------------------------------

DAY 2 — TOPIC 2
NODE.JS PROCESS & MEMORY

1. WHAT IS A NODE.JS PROCESS?

→ When we run:

   node server.js

→ The OS creates a Node.js process.

→ A process is a running instance of a program managed by the OS.

Mental Model:

OS
 ↓
Node.js Process
 ├── V8
 ├── Main JS Thread
 ├── Event Loop
 ├── Heap
 ├── Stack
 └── Runtime / Native Resources


2. PROCESS ID

→ Every Node.js process gets a unique Process ID (PID).

Example:

console.log(process.pid);

→ PID is assigned and managed by the OS.


3. WHAT DOES A NODE PROCESS CONTAIN?

A Node.js process contains:

→ Application code
→ V8 JavaScript engine
→ Main JavaScript thread
→ Event Loop
→ Heap
→ Call Stack
→ libuv/runtime resources
→ Native/OS resources


4. STACK

→ Stack is primarily used for managing active function
  execution / execution contexts.

Example:

function a() {
    b();
}

function b() {
    console.log("hello");
}

a();

Conceptually:

Call Stack
┌──────────────┐
│ console.log  │
├──────────────┤
│ b()          │
├──────────────┤
│ a()          │
└──────────────┘

→ Functions are pushed onto the stack when execution starts.
→ They are removed when execution completes.


5. HEAP

→ Heap is the memory area where dynamically allocated
  JavaScript objects and data are managed by V8.

Example:

const user = {
    name: "Avinash",
    age: 27
};

Conceptually:

Stack
  ↓
reference
  ↓
Heap
┌─────────────────┐
│ name: "Avinash" │
│ age: 27         │
└─────────────────┘


6. REQUEST AND MEMORY

When a request arrives:

Request
   ↓
Route Handler
   ↓
JavaScript executes
   ↓
Variables / objects are created
   ↓
Memory is allocated
   ↓
Request processing
   ↓
Response
   ↓
Objects that are no longer reachable
   ↓
Can eventually be reclaimed by GC


7. WHAT HAPPENS WITH async/await?

Example:

app.get("/user", async (req, res) => {

    const user = await getUser();

    res.json(user);
});

Mental Model:

Request
   ↓
Handler starts executing
   ↓
getUser() starts async operation
   ↓
await suspends this function's continuation
   ↓
Main JS thread is available for other work
   ↓
Async operation completes
   ↓
Promise continuation becomes ready
   ↓
V8 eventually executes continuation


IMPORTANT:

→ await does NOT freeze the entire Node.js process.
→ It suspends the continuation of that particular async function.


8. GARBAGE COLLECTION (GC)

→ V8 automatically manages JavaScript memory.

If an object is no longer reachable:

Object
  ↓
No references
  ↓
Unreachable
  ↓
Garbage Collector
  ↓
Memory can be reclaimed


9. MEMORY LEAK

→ A memory leak occurs when objects that are no longer
  logically needed remain reachable.

Example:

const users = [];

app.get("/user", (req, res) => {

    users.push({
        name: req.query.name
    });

    res.send("ok");
});

Every request adds an object:

Request 1 → users = [A]
Request 2 → users = [A, B]
Request 3 → users = [A, B, C]
...

→ The global array still references those objects.
→ GC cannot reclaim them.
→ Memory keeps growing.


10. GLOBAL / MODULE-LEVEL MEMORY

Example:

const users = [];

→ Created when the Node.js module/process initializes.

→ It remains available across requests during the lifetime
  of that Node.js process.

Request 1 → users = [A]
Request 2 → users = [A, B]
Request 3 → users = [A, B, C]

IMPORTANT:

→ This is PROCESS MEMORY.
→ It is NOT persistent storage.
→ It disappears when the process restarts.
→ It is NOT automatically shared between Node.js processes.


11. MULTIPLE NODE PROCESSES

If we have:

Load Balancer
     ↓
 ┌───┼────┐
 ↓   ↓    ↓
P1  P2   P3

Each process has separate memory:

P1 → users = [A, B]
P2 → users = [C]
P3 → users = [D, E]

→ Process memory is isolated.
→ Updating memory in P1 does not automatically update P2/P3.


12. process.memoryUsage()

Node provides:

console.log(process.memoryUsage());

Important fields:

heapUsed
→ JavaScript heap currently being used.

heapTotal
→ V8 heap allocated for its use.

rss
→ Overall memory occupied by the process in RAM.

external
→ Memory used by resources outside the normal V8 heap.


13. IMPORTANT MEMORY MENTAL MODEL

Node Process
│
├── V8 Heap
│     └── JS objects / arrays / closures / etc.
│
├── Call Stack
│     └── Active JavaScript execution
│
├── Native / External Memory
│     └── Buffers and other native resources
│
└── Runtime / OS Resources


14. CORE PRODUCTION IDEA

Memory allocation ≠ memory leak.

Normal:

Allocate
   ↓
Object becomes unreachable
   ↓
GC
   ↓
Memory reclaimed


Leak:

Allocate
   ↓
Object remains referenced
   ↓
GC cannot reclaim
   ↓
Memory keeps growing
   ↓
Potential process crash


15. FINAL MENTAL MODEL

node server.js
      ↓
OS creates Node Process
      ↓
Process contains:
      ├── V8
      ├── Main JS Thread
      ├── Call Stack
      ├── Heap
      ├── Event Loop
      └── Runtime resources
      ↓
Requests execute JavaScript
      ↓
Objects consume memory
      ↓
Objects become unreachable
      ↓
Garbage Collector
      ↓
Memory can be reclaimed


ONE-LINE INTERVIEW ANSWER:

"A Node.js application runs as an OS-managed process containing
the V8 engine, JavaScript execution thread, runtime resources and
memory. V8 manages JavaScript objects in the heap and uses garbage
collection to reclaim objects that are no longer reachable."


KEY THINGS TO REMEMBER:

Process
→ Running instance of the Node application.

Heap
→ Memory managed by V8 for dynamically allocated JS data.

Stack
→ Tracks active JavaScript execution.

Garbage Collector
→ Reclaims unreachable JavaScript objects.

Global/module-level variable
→ Lives in the Node process memory for that process lifetime.

Memory leak
→ Unwanted objects remain reachable and therefore cannot be
  garbage-collected.

---------------------------------------------------------------------------------------------------

DAY 2 — TOPIC 3
NODE.JS MODULE SYSTEM

1. WHAT IS A MODULE?

→ A module is an independent unit of code that can expose
  selected functionality to other parts of the application.

Example:

server.js
   ↓
user.js
   ↓
exports functionality


2. WHY DO WE NEED MODULES?

→ Avoid huge files
→ Separate responsibilities
→ Encapsulate implementation
→ Improve maintainability
→ Improve testability
→ Control what other modules can access


3. TWO MAJOR MODULE SYSTEMS

CommonJS
→ require()
→ module.exports
→ exports

ES Modules (ESM)
→ import
→ export


4. COMMONJS

Example:

// math.js

const add = (a, b) => a + b;

module.exports = { add };


Consumer:

// app.js

const { add } = require("./math");

→ require() loads the module.
→ module.exports defines what the module exposes.


5. require() MENTAL MODEL

require("./math")
      ↓
Resolve module
      ↓
Load module
      ↓
Execute module
      ↓
Get module.exports
      ↓
Return exported value


IMPORTANT:

→ require() does NOT simply copy/paste another file's code.
→ Node loads the module and returns its exported value.


6. MODULE SCOPE

Each CommonJS module has its own scope.

Example:

// user.js

const secret = "123";

function getUser() {
    return "Avinash";
}

module.exports = { getUser };


→ secret is NOT automatically available to another module.
→ Only exported values are exposed.

Mental Model:

Module
├── Private implementation
└── Public exports


7. module.exports

Conceptually:

module = {
    exports: {}
};

When we write:

module.exports = {
    getUser
};

→ We are defining the public value of that module.


8. exports vs module.exports

Initially:

exports
   ↓
module.exports

Therefore:

exports.getUser = getUser;

works because both initially point to the same object.

But:

exports = getUser;

does NOT replace module.exports.

To replace the exported value:

module.exports = getUser;


RULE:

→ module.exports is the actual value returned by require().


9. MODULE CACHING 🔥

When a module is required for the first time:

require("./math")
      ↓
Load
      ↓
Execute
      ↓
Cache
      ↓
Return exports

Next require():

require("./math")
      ↓
Check cache
      ↓
Already loaded
      ↓
Return cached exports


IMPORTANT:

→ A CommonJS module normally executes once per Node process.
→ Subsequent require() calls reuse the cached module.


10. MODULE-LEVEL STATE

Example:

// counter.js

let count = 0;

function increment() {
    count++;
    return count;
}

module.exports = { increment };


If required and called multiple times:

increment(); // 1
increment(); // 2
increment(); // 3

→ count persists because the module remains loaded in the
  Node process.


11. CONNECTION WITH PROCESS MEMORY

Module-level state:

Module
   ↓
Process Memory
   ↓
Persists while process is alive

But:

→ Process restart → state disappears
→ Multiple Node processes → each has its own module state
→ Module cache is NOT shared between processes


12. COMMONJS MODULE WRAPPER

Node conceptually wraps CommonJS modules like:

(function (
    exports,
    require,
    module,
    __filename,
    __dirname
) {

    // module code

});

This is why CommonJS modules have access to:

→ require
→ module
→ exports
→ __filename
→ __dirname


13. ES MODULES

Modern Node.js also supports standard JavaScript modules.

Example:

// math.js

export const add = (a, b) => a + b;


Consumer:

import { add } from "./math.js";


ESM:

export
   ↓
Module interface
   ↓
import
   ↓
Consumer


14. COMMONJS vs ESM

CommonJS:
→ require()
→ module.exports
→ exports
→ Traditional Node.js module system

ESM:
→ import
→ export
→ Standard JavaScript module system
→ Modern approach


15. WHY MODULE BOUNDARIES MATTER

Example:

Payment Module
├── Internal implementation
└── Public interface

Other modules should interact through the
public interface instead of depending on
internal implementation.

Benefits:

→ Encapsulation
→ Separation of concerns
→ Maintainability
→ Testability
→ Reduced coupling


16. FINAL MENTAL MODEL

Module
   ↓
Independent code unit
   ↓
Own scope
   ↓
Explicit exports
   ↓
Another module imports/requires it
   ↓
Node loads + executes it
   ↓
Exports are cached
   ↓
Future imports can reuse cached module


ONE-LINE INTERVIEW ANSWER:

"Node's module system provides code isolation and dependency
management by giving each module its own scope and allowing it
to explicitly expose functionality through CommonJS or ES
Modules; loaded modules are cached within the process."


KEY THINGS TO REMEMBER:

require/import
→ Load/use another module

module.exports/export
→ Expose functionality

Module scope
→ Keeps implementation isolated

Module cache
→ Prevents repeated module execution

Module-level state
→ Persists for the lifetime of that Node process

CommonJS
→ require + module.exports

ESM
→ import + export

---------------------------------------------------------------------------------------------------

DAY 2 — TOPIC 4
NODE.JS HTTP SERVER

1. WHAT IS NODE HTTP?

→ Node.js provides a built-in `http` module.
→ We can create an HTTP server without Express.

Example:

const http = require("http");

const server = http.createServer((req, res) => {
  res.end("Hello World");
});

server.listen(3000);


2. BASIC REQUEST FLOW

Client
  ↓
HTTP Request
  ↓
Node HTTP Server
  ↓
http.createServer()
  ↓
(req, res) callback
  ↓
Process request
  ↓
Build response
  ↓
res.end()
  ↓
Client


3. WHAT IS `http.createServer()`?

→ Creates an HTTP server.
→ Accepts a request handler callback.
→ The callback runs when an HTTP request reaches the server.

http.createServer((req, res) => {
    // handle request
});


4. WHAT IS `req`?

→ `req` represents the incoming HTTP request.

It provides information such as:

req.method
→ GET, POST, PUT, DELETE, etc.

req.url
→ Requested URL.

req.headers
→ Incoming HTTP headers.

req body
→ Arrives as a readable stream.


5. WHAT IS `res`?

→ `res` represents the outgoing HTTP response.

We can control:

res.statusCode
→ HTTP status code.

res.setHeader()
→ Response headers.

res.write()
→ Write response data.

res.end()
→ Finish the response.


6. BASIC RESPONSE

res.statusCode = 200;

res.setHeader(
  "Content-Type",
  "application/json"
);

res.end(
  JSON.stringify({
    message: "Success"
  })
);


7. ROUTING IN VANILLA NODE

Node's HTTP module does NOT provide application-level
routing like Express.

We manually inspect:

req.method
req.url

Example:

if (req.method === "GET" && req.url === "/users") {
    // handle users
}

Therefore:

HTTP Request
   ↓
req.method + req.url
   ↓
Manual route matching
   ↓
Handler


8. QUERY PARAMETERS

Example:

GET /users?page=2&limit=10

Raw Node gives:

req.url

We can parse it using:

const url = new URL(
  req.url,
  `http://${req.headers.host}`
);

url.pathname
url.searchParams.get("page")
url.searchParams.get("limit")


9. REQUEST BODY

For POST/PUT/PATCH requests, the body arrives as a stream.

Example:

POST /users

{
  "name": "Avinash"
}

Raw Node requires manual handling:

let body = "";

req.on("data", chunk => {
  body += chunk;
});

req.on("end", () => {
  const data = JSON.parse(body);
});


Mental Model:

Request Body
    ↓
Readable Stream
    ↓
Chunks
    ↓
Collect chunks
    ↓
Parse
    ↓
JavaScript object


10. STATUS CODES

Node allows us to manually set status codes:

res.statusCode = 200;
res.statusCode = 201;
res.statusCode = 400;
res.statusCode = 404;
res.statusCode = 500;


11. HEADERS

Incoming:

req.headers

Outgoing:

res.setHeader(
  "Content-Type",
  "application/json"
);


12. `res.write()` vs `res.end()`

res.write()
→ Writes response data.

res.end()
→ Finishes the response.

Example:

res.write("Hello ");
res.write("Avinash");
res.end();


13. VANILLA NODE REST API

We can implement:

GET
POST
PUT
PATCH
DELETE

without Express.

But we have to manually implement:

→ Routing
→ URL parsing
→ Request body parsing
→ Parameters
→ Headers
→ Status codes
→ Response formatting
→ Error handling


14. WHY EXPRESS EXISTS

Node HTTP provides the low-level HTTP primitives.

Express provides higher-level application abstractions.

Node:

HTTP Request
    ↓
(req, res)
    ↓
Manual handling


Express:

HTTP Request
    ↓
Node HTTP
    ↓
Express
    ↓
Middleware
    ↓
Router
    ↓
Route Handler
    ↓
Response


15. EXPRESS DOES NOT REPLACE NODE

Express sits on top of Node.js.

Your Application
      ↓
   Express
      ↓
 Node.js HTTP
      ↓
    libuv
      ↓
     OS


16. IMPORTANT DISTINCTION

Node.js
→ Runtime

Node HTTP
→ Built-in HTTP/networking APIs

Express
→ Web framework providing higher-level abstractions


17. FINAL MENTAL MODEL

Client
   ↓
HTTP Request
   ↓
Node HTTP Server
   ↓
(req, res)
   ↓
Application logic
   ↓
res.statusCode
res.setHeader()
res.write()
res.end()
   ↓
HTTP Response
   ↓
Client


ONE-LINE INTERVIEW ANSWER:

"Node.js provides the built-in HTTP module for creating servers
and handling HTTP requests and responses directly, but without a
framework we need to manually implement routing, body parsing,
headers, status codes, and other application-level concerns."


KEY THINGS TO REMEMBER:

http.createServer()
→ Creates an HTTP server.

req
→ Represents the incoming request.

res
→ Represents the outgoing response.

req.method
→ HTTP method.

req.url
→ Requested URL.

req.headers
→ Request headers.

res.statusCode
→ Response status.

res.setHeader()
→ Response headers.

res.end()
→ Completes the response.

Express
→ Higher-level abstraction over Node's HTTP capabilities.

---------------------------------------------------------------------------------------------------

# DAY 2 — T5

# EXPRESS.JS

## 1. What is Express?

**Express is a lightweight web framework built on top of Node.js.**

It provides higher-level abstractions over Node's low-level HTTP APIs.

```text
Your Application
       ↓
    Express
       ↓
  Node.js HTTP
       ↓
     libuv
       ↓
      OS
```

### Interview Answer

> Express is a lightweight web framework for Node.js that provides abstractions for routing, middleware, request/response handling, and error handling.

---

# 2. Why do we need Express?

Node.js can create an HTTP server directly:

```js
http.createServer((req, res) => {
  // manually handle request
});
```

But with vanilla Node, we need to manually handle:

```text
Routing
HTTP methods
URL parsing
Request body
Parameters
Headers
Status codes
Response formatting
Error handling
```

Express abstracts these repetitive operations.

---

# 3. Node HTTP vs Express

### Vanilla Node

```text
Request
   ↓
Node HTTP
   ↓
Manual routing
   ↓
Manual parsing
   ↓
Manual response
```

### Express

```text
Request
   ↓
Node HTTP
   ↓
Express
   ↓
Middleware
   ↓
Router
   ↓
Route Handler
   ↓
Response
```

---

# 4. Express does NOT replace Node.js

This distinction is important.

```text
Node.js
→ JavaScript runtime

Node HTTP
→ HTTP primitives

Express
→ Web framework / abstraction layer
```

Express runs **on top of Node.js**.

It doesn't replace:

```text
V8
libuv
Node runtime
```

---

# 5. Routing

Express makes routing simple.

```js
app.get("/users", (req, res) => {
  res.json(users);
});
```

Instead of manually checking:

```js
if (req.method === "GET" && req.url === "/users") {
  // ...
}
```

Common methods:

```js
app.get("/users", handler);

app.post("/users", handler);

app.put("/users/:id", handler);

app.patch("/users/:id", handler);

app.delete("/users/:id", handler);
```

---

# 6. Route Parameters

Example:

```js
app.get("/users/:id", (req, res) => {
  console.log(req.params.id);
});
```

Request:

```text
GET /users/123
```

Then:

```js
req.params.id
```

→ `"123"`

Mental model:

```text
/users/:id
     ↓
Express Router
     ↓
req.params
```

---

# 7. Query Parameters

Request:

```text
GET /users?page=2&limit=20
```

Express provides:

```js
req.query
```

Example:

```js
req.query.page
req.query.limit
```

Mental model:

```text
/users?page=2&limit=20
        ↓
    req.query
```

---

# 8. Request Body

Raw Node requires manually reading the request stream:

```js
req.on("data", ...);
req.on("end", ...);
```

Express provides middleware:

```js
app.use(express.json());
```

Then:

```js
app.post("/users", (req, res) => {
  console.log(req.body);
});
```

For:

```json
{
  "name": "Avinash"
}
```

we can access:

```js
req.body
```

---

# 9. Middleware

Middleware is one of Express's core concepts.

```js
app.use((req, res, next) => {

  console.log("Request received");

  next();

});
```

Mental model:

```text
Request
   ↓
Middleware
   ↓
next()
   ↓
Next Middleware / Route
   ↓
Response
```

Middleware can:

```text
Read request
Modify request
Modify response
Perform logic
End request
Pass control using next()
```

---

# 10. Response Abstraction

### Vanilla Node

```js
res.statusCode = 200;

res.setHeader(
  "Content-Type",
  "application/json"
);

res.end(JSON.stringify(user));
```

### Express

```js
res.status(200).json(user);
```

Common Express response methods:

```js
res.json(data);

res.status(201).json(data);

res.send("Hello");

res.sendStatus(404);
```

---

# 11. Error Handling

Express provides error-handling middleware:

```js
app.use((err, req, res, next) => {

  console.error(err);

  res.status(500).json({
    message: "Internal Server Error"
  });

});
```

Special signature:

```text
(err, req, res, next)
```

---

# 12. Express Request Pipeline

The core mental model:

```text
HTTP Request
      ↓
Node HTTP
      ↓
Express
      ↓
Middleware
      ↓
Router
      ↓
Route Handler
      ↓
Response
```

Production architecture:

```text
Request
   ↓
Logger
   ↓
Authentication
   ↓
Validation
   ↓
Router
   ↓
Controller
   ↓
Service
   ↓
Database
   ↓
Response
```

---

# 13. Express Doesn't Change Node's Concurrency Model

Express is only a framework/abstraction.

It does **not** make CPU-heavy JavaScript magically asynchronous.

Example:

```js
app.get("/report", (req, res) => {

  // CPU-heavy synchronous operation

  for (let i = 0; i < 10_000_000_000; i++) {}

  res.send("done");
});
```

This can block Node's main JavaScript thread.

Mental model:

```text
Express
   ↓
Node.js
   ↓
V8
   ↓
CPU-heavy JS
   ↓
Main thread blocked
```

---

# 14. Complete Architecture

```text
Client
  ↓
Network
  ↓
OS
  ↓
libuv
  ↓
Node HTTP
  ↓
Express
  ↓
Middleware
  ↓
Router
  ↓
Controller
  ↓
Service
  ↓
Database
  ↓
Response
```

---

# 🔥 FINAL MENTAL MODEL

```text
Node.js
→ Runtime

Node HTTP
→ Low-level HTTP foundation

Express
→ Abstraction/framework

Middleware
→ Request processing pipeline

Router
→ Maps method + path

Controller
→ Handles endpoint operation

Service
→ Business logic

Database
→ Persistent data
```

### Remember this:

```text
Client
  ↓
Node HTTP
  ↓
Express
  ↓
Middleware
  ↓
Router
  ↓
Controller
  ↓
Service
  ↓
Database
```

### 🎯 One-line interview answer

> **Express is a lightweight Node.js web framework that abstracts low-level HTTP handling and provides routing, middleware, request/response utilities, and error-handling mechanisms for building web applications and APIs.**

---------------------------------------------------------------------------------------------------

# DAY 2 — T6

# EXPRESS MIDDLEWARE & REQUEST LIFECYCLE

---

## 1. What is Middleware?

**Middleware is a function that runs during the request-response lifecycle.**

It sits between the incoming request and the final response/handler.

```js
app.use((req, res, next) => {
  console.log("Request received");

  next();
});
```

Mental model:

```text
Request
   ↓
Middleware
   ↓
next()
   ↓
Next Middleware / Route
   ↓
Response
```

---

# 2. Why Middleware?

Many operations are common across multiple routes:

```text
Authentication
Authorization
Logging
Validation
Rate Limiting
Request Parsing
Tracing
Error Handling
```

Instead of repeating the same logic inside every route, we create reusable middleware.

```text
Request
   ↓
Logger
   ↓
Authentication
   ↓
Validation
   ↓
Controller
   ↓
Response
```

---

# 3. Middleware Function

Typical middleware:

```js
(req, res, next) => {
  // logic
  next();
}
```

### Three important objects:

```text
req
→ Incoming request

res
→ Outgoing response

next
→ Pass control to next matching layer
```

---

# 4. What does `next()` do?

`next()` tells Express:

> **"This middleware is done. Continue processing the request."**

Example:

```js
app.use((req, res, next) => {
  console.log("Middleware 1");

  next();
});

app.use((req, res, next) => {
  console.log("Middleware 2");

  next();
});
```

Execution:

```text
Request
   ↓
Middleware 1
   ↓
next()
   ↓
Middleware 2
   ↓
next()
   ↓
Next matching layer
```

---

# 5. Middleware Can Terminate Request

Middleware does **not** always need to call `next()`.

Example:

```js
function authenticate(req, res, next) {

  if (!req.headers.authorization) {
    return res.status(401).json({
      message: "Unauthorized"
    });
  }

  next();
}
```

If authentication fails:

```text
Request
   ↓
Auth Middleware
   ↓
❌ Unauthorized
   ↓
Response
```

The request never reaches the controller.

---

# 6. Middleware Can Modify `req`

Example:

```js
app.use((req, res, next) => {

  req.user = {
    id: 123,
    name: "Avinash"
  };

  next();

});
```

Later:

```js
app.get("/profile", (req, res) => {
  console.log(req.user);
});
```

Mental model:

```text
Request
   ↓
Middleware
   ↓
Add req.user
   ↓
Controller
```

Middleware can therefore **enrich the request context**.

---

# 7. Middleware Can Modify `res`

Example:

```js
app.use((req, res, next) => {

  res.setHeader(
    "X-App-Version",
    "1.0"
  );

  next();

});
```

The request continues, but the response has been modified.

---

# 8. Middleware Order 🔥

Express executes middleware in the order it is registered.

```js
app.use(authenticate);

app.get("/profile", profileHandler);
```

Authentication runs before `/profile`.

But:

```js
app.get("/profile", profileHandler);

app.use(authenticate);
```

The route can handle the request before the authentication middleware gets a chance.

Therefore:

```text
Registration Order
       ↓
Execution Order
```

**Middleware order matters.**

---

# 9. Global Middleware

Example:

```js
app.use((req, res, next) => {

  console.log(req.method, req.url);

  next();

});
```

This middleware can apply broadly to matching requests.

Common global middleware:

```text
Logger
JSON Parser
CORS
Security Headers
Request ID
Tracing
```

---

# 10. Route-Specific Middleware

Middleware can be attached to a specific route.

```js
app.get(
  "/profile",
  authenticate,
  profileHandler
);
```

Flow:

```text
GET /profile
     ↓
authenticate
     ↓
profileHandler
     ↓
Response
```

Other public routes don't need to use that middleware.

---

# 11. Multiple Middleware

Multiple middleware can be chained:

```js
app.post(
  "/users",
  authenticate,
  validateUser,
  createUser
);
```

Execution:

```text
POST /users
     ↓
authenticate
     ↓
validateUser
     ↓
createUser
     ↓
Response
```

This promotes **separation of responsibilities**.

---

# 12. Error-Handling Middleware

Express has a special error-handling middleware signature:

```js
(err, req, res, next)
```

Example:

```js
app.use((err, req, res, next) => {

  console.error(err);

  res.status(500).json({
    message: "Something went wrong"
  });

});
```

An error can be forwarded with:

```js
next(error);
```

Flow:

```text
Request
   ↓
Middleware
   ↓
Controller
   ↓
Error
   ↓
next(error)
   ↓
Error Middleware
   ↓
Response
```

---

# 13. Middleware vs Controller

### Middleware

Handles **cross-cutting concerns**:

```text
Authentication
Authorization
Logging
Validation
Rate Limiting
Tracing
```

### Controller

Handles **endpoint-specific operations**:

```text
Create User
Get Product
Update Order
Delete Account
```

Mental model:

```text
Middleware
→ "Can / should this request proceed?"

Controller
→ "What should this endpoint actually do?"
```

---

# 14. Middleware vs Service

Production architecture:

```text
Request
   ↓
Middleware
   ↓
Controller
   ↓
Service
   ↓
Repository / Database
```

Example:

```text
POST /orders
      ↓
Auth Middleware
      ↓
Validation Middleware
      ↓
Order Controller
      ↓
Order Service
      ↓
PostgreSQL
```

---

# 15. Middleware Can Be Sync or Async

### Synchronous

```js
app.use((req, res, next) => {

  console.log("Hello");

  next();

});
```

### Asynchronous

```js
app.use(async (req, res, next) => {

  const user = await getUser();

  req.user = user;

  next();

});
```

The concept of middleware is independent of whether its internal work is sync or async.

---

# 16. Complete Express Request Lifecycle

```text
HTTP Request
     ↓
Node HTTP
     ↓
Express
     ↓
Global Middleware
     ↓
Authentication
     ↓
Validation
     ↓
Router
     ↓
Route Middleware
     ↓
Controller
     ↓
Service
     ↓
Database / External API
     ↓
Result
     ↓
Controller
     ↓
Response
     ↓
Node HTTP
     ↓
Client
```

---

# 17. Real-World Example

```js
app.use(logger);

app.use(express.json());

app.post(
  "/users",
  authenticate,
  validateUser,
  createUser
);
```

Execution:

```text
POST /users
     ↓
logger
     ↓
express.json()
     ↓
authenticate
     ↓
validateUser
     ↓
createUser
     ↓
Response
```

---

# 18. Core Mental Model

Think of Express as a **chain of functions**:

```text
Request
   ↓
[ Middleware ]
   ↓
[ Middleware ]
   ↓
[ Middleware ]
   ↓
[ Router ]
   ↓
[ Controller ]
   ↓
Response
```

At each stage:

```text
Continue?
   ↓
next()

OR

Stop?
   ↓
res.send()
res.json()
res.end()
```

---

# 🔥 FINAL T6 MENTAL MODEL

> **Express middleware is a sequential request-processing pipeline. Each middleware can inspect or modify the request/response, perform some logic, terminate the request, or call `next()` to pass control to the next matching layer.**

```text
                 REQUEST
                    ↓
              ┌──────────┐
              │  Logger  │
              └────┬─────┘
                   ↓
              ┌──────────┐
              │   Auth   │
              └────┬─────┘
                   ↓
              ┌──────────┐
              │ Validate │
              └────┬─────┘
                   ↓
              ┌──────────┐
              │  Router  │
              └────┬─────┘
                   ↓
              ┌──────────┐
              │Controller│
              └────┬─────┘
                   ↓
                RESPONSE
```

---

# 🎯 INTERVIEW ONE-LINER

> **"Express middleware forms a sequential request-processing pipeline where each middleware can perform cross-cutting logic, modify request/response state, terminate the request, or pass control to the next layer using `next()`."**

---

# MUST REMEMBER

```text
Middleware
→ Function in request pipeline

req
→ Incoming request

res
→ Outgoing response

next()
→ Continue to next matching layer

Middleware can:
→ Read request
→ Modify request
→ Modify response
→ Perform logic
→ End request
→ Call next()

Order matters:
→ Registration order = execution order

Global middleware:
→ Applies broadly

Route middleware:
→ Applies to specific routes

Error middleware:
→ (err, req, res, next)

Controller:
→ Endpoint-specific logic

Service:
→ Business logic
```

---

# 🔥 ULTIMATE ARCHITECTURE

```text
Client
  ↓
Network
  ↓
Node HTTP
  ↓
Express
  ↓
Middleware
  ↓
Router
  ↓
Controller
  ↓
Service
  ↓
Database
  ↓
Response
```

---------------------------------------------------------------------------------------------------

# DAY 2 — T7

# EXPRESS ROUTING & REST API DESIGN

---

## 1. What is Routing?

**Routing means mapping an incoming HTTP request to the appropriate handler based on the HTTP method and URL path.**

Example:

```js
app.get("/users", getUsers);
```

Mental model:

```text
GET /users
    ↓
Express Router
    ↓
getUsers()
```

---

# 2. Route = Method + Path + Handler

A route consists of:

```text
HTTP Method
     +
URL Path
     +
Handler
```

Example:

```js
app.get("/users", getUsers);
```

```text
GET
 ↓
/users
 ↓
getUsers
```

---

# 3. Common HTTP Methods

```js
app.get("/users", getUsers);

app.post("/users", createUser);

app.put("/users/:id", replaceUser);

app.patch("/users/:id", updateUser);

app.delete("/users/:id", deleteUser);
```

Mental model:

```text
HTTP Request
     ↓
Method + Path
     ↓
Router
     ↓
Matching Route
     ↓
Handler
```

---

# 4. Resource-Based Routing 🔥

REST APIs generally represent **resources**, not actions.

### ❌ Bad

```text
/getUsers
/createUser
/updateUser
/deleteUser
```

### ✅ Better

```text
/users
/users/:id
```

The URL represents the **resource**.

The HTTP method represents the **operation**.

```text
URL
→ What resource?

HTTP Method
→ What operation?
```

---

# 5. Collection vs Individual Resource

### Collection

```text
/users
```

Means:

> Collection of users.

### Individual resource

```text
/users/123
```

Means:

> User with ID 123.

Therefore:

```text
GET /users
→ Get users

GET /users/123
→ Get user 123
```

---

# 6. CRUD Mapping

```text
CREATE
POST /users

READ
GET /users
GET /users/:id

UPDATE
PUT /users/:id
PATCH /users/:id

DELETE
DELETE /users/:id
```

Quick table:

| Operation      | Method | Endpoint     |
| -------------- | ------ | ------------ |
| Create         | POST   | `/users`     |
| Read all       | GET    | `/users`     |
| Read one       | GET    | `/users/:id` |
| Replace        | PUT    | `/users/:id` |
| Partial update | PATCH  | `/users/:id` |
| Delete         | DELETE | `/users/:id` |

---

# 7. Route Parameters

Route parameters identify a specific resource.

```js
app.get("/users/:id", (req, res) => {
  console.log(req.params.id);
});
```

Request:

```text
GET /users/123
```

Then:

```js
req.params.id
```

→ `"123"`

Mental model:

```text
/users/:id
     ↓
Express Router
     ↓
req.params
```

---

# 8. Multiple Route Parameters

Example:

```js
app.get(
  "/users/:userId/orders/:orderId",
  handler
);
```

Request:

```text
/users/123/orders/456
```

Then:

```js
req.params
```

Conceptually:

```js
{
  userId: "123",
  orderId: "456"
}
```

---

# 9. Query Parameters

Query parameters usually control how a resource collection is retrieved.

Example:

```text
GET /users?page=2&limit=20
```

Access through:

```js
req.query
```

Mental model:

```text
/users?page=2&limit=20
        ↓
    req.query
```

Common uses:

```text
Filtering
Searching
Sorting
Pagination
```

---

# 10. Route Params vs Query Params 🔥

### Route parameter

Used to identify a specific resource:

```text
/users/123
```

```js
req.params.id
```

### Query parameter

Used to modify the retrieval:

```text
/users?page=2&limit=20
```

```js
req.query.page
req.query.limit
```

Mental model:

```text
/users/123?page=2
       │       │
       │       └── Query parameter
       │
       └── Route parameter
```

---

# 11. Express Router

Large applications shouldn't put every route in one file.

Express provides:

```js
express.Router()
```

Example:

```js
const router = express.Router();

router.get("/", getUsers);

router.post("/", createUser);

router.get("/:id", getUser);

router.patch("/:id", updateUser);

router.delete("/:id", deleteUser);

module.exports = router;
```

Then:

```js
app.use("/users", router);
```

Now the routes become:

```text
GET    /users
POST   /users
GET    /users/:id
PATCH  /users/:id
DELETE /users/:id
```

---

# 12. Why Use Routers?

Routers help organize APIs by domain/resource.

Instead of:

```text
app.js
 ├── users
 ├── orders
 ├── products
 ├── payments
 └── authentication
```

Use:

```text
routes/
├── user.routes.js
├── order.routes.js
├── product.routes.js
└── payment.routes.js
```

Mental model:

```text
Application
    ↓
Routers
    ├── User Router
    ├── Order Router
    ├── Product Router
    └── Payment Router
```

---

# 13. Route-Specific Middleware

Routes can have middleware:

```js
router.post(
  "/users",
  authenticate,
  validateUser,
  createUser
);
```

Flow:

```text
POST /users
     ↓
authenticate
     ↓
validateUser
     ↓
createUser
```

This connects directly with **T6 — Middleware**.

---

# 14. Controller Separation

Avoid putting all logic inside the route.

### ❌ Bad

```js
router.post("/users", async (req, res) => {

  // validation
  // authentication
  // business logic
  // database
  // response

});
```

### ✅ Better

```js
router.post(
  "/users",
  authenticate,
  validateUser,
  createUser
);
```

Architecture:

```text
Route
 ↓
Middleware
 ↓
Controller
 ↓
Service
 ↓
Repository / DB
```

---

# 15. RESTful URL Naming

Prefer nouns:

```text
/users
/products
/orders
/payments
```

Avoid action-based URLs:

```text
/getUsers
/createUser
/deleteUser
/updateUser
```

Why?

Because HTTP method already tells us the operation.

```text
/users
   ↓
Resource

POST
   ↓
Create
```

---

# 16. Nested Resources

When resources have relationships:

```text
/users/123/orders
```

Meaning:

> Orders belonging to user 123.

Another example:

```text
/orders/456/items
```

Meaning:

> Items belonging to order 456.

But avoid excessive nesting:

```text
/users/123/orders/456/items/789/reviews/10
```

Sometimes a direct resource is cleaner:

```text
/reviews/10
```

---

# 17. HTTP Status Codes

Routes should return appropriate status codes.

### Success

```text
200 OK
→ Successful request

201 Created
→ Resource successfully created

204 No Content
→ Successful operation with no response body
```

### Client errors

```text
400 Bad Request
→ Invalid request

401 Unauthorized
→ Authentication missing/invalid

403 Forbidden
→ Authenticated but not allowed

404 Not Found
→ Resource doesn't exist

409 Conflict
→ Request conflicts with current state
```

### Server error

```text
500 Internal Server Error
→ Unexpected server-side failure
```

---

# 18. Production Request Flow

Example:

```text
PATCH /users/123
```

Architecture:

```text
HTTP Request
     ↓
Node HTTP
     ↓
Express
     ↓
Global Middleware
     ↓
User Router
     ↓
Match PATCH /:id
     ↓
Authentication
     ↓
Validation
     ↓
Controller
     ↓
Service
     ↓
Database
     ↓
Response
```

---

# 19. REST vs Express

🔥 Very important interview distinction.

```text
REST
→ Architectural style

Express
→ Web framework
```

Express is one tool that can be used to build RESTful APIs.

Other technologies can also implement REST APIs:

```text
Node.js
Express
Fastify
NestJS
Spring Boot
Django
Go
.NET
```

---

# 20. REST vs HTTP

Another important distinction:

```text
HTTP
→ Communication protocol

REST
→ Architectural style

Express
→ Web framework
```

REST commonly uses HTTP, but REST itself is **not a protocol**.

---

# 🔥 T7 FINAL MENTAL MODEL

```text
                    HTTP REQUEST
                         ↓
                  Method + URL
                         ↓
                      Express
                         ↓
                      Router
                         ↓
                 Match the Route
                         ↓
                Middleware Chain
                         ↓
                    Controller
                         ↓
                     Service
                         ↓
                    Database
                         ↓
                    Response
```

---

# 🎯 T7 ONE-LINER

> **Routing is the process of mapping an HTTP method and URL path to the appropriate handler, while RESTful routing models URLs around resources and uses HTTP methods to represent operations on those resources.**

---

# 🔥 T7 FORMULA

```text
Route
=
HTTP Method
+
URL Path
+
Handler
```

```text
REST API
=
Resource-oriented URLs
+
HTTP Methods
+
Proper Status Codes
```

---

# MUST REMEMBER

```text
/users
→ Collection

/users/123
→ Specific resource

req.params
→ Route parameters

req.query
→ Query parameters

Router
→ Organizes routes

GET
→ Read

POST
→ Create

PUT
→ Replace

PATCH
→ Partial update

DELETE
→ Delete

REST
→ Architectural style

Express
→ Framework
```

---------------------------------------------------------------------------------------------------

# DAY 2 — T8

# REST API DESIGN

---

## 1. What is REST?

**REST = Representational State Transfer**

REST is an **architectural style** for designing network APIs.

It is:

```text
REST
→ Architectural style

HTTP
→ Communication protocol

Express
→ Web framework
```

REST commonly uses HTTP to communicate with backend resources.

---

# 2. What is a Resource?

A resource is a meaningful entity in the application.

Examples:

```text
User
Product
Order
Payment
Booking
Train
```

REST APIs generally represent resources using URLs.

```text
/users
/products
/orders
/payments
```

Mental model:

```text
URL
 ↓
Resource

HTTP Method
 ↓
Operation
```

---

# 3. Resource-Oriented API Design 🔥

### ❌ Action-based URLs

```text
/getUsers
/createUser
/updateUser
/deleteUser
```

### ✅ Resource-oriented URLs

```text
/users
/users/:id
```

Then HTTP methods describe the operation.

```text
GET    /users
POST   /users
PATCH  /users/:id
DELETE /users/:id
```

---

# 4. CRUD Mapping

```text
CREATE
POST /users

READ
GET /users
GET /users/:id

UPDATE
PUT /users/:id
PATCH /users/:id

DELETE
DELETE /users/:id
```

Quick table:

| Operation      | Method | Endpoint     |
| -------------- | ------ | ------------ |
| Create         | POST   | `/users`     |
| Read all       | GET    | `/users`     |
| Read one       | GET    | `/users/:id` |
| Replace        | PUT    | `/users/:id` |
| Partial update | PATCH  | `/users/:id` |
| Delete         | DELETE | `/users/:id` |

---

# 5. PUT vs PATCH 🔥

### PUT

Conceptually:

> Replace the resource representation.

```http
PUT /users/123
```

Think:

```text
Old Resource
     ↓
   Replace
     ↓
New Resource
```

### PATCH

Conceptually:

> Partially modify the resource.

```http
PATCH /users/123
```

Body:

```json
{
  "name": "Avinash"
}
```

Only the required field is changed.

Mental model:

```text
PUT
→ Replace

PATCH
→ Partial modification
```

---

# 6. GET

GET is generally used to retrieve resources.

```http
GET /users
```

or:

```http
GET /users/123
```

GET should generally not modify server state.

---

# 7. POST

POST is generally used to create/process something on the server.

```http
POST /users
```

Body:

```json
{
  "name": "Avinash"
}
```

Typical successful response:

```text
201 Created
```

---

# 8. DELETE

Example:

```http
DELETE /users/123
```

Meaning:

> Delete user 123.

Possible successful response:

```text
204 No Content
```

when there is no response body.

---

# 9. Route Parameters

Used to identify a specific resource.

```text
/users/123
```

Access through:

```js
req.params.id
```

Mental model:

```text
/users/:id
     ↓
Specific Resource
```

---

# 10. Query Parameters

Used to control how a collection is retrieved.

Example:

```text
/users?page=2&limit=20
```

Access through:

```js
req.query
```

Common use cases:

```text
Filtering
Searching
Sorting
Pagination
```

Mental model:

```text
/users?page=2&limit=20
        ↓
    req.query
```

---

# 11. Route Params vs Query Params

### Route Parameter

Identifies the resource:

```text
/users/123
```

```js
req.params.id
```

### Query Parameter

Controls retrieval:

```text
/users?page=2&limit=20
```

```js
req.query.page
req.query.limit
```

Mental model:

```text
/users/123?page=2
       │       │
       │       └── Query parameter
       │
       └── Route parameter
```

---

# 12. Filtering

Instead of:

```text
/getActiveUsers
```

Use:

```http
GET /users?status=active
```

The resource remains:

```text
/users
```

and the query parameter defines the filter.

---

# 13. Sorting

Example:

```http
GET /products?sort=price
```

or:

```http
GET /products?sort=-price
```

The exact convention is an API design choice.

The principle:

> Query parameters can control how a collection is returned.

---

# 14. Pagination 🔥

Never blindly return huge datasets.

Instead:

```http
GET /users?page=2&limit=20
```

For large production datasets, cursor-based pagination is often preferable:

```http
GET /users?limit=20&cursor=abc123
```

Mental model:

```text
Offset/Page
→ Give me page 2

Cursor
→ Continue after this position
```

---

# 15. HTTP Status Codes

### Success

```text
200 OK
→ Successful request

201 Created
→ Resource created

204 No Content
→ Successful request with no response body
```

### Client errors

```text
400 Bad Request
→ Invalid request

401 Unauthorized
→ Authentication missing/invalid

403 Forbidden
→ Authenticated but not allowed

404 Not Found
→ Resource doesn't exist

409 Conflict
→ Request conflicts with current state
```

### Server error

```text
500 Internal Server Error
→ Unexpected server-side failure
```

---

# 16. Response Design

A good API should have predictable responses.

Example:

```json
{
  "data": {
    "id": 123,
    "name": "Avinash"
  }
}
```

Error:

```json
{
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "User not found"
  }
}
```

The exact response format is a design choice.

**Consistency is the important part.**

---

# 17. Statelessness 🔥

REST emphasizes **stateless communication**.

Meaning:

> Every request should contain the information necessary for the server to understand and process it.

Example:

```http
GET /profile
Authorization: Bearer <token>
```

The server shouldn't need hidden state from a previous request just to understand this request.

---

# 18. Stateless ≠ Server Has No Memory

Very important distinction.

Stateless does **NOT** mean:

```text
Server has zero memory.
```

The server can still have:

```text
Database
Redis
Cache
Logs
Sessions
```

Stateless means:

> The server should not depend on stored client/request context from a previous request to understand the current request.

---

# 19. Idempotency 🔥

An operation is idempotent when repeating it has the same intended effect as performing it once.

Generally:

```text
GET
PUT
DELETE
```

are idempotent according to HTTP semantics.

POST is generally **not** idempotent.

Example:

```http
POST /orders
```

If sent twice:

```text
Request 1 → Order #101
Request 2 → Order #102
```

Potentially two orders are created.

---

# 20. Idempotency Key

For critical operations like payments/orders, retries can cause duplicate operations.

A client can send:

```http
Idempotency-Key: abc123
```

Server can recognize:

```text
abc123
   ↓
Already processed?
   ↓
YES → Return previous result
NO  → Process request
```

This is a production-level API design concept.

---

# 21. Nested Resources

For relationships:

```http
GET /users/123/orders
```

Means:

> Get orders belonging to user 123.

Another example:

```http
GET /orders/456/items
```

Means:

> Get items belonging to order 456.

Avoid excessive nesting:

```text
/users/123/orders/456/items/789/reviews/10
```

Sometimes:

```text
/reviews/10
```

is cleaner.

---

# 22. REST vs RESTful API

### REST

Architectural style.

### RESTful API

An API designed following REST principles.

```text
REST
 ↓
Principles

RESTful API
 ↓
Implementation following those principles
```

---

# 23. REST vs HTTP vs Express 🔥

Keep this hierarchy clear:

```text
HTTP
 ↓
Communication Protocol

REST
 ↓
Architectural Style

Express
 ↓
Web Framework

Your API
 ↓
Actual Implementation
```

---

# 24. Production REST API Architecture

Example:

```http
PATCH /users/123
```

Flow:

```text
Client
  ↓
HTTP
  ↓
Node HTTP
  ↓
Express
  ↓
Middleware
  ↓
Router
  ↓
Controller
  ↓
Service
  ↓
Database
  ↓
Response
```

---

# 🧠 T8 FINAL MENTAL MODEL

```text
                REST API

                  RESOURCE
                     ↓
                  /users
                     │
          ┌──────────┼──────────┐
          ↓          ↓          ↓
         GET        POST       ...
          ↓          ↓
         READ       CREATE


/users/:id
     ↓
Specific Resource

PUT
→ Replace

PATCH
→ Partial Update

DELETE
→ Delete

Query Parameters
→ Filter / Search / Sort / Pagination

Route Parameters
→ Identify Resource

Status Codes
→ Communicate Result

Stateless
→ Request carries required context

Idempotency
→ Repeating operation has same intended effect
```

---

# 🔥 T8 FORMULA

```text
REST API
=
Resource-oriented URLs
+
HTTP Methods
+
Proper Status Codes
+
Stateless Communication
+
Consistent API Design
```

---

# 🎯 INTERVIEW ONE-LINER

> **"REST is an architectural style for designing resource-oriented APIs. Resources are represented through URLs, while HTTP methods such as GET, POST, PUT, PATCH and DELETE describe operations on those resources. RESTful APIs typically use stateless communication, meaningful HTTP status codes, and consistent resource-oriented design."**

---

# MUST REMEMBER

```text
REST
→ Architectural style

Resource
→ User / Product / Order / Booking

/users
→ Collection

/users/123
→ Specific resource

req.params
→ Route parameters

req.query
→ Query parameters

GET
→ Read

POST
→ Create

PUT
→ Replace

PATCH
→ Partial update

DELETE
→ Delete

Stateless
→ No dependency on hidden client state between requests

Idempotency
→ Repeating operation has same intended effect

REST ≠ HTTP
REST ≠ Express
```

---------------------------------------------------------------------------------------------------

# DAY 2 — T10

# API SECURITY & PRODUCTION BEST PRACTICES

---

## 1. Authentication vs Authorization

### Authentication

> **Who are you?**

```text
Client
  ↓
Credentials / Token
  ↓
Server
  ↓
Identity verified
```

Example:

```text
Is this user actually Avinash?
```

### Authorization

> **What are you allowed to do?**

```text
Authenticated User
       ↓
     Role
       ↓
Permission check
```

Example:

```text
Can Avinash delete this user?
```

### Mental Model

```text
Authentication
→ WHO are you?

Authorization
→ WHAT can you do?
```

---

# 2. Never Trust Client Input 🔥

Everything coming from the client should be treated as **untrusted input**.

Example:

```json
{
  "role": "admin"
}
```

Don't blindly trust:

```text
Client says → "I'm admin"
```

Server should determine the user's permissions.

```text
Client
  ↓
Untrusted Input
  ↓
Validation
  ↓
Authentication
  ↓
Authorization
  ↓
Business Logic
```

---

# 3. Input Validation

Validate incoming data before processing it.

Check:

```text
Required fields
Data types
Length
Format
Allowed values
Ranges
```

Example:

```text
email
→ Valid email format

age
→ Number

role
→ Allowed enum

limit
→ Positive number + maximum limit
```

Example:

```http
GET /posts?limit=999999999
```

Don't allow unlimited resource consumption.

```js
const limit = Math.min(
  Number(req.query.limit) || 10,
  100
);
```

Mental model:

```text
Client Input
     ↓
Validate
     ↓
Normalize
     ↓
Process
```

---

# 4. SQL Injection 🔥

Never concatenate user input directly into SQL.

### ❌ Bad

```js
const query = `
  SELECT *
  FROM users
  WHERE email = '${email}'
`;
```

User input becomes part of the SQL statement.

### ✅ Good

Use parameterized queries:

```js
const query = `
  SELECT *
  FROM users
  WHERE email = $1
`;

await db.query(query, [email]);
```

Mental model:

```text
User Input
    ↓
Parameter
    ↓
Database
```

The database treats the input as **data**, not SQL code.

---

# 5. Authentication Token

A common API authentication flow:

```text
Client
  ↓
Login
  ↓
Server validates credentials
  ↓
Access Token
  ↓
Client
```

Subsequent requests:

```http
Authorization: Bearer <token>
```

Server:

```text
Token
 ↓
Verify
 ↓
Identify User
 ↓
Authorization
 ↓
Process Request
```

---

# 6. Password Security

Never store plaintext passwords.

### ❌ Bad

```text
password = "mypassword123"
```

### ✅ Good

Store a secure password hash using a password-hashing algorithm such as:

```text
Argon2
bcrypt
```

Flow:

```text
Registration

Password
   ↓
Password Hash
   ↓
Database
```

Login:

```text
Password
   ↓
Verify against stored hash
   ↓
Valid?
```

---

# 7. HTTPS 🔐

Production APIs should use:

```text
HTTPS
```

HTTPS uses TLS to protect data in transit.

```text
Client
   ↓
🔐 Encrypted connection
   ↓
Server
```

Protects sensitive information such as:

```text
Passwords
Tokens
Personal Data
Payment Data
```

---

# 8. Rate Limiting

Rate limiting restricts how many requests a client can make within a period.

Example:

```text
POST /login
```

Attacker:

```text
100,000 requests
```

Rate limiter:

```text
Request
   ↓
Rate Limiter
   ↓
Allowed?
 ┌──┴──┐
YES    NO
 ↓      ↓
API    429
```

Response:

```http
429 Too Many Requests
```

Useful for:

```text
Brute-force protection
API abuse
Resource protection
Traffic spikes
```

---

# 9. CORS

**CORS = Cross-Origin Resource Sharing**

It controls which browser origins can make cross-origin requests to your API.

Example:

```text
Frontend
https://myapp.com

Backend
https://api.myapp.com
```

Backend can configure allowed origins.

Important:

> CORS is primarily a **browser security mechanism**, not an authentication mechanism.

---

# 10. Security Headers

Security-related HTTP headers can reduce certain browser-side risks.

Common examples:

```text
Content-Security-Policy
X-Content-Type-Options
Strict-Transport-Security
```

In Express, libraries such as Helmet can help configure common security headers.

---

# 11. Don't Expose Internal Errors 🚨

### ❌ Bad

```json
{
  "error": "Postgres connection refused at 10.0.2.15:5432"
}
```

This exposes infrastructure details.

### ✅ Better

```json
{
  "success": false,
  "message": "Internal Server Error"
}
```

Detailed information should go to:

```text
Application Logs
Monitoring
Error Tracking
```

Mental model:

```text
                 Error
                   ↓
          ┌────────┴────────┐
          ↓                 ↓
       Server             Client
          ↓                 ↓
Detailed Logs          Safe Message
```

---

# 12. Don't Expose Sensitive Data

Don't return unnecessary database fields.

### ❌ Bad

```json
{
  "id": 123,
  "name": "Avinash",
  "passwordHash": "...",
  "refreshToken": "..."
}
```

### ✅ Better

```json
{
  "id": 123,
  "name": "Avinash"
}
```

Principle:

> **Return only the data the client actually needs.**

---

# 13. API Security Layers

Production API security is not one feature.

It's a collection of layers:

```text
HTTPS
  ↓
Rate Limiting
  ↓
Authentication
  ↓
Authorization
  ↓
Input Validation
  ↓
Parameterized Queries
  ↓
Secure Response
  ↓
Logging & Monitoring
```

This is **defense in depth**.

---

# 14. Complete Production Request Flow 🔥

```text
                         CLIENT
                            ↓
                          HTTPS
                            ↓
                     Rate Limiter
                            ↓
                       Express
                            ↓
                       Middleware
                            ↓
                    Authentication
                            ↓
                    Authorization
                            ↓
                       Validation
                            ↓
                         Router
                            ↓
                       Controller
                            ↓
                         Service
                            ↓
                    Repository / ORM
                            ↓
                       PostgreSQL
                            ↓
                    Safe Response
                            ↓
                          CLIENT
```

If something fails:

```text
Error
  ↓
Central Error Handler
  ↓
Log Internally
  ↓
Safe Error Response
```

---

# 🧠 T10 FINAL MENTAL MODEL

```text
                    API SECURITY

                        HTTPS
                          ↓
                   Rate Limiting
                          ↓
                  Authentication
                          ↓
                  Authorization
                          ↓
                     Validation
                          ↓
                  Business Logic
                          ↓
               Parameterized Queries
                          ↓
                       Database
                          ↓
                    Safe Response
```

Throughout the system:

```text
Logging
Monitoring
Error Handling
Security Headers
CORS
```

---

# 🎯 INTERVIEW ONE-LINER

> **"For production APIs, I focus on authentication and authorization, strict input validation, parameterized database queries, HTTPS, rate limiting, secure credential handling, controlled CORS and security headers, and preventing sensitive information leakage through responses or errors."**

---

# 🔥 MUST REMEMBER

```text
Authentication
→ WHO are you?

Authorization
→ WHAT can you do?

Validation
→ Is the input valid?

Parameterized Query
→ Prevent SQL injection

HTTPS
→ Encrypt data in transit

Rate Limiting
→ Control request frequency

CORS
→ Browser cross-origin control

Security Headers
→ Additional browser security protections

Safe Errors
→ Don't expose internal implementation

Password
→ Hash, never plaintext

API Response
→ Return only required data
```

---

# 🚀 DAY 2 FINAL FORMULA

```text
Node.js
   ↓
Express
   ↓
Middleware
   ↓
REST Routing
   ↓
Validation
   ↓
Authentication
   ↓
Authorization
   ↓
Controller
   ↓
Service
   ↓
Database
   ↓
Error Handling
   ↓
Secure Response
```

**T1–T10 = Day 2 complete. 🔒**

---------------------------------------------------------------------------------------------------

# Backend Fundamentals — T6 & T7 Notes

## T6 — Graceful Shutdown

### What is Graceful Shutdown?

Graceful shutdown means:

> **Application ko abruptly kill karne ke bajay, existing work complete karne ka chance dena and resources properly close karke exit karna.**

Typical trigger:

```text
SIGTERM
```

### Bad Shutdown

```text
SIGTERM
   ↓
process.exit()
   ↓
Active requests terminated ❌
DB/Redis connections abruptly closed ❌
```

### Graceful Shutdown

```text
SIGTERM
   ↓
Stop accepting new requests
   ↓
Allow in-flight requests to finish
   ↓
Close DB connections
   ↓
Close Redis / queues / other resources
   ↓
Exit process
```

### Why is it important?

Especially in:

* Docker
* Kubernetes
* Rolling deployments
* Auto-scaling
* Server replacement

Without graceful shutdown, deployment ke time active users ke requests fail ho sakte hain.

### Important Mental Model

```text
                SIGTERM
                   ↓
        Stop accepting traffic
                   ↓
       Finish active requests
                   ↓
          Close resources
                   ↓
                 EXIT
```

### Interview Answer

> "On SIGTERM, the application should stop accepting new traffic, allow in-flight requests to complete within a bounded shutdown period, close resources such as database and Redis connections, and then terminate."

---

# T7 — Final Backend Fundamentals Challenge

T7 is not a new concept.

It is a **production incident that combines all the fundamentals we learned.**

## Scenario

Architecture:

```text
Client
  ↓
Node.js API
  ↓
PostgreSQL
```

Users report:

> "The API is extremely slow."

Metrics:

```text
RPS          → Normal
CPU          → 40%
Memory       → 55%
DB CPU       → 90%
p95 latency  → 4 seconds
Error rate   → 2%
```

Additionally:

```text
POST /reports
```

performs CPU-intensive JavaScript.

Authentication uses:

```text
HttpOnly JWT Cookie
```

---

# Investigation Strategy

## 1. Check Node.js

Don't immediately assume Node is the problem.

Check:

```text
CPU
Memory
Event-loop lag
GC
Request latency
Active connections
```

Important distinction:

```text
CPU high
   ↓
Possible CPU-bound JavaScript

Event-loop lag high
   ↓
Possible blocking operation

Memory high
   ↓
Possible memory leak / excessive allocations
```

---

# 2. Check Database

DB CPU:

```text
90%
```

This is already a strong signal.

Don't blindly add Node instances.

Why?

```text
More Node instances
       ↓
More incoming requests
       ↓
More DB queries
       ↓
DB gets even more overloaded
       ↓
💀
```

First investigate:

```text
Query latency
Slow queries
Connection pool
Indexes
Query plans
DB CPU
```

---

# 3. CPU-Heavy `/reports`

Problem:

```text
POST /reports
      ↓
CPU-heavy JavaScript
      ↓
Node main thread
      ↓
Event loop blocked
```

This can slow down unrelated endpoints:

```text
GET /users
GET /orders
GET /products
```

### Possible solution

Move CPU-intensive work away from the main Node.js thread.

Options:

```text
Worker Threads
```

or for long-running/report-generation workloads:

```text
API
 ↓
Create Job
 ↓
Queue
 ↓
Background Worker
 ↓
Generate Report
 ↓
Store Result
 ↓
Client retrieves result
```

### Important

`async/await` alone does **not** make CPU-heavy JavaScript non-blocking.

---

# 4. Authentication with HttpOnly Cookie

Login:

```text
POST /login
      ↓
Validate credentials
      ↓
Generate JWT
      ↓
Set HttpOnly Cookie
```

Later:

```text
GET /profile
      ↓
Browser automatically sends cookie
      ↓
Authentication Middleware
      ↓
Read JWT
      ↓
Verify JWT
      ↓
Attach user identity
      ↓
Controller
```

Mental model:

```text
Browser
   ↓
HttpOnly Cookie
   ↓
Request
   ↓
Auth Middleware
   ↓
JWT Verification
   ↓
Authorization
   ↓
Controller
```

### `withCredentials`

For cross-origin credentialed requests:

```js
fetch(url, {
  credentials: "include"
});
```

For same-origin requests, the browser normally handles cookies without needing this option.

For cross-origin cookies, the server must also configure CORS appropriately.

---

# 5. Login Security

For:

```text
POST /login
```

Protect against brute-force attacks using:

```text
Rate limiting
+
Account protection
+
Password hashing
+
Input validation
```

Example:

```text
Too many attempts
       ↓
429 Too Many Requests
```

Passwords should be stored using a password hashing algorithm such as:

```text
bcrypt
Argon2
```

Never store plain-text passwords.

---

# 6. Downstream Failure

If PostgreSQL or another dependency becomes slow:

```text
Node
 ↓
Database
 ↓
Slow response
```

Don't wait forever.

Use:

```text
Timeout
   ↓
Limited Retry
   ↓
Exponential Backoff
   ↓
Jitter
   ↓
Circuit Breaker
```

### Retry carefully

Don't retry every error.

```text
Transient failure
→ potentially retry

Invalid request
→ don't retry

Authentication failure
→ don't blindly retry
```

For operations where retrying could duplicate a business action, use an idempotency mechanism where appropriate.

---

# 7. Observability

When debugging production:

```text
Logs
Metrics
Traces
```

### Logs

Tell:

```text
What happened?
```

### Metrics

Tell:

```text
How much?
How often?
```

Examples:

```text
RPS
Error rate
CPU
Memory
p95
p99
Event-loop lag
```

### Tracing

Tells:

```text
Where did the time go?
```

Example:

```text
Request
 ↓
Order Service   50ms
 ↓
PostgreSQL     3500ms  ← Problem
 ↓
Response
```

---

# 8. Production Incident Mental Model

```text
                    Slow API
                       ↓
              ┌────────┴────────┐
              ↓                 ↓
          Node.js             DB
              ↓                 ↓
       CPU / Memory       CPU / Queries
       Event Loop         Connections
              ↓                 ↓
              └────────┬────────┘
                       ↓
                  Find Root Cause
                       ↓
                  Fix Bottleneck
```

---

# 🔥 Final Backend Fundamentals Mental Model

```text
Client
  ↓
HTTP / HTTPS
  ↓
CORS / Security
  ↓
Rate Limiting
  ↓
Validation
  ↓
Authentication
  ↓
Authorization
  ↓
Controller
  ↓
Service
  ↓
Database / External Services
  ↓
Response
```

Underneath the application:

```text
Node.js
├── V8
├── Call Stack
├── Event Loop
├── libuv
└── Thread Pool
```

Production reliability:

```text
Timeout
Retry
Backoff
Jitter
Circuit Breaker
Idempotency
```

Production visibility:

```text
Logs
Metrics
Traces
```

Production lifecycle:

```text
Start
 ↓
Serve traffic
 ↓
SIGTERM
 ↓
Graceful Shutdown
 ↓
Exit
```

# 🔒 Backend Fundamentals Status

```text
Backend Fundamentals
        ↓
       DONE ✅
```

The next dedicated deep-dive block can now be:

```text
PostgreSQL / Database Engineering
```

with a separate 7-day curriculum.

---------------------------------------------------------------------------------------------------

# Node.js Architecture — V8, Node APIs & libuv

## 1. What is Node.js?

**Node.js is a JavaScript runtime that allows JavaScript to run outside the browser.**

Node.js is built around:

1. **V8** → Executes JavaScript
2. **Node.js APIs** → Provides system/server capabilities
3. **libuv** → Provides asynchronous I/O infrastructure

---

# 2. High-Level Node.js Architecture

```text
                    YOUR NODE.JS APP
                           │
                           ▼
                  ┌─────────────────┐
                  │       V8        │
                  │ Execute JS      │
                  │                 │
                  │ Call Stack      │
                  │ Heap            │
                  │ Garbage Collector│
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │   Node.js APIs  │
                  │                 │
                  │ fs              │
                  │ http            │
                  │ net             │
                  │ crypto          │
                  │ timers          │
                  │ process         │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │      libuv      │
                  │                 │
                  │ Event Loop      │
                  │ Thread Pool     │
                  │ Async I/O       │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ Operating System│
                  │                 │
                  │ Networking      │
                  │ Filesystem      │
                  │ Processes       │
                  │ etc.            │
                  └─────────────────┘
```

---

# 3. V8

V8 is Google's JavaScript engine.

### Responsibility

V8's primary responsibility is:

> **Execute JavaScript code.**

Example:

```js
const x = 10;
const y = 20;

console.log(x + y);
```

Conceptually:

```text
JavaScript
    ↓
V8
    ↓
Machine Code
    ↓
CPU
```

### Important V8 components

```text
V8
├── Call Stack
├── Heap
└── Garbage Collector
```

### V8 does NOT directly provide:

* File system access
* HTTP server
* TCP networking
* Database connections
* OS APIs

These capabilities come from Node.js.

---

# 4. Node.js APIs

Node.js provides APIs that allow JavaScript to interact with system-level functionality.

Examples:

```js
fs.readFile()
http.createServer()
net.createServer()
crypto.randomBytes()
setTimeout()
process.env
```

Think:

```text
JavaScript
    ↓
Node.js API
    ↓
System-level operation
```

Examples:

```text
fs      → Filesystem
http    → HTTP networking
net     → TCP/Networking
crypto  → Cryptographic operations
timers  → Timers
process → Current Node.js process
```

---

# 5. libuv

**libuv is a cross-platform asynchronous I/O library used by Node.js.**

Its main purpose is to provide the infrastructure required for asynchronous operations.

Important parts:

```text
libuv
│
├── Event Loop
│
├── Thread Pool
│
└── OS-level async I/O integration
```

### Main idea

> **libuv allows Node.js to perform asynchronous I/O without blocking the main JavaScript thread.**

---

# 6. Event Loop

The Event Loop coordinates asynchronous operations.

It does NOT mean:

> "Event Loop performs all the I/O."

Instead:

> **Event Loop coordinates async operations and executes callbacks when their associated work is ready.**

Conceptually:

```text
JavaScript
    ↓
Node API
    ↓
libuv
    ↓
Async operation
    ↓
Operation completes
    ↓
Event Loop
    ↓
JavaScript callback
```

Detailed Event Loop phases will be studied separately.

---

# 7. Thread Pool

libuv has a thread pool used for certain operations that would otherwise block the main JavaScript thread.

Common examples include:

* Filesystem operations
* Certain DNS operations
* Other libuv work

Example:

```js
fs.readFile("data.txt", callback);
```

Conceptually:

```text
JavaScript
    ↓
Node fs API
    ↓
libuv
    ↓
Thread Pool
    ↓
Filesystem operation
```

Meanwhile:

```text
Main JavaScript Thread
        ↓
continues executing other work
```

When the operation finishes:

```text
Thread Pool
    ↓
libuv
    ↓
Event Loop
    ↓
JavaScript callback
```

---

# 8. Important: Sync vs Async File I/O

## Asynchronous

```js
fs.readFile("data.txt", callback);
```

Conceptually:

```text
Main JS Thread
      ↓
Node fs API
      ↓
libuv
      ↓
Thread Pool
      ↓
Filesystem
```

The main JavaScript thread does not wait for the file operation.

---

## Synchronous

```js
fs.readFileSync("data.txt");
```

Conceptually:

```text
Main JS Thread
      ↓
Filesystem operation
      ↓
WAIT / BLOCK
      ↓
Continue execution
```

The synchronous API blocks the JavaScript thread.

### Important

```text
Async File I/O
→ libuv Thread Pool

Sync File I/O
→ Blocks the calling JS thread
```

---

# 9. I/O — Important Definition

**I/O = Input / Output**

I/O is NOT only networking.

Two important examples:

```text
I/O
│
├── File I/O
│   ├── Read file
│   └── Write file
│
└── Network I/O
    ├── Receive data
    └── Send data
```

Therefore:

> **Network I/O and File I/O are both types of I/O.**

---

# 10. Network I/O

Network operations are generally handled using OS-level asynchronous networking mechanisms.

Conceptually:

```text
Node
 ↓
Node Networking API
 ↓
libuv
 ↓
OS Networking
 ↓
Network / Socket
```

Different operating systems have different mechanisms.

```text
Linux   → epoll
macOS   → kqueue
Windows → IOCP
```

libuv abstracts these platform-specific mechanisms so Node.js can provide a consistent API.

### Important

You don't need to understand `epoll`, `kqueue`, or `IOCP` in detail initially.

Just remember:

> **libuv integrates Node.js with platform-specific OS asynchronous networking mechanisms.**

---

# 11. File I/O vs Network I/O

This distinction is important.

### Network I/O

```text
Node
 ↓
libuv
 ↓
OS async networking
 ↓
Network
```

### File I/O

```text
Node
 ↓
libuv
 ↓
Thread Pool
 ↓
OS Filesystem
 ↓
Disk
```

Both are:

> **I/O operations**

Both can be exposed asynchronously to JavaScript.

But their underlying implementation can be different.

---

# 12. OS Work vs OS Async I/O

### OS Work

Broad term.

The operating system handles many types of work:

```text
OS
├── Filesystem
├── Networking
├── Processes
├── Memory
├── Hardware
└── etc.
```

### OS Async I/O

Specifically refers to asynchronous Input/Output handled with OS-level mechanisms.

Examples:

```text
Network I/O
File I/O
```

Therefore:

> **OS async I/O is a subset of OS-level work.**

---

# 13. Node.js Process

When you execute:

```bash
node app.js
```

the operating system creates a process.

Conceptually:

```text
Operating System
       ↓
Node.js Process
       │
       ├── V8
       ├── Node.js APIs
       ├── libuv
       └── Memory
```

A Node.js process contains the runtime required to execute the application.

---

# 14. Node.js Process & Threads

A Node.js process is NOT literally only one thread.

Conceptually:

```text
Node.js Process
│
├── Main JavaScript Thread
│      │
│      ├── V8
│      └── Event Loop
│
├── libuv Thread Pool
│      ├── Worker
│      ├── Worker
│      ├── Worker
│      └── Worker
│
└── Other runtime/system threads
```

The key point:

> **JavaScript execution primarily happens on the main JavaScript thread.**

Additional threads can be used internally for specific work.

---

# 15. Complete Mental Model

```text
                         NODE.JS
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
          ▼                 ▼                 ▼
         V8            Node.js APIs         libuv
          │                 │                 │
          │          ┌──────┴──────┐     ┌────┴─────┐
          │          │             │     │          │
     Execute JS      fs           http  Event Loop  Thread Pool
          │          net           etc.     │          │
          │                               │          │
          │                               ▼          ▼
          │                           OS Async     File /
          │                              I/O        DNS etc.
          │                               │
          └───────────────────────────────┴──────────────┐
                                                          ▼
                                                   Operating System
                                                          │
                                               ┌──────────┴──────────┐
                                               │                     │
                                          Networking             Filesystem
                                               │                     │
                                            Network                 Disk
```

---

# 16. One Complete Example

Code:

```js
fs.readFile("users.json", "utf8", (err, data) => {
    console.log(data);
});
```

High-level flow:

```text
JavaScript
    ↓
V8 executes fs.readFile()
    ↓
Node.js fs API
    ↓
libuv
    ↓
Thread Pool
    ↓
Operating System
    ↓
Filesystem / Disk
    ↓
File operation completes
    ↓
libuv
    ↓
Event Loop
    ↓
JavaScript callback
    ↓
V8 executes callback
```

---

# 17. Another Example — Network

Code:

```js
http.get("https://example.com", callback);
```

High-level flow:

```text
JavaScript
    ↓
V8
    ↓
Node HTTP API
    ↓
libuv
    ↓
OS Networking
    ↓
Network
    ↓
Response arrives
    ↓
libuv / Event Loop
    ↓
JavaScript callback
```

---

# 18. Golden Rules

### Rule 1

> **V8 executes JavaScript.**

### Rule 2

> **Node.js APIs expose system functionality to JavaScript.**

### Rule 3

> **libuv provides asynchronous I/O infrastructure.**

### Rule 4

> **Event Loop coordinates asynchronous operations and callbacks.**

### Rule 5

> **libuv Thread Pool handles certain operations outside the main JavaScript thread.**

### Rule 6

> **Network I/O and File I/O are both I/O.**

### Rule 7

> **Network I/O can use OS-level asynchronous networking mechanisms.**

### Rule 8

> **Async filesystem operations commonly use the libuv Thread Pool.**

### Rule 9

> **Synchronous filesystem operations block the calling JavaScript thread.**

### Rule 10

> **Node.js is not literally single-threaded; JavaScript execution is primarily handled by one main thread, while the runtime can use additional threads.**

---

# 19. One-Line Architecture

If you need to remember only one diagram:

```text
                 Node.js
                    │
        ┌───────────┼───────────┐
        │           │           │
       V8      Node.js APIs   libuv
        │           │           │
   Execute JS    fs/http    Event Loop
                              │
                         ┌────┴────┐
                         │         │
                    OS Async    Thread Pool
                       I/O          │
                         │       File/DNS
                         │
                         ▼
                    Operating System
                         │
                  ┌──────┴──────┐
                  │             │
               Network       Filesystem
```

## Core mental model

**V8 = JavaScript execution**

**Node APIs = system capabilities**

**libuv = asynchronous infrastructure**

**Event Loop = coordinates async work**

**Thread Pool = handles certain blocking operations away from JS thread**

**OS = ultimately provides the low-level system capabilities**


---------------------------------------------------------------------------------------------------



---------------------------------------------------------------------------------------------------

