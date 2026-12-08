
# TypeScript — Complete Revision Notes

> **Goal:** TypeScript fundamentals → Advanced practical TypeScript
> **Focus:** React / Node.js / Full Stack / LLD / Interviews

---

# 1. What is TypeScript?

TypeScript is a **superset of JavaScript** that adds a static type system.

```text
TypeScript
    ↓
Type Checking
    ↓
JavaScript
    ↓
Runtime
```

TypeScript types are primarily checked at **compile time** and are generally erased from the emitted JavaScript.

### Example

```ts
function add(a: number, b: number): number {
  return a + b;
}

add(10, 20); // ✅
add("10", 20); // ❌
```

JavaScript itself would allow the second call, but TypeScript catches the problem before runtime.

---

# 2. Basic Types

## string

```ts
let name: string = "Avinash";
```

## number

```ts
let age: number = 27;
```

## boolean

```ts
let isActive: boolean = true;
```

## null

```ts
let value: null = null;
```

## undefined

```ts
let data: undefined = undefined;
```

---

# 3. `any`

`any` effectively disables TypeScript's type checking for that value.

```ts
let value: any = "Avinash";

value = 100;
value = true;
value.foo.bar;
```

Everything is allowed.

### Mental model

```text
any
 ↓
"Trust me bro, don't check."
```

### Avoid unnecessary `any`

Prefer:

```ts
unknown
```

when the type genuinely isn't known.

---

# 4. `unknown`

`unknown` means:

> The type exists, but we don't know what it is yet.

```ts
let value: unknown = "Avinash";
```

You cannot directly do:

```ts
value.toUpperCase(); // ❌
```

First narrow it:

```ts
if (typeof value === "string") {
  value.toUpperCase(); // ✅
}
```

### Difference

```text
any
→ do anything

unknown
→ first prove/check the type
```

---

# 5. `void`

Usually used for functions that don't return a meaningful value.

```ts
function logMessage(message: string): void {
  console.log(message);
}
```

The function completes normally but has no useful return value.

---

# 6. `never`

`never` means:

> This function cannot complete normally and return a value.

### Throwing error

```ts
function fail(message: string): never {
  throw new Error(message);
}
```

### Infinite loop

```ts
function runForever(): never {
  while (true) {}
}
```

Important:

`never` does **not** mean the stack frame can never disappear.

If the function throws, runtime execution can unwind the stack.

### Mental model

```text
void
→ normal completion, no useful value

never
→ normal return is impossible
```

---

# 7. Type Inference

TypeScript can automatically infer types.

```ts
let name = "Avinash";
```

TypeScript understands:

```text
name → string
```

You don't always need:

```ts
let name: string = "Avinash";
```

Inference is usually preferred when TypeScript can determine the type clearly.

---

# 8. Arrays

## String array

```ts
const names: string[] = ["Avi", "Rahul"];
```

## Number array

```ts
const numbers: number[] = [10, 20, 30];
```

## Generic array syntax

```ts
const numbers: Array<number> = [10, 20, 30];
```

## Union array

```ts
const values: (string | number)[] = [
  "Avinash",
  27,
  "Mumbai"
];
```

Each element can independently be either `string` or `number`.

---

# 9. Tuples

Tuple = fixed positions with fixed types.

```ts
type Product = [string, number, boolean];
```

Example:

```ts
const product: Product = [
  "iPhone",
  99999,
  true
];
```

Meaning:

```text
index 0 → string
index 1 → number
index 2 → boolean
```

This:

```ts
[string | number]
```

is a **one-element tuple** whose single element can be string OR number.

---

# 10. Objects

```ts
type User = {
  name: string;
  age: number;
  isActive: boolean;
};
```

Usage:

```ts
const user: User = {
  name: "Avinash",
  age: 27,
  isActive: true
};
```

---

# 11. Optional Properties

Use `?`.

```ts
type User = {
  name: string;
  age: number;
  email?: string;
};
```

Now email can be missing:

```ts
const user: User = {
  name: "Avinash",
  age: 27
};
```

Conceptually:

```text
email?: string
→ email may be absent
```

---

# 12. `readonly`

