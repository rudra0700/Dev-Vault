## Understanding "catchAsync"

Your function:

```typescript
import {
  type NextFunction,
  type Request,
  type RequestHandler,
  type Response,
} from "express";

const catchAsync = (fn: RequestHandler) => {
  return async (req: Request, res: Response, next: NextFunction) => {
    try {
      await fn(req, res, next);
    } catch (err) {
      next(err);
    }
  };
};

export default catchAsync;
```

Let's forget TypeScript for a moment. Imagine you have this controller:

```javascript
const createPatient = async (req, res) => {
  const result = await UserServices.createPatient(req);

  sendResponse(res, {
    statusCode: 201,
    success: true,
    data: result,
  });
};
```

What happens if something goes wrong? For example:

- Database connection fails.
- Prisma throws an error.
- Password hashing fails.
- Some other asynchronous operation rejects.

Because your controller is asynchronous, it returns a Promise. If an error occurs inside it, that Promise becomes rejected. You need to handle that rejection and pass the error to `Express's error-handling middleware.`

You could write a `try/catch` inside every controller:

```javascript
const createPatient = async (req, res, next) => {
  try {
    const result = await UserServices.createPatient(req);

    sendResponse(res, {
      statusCode: 201,
      success: true,
      data: result,
    });
  } catch (err) {
    next(err);
  }
};
```

But imagine you have 30 controllers. Would you want to repeat the same `try/catch` in all 30? Probably not. That's exactly why `catchAsync` exists. It takes care of this repetitive error-handling work.

### Let's dissect catchAsync line by line

#### Line 1:

```typescript
const catchAsync = (fn: RequestHandler) => {};
```

This is a `higher-order function`. What does that mean? A higher-order function is simply a function that either:

- Accepts another function as an argument.
- Returns another function.
- Or does both.

Your `catchAsync` does both. It accepts a function:

```
fn
```

And returns another function. Let's use a simple example:

```javascript
const greet = () => {
  console.log("Hello");
};

const wrapper = (fn) => {
  return () => {
    console.log("Before");
    fn();
    console.log("After");
  };
};

const newGreet = wrapper(greet);

newGreet();
```

Output:

```
Before
Hello
After
```

See what happened?

`wrapper()` received `greet` as an argument and returned a new function. Your `catchAsync` follows the same concept, except it handles asynchronous errors.

#### Line 2:

```typescript
return async (req: Request, res: Response, next: NextFunction) => {};
```

This is the most important part to understand. Remember, `catchAsync` returns a function.

`That returned function is what Express eventually executes as middleware.` Let's connect it to your controller:

```javascript
const createPatient = catchAsync(async (req, res) => {
  // Controller logic
});
```

What happens here?

1. The controller function is passed into catchAsync.
2. catchAsync receives it as fn.
3. catchAsync returns another async function.
4. That returned function is assigned to createPatient.

In other words, your `createPatient` variable now holds the wrapper function, not the original `controller` function.

But don't worry: the original controller function hasn't disappeared. It's stored inside the wrapper through a JavaScript concept called a `closure`.

#### Line 3:

```javascript
try {
  await fn(req, res, next);
}
```

Now Express executes the returned function when a request comes in. Inside that function:

```javascript
fn(req, res, next);
```

`fn` is your original controller. You're executing it and passing the same three Express arguments. Why `await?` Because your original controller is asynchronous and returns a Promise. `await` allows the wrapper to wait for that Promise to settle. If it resolves successfully, execution continues after the try block. If it rejects, JavaScript throws the rejection reason, and execution jumps to catch.

#### Line 4:

```javascript
catch (err) {
  next(err);
}
```

This is where the magic happens. Suppose your service throws a `Prisma` error. The error travels through these steps:

1. The service Promise rejects.
2. The controller's `await` receives the rejection.
3. The controller Promise becomes rejected.
4. The wrapper's `await fn(...)` receives that rejection.
5. The `wrapper's` catch catches it.
6. `next(err)` passes the error to Express's error-handling middleware.

That's the whole purpose of this function. `next(err)` tells Express:

```
"Something went wrong. Stop the normal middleware flow and pass this error to the error-handling middleware."
```

For example, your global error handler might look something like this:

```typescript
const globalErrorHandler = (
  err: any,
  req: Request,
  res: Response,
  next: NextFunction,
) => {
  res.status(500).json({
    success: false,
    message: err.message,
  });
};
```

#### But where is the closure in catchAsync?

Let's make this crystal clear because this is one of the most important JavaScript concepts behind your code. Consider:

```javascript
const catchAsync = (fn) => {
  return async (req, res, next) => {
    try {
      await fn(req, res, next);
    } catch (err) {
      next(err);
    }
  };
};
```

When you write:

```javascript
const createPatient = catchAsync(async (req, res) => {
  const result = await UserServices.createPatient(req);
});
```

The `original controller` function is stored in the variable `fn` inside `catchAsync`. Even after `catchAsync` finishes executing and returns its new function, the returned function can still access `fn`. Why? Because of `closure`.

JavaScript remembers the surrounding lexical environment needed by a function. So when Express eventually executes the returned function, it can still access the original controller through `fn`.

#### Understand the difference between next() and next(err)

- `next()` : Continue to the next middleware

- `next(err)` : Skip normal middleware and enter error handling
