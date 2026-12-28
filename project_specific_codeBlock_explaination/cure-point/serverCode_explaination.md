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

Express executes middleware in the order you register it. Therefore:

- A request arrives.
- `express.json()` checks whether it needs to parse JSON.
- `express.urlencoded()` checks whether it needs to parse `URL-encoded data`.
- The request reaches the appropriate route.
- Your controller can access the parsed data through `req.body`.

If you register body-parsing middleware after your routes, those routes won't benefit from it.