```ts
type User = {
  readonly id: number;
  name: string;
};
```

```ts
const user: User = {
  id: 1,
  name: "Avinash"
};

user.name = "Avi"; // ✅
user.id = 2;       // ❌
```

`readonly` prevents modification **through that property at compile time**.

It is not deep runtime immutability.

---

# 13. `const` vs `readonly`

### `const`

Controls the variable binding:

```ts
const user = {
  name: "Avinash"
};

user.name = "Avi"; // ✅
```

You cannot reassign:

```ts
user = {}; // ❌
```

### `readonly`

Controls property modification:

```ts
type User = {
  readonly name: string;
};
```

### Mental model

```text
const
→ variable/reference cannot be reassigned

readonly
→ property cannot be changed through that property
```

---

# 14. Functions

## Parameter Types

```ts
function add(a: number, b: number) {
  return a + b;
}
```

## Return Type

```ts
function add(a: number, b: number): number {
  return a + b;
}
```

Return types can often be inferred.

---

# 15. Optional Parameters

```ts
function greet(
  firstName: string,
  lastName?: string
) {
  console.log(firstName, lastName);
}
```

Valid:

```ts
greet("Avinash");
greet("Avinash", "Patil");
```

---

# 16. Default Parameters

```ts
function greet(
  name: string,
  greeting = "Hello"
) {
  console.log(greeting, name);
}
```

```ts
greet("Avinash");
greet("Avinash", "Hi");
```

---

# 17. Function Types

A function itself can have a type.

```ts
let operation: (
  a: number,
  b: number
) => number;
```

Now:

```ts
operation = (a, b) => a + b;
```

This means:

```text
takes two numbers
        ↓
returns a number
```

---

# 18. Callback Functions

```ts
function calculate(
  a: number,
  b: number,
  operation: (x: number, y: number) => number
): number {
  return operation(a, b);
}
```

Usage:

```ts
calculate(10, 20, (x, y) => x + y);
```

Here `operation` is a callback.

---

# 19. `type`

`type` can define many kinds of types.

```ts
type User = {
  name: string;
  age: number;
};
```

But it can also define unions:

```ts
type ID = string | number;
```

Tuples:

```ts
type Coordinates = [number, number];
```

Intersections:

```ts
type Admin = User & {
  permissions: string[];
};
```

---

# 20. `interface`

Interfaces are mainly used to define object/class contracts.

```ts
interface User {
  name: string;
  age: number;
}
```

Usage:

```ts
const user: User = {
  name: "Avinash",
  age: 27
};
```

---

# 21. `type` vs `interface`

Both can describe object shapes:

```ts
type User = {
  name: string;
};

interface User {
  name: string;
}
```

But they aren't identical.

### Type

Can represent:

```ts
type ID = string | number;
```

```ts
type User = {
  name: string;
};
```

```ts
type Admin = User & {
  permissions: string[];
};
```

### Interface

Supports `extends`:

```ts
interface User {
  name: string;
}

interface Admin extends User {
  permissions: string[];
}
```

Interfaces also support declaration merging:

```ts
interface User {
  name: string;
}

interface User {
  age: number;
}
```

Result:

```ts
interface User {
  name: string;
  age: number;
}
```

### Practical rule

```text
type
→ more flexible type composition

interface
→ excellent for object/class contracts
```

Don't treat one as universally "better."

---

# 22. Classes

A class is a blueprint for objects.

```ts
class User {
  name: string;
  age: number;

  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }

  introduce() {
    console.log(`Hi, I am ${this.name}`);
  }
}
```

Create object:

```ts
const user = new User("Avinash", 27);
```

Here:

```text
User
→ class

user
→ instance/object
```

---

# 23. `this`

`this` refers to the current object instance when used in a normal class method/constructor context.

```ts
class User {
  constructor(public name: string) {}

  greet() {
    console.log(this.name);
  }
}
```

If:

```ts
const user = new User("Avinash");
```

then inside `greet()`:

```text
this
↓
user
```

---

# 24. Access Modifiers

## public

Default.

```ts
class User {
  public name: string;
}
```

Accessible outside.

```ts
user.name;
```

