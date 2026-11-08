# Prisma Architecture

### 2.1 First: the complete Prisma picture

At a high level:

```
                    DEVELOPMENT TIME
                         │
                         ▼
                  schema.prisma
                         │
              ┌──────────┴──────────┐
              │                     │
              ▼                     ▼
       Prisma Client          Prisma Migrate
              │                     │
              ▼                     ▼
       Generated Client       Database schema
              │
              │
              ▼
        Your TypeScript
          application
              │
              ▼
        Prisma Client
          at runtime
              │
              ▼
      Query execution layer
              │
              ▼
     Database driver/adapter
              │
              ▼
          PostgreSQL
```

There are actually two different worlds here:

```
DEVELOPMENT / BUILD TIME
        ↓
generation, schema, migrations

RUNTIME
        ↓
application executes queries
```

Understanding that separation is critical.

### 2.2 The five things you must distinguish

When people say `"Prisma",` they often mix together several different things. We need to separate them.

```
1. Prisma Schema
2. Prisma Client
3. Prisma Client Generator
4. Prisma Migrate
5. Prisma Studio
```

And then there's the thing Prisma ultimately talks to:

```
6. PostgreSQL
```

These are not the same thing.

### 2.3 Prisma Schema

Usually:

```
prisma/schema.prisma
```

Example:

```js
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id        Int      @id @default(autoincrement())
  name      String
  email     String   @unique
  createdAt DateTime @default(now())
}
```

This file describes several things.

**Datasource**

```
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

This tells Prisma:

```
Database provider → PostgreSQL
Connection information → DATABASE_URL
```

**Generator**

```
generator client {
  provider = "prisma-client-js"
}
```

This tells Prisma what code-generation functionality you want.

```
Model
model User {
  ...
}
```

This describes your `application/database model`.

So conceptually:

```
schema.prisma
      │
      ├── datasource
      ├── generator
      └── models
```

### 2.4 Is schema.prisma the database?

```
No.
```

This distinction is extremely important. Suppose you have:

```
model User {
  id    Int    @id @default(autoincrement())
  name  String
}
```

That doesn't mean:

```
schema.prisma = PostgreSQL database
```

Instead:

```
schema.prisma
      │
      │ describes
      ▼
desired/declared data model
      │
      │ migration
      ▼
PostgreSQL database
```

Think of `schema.prisma` as a `declaration/description used by Prisma tooling` . PostgreSQL has its own actual schema. For example:

```
PostgreSQL
 └── database
      └── public schema
           └── users table
```

These are different concepts.

### 2.5 What is Prisma Client?

Now we reach the most important runtime component.
Your application might contain:

```js
import { PrismaClient } from "@prisma/client";
const prisma = new PrismaClient();
```

Then:

```js
const users = await prisma.user.findMany();
```

`prisma` is an instance of Prisma Client . Conceptually:

```
PrismaClient
     │
     ├── user
     ├── product
     ├── order
     ├── payment
     └── ...
```

Those `model-specific APIs` correspond to your `Prisma models`. If your schema has:

```
model User
model Product
model Order
```

your generated client exposes corresponding delegates such as:

```
prisma.user
prisma.product
prisma.order
```

That's why you can write:

```js
prisma.user.findMany();
```

without manually creating:

```
prisma.user
```

yourself. The generated client provides it.

### 2.6 Where does it prisma.user come from?

This is one of the most important `"under the hood"` questions. Suppose your schema contains:

```
model User {
  id    Int
  name  String
}
```

You run `Prisma's client generation process`.

```
Conceptually:

schema.prisma
      │
      ▼
Prisma generator
      │
      ▼
generated Prisma Client
      │
      ▼
PrismaClient knows about User
```

Therefore:

```
prisma.user
```

It's not magic. It exists because your schema defined:

```
model User
```

and Prisma generated a `client API` around it.

### 2.7 The generated client

This is another important concept. When you generate Prisma Client, Prisma produces `code and metadata` that allow `TypeScript` to understand your `database model` and provide the corresponding `runtime API`.

