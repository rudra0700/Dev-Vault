# PHASE 1 — UNDERSTAND PRISMA ITSELF

## LEVEL 1 — WHY PRISMA EXISTS

Before touching Prisma, let's temporarily remove Prisma. Imagine you're building a `Node.js + TypeScript` backend. Your application has:

```
User
Product
Order
Payment
Review
```

And `PostgreSQL` stores those things. At the highest level:

```
TypeScript application
        ↓
     Database
```

But this picture `hides` a lot. A real application looks more like:

```
┌──────────────────────────┐
│     TypeScript code      │
│                          │
│ User object              │
│ Order object             │
│ Product object           │
└────────────┬─────────────┘
             │
             │ somehow communicate
             ↓
┌──────────────────────────┐
│       PostgreSQL         │
│                          │
│ users table              │
│ orders table             │
│ products table           │
└──────────────────────────┘
```

And the `language` `PostgreSQL` understands is primarily:

```
SELECT
INSERT
UPDATE
DELETE
JOIN
WHERE
GROUP BY
...
```

So your application has a `translation problem`.

### 1.1 The fundamental mismatch

Your TypeScript world thinks in:

```js
const user = {
  id: 1,
  name: "Rudra",
  email: "rudra@example.com",
};
```

PostgreSQL thinks in:

```
table
    ↓
row
    ↓
columns
```

For example:

```
users

id | name  | email
---+-------+-------------------
1  | Rudra | rudra@example.com
```

And to retrieve that row, PostgreSQL expects something like:

```sql
SELECT id, name, email
FROM users
WHERE id = 1;
```

So there are fundamentally different representations:

```
JavaScript / TypeScript
        ↕
relational model
        ↕
SQL
```

This is one reason database programming can feel awkward.

### 1.2 This is called impedance mismatch

You will hear this term constantly when discussing ORMs.Object-relational impedance mismatch describes the conceptual differences between:

```
Object-oriented/application world
```

and

```
Relational/database world
```

Let's make it concrete. Application thinks:

```
user.name
user.email
user.orders
```

The application naturally wants:

```
user.orders
```

because an object can contain another `object` or an `array`. But PostgreSQL doesn't store this as:

```
User
 └── orders[]
```

Instead, it might have:

```
users
```

and:

```
orders
```

with:

```
orders.user_id → users.id
```

So:

**Application**:

```
User
 └── orders[]
```

versus:

**Database**:

```
users
   │
   │ 1
   │
   │
   │ N
orders
```

The relationship exists in both worlds, but it is represented differently. That's the important idea.

### 1.3 Example: creating an order

Your application might conceptually think:

```js
const order = {
  user: user,
  total: 500,
  status: "PENDING",
};
```

But PostgreSQL might require:

```sql
INSERT INTO orders (
  user_id,
  total,
  status
)
VALUES (
  10,
  500,
  'PENDING'
);
```

Notice what happened. The application has:

```
user
```

while the database needs:

```
user_id
```

That's a tiny example of the mismatch.

### 1.4 Another mismatch: relationships

Assumed:

```
User
 ├── id
 ├── name
 └── orders[]
```

TypeScript might represent:

```js
type User = {
  id: number;
  name: string;
  orders: Order[];
};
```

But PostgreSQL might represent:

```
users
---------
id
name
```

and:

```
orders
---------
id
user_id
total
```

So:

**TypeScript**

```
User
 └── Order[]
```

becomes:

**PostgreSQL**

```
users
   ↓
orders
```

connected using:

```
foreign key
```

Prisma exists partly to make working between these worlds much easier.

### 1.5 But here's an important correction

Don't think:

```
Prisma converts JavaScript objects into database tables.
```

That's not. its primary purpose. A better mental model is:

```
You design the domain/data model
             ↓
Prisma describes that model
             ↓
Prisma gives your application
a type-safe database API
             ↓
Prisma communicates with database
```

You still need to understand databases. Prisma doesn't replace database knowledge. In fact:

```
The better you understand relational databases, SQL, transactions, indexes, constraints, and data modeling, the better you will use Prisma.
```

This is particularly important for production systems.