---

## private

Only accessible inside the class.

```ts
class BankAccount {
  private balance = 0;

  deposit(amount: number) {
    this.balance += amount;
  }
}
```

Outside:

```ts
account.balance; // ❌
```

---

## protected

Accessible inside the class and child classes.

```ts
class Animal {
  protected name: string;

  constructor(name: string) {
    this.name = name;
  }
}

class Dog extends Animal {
  bark() {
    console.log(this.name); // ✅
  }
}
```

Outside:

```ts
dog.name; // ❌
```

---

# 25. Encapsulation

Encapsulation means:

> Keep state and the operations that control that state together, while controlling how outside code accesses it.

Example:

```ts
class BankAccount {
  private balance = 0;

  deposit(amount: number) {
    if (amount <= 0) return;

    this.balance += amount;
  }

  withdraw(amount: number) {
    if (amount > this.balance) {
      throw new Error("Insufficient balance");
    }

    this.balance -= amount;
  }

  getBalance() {
    return this.balance;
  }
}
```

Outside code cannot directly modify `balance`.

It must use:

```text
deposit()
withdraw()
getBalance()
```

---

# 26. Inheritance

Inheritance represents an **IS-A** relationship.

```ts
class Vehicle {
  move() {
    console.log("Moving");
  }
}

class Car extends Vehicle {
  drive() {
    console.log("Driving");
  }
}
```

`Car` inherits accessible members/behavior from `Vehicle`.

```ts
const car = new Car();

car.move();  // inherited
car.drive(); // own method
```

---

# 27. `super`

`super` refers to the parent class.

### Parent constructor

```ts
class Vehicle {
  constructor(public brand: string) {}
}

class Car extends Vehicle {
  constructor(brand: string, public model: string) {
    super(brand);
  }
}
```

`super(brand)` calls the parent constructor.

### Parent method

```ts
class Vehicle {
  move() {
    console.log("Vehicle moving");
  }
}

class Car extends Vehicle {
  move() {
    super.move();
    console.log("Car moving");
  }
}
```

---

# 28. Method Overriding

Child class provides its own implementation of a parent method.

```ts
class Payment {
  pay(amount: number) {
    console.log("Generic payment");
  }
}

class Razorpay extends Payment {
  override pay(amount: number) {
    console.log("Razorpay payment");
  }
}
```

`override` makes the intention explicit and helps TypeScript verify that the parent actually has the method being overridden.

---

# 29. Polymorphism

Polymorphism means:

> Same contract/interface can represent different implementations/behaviors.

```ts
class Razorpay {
  pay(amount: number) {
    console.log("Paid using Razorpay");
  }
}

class Stripe {
  pay(amount: number) {
    console.log("Paid using Stripe");
  }
}
```

A common contract can be:

```ts
interface PaymentGateway {
  pay(amount: number): void;
}
```

Then:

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

Function:

```ts
function processPayment(
  gateway: PaymentGateway
) {
  gateway.pay(500);
}
```

Same call:

```ts
processPayment(new Razorpay());
processPayment(new Stripe());
```

Different behavior.

---

# 30. Abstraction

Abstraction means exposing the required contract while hiding implementation details.

```ts
abstract class PaymentGateway {
  abstract pay(amount: number): void;

  calculateFee(amount: number) {
    return amount * 0.02;
  }
}
```

Child must implement the abstract method:

```ts
class Razorpay extends PaymentGateway {
  override pay(amount: number) {
    console.log(`Paid ${amount}`);
  }
}
```

You cannot:

```ts
new PaymentGateway(); // ❌
```

Abstract class can contain:

* properties
* constructor
* concrete methods
* abstract methods

---

# 31. Interface vs Abstract Class

### Interface

```ts
interface PaymentGateway {
  pay(amount: number): void;
}
```

Mainly a contract.

A class can implement multiple interfaces:

```ts
class Payment
  implements PaymentGateway, Logger {
}
```

### Abstract class

```ts
abstract class PaymentGateway {
  abstract pay(amount: number): void;

  calculateFee(amount: number) {
    return amount * 0.02;
  }
}
```

Can contain shared implementation/state.

