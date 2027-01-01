# Server code block explainaion

### What does two statement below do in express app?

```javascript
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
```

These two lines are `middleware` in Express.js. Their primary purpose is to parse incoming request bodies so that you can access the submitted data through `req.body.`

### 1. app.use(express.json())

This middleware parses incoming requests containing `JSON data`. For example, imagine your frontend sends a POST request:

```javascript
fetch("/api/users", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    name: "John",
    email: "john@example.com",
  }),
});
```

When this request reaches your Express server, the request body contains `JSON data`. Without `express.json()`, Express does not automatically parse that `JSON body` for you. With:

```javascript
app.use(express.json());
```

You can access the parsed data:

```javascript
app.post("/api/users", (req, res) => {
  console.log(req.body);

  // {
  //   name: "John",
  //   email: "john@example.com"
  // }

  res.send("User received");
});
```

In simple words, `express.json()` converts incoming `JSON request data` into a `JavaScript object` that you can access through `req.body`.

### 2. app.use(express.urlencoded({ extended: true }))

This middleware parses incoming requests containing `URL-encoded form data`. For example, imagine you have a traditional HTML form:

```html
<form action="/login" method="POST">
  <input type="text" name="email" />
  <input type="password" name="password" />
  <button type="submit">Login</button>
</form>
```

When submitted, the browser sends data in this format:

```
email=john%40example.com&password=123456
```

This is called `application/x-www-form-urlencoded`. Express needs middleware to parse this format. That's why we use:

```javascript
app.use(express.urlencoded({ extended: true }));
```

Now you can access the submitted data:

```javascript
app.post("/login", (req, res) => {
  console.log(req.body);

  // {
  //   email: "john@example.com",
  //   password: "123456"
  // }

  res.send("Login request received");
});
```

### 3. What does "extended: true" mean?

This is an important detail. The `extended` option determines how Express parses `URL-encoded data`.

With `extended: false:`

It uses Node.js's `built-in query-string parsing behavior`. It supports simple key-value pairs.

```
name=John&age=25
```

Result:

```javascript
{
  name: "John",
  age: "25"
}
```

With `extended: true:`

Uses the `qs` library, which supports `nested objects and arrays`. For example:

```
user[name]=John&user[age]=25
```

Result:

```javascript
{
  user: {
    name: "John",
    age: "25"
  }
}
```

### 4. What is the difference?

| Middleware           | Parses                | Content-type                      |
| :------------------- | :-------------------- | :-------------------------------- |
| express.json()       | JSON data             | appplication/json                 |
| express.urlencoded() | URL-encoded form data | application/x-www-form-urlencoded |
|                      |                       |                                   |

### 5. Why do we put them at the beginning of our Express application?

Consider this:

```javascript
import express from "express";

const app = express();

// Body parsing middleware
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Routes
app.use("/api/users", userRouter);
app.use("/api/auth", authRouter);
```

`Express executes middleware in the order you register it`. Therefore:

- A request arrives.
- `express.json()` checks whether it needs to parse JSON.
- `express.urlencoded()` checks whether it needs to parse `URL-encoded data`.
- The request reaches the appropriate route.
- Your controller can access the parsed data through `req.body`.

If you register body-parsing middleware after your routes, those routes won't benefit from it.

### Understanding the Express request-response lifecycle :

```
Express is fundamentally a middleware-based framework.
```

Whenever a request reaches your Express application, it passes through a `sequence of middleware functions` until a response is sent.

### Middleware execution order

```javascript
import express from "express";

const app = express();

// Middleware 1
app.use(express.json());

// Middleware 2
app.use((req, res, next) => {
  console.log("Request received");
  next();
});

// Middleware 3
app.use((req, res, next) => {
  console.log("Second middleware executed");
  next();
});

// Route handler
app.post("/register", (req, res) => {
  console.log(req.body);

  res.status(201).json({
    message: "User registered successfully",
  });
});

app.listen(5000);
```

When a request arrives at `/register`, the execution order is:

```
express.json()
      ↓
First middleware
      ↓
Second middleware
      ↓
Route handler
      ↓
Response sent
```

#### What exactly does `next()` do?

`next()` tells Express:

```
"Hey Express, I'm finished with my current middleware. Continue executing the next matching middleware or route."
```

```javascript
app.use((req, res, next) => {
  console.log("Middleware executed");

  next();
});
```

Without `next()`, the request doesn't automatically continue to the next middleware.

There are three common ways `middleware` can finish its work:

- Call `next()` to continue.
- Send a response using `res.send()`, `res.json()`, etc.
- Pass an error using `next(error)` to enter error-handling middleware.

`Important` : Once you've sent a response, don't call `next()` to continue normal request processing.

### Why do we send JSON data from frontend?

Imagine you're building an e-commerce application.
A user wants to register an account. Your React frontend collects:

