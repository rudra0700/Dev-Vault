### What is a managed backend platform?

Let's first understand the problem that managed backend platforms solve. Imagine you want to develop an application with:

- User registration.
- Login.
- Database.
- Image uploads.
- File storage.
- Real-time communication.

Normally, you might build and manage:

```
Frontend
   |
   v
Your Backend (Express)
   |
   ├── Authentication logic
   ├── API endpoints
   ├── Business logic
   ├── Database connection
   └── File upload logic
          |
          v
       Database
```

You must write backend code, configure infrastructure, manage deployments, secure services, monitor them, and maintain them.

But what if a third-party provider already offers some of these backend capabilities? That's where a `managed backend platform` comes in.

A managed backend platform provides backend infrastructure and services so developers don't have to build and operate every backend component themselves.These platforms are commonly called `BaaS (Backend as a Service)`.

#### Supabase :

Provides PostgreSQL database, authentication, storage, real-time capabilities, and APIs.

#### Firebase :

Provides authentication, databases, storage, hosting, and other backend services.

#### Appwrite :

Provides authentication, databases, storage, and server-side functions.

### How does it work?

Suppose you're building a React application with Supabase. Instead of creating your own `Express authentication API and database access endpoints`, you can use `Supabase's client library`.

```javascript
const { data, error } = await supabase.from("products").select("*");
```

What happens?

1. React calls the Supabase client library.
2. The library communicates with Supabase's remote services.
3. Supabase handles the request.
4. Its services access the database.
5. Results return to your React application.

`Notice something interesting`: You didn't write an Express backend. But a backend still exists! Supabase is operating backend infrastructure for you. You are using someone else's managed backend instead of building and maintaining all those services yourself.

### Does managed backend mean no business logic?

`No`. You still write your application's business logic. For example:

- What happens when an order is placed?
- What discounts should a customer receive?
- What happens when an order is cancelled?
- Can a customer purchase more products than available stock?

You may implement these rules in:

- Your frontend, for non-sensitive UI behaviour.
- Database functions or policies.
- Serverless functions.
- A separate custom backend.

`Remember` : Managed backend means managed infrastructure and backend capabilities, not that `the platform automatically understands your application's business requirements`.

### What is a database server?

Let's break down the name.

- Database = Organized collection of data.
- Server = Something that provides a service to other clients.

A database server is a `computer or software process` that manages a database and responds to requests to `store, retrieve, update, and delete data`. For example, `PostgreSQL is database server software`.

Imagine:

```
             Your Express Backend
                     |
                     | SQL Query
                     |
                     v
              PostgreSQL Server
                     |
                     v
                Database
                 (Data)
```

Your Express application sends a query:

```sql
SELECT * FROM products;
```

`PostgreSQL receives the query, executes it, and returns the results`. The database `server` handles responsibilities such as:

- Storing data.
- Retrieving data.
- Updating data.
- Deleting data.
- Managing concurrent database operations.
- Enforcing database constraints.
- Managing transactions.
- Managing database users and permissions.
- Recovery and durability mechanisms.

### Is database server the same as database?

`No`. This distinction matters.

| Term                    | Meaning                                              |
| :---------------------- | :--------------------------------------------------- |
| Database                | Organized collection of data                         |
| Database server         | `Software that manages and serves database requests` |
| Database server machine | Computer that runs database server software          |
| PostgreSQL              | Database management system (DBMS)                    |

For example, your PostgreSQL server might manage a database called `ecommerce`. Inside that database, you might have:

```
ecommerce
│
├── users
├── products
├── orders
├── payments
└── categories
```

`Your application sends requests to PostgreSQL, not directly to individual table files`.

### What is an application server?

```
An application server is software that executes application code and provides application-level functionality to clients or other services.
```

Let's use your Express backend. Imagine this request:

```
POST /orders
```

Your Express application receives the request. Then it:

```
1. Checks whether the user is authenticated.
2. Validates the order.
3. Checks product availability.
4. Calculates the order total.
5. Coordinates order creation.
6. Communicates with PostgreSQL.
7. Returns a response.
All this application-specific processing happens in your application.
```

That's the role of an `application server`.

### Database server vs application server

This is one of the most important distinctions in backend development.

| Application server                                         | Database server                                       |
| :--------------------------------------------------------- | :---------------------------------------------------- |
| Executes application code                                  | Manages database operations                           |
| Handles business workflows                                 | Handles data storage and retrieval                    |
| Applies business rules                                     | Enforces database rules                               |
| Handles application-level authentication and authorization | Handles database-level authentication and permissions |
| Communicates with external APIs                            | Manages database transactions                         |
| Example: Node.js / Express                                 | Example: PostgreSQL                                   |

Think about their responsibilities this way:

- `Application server` : What should the application do?