A class can extend only one class.

### Mental model

```text
interface
→ WHAT should exist?

abstract class
→ WHAT should exist + some shared HOW
```

---

# 32. `implements`

`implements` means:

> This class satisfies the interface contract.

```ts
interface PaymentGateway {
  pay(amount: number): void;
}

class Razorpay implements PaymentGateway {
  pay(amount: number) {
    console.log("Razorpay");
  }
}
```

Important:

```text
extends
→ inheritance

implements
→ contract satisfaction
```

`implements` is not class inheritance.

---

# 33. Composition

Composition represents a **HAS-A** relationship.

Instead of:

```ts
class Car extends Engine
```

we can have:

```ts
class Engine {
  start() {
    console.log("Engine started");
  }
}

class Car {
  constructor(private engine: Engine) {}

  startCar() {
    this.engine.start();
  }
}
```

Car **has an** Engine.

### Mental model

```text
Inheritance
→ IS-A

Composition
→ HAS-A
```

Composition is heavily used in LLD.

---

# 34. Static

`static` members belong to the class itself rather than individual instances.

```ts
class User {
  static totalUsers = 0;

  constructor(public name: string) {
    User.totalUsers++;
  }
}
```

Usage:

```ts
const user1 = new User("Avi");
const user2 = new User("Rahul");

console.log(User.totalUsers); // 2
```

Not:

```ts
user1.totalUsers; // ❌
```

Mental model:

```text
instance property
→ belongs to each object

static property
→ belongs to class
```

---

# 35. Parameter Properties

TypeScript provides a shortcut for declaring and assigning constructor properties.

Instead of:

```ts
class User {
  private name: string;
  private age: number;

  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }
}
```

You can write:

```ts
class User {
  constructor(
    private name: string,
    private age: number
  ) {}
}
```

This is called a **parameter property**.

---

# 36. Generics

Generic = **type placeholder**.

```ts
type Box<T> = {
  value: T;
};
```

Here:

```text
T
↓
type placeholder
```

Use:

```ts
const numberBox: Box<number> = {
  value: 100
};
```

Now:

```text
T → number
```

Another:

```ts
const stringBox: Box<string> = {
  value: "Avinash"
};
```

Now:

```text
T → string
```

### Mental model

```text
Box<T>
→ template

Box<number>
→ T becomes number

Box<string>
→ T becomes string
```

---

# 37. Generic Functions

```ts
function identity<T>(value: T): T {
  return value;
}
```

Call:

```ts
const result = identity("Avinash");
```

TypeScript infers:

```text
T → string
```

Therefore:

```text
result → string
```

Another:

```ts
const result = identity(100);
```

```text
T → number
```

### Key idea

Normal parameter:

```text
value
→ placeholder for a VALUE
```

Generic:

```text
T
→ placeholder for a TYPE
```

---

# 38. Generic vs `any`

### `any`

```ts
function identity(value: any): any {
  return value;
}
```

Type relationship is lost.

### Generic

```ts
function identity<T>(value: T): T {
  return value;
}
```

The relationship is preserved.

```text
any
→ don't check

generic
→ preserve and track the type
```

---

# 39. Generic Constraints

Normal generic:

```ts
<T>
```

means T can be anything.

Constraint:

```ts
<T extends X>
```

means:

> T can vary, but it must satisfy X.

Example:

```ts
function printLength<T extends { length: number }>(
  value: T
) {
  console.log(value.length);
}
```

Valid:

```ts
printLength("Avinash");
printLength([1, 2, 3]);
```

Invalid:

```ts
printLength(100); // ❌
```

Because number doesn't have `length`.

### Important

`extends` here is a **generic constraint**, not class inheritance.

---

# 40. Multiple Generic Parameters

```ts
function pair<T, U>(first: T, second: U) {
  return {
    first,
    second
  };
}
```

Call:

```ts
const result = pair("Avinash", 27);
```

TypeScript infers:

```text
T → string
U → number
```

Result:

```ts
{
  first: string;
  second: number;
}
```

Mental model:

```text
<T, U>
 ↓  ↓
two independent type placeholders
```

---

# 41. Generic Interfaces