Conceptually:

```
schema.prisma
      ↓
   generator
      ↓
generated client
      ↓
PrismaClient
```

The generated client contains knowledge such as:

```
User exists
User fields:
    id
    name
    email

Product exists
Product fields:
    id
    name
    price
```

That knowledge enables things such as:

```js
prisma.user.findUnique({
  where: {
    id: 10,
  },
});
```

and TypeScript can understand:

```
user
 ├── id
 ├── name
 ├── email
 └── createdAt
```

### 2.8 Why is Prisma called type-safe?

Consider this schema:

```
model User {
  id    Int
  name  String
  email String
}
```

Now imagine:

```js
await prisma.user.findUnique({
  where: {
    id: 10,
  },
});
```

Correct.

But look at this below:

```js
await prisma.user.findUnique({
  where: {
    id: "10",
  },
});
```

TypeScript can detect that mismatch because:

```
id → Int
```

maps into the generated TypeScript API as a number-like type.Similarly:

```js
await prisma.user.create({
  data: {
    name: 123,
    email: "test@example.com",
  },
});
```

TypeScript can flag:

```
name expects Strins but received number
```

So:

```
Prisma Schema
      ↓
generated types
      ↓
TypeScript compiler
      ↓
errors caught during development
```

This is one of Prisma's major strengths.

### 2.9 Very important: TypeScript types are not database constraints

Don't confuse these. Suppose Prisma generates:

```
email: string
```

That does not mean `PostgreSQL` is enforcing:

```
email must be a string
```

`TypeScript` exists primarily at `development/compile` time.`PostgreSQL` exists at `runtime` and enforces database constraints.
For example:

```sql
email String @unique
```

has a database-level consequence. The `@unique` constraint is fundamentally different from merely having:

```
email: string
```

Mental model:

```
TypeScript
    ↓
developer-time type checking

PostgreSQL
    ↓
runtime data integrity
```

Both matters.

### 2.10 Prisma Client is not the database

This sounds obvious, but developers often mentally merge them. You have:

```
Application
     │
     ▼
Prisma Client
     │
     ▼
PostgreSQL
```

Prisma Client does not store:

```
users
orders
payments
```

`PostgreSQL` does. Prisma Client is the software layer your application uses to interact with the database.

### 2.11 Is Prisma a database driver?

Generally, don't think of Prisma Client as being the same thing as a `traditional database driver`.

A simplified conceptual stack is:

```
Your application
       ↓
Prisma Client
       ↓
Prisma's query execution machinery
       ↓
database connectivity layer
       ↓
PostgreSQL
```

The exact internals depend on the Prisma version and configuration, especially with Prisma's evolving driver-adapter architecture. The key distinction is:

```
Prisma Client
≠
PostgreSQL itself

Prisma
≠
just a PostgreSQL driver
```

Prisma provides a higher-level, `schema-driven API` and `tooling` around database access.

### 2.12 The runtime journey

Now let's answer the main question. Assumed:

```js
const users = await prisma.user.findMany();
```

What happens? Let's go step-by-step.

### Step 1 — Your JavaScript/TypeScript executes

`Node.js` runs your application. For example:

```js
async function getUsers() {
  const users = await prisma.user.findMany();

  return users;
}
```

The JavaScript runtime reaches:

```js
prisma.user.findMany();
```

### 2.13 Step 2 — Prisma Client receives the operation

The `generated Prisma Client` knows:

```
model → User
operation → findMany
```

Conceptually:

```
prisma
  ↓
user
  ↓
findMany
```

with arguments:

```
{}
```

So Prisma has enough information to `construct the intended database operation`. Conceptually:

```
Model:
User

Operation:
findMany

Arguments:
none
```

### 2.14 Step 3 — Prisma processes the query

Prisma's `runtime machinery` `interprets that operation` and prepares it for execution. Conceptually:

```
findMany()
    ↓
query representation
    ↓
query execution machinery
```

You should not think:

```
findMany()
    ↓
string concatenation
    ↓
"SELECT * FROM User"
```

It is more sophisticated than that. Prisma has to account for:

```
filters
ordering
pagination
relations
selected fields
nested writes
transactions
parameters
database provider
```

etc.

### 2.15 Step 4 — SQL/database operation is executed

For a simple query such as:

```js
await prisma.user.findMany();
```

the underlying database operation is conceptually equivalent to:

```
SELECT
  ...
FROM
  "User";
```

The exact SQL depends on your schema, provider, selected fields, Prisma version, relationship loading strategy, and query. The important thing is:

```
Your API call
      ↓
Prisma query representation
      ↓
database operation
      ↓
PostgreSQL
```

### 2.16 Step 5 — PostgreSQL executes the query

Now Prisma is `no longer deciding` things like:

```
How should PostgreSQL scan this table?
Should it use an index?
How should PostgreSQL execute the plan?
```

`PostgreSQL` takes over. It parses/plans/executes the SQL/database request using its own `database engine`. Conceptually:

```
Prisma
   ↓
database request
   ↓
PostgreSQL
   ↓
query planner
   ↓
execution
   ↓
rows
```

This distinction matters enormously for performance.

### 2.17 Step 6 — PostgreSQL returns data

Suppose PostgreSQL has:

```
User
--------------------------------
id | name  | email
1  | Rudra | rudra@example.com
2  | Alex  | alex@example.com
```

It returns the relevant result. Conceptually:

```
PostgreSQL
     ↓
rows
```

### 2.18 Step 7 — Prisma turns the result into application data

Prisma receives the database result and returns a JavaScript/TypeScript-friendly structure. Your code receives something conceptually like:

```js
[
  {
    id: 1,
    name: "Rudra",
    email: "rudra@example.com",
  },
  {
    id: 2,
    name: "Alex",
    email: "alex@example.com",
  },
];
```

Then:

```js
console.log(users);
```

works naturally. So the complete journey is:

```
prisma.user.findMany()
        ↓
Prisma Client
        ↓
query processing
        ↓
database connectivity
        ↓
PostgreSQL
        ↓
query execution
        ↓
rows
        ↓
Prisma
        ↓
JavaScript objects
        ↓
your application
```

That is the mental model I want you to keep.

### 2.19 When does SQL execute?

This is a very important distinction. Consider:

```js
const query = prisma.user.findMany({
  where: {
    active: true,
  },
});
```

The `database operation` is associated with the `Prisma Client operation` and its execution is tied to `awaiting/consuming` the resulting promise. For normal application code, think:

```js
const users = await prisma.user.findMany();
```

as:

```
construct request
      ↓
execute database operation
      ↓
wait for database
      ↓
receive result
```

The important distinction is:

```
Creating/configuring the client
        ≠
Executing a query
```

and:

```
Calling a database operation
        → actual database work occurs asynchronously
```

### 2.20 What happens when new PrismaClient()runs?

This is another question worth understanding. You write:

```js
const prisma = new PrismaClient();
```

You might imagine:

```
new PrismaClient()
      ↓
connect to PostgreSQL immediately
```

But that's too simplistic. Prisma Client initialization prepares the `client/runtime` machinery. Database connections are managed by the underlying `Prisma engine/adapter and connection pool` as needed according to the runtime and configuration. The important distinction is:

```
new PrismaClient()
```

means:

```
“Create my Prisma Client instance.”
```

It does not mean:

```
"Run a SELECT query."
```

And it does not mean:

```
"Execute every database operation now."
```

Actual database operations occur when you execute Prisma queries.

### 2.21 Connection pooling

Now we're entering an important production concept. Suppose your API receives:

```
Request 1
Request 2
Request 3
Request 4
Request 5
...
```

You don't normally want every request to create a brand-new PostgreSQL connection:

```
Request
 ↓
new connection
 ↓
query
 ↓
close connection
```

That can be `expensive` and problematic at scale. Instead, database access commonly uses a `connection pool` . Conceptually:

```
             Prisma
                │
                ▼
         Connection Pool
        ┌────┬────┬────┐
        │ C1 │ C2 │ C3 │
        └────┴────┴────┘
          │    │    │
          └────┼────┘
               ▼
          PostgreSQL
```

Queries can use available connections. This becomes extremely important when deploying Node.js applications.

### 2.22 Why one PrismaClient instance is usually preferred

You might write:

```js
const prisma = new PrismaClient();
```

and then export/use that instance.

```
Conceptually:

Application
     │
     └── one shared PrismaClient
              │
              ▼
         connection pool
              │
              ▼
          PostgreSQL
```

Instead of:

```js
app.get("/users", async () => {
  const prisma = new PrismaClient();

  return prisma.user.findMany();
});
```

creating clients repeatedly inside request handlers. `Why?` Because repeated client creation can cause `unnecessary connection/resource management` problems, particularly in long-running servers. A typical structure is:

```js
// lib/prisma.ts

import { PrismaClient } from "@prisma/client";

export const prisma = new PrismaClient();
```

Then:

```js
import { prisma } from "./lib/prisma";

const users = await prisma.user.findMany();
```

In production applications, exact lifecycle patterns can differ for serverless, development hot reload, and framework-specific environments, but the general principle remains: Don't casually instantiate a new Prisma Client for every request.

### 2.23 Prisma Client vs. Prisma Client Generator

These are easy to confuse.

**Prisma Client**

Runtime library/API:

```js
const prisma = new PrismaClient();
```

Used by your application.

**Prisma Client Generator**

```
Development/build-time machinery that generates the client based on your Prisma schema.
```

Conceptually:

```
schema.prisma
      ↓
generator
      ↓
Prisma Client
      ↓
your application
```

So:

```
Generator → creates client artifacts

Client → your application uses them
```

### 2.24 Prisma Migrate

Now let's separate another component. Suppose you change:

```prisma
model User {
  id   Int    @id @default(autoincrement())
  name String
}
```

to:

```
model User {
  id    Int    @id @default(autoincrement())
  name  String
  email String @unique
}
```

Your database currently might be:

```
users
---------
id
name
```

But you want:

```
users
---------
id
name
email
```

`Prisma Migrate` helps manage that evolution. Conceptually:

```
Old database state
        ↓
schema change
        ↓
migration
        ↓
new database state
```

It may produce SQL resembling:

```sql
ALTER TABLE "User"
ADD COLUMN "email" TEXT NOT NULL;
```

with additional handling depending on the exact situation.

### 2.25 Prisma Migrate is not Prisma Client

This distinction:

```
Prisma Client
→ application ↔ database operations

Prisma Migrate
→ database schema evolution
```

Think:

```
             Prisma
                │
       ┌────────┴─────────┐
       │                  │
       ▼                  ▼
Prisma Client       Prisma Migrate
       │                  │
       ▼                  ▼
Runtime queries     Schema changes
```

```
One is mainly about using the database .

The other is about evolving the database structure
```

### 2.26 Prisma Studio

Prisma Studio is a visual database interface. Conceptually:

```
PostgreSQL
    ↑
    │
Prisma Studio
    ↑
    │
Developer
```

You can inspect records and work with your data through a UI. But again:

```
Prisma Studio
≠
database
```

It is a tool for interacting with/inspecting your database.

### 2.27 The entire Prisma ecosystem

Now put everything together:

```
                         YOU
                          │
                          ▼
                   schema.prisma
                          │
          ┌───────────────┴───────────────┐
          │                               │
          ▼                               ▼
   Prisma Client                    Prisma Migrate
      Generator                           │
          │                               │
          ▼                               ▼
   Generated Client                Database changes
          │                               │
          ▼                               │
   Your application                       │
          │                               │
          ▼                               ▼
      Prisma Client ────────────────→ PostgreSQL
                                           ↑
                                           │
                                     Prisma Studio
```

### 2.28 Development time vs. runtime

Let's make this even clearer.

**Development/build side**