- `Database server`: How should the application's data be stored and managed?

`For example`: A customer orders five products.

#### Application server:

```javascript
const orderTotal = quantity * product.price;

if (quantity > product.stock) {
  throw new Error("Insufficient stock");
}
```

#### Database server:

```sql
INSERT INTO orders (
    user_id,
    total_amount
)
VALUES (
    10,
    500
);
```

Of course, production order processing needs transactional stock checks and updates to avoid race conditions. The example only illustrates the responsibility distinction.

### What exactly is a server?

You've heard:

- Web server.
- Application server.
- Database server.
- Physical server.
- Centralized server.

`Why do we call all of them servers?`

Let's understand the underlying meaning.

```
A server is something that provides a service or resource to another computer or program, called a client.

```

The word server comes from the idea of serving. Think about a restaurant.

- Customer = Client.
- Waiter = Server.
- Food and drinks = Services/resources.

The customer makes a request. The waiter serves the requested item (resources).

In computing, the same concept applies.

```
Client                   Server
  |                         |
  |------ Request --------->|
  |                         |
  |                    Processes request
  |                         |
  |<------ Response --------|
```

For example:

Your React application requests `product information`.
Your Express backend receives the request and serves the requested information (resources). That's why it's called a server.

### Does a server have to be a physical computer?

`No!`

A server can refer to:

1. A physical computer.
2. A virtual machine.
3. A software process providing a service.

For example:

```
You run:
node server.js
```

Your Node.js application `starts listening for HTTP requests`. `That Node.js process is acting as a server`.
It is software running on a computer. `It doesn't mean you have purchased a separate physical machine`.Similarly, PostgreSQL runs as a `server process`. One physical computer can run several server processes.

### What is a web server?

A web server is `software` that handles HTTP requests and provides `web resources or responses to clients`.

Its primary responsibilities commonly include:

- Receiving HTTP requests.
- Serving HTML, CSS, JavaScript, and images.
- Handling HTTP responses.
- Acting as a reverse proxy.
- Forwarding requests to application servers.
- Handling TLS termination and other HTTP infrastructure concerns.

Examples:

- Nginx.
- Apache HTTP Server.
- Caddy.

### How does a web server work?

Imagine you enter:

```
https://example.com/about
```

Your browser sends an HTTP request. The web server receives it. If the requested resource is a `static HTML file`, the web server can serve it directly.

```
Browser
   |
   | HTTP Request
   v
Nginx Web Server
   |
   | Static HTML
   v
Browser
```

But what if the request requires business logic?

```
For example:
POST /api/orders
```

The web server can forward the request to an `application server`.

```
Browser
   |
   | HTTP Request
   v
Nginx Web Server
   |
   | Forward Request
   v
Node.js Application Server
   |
   v
PostgreSQL Database
```

Here:

- `Nginx handles web traffic`.
- Node.js executes application logic.
- PostgreSQL manages data.

### Is Express a web server or application server?

This question is slightly tricky. Express is a `web application framework`. When you use:

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
  res.send("Hello World");
});