```ts
interface ApiResponse<T> {
  success: boolean;
  data: T;
}
```

User:

```ts
type User = {
  id: number;
  name: string;
};
```

Use:

```ts
const response: ApiResponse<User> = {
  success: true,
  data: {
    id: 1,
    name: "Avinash"
  }
};
```

Here:

```text
T → User
```

Product:

```ts
type Product = {
  id: number;
  price: number;
};

const response: ApiResponse<Product> = {
  success: true,
  data: {
    id: 101,
    price: 50000
  }
};
```

Same generic interface, different types.

---

# 42. Generic Classes

```ts
class Box<T> {
  constructor(public value: T) {}
}
```

Number:

```ts
const numberBox = new Box(100);
```

TypeScript infers:

```text
T → number
```

String:

```ts
const stringBox = new Box("Avinash");
```

```text
T → string
```

---

# 43. `keyof`

`keyof` gives the keys of a type as a union.

```ts
type User = {
  name: string;
  age: number;
  email: string;
};
```

Then:

```ts
keyof User
```

becomes:

```ts
"name" | "age" | "email"
```

Example:

```ts
let key: keyof User;

key = "name";  // ✅
key = "age";   // ✅
key = "email"; // ✅

key = "salary"; // ❌
```

Mental model:

```text
User
↓
object structure

keyof User
↓
keys of that object
```

---

# 44. `K extends keyof T`

This combines generics + `keyof`.

```ts
function getValue<T, K extends keyof T>(
  obj: T,
  key: K
) {
  return obj[key];
}
```

Meaning:

```text
T
→ object type

keyof T
→ keys of that object

K extends keyof T
→ K must be one of those keys
```

Example:

```ts
const user = {
  name: "Avinash",
  age: 27,
  email: "avi@gmail.com"
};

getValue(user, "name");   // ✅
getValue(user, "age");    // ✅
getValue(user, "email");  // ✅

getValue(user, "salary"); // ❌
```

---

# 45. `T[K]`

`T[K]` means:

> Give me the type of property K inside T.

Example:

```ts
type User = {
  name: string;
  age: number;
  email: string;
};
```

Then:

```ts
User["name"]  // string
User["age"]   // number
User["email"] // string
```

Together:

```ts
function getValue<T, K extends keyof T>(
  obj: T,
  key: K
): T[K] {
  return obj[key];
}
```

If:

```ts
getValue(user, "name");
```

Then:

```text
T = User
K = "name"

T[K]
↓
User["name"]
↓
string
```

If:

```ts
getValue(user, "age");
```

Then:

```text
T[K]
↓
User["age"]
↓
number
```

### Full mental model

```text
T
↓
Which object?

keyof T
↓
What keys exist?

K extends keyof T
↓
Which valid key?

T[K]
↓
What is that key's value type?
```

---

# 46. Utility Types

Utility types transform existing types into new types.

---

## `Partial<T>`

Makes all properties optional.

```ts
type User = {
  name: string;
  age: number;
  email: string;
};

type UpdateUser = Partial<User>;
```

Conceptually:

```ts
type UpdateUser = {
  name?: string;
  age?: number;
  email?: string;
};
```

Useful for update/patch APIs:

```ts
function updateUser(data: Partial<User>) {}
```

```ts
updateUser({
  email: "new@gmail.com"
});
```

---

## `Required<T>`

Makes optional properties required.

```ts
type User = {
  name?: string;
  age?: number;
};

type CompleteUser = Required<User>;
```

Conceptually:

```ts
type CompleteUser = {
  name: string;
  age: number;
};
```

---

## `Readonly<T>`

Makes properties readonly.

```ts
type User = {
  name: string;
  age: number;
};

type ReadonlyUser = Readonly<User>;
```

Conceptually:

```ts
type ReadonlyUser = {
  readonly name: string;
  readonly age: number;
};
```

---

## `Pick<T, K>`

Keeps selected properties.

```ts
type User = {
  id: number;
  name: string;
  email: string;
  age: number;
};

type UserSummary = Pick<User, "id" | "name">;
```

Result:

```ts
type UserSummary = {
  id: number;
  name: string;
};
```