- Name
- Email
- Password
- Phone number

Now, how does your React application send this information to your Express backend? The answer is: `through an HTTP request`. `But HTTP doesn't automatically understand JavaScript objects`. `We need a format to represent the data being transferred`.

`JSON (JavaScript Object Notation)` is one of the most commonly used `formats` for exchanging structured data between applications.

### How does JSON communication actually work?

Suppose you have this JavaScript object in React:

```javascript
const user = {
  name: "John",
  email: "john@example.com",
  password: "123456",
};
```

`This is a JavaScript object, not a JSON string`. When you send it through `fetch()`, you typically convert it into a `JSON string` using `JSON.stringify()`.

```javascript
fetch("http://localhost:5000/api/users/register", {
  method: "POST",

  headers: {
    "Content-Type": "application/json",
  },

  body: JSON.stringify(user),
});
```

#### JSON.stringify(user)

Converts a `JavaScript value` into a `JSON-formatted string`.

Before:

```javascript
{
  name: "John",
  email: "john@example.com"
}
```

After:

```javascript
{
  "name": "John",
  "email": "john@example.com"
}
```

#### Content-Type: application/json

This `HTTP header` tells the receiving server:

```
"The body of this request is formatted as JSON."
```

#### body

Contains the actual data `being transmitted`. The browser sends this data through an HTTP request to your Express server.

### What happens on the Express side?

Your Express application receives the HTTP request.

```javascript
app.use(express.json());

app.post("/api/users/register", (req, res) => {
  console.log(req.body);

  res.status(201).json({
    success: true,
    message: "User registered successfully",
  });
});
```

Here's what happens:

1. Express receives the request.
2. `express.json()` recognizes the `JSON content type`.
3. It reads and parses the request body.
4. It converts the JSON string into a JavaScript value.
5. It attaches that value to req.body.
6. Your controller can access the submitted information.

`Notice something interesting` : the frontend converts an object into a JSON string, and the backend parses that string back into a JavaScript value. The reverse happens when sending a JSON response using `res.json()`.

### What are the benefits of JSON?

Why do developers prefer JSON instead of sending data in other formats? There are several reasons.

#### Language independence

`Despite its name, JSON isn't restricted to JavaScript`.
You can use JSON with:

- JavaScript / TypeScript
- Python
- Java
- PHP
- Go
- C#
- Ruby

For example, your frontend could be React, and your backend could be Python. They can still communicate using JSON.

#### Human-readable format

Compare these two formats.

JSON:

```javascript
{
  "name": "John",
  "age": 25,
  "isActive": true
}
```

A more difficult-to-read binary representation would not be as convenient for developers to inspect. JSON is easy to understand, debug, log, and troubleshoot.

#### Supports structured data

JSON supports:

- Strings
- Numbers
- Booleans
- Arrays
- Objects
- Null

For example:

```javascript
{
  "user": {
    "name": "John",
    "email": "john@example.com"
  },
  "skills": ["React", "Node.js", "TypeScript"],
  "isActive": true,
  "address": null
}
```

This is particularly useful when building real-world applications with complex data structures.

#### Easy integration with REST APIs

JSON works naturally with REST API architecture.

#### Lightweight and widely supported

JSON generally has relatively little formatting overhead and is supported by practically every modern programming language and web platform. `It is also easy to serialize and deserialize.` However, JSON isn't always the smallest or fastest possible data format. Binary formats such as Protocol Buffers can be more efficient in certain systems.

### Why do we also send JSON from backend to frontend?

`Communication isn't one-directional`. Your backend also needs to send information back to your frontend.
For example:

```javascript
app.get("/api/users", async (req, res) => {
  const users = [
    {
      id: 1,
      name: "John",
      email: "john@example.com",
    },
    {
      id: 2,
      name: "David",
      email: "david@example.com",
    },
  ];

  res.status(200).json({
    success: true,
    data: users,
  });
});
```

React receives the response:

```javascript
const response = await fetch("http://localhost:5000/api/users");

const result = await response.json();

console.log(result.data);
```

Here, `response.json()` reads the response body and parses JSON into a JavaScript value.

### Is JSON always necessary?

`No!` This is an important distinction. Different situations require different data formats.

| Content Type                        | Common Use Case                 |
| ----------------------------------- | ------------------------------- |
| `application/json`                  | REST API communication          |
| `application/x-www-form-urlencoded` | Traditional HTML forms          |
| `multipart/form-data`               | File uploads with form fields   |
| `text/plain`                        | Plain text communication        |
| `application/xml`                   | XML-based APIs and integrations |

Also, JSON has some limitations:

- It doesn't directly support functions.
- It doesn't have native Date, Map, or Set types.
- It doesn't directly represent binary files.
- It cannot represent circular object references.