app.listen(3000);
```

Node.js creates an `HTTP server that listens for requests`, while Express provides routing and middleware functionality. So your Express application can act as an HTTP server and an application server.

The categories are based on responsibilities, not necessarily separate physical machines or processes.Similarly, Nginx can serve static content and reverse-proxy requests to Node.js.

### What is a physical server?

Now let's distinguish software servers from physical servers.

```
A physical server is an actual computer designed to provide services to other computers over a network.
```

It contains physical hardware:

- CPU.
- RAM.
- Storage drives.
- Network interfaces.
- Motherboard.
- Power supply.

Imagine a company purchases a physical server and installs:

```
Physical Server Machine
│
├── Operating System
│
├── Nginx
│
├── Node.js Application
│
└── PostgreSQL
```

All three `software components` run on the same physical computer. That computer is the physical server.
But the three software components have different responsibilities.

### What about cloud servers?

When you rent a server from a cloud provider, you may actually be renting a virtual machine rather than an entire physical machine. For example:

- Amazon EC2.
- Google Compute Engine.
- Azure Virtual Machines.

`A cloud provider owns physical machines in its data center`. It uses `virtualization to create multiple virtual machines`.

You rent one of those virtual machines and deploy your application there. So you might say:

```
"I'm deploying my backend to a cloud server."
```

Technically, you might be deploying to a virtual server hosted on physical infrastructure.

### What is a centralized server?

A centralized server is a server that acts as a common, central point for providing services, processing requests, or managing shared resources for `multiple clients`.

Imagine a school management application. The school has:

- 500 students.
- 50 teachers.
- 10 administrators.

All of them need to access the same information. Instead of maintaining separate databases on every user's computer, the application uses a central backend and database.

The central backend provides:

- Authentication.
- Authorization.
- Business logic.
- Shared data access.
- Consistent application rules.

### Why centralize?

Imagine you didn't have a central backend. Every client would need to manage its own business rules and potentially maintain its own data. You could encounter:

- Different versions of business rules.
- Inconsistent information.
- Difficult synchronization.
- Duplicate data.
- Difficult access management.
  A centralized service can solve many of these problems.

### Does centralized mean one physical server?

`No!` This is another common misunderstanding.
A centralized service can run on:

- One physical machine.
- Multiple virtual machines.
- Multiple application instances.
- A cloud infrastructure distributed across multiple data centers.

For example, your backend might have 20 instances behind a load balancer, but they collectively provide one logically centralized application service.

Centralized describes the organization and control of a service, not necessarily the number of physical machines.

It also introduces potential trade-offs: if the central service becomes unavailable, many clients may be affected. Therefore, production systems often use redundancy and failover.

### Next.js: Is it monolithic or modular monolithic?

Now let's connect everything to modern full-stack development. You mentioned Next.js. Next.js is a full-stack React framework. You can build:

- Frontend UI.
- Backend API endpoints.
- Server-side rendering.
- Server-side data fetching.
- Authentication workflows.
- Database interactions.
- Server-side business logic.

You don't necessarily need a separate Express application. But what architectural style does this represent? It can be a monolithic application or a modular monolith, depending on how you organize and deploy it. Let's understand the difference.

### Next.js as a monolithic application

Imagine this project:

```
my-ecommerce/
│
├── app/
│   ├── page.js
│   ├── products/
│   │   └── page.js
│   ├── orders/
│   │   └── page.js
│   └── api/
│       ├── products/
│       └── orders/
│
├── lib/
│   └── db.js
│
└── package.json
```

Your frontend and backend functionality exist in one Next.js project. You deploy the application as `one application unit`.

For example:

```
                  Next.js Application
                          |
             ┌────────────┴────────────┐
             |                         |
         Frontend                  Backend
             |                         |
         React UI              Route Handlers
                                       |
                                 Business Logic
                                       |
                                       v
                                  PostgreSQL
```

This is a full-stack `monolithic application`.Why?Because the frontend and backend functionality are organized inside one application and deployed together as one application unit.

### Next.js as a modular monolith

Now imagine you organize your application into `business modules`.

```
src/
│
├── modules/
│   ├── auth/
│   │   ├── auth.service.js
│   │   ├── auth.repository.js
│   │   └── auth.validation.js
│   │
│   ├── products/
│   │   ├── product.service.js
│   │   ├── product.repository.js
│   │   └── product.validation.js
│   │
│   ├── orders/
│   │   ├── order.service.js
│   │   ├── order.repository.js
│   │   └── order.validation.js
│   │
│   └── payments/
│       ├── payment.service.js
│       └── payment.repository.js
│
├── app/
│   ├── products/
│   ├── orders/
│   └── api/
│
└── lib/
    └── db.js
```

Now you have:

- One Next.js project.
- Multiple business modules.
- Separate responsibilities.
- A shared application codebase.
- One application deployment unit.

`This is a modular monolith`.

`Important concept` : Modular monolith is still a type of monolithic architecture.

The difference is that a modular monolith has intentionally defined internal module boundaries.

### But does deploying to one server automatically make it a monolith?

Not necessarily! This is a thinking mistake I want you to avoid. You said:

```
"Next.js is deployed on one server, so it must be a monolith."
```

There is a problem with that reasoning. Deployment location alone doesn't determine the architecture.
Imagine you have three independent services running on one physical server:

```
One Physical Server
│
├── User Service
├── Order Service
└── Payment Service
```

They might be independently developed, deployed, and communicated with over HTTP. his could still be a microservices architecture, despite all three services running on the same physical machine.

Likewise, one application can run across multiple physical servers and remain a monolith.

Monolith vs microservices is primarily about `application/service boundaries and independent deployment`, not simply the number of physical servers.

### 9.4 One more important Next.js detail

Next.js can be deployed in different ways:

- As a traditional Node.js server.
- Using Docker.
- On serverless infrastructure.
- On supported edge runtimes.
- As a static export for suitable applications.

Therefore, a Next.js application doesn't necessarily run on one physical server or even one continuously running server process.

If you use serverless deployment, different routes or functions may execute independently on managed infrastructure.

Not every application needs every component. For example, a simple static website might only need browser execution and static file hosting.

A Next.js application might combine web serving and application processing within the Next.js runtime.

A larger system might use separate web servers, application servers, databases, caches, and other infrastructure.

The architecture depends on the requirements.

```
Technology should follow architectural requirements, not the other way around.
```

`Don't ask only what a component is called. Ask what responsibility it performs, why it exists, where it runs, and how other components communicate with it.`