Mental model:

```text
Pick
→ "Ye properties rakho."
```

---

## `Omit<T, K>`

Removes selected properties.

```ts
type UserWithoutEmail = Omit<User, "email">;
```

Result:

```ts
type UserWithoutEmail = {
  id: number;
  name: string;
  age: number;
};
```

Mental model:

```text
Pick
→ selected properties keep

Omit
→ selected properties remove
```

---

# 47. `Record<K, V>`

Creates an object type using a set of keys and a value type.

```ts
Record<K, V>
```

Mental model:

```text
K → keys
V → values
```

Example:

```ts
type Role = "admin" | "user" | "manager";

type Permissions = Record<Role, boolean>;
```

Conceptually:

```ts
type Permissions = {
  admin: boolean;
  user: boolean;
  manager: boolean;
};
```

Usage:

```ts
const permissions: Permissions = {
  admin: true,
  user: false,
  manager: true
};
```

Very useful when you have a fixed set of keys and want consistent value types.

---

# 48. Type Narrowing

When a value has multiple possible types, we perform a runtime check to narrow it to a more specific type.

```ts
function process(value: string | number) {
  if (typeof value === "string") {
    value.toUpperCase();
  }

  if (typeof value === "number") {
    value.toFixed(2);
  }
}
```

Flow:

```text
string | number
      ↓
   runtime check
    ↙       ↘
string     number
   ↓          ↓
string       number
logic        logic
```

### Common narrowing techniques

```text
typeof
instanceof
in
equality checks
```

---

# 49. `typeof` Narrowing

```ts
function process(value: string | number) {
  if (typeof value === "string") {
    return value.toUpperCase();
  }

  return value.toFixed(2);
}
```

After:

```ts
typeof value === "string"
```

TypeScript knows that branch has:

```text
value → string
```

---

# 50. `instanceof` Narrowing

Useful with classes.

```ts
class Dog {
  bark() {}
}

class Cat {
  meow() {}
}

function makeSound(animal: Dog | Cat) {
  if (animal instanceof Dog) {
    animal.bark();
  } else {
    animal.meow();
  }
}
```

The check identifies the class instance.

---

# 51. `in` Narrowing

Checks whether a property exists.

```ts
type Admin = {
  name: string;
  permissions: string[];
};

type User = {
  name: string;
};

function greet(person: Admin | User) {
  if ("permissions" in person) {
    console.log(person.permissions);
  }
}
```

Inside that branch TypeScript narrows `person` toward `Admin`.

---

# 52. Discriminated Unions

A discriminated union is a union where each object has a common property that identifies which variant it is.

```ts
type Success = {
  status: "success";
  data: string;
};

type ErrorResponse = {
  status: "error";
  message: string;
};

type Response = Success | ErrorResponse;
```

Now:

```ts
function handleResponse(response: Response) {
  if (response.status === "success") {
    console.log(response.data);
  }

  if (response.status === "error") {
    console.log(response.message);
  }
}
```

`status` is the **discriminator**.

Flow:

```text
Response
   ↓
status check
   ↓
success → Success
error   → ErrorResponse
```

Mental model:

> **Union + identifying property + narrowing = discriminated union**

Very common in state management, API results, reducers, events, and UI states.

---

# 53. Type Assertion — `as`

`as` tells TypeScript:

> Treat this value as this type.

```ts
const value: unknown = "Avinash";

const name = value as string;
```

Now:

```ts
name.toUpperCase(); // ✅
```

But:

```ts
const value: unknown = 100;

const name = value as string;
```

does NOT convert `100` into a string.

`as` is not runtime conversion.

It is a **compile-time type assertion**.

### Mental model

```text
as
↓
"TypeScript, trust me."
```

---

# 54. `as` Does Not Validate Runtime Data

This is dangerous:

```ts
const data = JSON.parse(input) as User;
```

The assertion doesn't verify that the JSON actually matches `User`.

It only tells TypeScript to treat it as `User`.

For external/untrusted data, runtime validation is a separate concern.

---

# 55. `satisfies`

`satisfies` checks whether a value conforms to a type while allowing TypeScript to retain the value's more specific inferred type.