You write:

```
schema.prisma
```

Then Prisma tooling can:

```
validate schema
generate client
create migrations
inspect database
```

So:

```
schema.prisma
      ↓
Prisma tooling
      ↓
generated artifacts / migration files
```

**Runtime side**

Your Node.js application runs:

```js
const users = await prisma.user.findMany();
```

Then:

```
Node.js
   ↓
Prisma Client
   ↓
database access
   ↓
PostgreSQL
```

This separation is extremely important.

### 2.29 Does PostgreSQL read schema.prisma?

```
No.
```

This is a common `misconception`.

`PostgreSQL` doesn't know anything about:

```
schema.prisma
```

PostgreSQL understands its own database structures and `SQL/database protocols`.

Instead:

```
schema.prisma
      ↓
Prisma tooling
      ↓
migration/schema operations
      ↓
PostgreSQL
```

The database ultimately gets actual database definitions such as:

```sql
CREATE TABLE ...
ALTER TABLE ...
CREATE INDEX ...
ALTER TABLE ... ADD CONSTRAINT ...
```

PostgreSQL understands those.

### 2.30 Does Prisma Client read schema.prisma on every query?

Not in the simplistic way people sometimes imagine. You shouldn't picture:

```
every request
    ↓
open schema.prisma
    ↓
read model User
    ↓
generate SQL
```

That's not the correct mental model. Instead, the schema is used during `Prisma's tooling/generation process` to produce the client and `associated metadata/configuration` needed for `runtime behavior`. Then your application runs using the `generated/client runtime`. Think:

```
Development
schema.prisma
     ↓
generate
     ↓
client

Runtime
client
     ↓
database operation
```

### 2.31 What is actually generated?

This deserves careful attention. When `Prisma Client` is generated, Prisma produces the `client implementation` and `type information` corresponding to your `schema`. Conceptually, if you have:

```
model User {
  id    Int
  name  String
  email String
}
```

the generated client understands:

```
User
 ├── id: number
 ├── name: string
 └── email: string
```

and exposes operations around:

```
UserDelegate
 ├── findUnique
 ├── findFirst
 ├── findMany
 ├── create
 ├── update
 ├── delete
 ...
```

The exact generated internals are implementation details and can vary by Prisma version/generator configuration. For learning architecture, the key is:

```
Your schema
      ↓
Prisma knows your models
      ↓