### 1.6 The problem Prisma is solved

Suppose we don't use an ORM. We could write:

```js
import { Pool } from "pg";

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

const result = await pool.query(
  `
    SELECT id, name, email
    FROM users
    WHERE id = $1
  `,
  [userId],
);

const user = result.rows[0];
```

This is perfectly legitimate. There is nothing inherently wrong with it. In fact, `raw SQL is extremely powerful`. But notice what you have to manage:

```
SQL syntax
+
parameter binding
+
database connection
+
query results
+
TypeScript types
+
mapping database results
+
relationships
+
migrations
+
schema synchronization
```

As an application grows, this becomes a significant amount of infrastructure. Prisma tries to give you a higher-level abstraction.
For example:

```js
const user = await prisma.user.findUnique({
  where: {
    id: userId,
  },
});
```

Much less code. But the important question is:

```
What did Prisma actually save us from?
```

`Not SQL itself.` It saved us from manually managing many pieces of the application ↔ database boundary.

### 1.7 Three levels of database interaction

This distinction is extremely important. We can roughly think of `three` approaches:

```
Raw SQL
   ↓
Query Builder
   ↓
ORM
```

Let's understand them properly.

**LEVEL A — RAW SQL**

You write SQL directly. Example:

```js
const result = await pool.query(
  `
    SELECT id, name, email
    FROM users
    WHERE email = $1
  `,
  [email],
);
```

You control the SQL. Advantages You get:

```
maximum SQL control
database-specific features
explicit queries
easy access to advanced SQL
no ORM abstraction overhead
```

**Disadvantages**

You manually manage more things. For example:

```
SQL
↓
result.rows
↓
TypeScript types
```

You have to keep these synchronized.

**LEVEL B — QUERY BUILDER**

A query builder lets you `construct SQL using code`. For example, conceptually:

```js
db.selectFrom("users")
  .select(["id", "name", "email"])
  .where("email", "=", email)
  .execute();
```

The query builder might generate SQL conceptually similar to:

```sql
SELECT id, name, email
FROM users
WHERE email = $1;
```

The important difference: You are still `thinking relatively close to SQL.` A query builder generally says:

```
"I'll help you construct SQL safely."
```

**LEVEL C — ORM**

An ORM goes one `abstraction level higher`. Instead of thinking:

```sql
SELECT ...
FROM users
WHERE ...
```

You might think:

```js
prisma.user.findMany({
  where: {
    ...
  }
});
```

You're interacting with:

```
User
Order
Product
Payment
```

as `application-level models`. That's where the term Object-Relational Mapping comes from.

### 1.8 What does ORM actually mean?

Let's break the name apart.

**Object**

Your application works with `objects`:

```js
const user = {
  id: 1,
  name: "Rudra",
};
```

**Relational**

Your database works with relational structures:

```
users
----------------
id | name
1  | Rudra
```

**Mapping**

Something maps one representation to another:

```
Application object
        ↕
Database representation
```

Therefore:

```
Object
   ↓
Relational
   ↓
Mapping
```

ORM. But Prisma deserves a little more nuance.

### The Architecture: It's a Hybrid Engine

Prisma Client actually consists of two main parts working together when your application runs:

- `The JavaScript/TypeScript Layer:` This is the module you import into your code `(import { PrismaClient } from '@prisma/client')`. It handles autocomplete, validates your inputs, and provides the friendly code syntax.

- `The Query Engine (The "Heavy Lifter"):` Behind the scenes, the module starts up a highly optimized, pre-compiled binary engine written in Rust. When you call `prisma.user.findMany()`, the JS module sends that request to the Rust query engine. The engine optimizes the query, translates it into raw SQL, talks directly to the database, and converts the database rows back into clean JSON objects for your application.

### 1.9 Is Prisma "just an ORM"?

This is where I want you to develop a precise understanding. Calling Prisma an ORM is useful. But if you think:

```
"Prisma is just a traditional ORM that converts every object into a database row."
```

your mental model becomes `too simplistic`. Prisma provides a broader `database toolkit` around:

```
Prisma Schema
      +
Prisma Client
      +
Prisma Migrate
      +
Prisma Studio
      +
database connectivity
```

And Prisma Client gives you a `generated, type-safe API` based on your `schema`. For example:

```js
prisma.user.findUnique(...)
```

is not just a `random JavaScript function`. It exists because your Prisma schema contains:

```prisma
model User {
  id    Int    @id @default(autoincrement())
  name  String
  email String @unique
}
```

The schema describes:

```
User
 ├── id
 ├── name
 └── email
```

and `Prisma Client generates a corresponding API`. So mentally:

```
Prisma Schema
      ↓
describes data model
      ↓
Prisma generates Client API
      ↓
TypeScript application
      ↓
database
```

This `generated/type-safe` aspect is one of the most important characteristics of Prisma.

### 1.10 Raw SQL vs Query Builder vs Prisma

Let's compare one simple operation. The requirement is:

```
Find an active user whose email is rudra@example.com.
```

**Raw SQL**

```js
const result = await pool.query(
  `
    SELECT id, name, email
    FROM users
    WHERE email = $1
      AND active = $2
  `,
  ["rudra@example.com", true],
);

const user = result.rows[0];
```

**Query builder**

Conceptually:

```js
const user = await db
  .selectFrom("users")
  .select(["id", "name", "email"])
  .where("email", "=", "rudra@example.com")
  .where("active", "=", true)
  .executeTakeFirst();
```

**Prisma**

```js
const user = await prisma.user.findFirst({
  where: {
    email: "rudra@example.com",
    active: true,
  },
});
```

Three different abstraction levels:

```
RAW SQL

"Tell PostgreSQL exactly what SQL to execute."


QUERY BUILDER

"Help me construct SQL using TypeScript."


ORM / Prisma

"Let me work with my application's data model."
```

None of these is `automatically "better"` in every situation. That's an important professional mindset.

### 1.11 What Prisma does NOT do

This is perhaps more important than what it does. Suppose you build an ecommerce application. You have:

```
User
Product
Cart
Order
OrderItem
Payment
Coupon
Review
Address
Shipment
```

Prisma doesn't magically know that. It doesn't look at:

```
Ecommerce application
```

and say:

```
"Ah yes, you need 10 tables."
```

**`You design the domain.`** You decide:

```
model User {
   ...
}

model Product {
   ...
}

model Order {
   ...
}
```

Prisma then helps represent and operate that design. Think:

```
YOU
 ↓
Understand business domain
 ↓
Design entities
 ↓
Define relationships
 ↓
Define constraints
 ↓
Prisma schema
 ↓
Prisma tooling
 ↓
Database
```

Not:

```
Prisma
 ↓
automatically designs my database
```

This distinction will become extremely important when we reach your database-design mastery work.

### 1.12 Prisma doesn't replace SQL knowledge

Imagine you write:

```js
const users = await prisma.user.findMany({
  where: {
    name: {
      contains: "R",
    },
  },
});
```

You shouldn't think:

```
"I don't need SQL anymore."
```

Instead:

```
Prisma API
    ↓
conceptual query
    ↓
SQL/database operation
```

You should eventually be able to mentally understand:

```
findMany
    ↓
SELECT
    ↓
users table
    ↓
WHERE condition
```

And when you add:

```js
include: {
  orders: true,
}
```

You should start thinking:

```
users
   ↓
relationship
   ↓
orders
   ↓
JOIN / additional relational operation
```

You don't necessarily need to predict Prisma's exact generated SQL `character-for-character`. But you should understand the `database operation` .

### 1.13 What Prisma gives you

Let's build a mental list.

**1. Type safety**

Your diagram says:

```
model User {
  id    Int
  name  String
  email String
}
```

Then TypeScript understands things like:

```js
prisma.user.findMany();
```

and the resulting shape.

**2. Generated API**

From:

```
model User
```

You get APIs around:

```
prisma.user
```

with operations such as:

```js
findUnique()
findFirst()
findMany()
create()
createMany()
update()
updateMany()
delete()
deleteMany()
count()
aggregate()
groupBy()
```

**3. Schema management**

Prisma schema lets you describe your database model:

```
model User {
  id    Int    @id @default(autoincrement())
  name  String
  email String @unique
}
```

**4. Migrations**

You can evolve the database over time. For example:

**Version 1**

```
User
 ├── id
 └── name
```

Then your application needs:

```
email
```

You modify the schema:

```
model User {
  id    Int    @id @default(autoincrement())
  name  String
  email String @unique
}
```

Migration tooling can represent the database change.

**5. Developer tooling**

Prisma also provides tools such as:

```
Prisma Studio
```

for inspecting/managing data through a UI.

### 1.14 But what Prisma doesn't give you

Prisma doesn't automatically give you:

```
Good database design
Good indexes
Correct relationships
Correct transaction boundaries
Correct concurrency strategy
Correct business rules
Good architecture
Good API design
Good authorization
Good security
```

For example:

```
model Order {
  id Int @id
}
```

Prisma is valid. But perhaps your application actually requires:

```
User
Order
OrderItem
Product
Payment
Shipment
```

Prisma won't tell you that. That's your `engineering responsibility` .

### 1.16 A realistic example

Suppose we're building a food delivery system. Business requirement:

```
A customer can place orders. Each order contains multiple products.
```

You decide:

```
Customer
    │
    │ 1
    │
    │ N
Order
    │
    │ 1
    │
    │ N
OrderItem
    │
    │ N
    │
    │ 1
Product
```

Then you might express that using Prisma:

```
model Customer {
  id     Int     @id @default(autoincrement())
  name   String
  orders Order[]
}

model Order {
  id         Int         @id @default(autoincrement())
  customerId Int
  customer   Customer    @relation(fields: [customerId], references: [id])

  items      OrderItem[]
}

model Product {
  id         Int         @id @default(autoincrement())
  name       String
  price      Decimal

  orderItems OrderItem[]
}

model OrderItem {
  id        Int      @id @default(autoincrement())
  orderId   Int
  productId Int
  quantity  Int

  order     Order    @relation(fields: [orderId], references: [id])
  product   Product  @relation(fields: [productId], references: [id])
}
```

Notice the `order of thinking`. We did not start with Prisma.
We started with:

```
business requirement
       ↓
domain concepts
       ↓
entities
       ↓
relationships
       ↓
database design
       ↓
Prisma representation
```

That is the professional workflow.

### 1.17 Why not just use raw SQL everywhere?

Excellent question. You absolutely can. For example:

```js
const result = await pool.query(`
  SELECT *
  FROM users
`);
```

There are companies and projects that use SQL heavily. The question isn't:

```
"Is raw SQL bad?"
```

`It isn't`. The real question is:

```
What abstraction level gives the team the right balance of control, safety, productivity, maintainability, and database access?
```

Prisma gives you:

```
high-level developer experience
+
strong TypeScript integration
+
schema-driven development
+
generated client
+
migration tooling
```

while still ultimately operating against a relational database.

### 1.18 One more important misconception

Don't think:

```
Prisma
 ↓
hides the database
```

A better statement is:

```
Prisma
 ↓
abstracts some database interaction
```

```
The database is still there.
Indexes are still there.
Foreign keys are still there.
Transactions are still there.
The locks are still there.
Constraints are still there.
SQL is still there.
Query performance is still there.
Database design is still there.
```

That's why we're going to learn Prisma under the abstraction , not merely memorize:

```
findMany()
findUnique()
create()
update()
```

### LEVEL 1 — YOUR FIRST MENTAL MODEL

At the end of Level 1, you should be able to explain this yourself:

```
                 APPLICATION
                     │
                     │
              TypeScript objects
                     │
                     │
                     ↓
              Prisma Client
                     │
                     │
                     ↓
               SQL/database
                     │
                     │
                     ↓
                PostgreSQL
```

And understand that there are different abstraction levels:

```
                 HIGH LEVEL
                     ↑
                     │
                  Prisma
                     │
              Query Builder
                     │
                  Raw SQL
                     │
                     ↓
                 LOW LEVEL
```

`Higher abstraction` doesn't mean `"better."` It means:

```
You work farther away from the database's raw representation.
```