```ts
type Config = {
  port: number;
  host: string;
};

const config = {
  port: 3000,
  host: "localhost"
} satisfies Config;
```

If:

```ts
const config = {
  port: "3000",
  host: "localhost"
} satisfies Config;
```

TypeScript reports an error because `port` should be a number.

### Mental model

```text
as
→ "Trust me."

satisfies
→ "Check me."
```

`as` is an assertion.

`satisfies` is a conformance check.

---

# 56. `as` vs `satisfies`

```ts
const config = value as Config;
```

means:

> Treat this value as `Config`.

Whereas:

```ts
const config = value satisfies Config;
```

means:

> Verify that this value satisfies `Config`.

This distinction is especially useful for configuration objects and strongly typed constants.

---

# 57. Utility Type Quick Revision

```text
Partial<T>
→ all optional

Required<T>
→ all required

Readonly<T>
→ all readonly

Pick<T, K>
→ keep selected properties

Omit<T, K>
→ remove selected properties

Record<K, V>
→ specified keys + common value type
```

---

# 58. Generic Quick Revision

```text
<T>
→ type placeholder

<T, U>
→ multiple type placeholders

<T extends X>
→ type placeholder with restriction

keyof T
→ keys of T

K extends keyof T
→ K must be a valid key of T

T[K]
→ value type of key K inside T
```

---

# 59. OOP Quick Revision

```text
Class
→ blueprint

Object
→ instance

Encapsulation
→ control access to state/behavior

Inheritance
→ IS-A

Composition
→ HAS-A

Polymorphism
→ same contract, different behavior

Abstraction
→ expose required contract, hide implementation

extends
→ inheritance

implements
→ contract satisfaction

super
→ parent class

static
→ belongs to class, not instance

private
→ class only

protected
→ class + child

public
→ everywhere accessible
```

---

# 60. Final TypeScript Mental Model

The most important thing is not memorizing syntax.

Think in these layers:

```text
                TypeScript
                    │
        ┌───────────┴───────────┐
        │                       │
    Basic Types              Structures
        │                       │
 string/number            object/interface
 boolean                  tuple/array
 unknown                  type
 any
        │
        ↓
      Unions
        │
        ↓
 Type Narrowing
        │
        ↓
Discriminated Unions


        ┌───────────────────────┐
        │                       │
     Generics               OOP / Classes
        │                       │
      <T>                  Encapsulation
      extends               Inheritance
      keyof                 Polymorphism
      T[K]                  Abstraction
      Utility Types          Composition
```

### The most important mental models

```text
Union
→ "Multiple possibilities."

Narrowing
→ "Check which possibility I actually have."

Generic
→ "Keep the type flexible but preserve the relationship."

Utility Type
→ "Transform an existing type."

Interface
→ "This is the contract."

Class
→ "This is the implementation/behavior."

Composition
→ "Build bigger things using smaller objects."
```

---

# TypeScript Checklist — Before Moving On

* [x] Basic types
* [x] any / unknown / void / never
* [x] Type inference
* [x] Arrays
* [x] Tuples
* [x] Objects
* [x] Optional properties
* [x] readonly
* [x] Functions
* [x] Callback functions
* [x] type
* [x] interface
* [x] Classes
* [x] Access modifiers
* [x] Encapsulation
* [x] Inheritance
* [x] super
* [x] Method overriding
* [x] Polymorphism
* [x] Abstraction
* [x] implements
* [x] Composition
* [x] static
* [x] Parameter properties
* [x] Generics
* [x] Generic constraints
* [x] Multiple generics
* [x] Generic interfaces
* [x] Generic classes
* [x] keyof
* [x] T[K]
* [x] Partial
* [x] Required
* [x] Readonly
* [x] Pick
* [x] Omit
* [x] Record
* [x] Type narrowing
* [x] Discriminated unions
* [x] `as`
* [x] `satisfies`

## 🎯 Status

**TypeScript fundamentals + practical intermediate concepts: DONE.**

Next step should be **using TypeScript in actual React + Node.js code**, rather than continuing into increasingly obscure type-level programming.