Prisma generates a typed database API
```

### 2.32 Why does autocomplete know my fields?

Assumed:

```
model User {
  id    Int
  name  String
  email String
}
```

You type:

```js
prisma.user.findMany({
  select: {}
```

Your editor can suggest:

```
id
name
email
```

`Why?` Because Prisma `generated TypeScript types` based on your `schema`. So:

```
schema.prisma
      ↓
generated TypeScript definitions
      ↓
TypeScript language server
      ↓
VS Code autocomplete
```

This is a fantastic example of how Prisma and TypeScript work together.

### 2.33 What happens if I rename a field?

Assumed:

```
name String
```

becomes:

```
fullName String
```

Then after regeneration, code like:

```js
prisma.user.findMany({
  select: {
    name: true,
  },
});
```

Above can produce a TypeScript error because:

```
name
```

is no longer part of the `generated model API` That's a major benefit of `schema-driven type generation`. The compiler can expose mismatches between your application code and data model.

### 2.34 But what if the database changes without Prisma?

Assume someone manually changes PostgreSQL:

```sql
ALTER TABLE users
ADD COLUMN age INTEGER;
```

while your Prisma schema doesn't contain:

```
age Int
```

Then your Prisma Client doesn't automatically become aware of that new field just because PostgreSQL has it. This demonstrates an important principle:

```
Database state
      ≠
Prisma schema
      ≠
Generated client
```

They are related, but they are separate artifacts/states. Keeping them synchronized is part of the development workflow.

### 2.35 Schema drift

This leads to the concept of schema drift . Assumed: Prisma schema says:

```
User
 ├── id
 ├── name
 └── email
```

But PostgreSQL actually has:

```
User
 ├── id
 ├── name
 ├── email
 └── phone
```

Now:

```
Prisma schema ≠ database schema
```

That's `drift`. Migration workflows exist partly to keep schema evolution controlled and reproducible.

### 2.36 Why migrations matter in teams

Imagine five developers. Developer A has:

```
User
 ├── id
 └── name
```

Developer B adds:

```
email
```

Developer C adds:

```
phone
```

Developer D adds:

```
role
```

If everyone manually changes the database, things become chaotic. Instead, migrations provide a history:

```
migration 001
Create User

migration 002
Add email

migration 003
Add phone

migration 004
Add role
```

Conceptually:

```
Database state
     ↑
     │
migration history
     ↑
     │
schema evolution
```

This is a major production concept.

### 2.37 Prisma architecture isn't just "Prisma → PostgreSQL"

A beginner diagram:

```
App
 ↓
Prisma
 ↓
PostgreSQL
```

is useful initially. But a more mature mental model is:

```
                     DEVELOPMENT
                          │
                   schema.prisma
                          │
          ┌───────────────┼──────────────┐
          │               │              │
          ▼               ▼              ▼
       Generate        Migrate        Studio
          │               │              │
          ▼               ▼              │
   Prisma Client      DB schema          │
          │               │              │
          └───────────────┴──────────────┘
                          │
                          ▼
                     PostgreSQL
                          ▲
                          │
                     RUNTIME
                          │
                    Prisma Client
                          ▲
                          │
                     Node.js app
```

That is much closer to how you should mentally organize Prisma.

### 2.38 Let's trace one complete example

Suppose:

```
model User {
  id    Int    @id @default(autoincrement())
  name  String
  email String @unique
}
```

You generate `Prisma Client` using `npx prisma generate`.

Then:

```js
import { PrismaClient } from "@prisma/client";

const prisma = new PrismaClient();

async function main() {
  const user = await prisma.user.create({
    data: {
      name: "Rudra",
      email: "rudra@example.com",
    },
  });

  console.log(user);
}

main();
```

Let's mentally execute it.

**Phase A — Client exists**

```js
const prisma = new PrismaClient();
```

You create the client instance.

```
Node.js
   ↓
Prisma Client instance
```

No `INSERT` has happened merely because you `instantiated the client`.

**Phase B — create operation**

Node reaches:

```
prisma.user.create(...)
```

Prisma knows:

```
Model → User
Operation → create
Data → name + email
```

**Phase C — database operation**

Prisma translates that high-level request into the appropriate database operation. Conceptually:

```sql
INSERT INTO "User" ("name", "email")
VALUES ($1, $2)
RETURNING ...
```

The `exact SQL is implementation-dependent`.

**Phase D — PostgreSQL**

PostgreSQL receives the operation. It checks `constraints`. For example:

```
email @unique
```

means PostgreSQL can enforce uniqueness at the database level. If the email already exists, the database can reject the insert.

**Phase E — result**

PostgreSQL returns the created `row`. Prisma turns the result into an application-friendly object:

```js
{
  id: 1,
  name: "Rudra",
  email: "rudra@example.com"
}
```

Then your code gets that object.

### 2.39 What if the database rejects the query?

Suppose:

```
email String @unique
```

and you attempt:

```js
await prisma.user.create({
  data: {
    name: "Another User",
    email: "rudra@example.com",
  },
});
```

PostgreSQL may reject the operation because the unique constraint is violated. Then Prisma `surfaces` the `database error` through its error system. So:

```
Application
   ↓
Prisma
   ↓
PostgreSQL
   ↓
constraint violation
   ↓
Prisma error
   ↓
Application
```

Again:

```
Prisma doesn't replace PostgreSQL's integrity rules.
```

It communicates with them.

### 2.40 Prisma and the database are separate authorities

This is a very useful professional mental model.

**Prisma knows about:**

```
application-facing schema representation
generated API
query construction
client behavior
migrations/tooling
```

**PostgreSQL knows about:**

```
tables
rows
indexes
constraints
transactions
locks
query planning
storage
SQL execution
```

So:

```
Prisma = application-side database toolkit

PostgreSQL = database engine
```

They're complementary.

### 2.41 What happens during application startup?

A simplified lifecycle:

```
Node process starts
       ↓
application imports Prisma Client
       ↓
PrismaClient instance created
       ↓
application starts HTTP server
       ↓
request arrives
       ↓
Prisma query executes
       ↓
database connection is obtained/used
       ↓
PostgreSQL executes
       ↓
result returns
```

For example:

```js
const prisma = new PrismaClient();

const app = express();

app.get("/users", async (req, res) => {
  const users = await prisma.user.findMany();

  res.json(users);
});

app.listen(5000);
```

```
The architecture is:

                Node.js process
                     │
          ┌──────────┴──────────┐
          │                     │
       Express              Prisma
          │                     │
          │                     ▼
          │                PostgreSQL
          │
       HTTP requests
```

### 2.42 Request lifecycle

A real request:

```
GET /users
```

might flow:

```
Browser
   ↓
Express route
   ↓
Controller
   ↓
Service
   ↓
Prisma Client
   ↓
PostgreSQL
   ↓
Prisma Client
   ↓
Service
   ↓
Controller
   ↓
HTTP response
   ↓
Browser
```

For a production backend, you might structure it:

```
Route
 ↓
Controller
 ↓
Service
 ↓
Repository / Prisma
 ↓
Database
```

Prisma doesn't `dictate that architecture`. That's your application architecture.

### 2.43 Prisma doesn't replace your service layer

For example, don't conclude:

```
Prisma
=
business logic
```

`It isn't`. Suppose:

```
A user cannot place an order if their account is suspended.
```

That's `business logic`. You might have:

```js
if (user.status === "SUSPENDED") {
  throw new Error("Suspended users cannot place orders");
}
```

Then:

```
business rule
      ↓
service
      ↓
Prisma
      ↓
database
```

```
Prisma handles database interaction. Your application handles business behavior.
```

### 2.44 Prisma doesn't replace transactions

Suppose:

```
Create order
+
decrease inventory
+
create payment record
```

These operations may need to succeed or fail together. That's a `transaction problem`. Prisma provides `transaction APIs`, but:

```
Prisma doesn't invent the concept of transactions.
```

Transactions fundamentally belong to `database systems`. The deeper stack is:

```
Prisma transaction API
       ↓
database transaction
       ↓
PostgreSQL transaction machinery
```

### 2.45 Prisma and connection errors

Suppose `PostgreSQL isn't running`. Your application tries:

```js
await prisma.user.findMany();
```

The path becomes:

```
Application
   ↓
Prisma
   ↓
database connection attempt
   ↓
PostgreSQL unavailable
   ↓
error
   ↓
Prisma
   ↓
your application
```

So Prisma doesn't magically make the `database available`. It still depends on:

```
database server
network
credentials
connection configuration
database health
```

### 2.46 Environment variables

Your datasource might contain:

```
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

And **`.env`**:

```
DATABASE_URL="postgresql://postgres:password@localhost:5432/mydb"
```

Conceptually:

```
schema.prisma
      ↓
DATABASE_URL
      ↓
database connection configuration
      ↓
PostgreSQL
```

You should `never commit real production database credentials to Git`. Use environment/secret management appropriate to your deployment environment.

### 2.47 Why Prisma needs generation

Imagine your schema changes from:

```
model User {
  id   Int
  name String
}
```

to:

```
model User {
  id    Int
  name  String
  email String
}
```

Your client needs to know:

```
User.email exists
```

Therefore the `generated client/types` need to reflect the `schema`. That's why the workflow is conceptually:

```
change schema
     ↓
generate client
     ↓
TypeScript understands new shape
```

```
In modern Prisma versions and workflows, the exact generator/package setup can differ, so always follow the generator configuration appropriate to your Prisma version.
```