So JSON is an excellent general-purpose data exchange format, but it isn't suitable for everything.

### Think about API contracts

Now I want to introduce one concept that will help you move beyond simply knowing how to use Express. `It's called an API contract`. `An API contract defines how your frontend and backend communicate.` For example, suppose your registration endpoint expects:

```javascript
{
  "name": "John",
  "email": "john@example.com",
  "password": "password123"
}
```

Your backend should define:

- Which fields are required?
- What data types are expected?
- What happens if a field is missing?
- What happens if an email is invalid?
- What response format will the frontend receive?
- Which HTTP status codes should be returned?

You can enforce these rules using a validation library such as `Zod`. For example:

```javascript
import { z } from "zod";

const registerSchema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
  password: z.string().min(8),
});
```

Then validate incoming data:

```javascript
app.post("/register", (req, res) => {
  const result = registerSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json({
      success: false,
      errors: result.error.issues,
    });
  }

  return res.status(201).json({
    success: true,
    message: "Registration successful",
  });
});
```

`Remember`: JSON parsing only establishes the data's structure. It does not guarantee that the data is valid, safe, or trustworthy

```
JSON is the data format. HTTP is the communication protocol. Express is the framework that helps your Node.js application handle HTTP communication.
```

### Why do we keep seperate app and server file in express application?

The reason you have two files, `app.ts` and `server.ts`, is that they have two different responsibilities.

### What is "app.ts" responsible for?

Think of `app.ts` as the `application configuration and definition layer`. It defines what your application can do and how it should behave when HTTP requests arrive.
For example:

- Which middleware should be used?
- How should CORS work?
- How should incoming JSON be parsed?
- Which API routes are available?
- What happens when someone visits /?
- How should application errors be handled?

Essentially, `app.ts` defines your Express application.
But there is an important distinction:

`Defining an application does not necessarily mean starting a network server`. When you write:

```javascript
const app = express();
```

You create an `Express application instance`. At this point, you have configured an application, but you haven't `instructed Node.js to listen for incoming HTTP connections on a port`. You can export this application and use it `elsewhere`.

### What is server.ts responsible for?

`server.ts` is responsible for the `lifecycle` of your `HTTP server`. Its job is to actually start and manage the server. For example:

- On which port should the server listen?
- When should the server start?
- What happens if an unhandled rejection occurs?
- How should the server shut down?
- How should the application exit when something goes wrong?

The important part is:

```javascript
server = app.listen(config.port);
```

This is where your Express application gets attached to an HTTP server that starts listening for incoming connections. In other words, this is where your application becomes accessible `through a network port`.

## Express Application vs HTTP Server

| Express Application (`app`)       | HTTP Server (`server`)         |
| :-------------------------------- | :----------------------------- |
| Defines application behavior      | Manages network communication  |
| Contains middleware               | Listens on a port              |
| Contains routes                   | Accepts incoming connections   |
| Handles request processing        | Handles server lifecycle       |
| Created using `express()`         | Created through `app.listen()` |
| Can be exported without listening | Can be started and closed      |

`One technical clarification` : Express's `app.listen()` internally creates a Node.js HTTP server and returns that server instance. So your server variable is actually holding a Node.js HTTP server, `not another Express application`.

### Why separate these two files?

You might wonder:

```
"If I can put everything in one file, why create two files?"
```

Because we want to keep `application configuration` separate from `server management`. There are several practical benefits.

#### Easier testing

Suppose you want to test your API using Jest or another testing framework. You can import app directly without starting a real network server. For example:

```javascript
import app from "./app.js";
```

Your testing tool can use the Express application to make HTTP requests without requiring your normal server startup process.

#### Better maintainability

As your project grows, application configuration and server lifecycle management become `different concerns`.
Keeping them separate makes the responsibilities easier to understand and maintain.

#### Better control over server startup and shutdown

You might eventually need to:

- Connect to your database before accepting requests.
- Start background workers.
- Handle operating-system shutdown signals.
- Close database connections when shutting down.

These responsibilities naturally belong in your server startup layer.

### One important thing to understand

Your architecture looks like this:

```
Your Node.js Backend
│
├── app.ts
│   └── Defines the Express application
│       ├── Middleware
│       ├── Routes
│       └── Error handlers
│
├── server.ts
│   └── Starts and manages the HTTP server
│
└── config/
    └── Application configuration
```

Notice that `app.ts` and `server.ts` aren't two different servers. They are two different responsibilities within the `same backend application`.

### The mental model to remember

Think about building a restaurant:

- `Application (app.ts)` : Defines the restaurant's operations: menu, ordering process, kitchen rules, and customer service.

- `Server (server.ts)` : Opens the restaurant, makes it available to customers, and handles closing operations.

The restaurant's operational rules can exist before it opens. Similarly, your Express application can exist before your HTTP server starts listening.
