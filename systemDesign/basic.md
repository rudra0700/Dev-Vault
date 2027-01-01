# System Design

You have to look every corner of your project.

At a first glance, you may not need everything but have to gather knowledge of every corner case. You must know where to look and when to look when making large application.

System design is not about choosing technologies. It is about making `architectural decisions (to choose architecture like monolith, microservices)` to solve a problem while considering `scalability, performance, maintainability, reliability, security, and cost`.

Always learn this topic from an `engineering perspective` rather than memorizing architecture names.

### What is system design?

Imagine you're building an e-commerce application.Initially, your application needs to:

- Register and authenticate users.
- Display products.
- Allow users to place orders.
- Process payments.
- Manage inventory.
- Store order history.
- Send notifications.

You can write all this functionality in one application. But as the application grows, several questions arise:

1. Where should the business logic live?
2. Where should the database live?
3. Should the frontend and backend be separate?
4. Should everything run in one application?
5. Should different responsibilities be separated?
6. How will the application handle thousands of users?
7. What happens if one part of the application fails?
8. How can developers maintain and update the system?

```
System design is the process of answering these questions and defining how different components of a software system interact with one another.
```

### Two major areas of system design

#### High-Level Design (HLD) - Big Picture :

Focuses on the overall architecture of the system.

- Components and their responsibilities.
- Communication between components.
- Database architecture.
- Application deployment.
- Scalability and reliability.

#### What is component?

A Software system is made up of multiple parts, and each part has a `particular responsibility`.

```
A component is an individual building block of a software system that performs a particular responsibility.
```

For example, imagine you're building an e-commerce application. What does this application need?

- A user interface.
- Authentication.
- Product management.
- Order management.
- Payment processing.
- Database.
- Image storage.
- Notification system.

These are examples of components. Each component handles a particular responsibility, and components communicate to complete the application's functionality.

Notice that these components don't necessarily mean `separate servers`.

```
Node.js Backend
│
├── Authentication Module
├── Product Module
├── Order Module
├── Payment Module
└── Notification Module
```

All five components can exist inside one `Node.js application`. They are logically separate components, but they might run inside the same process. This is why you should distinguish between:

- `Logical components` :Parts separated by responsibility.
- `Deployment components` :Parts deployed independently.
- `Infrastructure components` :Servers, databases, caches, networks, and other infrastructure.

`A component is not automatically a server`.

#### Follow the url : Components in real application (Image) :

https://i.ibb.co.com/5gRSB3hL/i-6b34acf9b5d48191a50e1368fb7b2599-attachment-0.jpg

#### Low-Level Design (LLD) - Internal Details

Focuses on how individual components are implemented.

- Classes and objects.
- Interfaces.
- Functions and methods.
- Design patterns.
- Relationships between modules.
- Detailed database models.

### What is software archtechture ?

Software architecture is the `fundamental structural organization` of a software system. It describes:

- What components exist?
- What responsibilities each component has.
- How components communicate.
- Where components are deployed.
- How data flows through the system.

Think about constructing a building. Before constructing it, you need an architectural plan:

- How many floors?
- Where are the rooms?
- Where are the stairs?
- Where are the entrances?
- How are different areas connected?

Software architecture works similarly. You decide how your software components are organized before implementing the entire system.

#### Archtural pattern practice by as counting day :

- Day 1 - Application architecture
- Day 2 - Application performance
- Day 3 - Application scability
- Day 4 - Microservice architecture
- Day 5 - Application reliability
- Day 6 - Application security
- Day 7 - Technology Stack
- Day 8-10 - System design case studies

## Application Architechture

First thought should be **`what are we going to develop?`**. Then **`what architecture we need`** and **`why this architecture is best.`**

Lets walk with a hypothetical e-commerce application

```
An E-commerce application requirement by client. Below  feature must include

Catalog
Shopping Cart
Recommendation
Reviews
Orders
Payment
Inventory
```

Then we have to think, `which architecture should we follow? what are the options?`

#### Architecture Options :

- Monolithic
- 2-tier
- N-tier
- Modular monolith
- Microservice
- Event Driven
- Cloud Native
- Serverless
- etc

By the way, above all architecture is about `client-server` architechre since we are making `web application`

We can also follow `hybrid architecure` like mix two or more architecture together

### Monolithic architechture :

Monolithic architecture refers to a software application design where all components are tightlt coupled and integrated into a single, sef-contained unit. Imagine a large building constructed from a single piece of a stone. Thats the essence of a monolithic architecture.

In other words :

```
A monolithic architecture is an architecture in which the application's major functional components are developed and deployed together as one application.
```

For example, imagine an e-commerce backend containing:

- Authentication module.
- User module.
- Product module.
- Order module.
- Payment module.
- Notification module.

In a monolithic application, these modules can all exist inside `one backend application`. They may have separate folders, files, services, and responsibilities, but they belong to one deployable application.

`The important point` : One application, one deployment unit.

### Why is it called monolithic?

Let's understand the word.

- Mono = One.
- Lithic = Stone.

Monolithic literally refers to something resembling one large stone. The name represents the idea that the application is `packaged and deployed as one unified unit`. `It doesn't mean that your code must be written in one file`. You can have 500 files and 50 modules and still have a monolithic architecture.

### How does monolithic architecture work?

The request flow:

- The frontend sends an HTTP request.
- The backend receives the request.
- The relevant route handles it.
- The corresponding controller processes it.
- The service layer executes business logic.
- he database layer communicates with the database.
- The backend sends a response.

`All backend modules run as part of the same application`. For example:

```
E-commerce Application
│
├── Authentication
│   ├── auth.controller.js
│   ├── auth.service.js
│   └── auth.routes.js
│
├── Users
│   ├── user.controller.js
│   ├── user.service.js
│   └── user.routes.js
│
├── Products
│   ├── product.controller.js
│   ├── product.service.js
│   └── product.routes.js
│
├── Orders
│   ├── order.controller.js
│   ├── order.service.js
│   └── order.routes.js
│
├── Payments
│   ├── payment.controller.js
│   ├── payment.service.js
│   └── payment.routes.js
│
└── server.js
```

`This is a modular monolith` : `one deployable application with internally separated modules`. A monolithic application doesn't have to be poorly organized.

**`Note`** : Single Tier Architecure

Tier means `logical layer`. Logical layer means `user interface, business logic, data interface, database`. If all this layer stayed together, then its a monolithic application.

#### Key characteristics :

- `Single codebase`

- `Simple commmunication` (Modules can communicate through oridinary function calls. You don't necessarily need HTTP requests between internal modules.)

```javascript
const order = await orderService.createOrder(data);

const payment = await paymentService.processPayment(order);
```

- `Shared codebase` Different developers can work on different modules inside the same repository.

- `Easier initial development` (You don't need to establish multiple independently deployed services).

- `Centralized deployment` ( even a single comma change will cause an another full deployment)

- `Shared Database` ( All component will use a single database. You can also enforce module ownership over particular tables.)

- `Tight coupling` (All component are together)

- 6. `Easier local debugging` (You can often run the complete backend locally and debug a request across multiple modules).

#### Advantage of monolith architecture :

- `Simpliciy` : Easy to understand, build and deploy `initially`.

- `Mantainability` : Easier to maintain a due to a single codebase and centralised deployment.

- `Cost-affective` - Lower initial development and deployment cost as no multiple server is not required.

- `Performance` - Can be faster for simple applications due to tight coupling and shared resources (Multiple server cause network latency, but here everything like order, product, inventory in same place. )

#### Disadvantage of monolith architecture :

- `Scalibility` : Difficult to scale individual feature without impactice the entire application.

- `Maintainability` : Can become difficult to maintain as the application grows and becomes more complex.

- `Agility` - Difficult to implement new features or updates without affecting the entire application.

- `Single point of failure` : If the application crashes, the entire system is down

`One important clarification : a bug in one module doesn't automatically crash every monolithic application. Proper error handling and process isolation matter. However, everything shares the same application runtime and deployment boundary.

#### Suitable for :

- `Simple application` : where the functionality is limited and unlikely to change significantly

- `Small teams` : where resources are limited and simplitcity is essential.

- `Proof of concept (POC)` : where the focus is on validating a concept before investing in a more complex architecture. Its also called `MVP` or `Prototype`.

### Best-case scenarios

#### Scenario 1: Blog application

Features

- User authentication.
- Create posts.
- Edit posts.
- Delete posts.
- Comments.
- Categories.

A monolithic backend is an excellent choice.

#### Scenario 2: School management application

Features

- Student management.
- Teacher management.
- Waiting.
- Results.
- Races.

A modular monolith can handle this perfectly well.

#### Scenario 3: Small e-commerce application

Features

- Products.
- Users.
- Orders.
- Payments.
- Admin dashboard.

You don't need `microservices` just because your application has `multiple modules`.

### Worst-case scenarios

Consider an application with extremely high traffic and different workloads. For example:

- Product browsing receives millions of requests.
- Order processing has a completely different workload.
- Notifications need independent background processing.
- Different teams need to deploy their modules independently.

If everything is tightly coupled inside one deployment unit, independent scaling and deployment become difficult. But remember:

```
A monolith can serve millions of users if it's properly designed and scaled.Traffic alone does not automatically mean you need microservices.
```

### 2 Tier architechture :

A 2-tier architecture is a software architecture pattern that divides the application into two distinct layers. `The client communicates directly with the database tier.`

- `Presentation tier (client)/ Third party client` : This layer handles the user interface and interacts with the user directly

- `Data tier (server)` : This layer handles the business logic, data, storage and processing

#### Follow the image to understand the 2-tier architecture :

https://i.ibb.co.com/v6Kmt380/i-6b34b8fe3c8c819183d899802b9d3ad1-attachment-0.jpg

#### Tier 1: Third-party client

The client handles the user interface and potentially some `application logic`. Examples:

- Desktop application.
- Browser application.
- Mobile application.

#### Tier 2: Data tier

The data tier stores and manages data. Examples:

- PostgreSQL.
- MySQL.
- SQL Server.

The client communicates directly with the database.

### Why is it called two-tier?

Because the architecture has two logical layers of responsibility:

```
Tier 1: Client
        |
        |
Tier 2: Database
```

The important thing is the `direct communication` between the `client` and the `data tier`. This is different from a traditional three-tier architecture where an application server sits between them.

#### How does it work?

Imagine a `desktop inventory management` application. A user wants to retrieve product information. The flow:

1. User clicks the View Products button.
2. The desktop application creates a `database query`.
3. The application connects directly to the database.
4. The database executes the query.
5. The database returns the results.
6. The desktop application displays the products.

For example:

```
Desktop Application
        |
        | SQL Query
        |
        v
   PostgreSQL
        |
        | Query Result
        |
        v
Desktop Application
```

The client itself can contain database connection logic.

#### Characteristics of two-tier architecture

- `Direct database communication` : There is no separate application server between the client and database.

- `Simple architecture` : Only two primary thirds need to communicate.

- `Client-side processing` : Some application logic can execute on the client.

- `Database dependency` : The client needs access to the database service.

- `Potential security concerns` : If clients connect directly to the database, database credentials and access permissions must be handled carefully.

- `Scaling challenges` : As the number of clients increases, managing database connections and access becomes more challenging.

#### Advantage of 2-tier architecture :

- `Improved scalibility` : The tiers can be scaled independently, which makes it easier to adapt to changing demands

- `Enhanced maintainability` : Changes to the presantation layer do not affect the data tier and vice versa, making it easier to maintain and update the application.

- `Increased security` : Sensitive data can be stored securely on the server, while the presenation layer only deals with the displaying information

- `Flexibility in technology choice` : Different technologies can be used for each tier, which allows for better specialization and optimization.

- `Simplified deployment` : Each tier can be deployed independently, making it easier to manage and update the application.

- `Performance benefit` : 2-tier architechture can be more efficient than single tier architecture for complex application, as it avoids unnessary data transfer and processing on the client.

#### Disadvantage of 2-tier architechture :

- `Increased complexity` : Compared to single-tier architecture, 2-tier architechtures are more complex to design and implement`

- `Additional network traffic` : Communication between ties can generate additional network traffic, which may impace performance for geographically distributed user.

- `Single point of failure` : If the server fails, the entire application becomes unavailable.

#### Another Advantage and disadvantage of 2-tier architecture :

| Advantage                                   | Disadvantage                         |     |
| :------------------------------------------ | :----------------------------------- | :-- |
| Simple architecture                         | Database exposed to clients          |     |
| Direct communication                        | Harder to centralize business logic  |     |
| Fewer infrastructure components             | Database connection management       |     |
| Can perform well in controlled environments | Difficulty managing many clients     |     |
| Suitable for small controlled systems       | Changes may require updating clients |     |

#### Suitable for :

- Medium-sized applications with increasing complexity

- Applications requiring scalibilty and maintainabilty.

- Applicaitons where security and data protection are important.

- Applications needing different technologies for presantation and data processing.

### When should you use two-tier architecture?

Use it when:

- You're developing an internal desktop application.
- The number of users is limited.
- Users operate within a trusted network.
- The application has controlled database access.
- The system doesn't require a separate centralized
  application server.

### Best-case scenarios

#### Scenario 1: Small office inventory application

Imagine a company has a few employees who use a desktop application to manage inventory. The desktop application communicates directly with a database on the company's internal network. This can be a reasonable two-tier architecture.

#### Scenario 2: Small internal database application

A company creates an internal application to retrieve and update records from a controlled database. Two-tier architecture can be sufficient.

### Worst-case scenarios

Imagine you're developing a public-facing banking application. You don't want every user's browser or mobile application to connect directly to your database.Why?

- You would need to manage database access across many clients.
- You cannot safely rely on client-side business rules.
- Centralized authorization becomes more difficult.
- Database credentials and network exposure become serious concerns.
- Scaling database connections becomes challenging.

For public web applications, placing a backend application server between the client and database is generally the best design.

`Important` :Two-tier doesn't inherently mean insecure. Security depends on the `deployment environment and controls`. However, direct client-to-database access creates additional security and management `challenges`.

### In two-tier architecture, who writes the business logic?

In a typical three-tier architecture, we write business logic in an application server, usually using a backend language or framework.

But in two-tier architecture, there is no separate application server between the client and database. So, where does the business logic go?

```
The business logic is generally written in the client application, or in the database itself.
```

Let's understand both possibilities.

#### Business logic inside the client application :

Imagine you're developing a desktop inventory management application. Its architecture:

Client application (Desktop)

- User interface
- Business logic
- Validation
- Database connection code

```javascript
async function addProduct(product) {
  if (product.price <= 0) {
    throw new Error("Invalid price");
  }

  await database.query("INSERT INTO products ...");
}
```

Here, the developer writes the business logic inside the desktop application. For example:

- Product price must be greater than zero.
- Product quantity cannot be negative.
- Product name cannot be empty.
- Calculate the total price.

The client executes these rules and communicates `directly with the database`. There is no separate application server.

#### Business logic inside the database

There is another possibility. A database can execute logic using:

```
- Stored procedures.
- Functions.
- Triggers.
- Constraints.
```

For example, PostgreSQL supports `stored functions and procedures`. Imagine you want to calculate the total price of an order. You could implement this calculation in a database function.

```sql
CREATE FUNCTION calculate_total(
    quantity INTEGER,
    price NUMERIC
)
RETURNS NUMERIC
LANGUAGE SQL
AS $$
    SELECT quantity * price;
$$;
```

Then the client can call this database function.

```sql
SELECT calculate_total(5, 100);
```

```
Result:
500
```

So, in two-tier architecture, business logic can exist in the client, database, or both.

`Important` : A database `constraint or stored procedure` is not a complete replacement for a backend application. Complex workflows, authentication, external API integration, and authorization often become difficult to manage if everything is pushed into the database.

### N-tier (3) architechure :

N-tier architecture, also known as multi-tie architecture, is a software architecture pattern that
separates the application into multiple layers, each with distinct responsibilities.

1. Presentation Tier
2. Business Logic Tier
3. Data Access Tier
4. Integration Tier (Optional)
5. Third-party Tier
6. Database Tier

### Understand three-tier architecture first

`Three-tier` architecture is one of the most common forms of N-tier architecture. It contains:

1. Presentation tier.
2. Application/Business tier.
3. Data tier.

#### Tier 1: Presentation tier

This is the user interface. Its responsibility is to:

- Display information.
- Collect user input.
- Send requests.
- Display responses.

Examples:

- React.
- Angular.
- View.
- Mobile application.

#### Tier 2: Application/Business tier

This is where the application processes requests and applies business rules. Its responsibilities include:

- Authentication.
- Authorization.
- Validation.
- Business logic.
- Application workflows.
- Coordinating data access.

Examples:

- Node.js with Express.
- Java Spring Boot.
- Python Django.
- ASP.NET Core.

#### Tier 3: Data tier

This tier is responsible for storing and retrieving information. Examples:

- PostgreSQL.
- MySQL.
- MongoDB.

### How does it work?

Let's use a real example. A user places an order in your e-commerce application. The request flow:

1. User clicks Place Order in React.
2. React sends an HTTP request to the Express backend.
3. Express receives the request.
4. The backend validates the request.
5. Business logic checks inventory and order rules.
6. The data access layer communicates with PostgreSQL.
7. PostgreSQL stores the order.
8. The backend returns the response.
9. React displays the order confirmation.

`Notice something important` : The frontend doesn't directly communicate with PostgreSQL. The backend sits between the frontend and database.

### Features of N-tier architecture

- `Separation of responsibilities` : Different third parties handle different responsibilities.

- `Better maintainability` : You can modify one part without necessarily changing everything else.

- `Centralized business logic` : Business rules can live in the backend rather than being duplicated across clients.

- `Better security boundaries` : The database can remain private behind the application tier.

- `Independent scaling (when deployed independently)` : different third parties can have different scaling strategies.

- `More complex infrastructure` : More third parties can mean more communication, configuration, deployment, and monitoring work

For example:

- More frontend delivery capabilities.
- More backend instances.
- Separate database scaling.

### When should you use N-tier architecture?

Use it when:

- Your application has multiple distinct responsibilities.
- You need centralized business logic.
- Multiple clients use the same backend.
- You need clear separation between UI, business logic, and data.
- Your application requires maintainability and controlled growth.

### Best-case scenarios

#### Scenario 1: E-commerce application

```
React Frontend
      |
      v
Express Backend
      |
      v
PostgreSQL Database
```

Responsibilities are separated.

#### Scenario 2: Hospital management system

```
Presentation
     |
Application / Business Logic
     |
Data Access
     |
Database
```

Different business workflows can be organized into separate modules and layers.

#### Scenario 3: Banking application

A layered architecture can help centralize authorization, validation, transaction rules, and data access.

A production banking system would also need additional security, auditing, availability, and resilience mechanisms.

### Worst-case scenarios

Imagine you're building a tiny application that only allows users to save personal notes. If you introduce:

- Five independently deployed third parties.
- Multiple communication protocols.
- Several infrastructure components.
- Separate deployment pipelines for every tier.

You might create unnecessary complexity. `More thirds do not automatically mean better architecture`.

#### Advantage of N-tier architechture :

- `Improved Scalability`: Each tier can be scaled independently, which allows the application to adapt to changing demands more efficiently.

- `Enhanced Maintainability`: Changes to one tier do not affect other tiers, making the application easier to maintain and update.

- `Increased Security`: Sensitive data can be securely stored in separate tiers, limiting access an potential vulnerabilities.

- `Flexibility in Technology Choices` : Different technologies can be used for each tier, enabling specialized tools and optimized performance.

- `Simplified Deployment` : Each tier can be deployed independently, making deployment an management more manageable.

#### Disadvantage of N-tier architechture :

- `Increased Complexity` : Compared to simpler architectures, N-tier architectures require more planning and design effort.

- `Additional Network Traffic` : Communication between tiers can generate additional network traffic, potentially impacting performance.

- `Increased Debugging Difficulty` : Debugging issues across multiple tiers can be more complex than in simpler architectures.

#### Suitable For :

- Large-scale web applications with complex business logic and multiple data sources.

- Enterprise applications that require integration with different external systems and services.

- Mission-critical applications where security and reliability are paramount

### The most important distinction: Monolithic vs Two-tier vs N-tier

Monolithic, two-tier, and N-tier are not three mutually exclusive alternatives on the same architectural dimension.

They describe different aspects of architecture.

- Monolithic describes how an application is packaged and deployed.
- Two-tier describes how the client and server/data responsibilities are organized.
- N-tier describes how an application is divided into tiers.

This is an extremely important distinction.

### Can monolithic and N-tier exist together?

Absolutely! Imagine this application:

```
                 React Frontend
                       |
                       v
              Node.js Backend
              (ONE deployment)
                       |
          ┌────────────┼────────────┐
          |            |            |
      Controller    Services    Data Access
          |            |            |
          └────────────┼────────────┘
                       |
                       v
                   PostgreSQL
```

Your Node.js backend is a monolithic application because it is deployed as `one application`. But internally, it has `multiple logical layers`. It can therefore be described as a `layered monolith`. This is a common and useful architecture.

You can even have a modular monolith with separate business modules:

```
                 Backend Application
                 (Single Deployment)
                          |
       ┌──────────────────┼──────────────────┐
       |                  |                  |
   User Module       Product Module     Order Module
       |                  |                  |
       └──────────────────┼──────────────────┘
                          |
                       Database
```

The modules are separated logically, but deployed together

### Layer vs Tier: What's the difference?

These terms are often used interchangeably, but technically they are different.

| Layer                            | Tier/Third                                    |
| :------------------------------- | :-------------------------------------------- |
| Logical separation               | Physical/deployment separation                |
| Separates responsibilities       | Separate execution environments               |
| Can exist inside one application | Often involves separate processes or machines |
| Example: service layer           | Example: backend server                       |

```
One Node.js Application
        |
        ├── Controller Layer
        ├── Service Layer
        └── Repository Layer
```

These are three `logical layers`. But they might all execute inside the same Node.js process on `one server`. Therefore, you have three layers, but not necessarily three physical tiers.

### Four possible combinations :

| Architecture description             | Possible? |
| :----------------------------------- | :-------- |
| Monolithic + modular                 | Yes       |
| Monolithic + modular                 | Yes       |
| Monolithic + three-tier deploymen    | Yes       |
| Monolithic + multiple logical layers | Yes       |

For example, you can deploy a layered monolithic backend on one application server, with PostgreSQL on a separate database server. It remains a monolithic backend application even though the overall system has multiple physical tiers.

`One important caveat about scaling`: a monolith can be horizontally scaled by running multiple copies behind a load balancer. What is difficult is independently scaling one internal module without scaling the rest of the application.

### A very important real-world example: Build the same project using different architectures

Let's imagine you're developing a school management application. It contains:

- Students.
- Teachers.
- Races.
- Waiting.
- Results.
- Payments.

How would you design it?

#### Option A: Monolithic architecture

```
School Management System
│
├── Authentication
├── Students
├── Teachers
├── Courses
├── Attendance
├── Results
└── Payments
```

One backend application handles everything.Suitable for a small or medium-sized school management product.

#### Option B: Two-tier architecture

```
Desktop School Application
          |
          | Direct database connection
          |
          v
      PostgreSQL
```

A school installs a desktop application on a few authorized computers. The application directly communicates with a database on the school's internal network. Suitable for a `controlled environment`.

#### Option C: Three-tier architecture

```
React Web Application
          |
          v
Node.js / Express Backend
          |
          v
      PostgreSQL
```

This is suitable for a web-based school management platform where students, teachers, and administrators access the same system through different interfaces.

`Notice that you could still implement Option C as a modular monolith`. That's why architecture decisions must be made by understanding the actual problem, not by choosing the architecture with the most impressive name.

### Common mistakes you should avoid

These are particularly important when studying system design.

- `Mistake 1 : Thinking monolithic means one file` - Wrong. A monolith can have hundreds of files and properly separated modules.

- `Mistake 2: Thinking monolithic means one server` - . Wrong. You can run multiple instances of the same monolithic application behind a load balancer.

- `Mistake 3: Thinking N-tier means microservices`- Wrong. N-tier describes tiers and separation of responsibilities. It doesn't require independently deployed services.

- `Mistake 4: Thinking more third parties mean better performance` - Wrong. Every additional network boundary can introduce latency and operational complexity.

- `Mistake 5: Thinking two-tier is always insecure` - Wrong. It can work in a controlled environment with appropriate network restrictions and database permissions. Its limitations become more significant when clients are numerous or untrusted.

- `Mistake 6: Thinking every project needs a complex architecture` - Wrong. Architecture should solve actual problems, not create unnecessary ones.

### Does every application need a server?

`No!`. An application can work without a remote backend server. However, `we need to understand what kind of application we're talking about`. There are two common categories.

### Standalone applications

A standalone application can execute its main functionality locally without depending on a remote backend server. Examples:

- Calculator.
- Offline text editor.
- Simple image viewer.
- Offline note-taking application.
- Desktop drawing application.

Let's take a calculator application.

```
When you enter:
10 + 20
```

The application calculates the result locally.

```javascript
const result = 10 + 20;

console.log(result); // 30
```

Does this require a backend server? `No.` Why? Because:

- Input comes from the user.
- Calculation happens locally.
- Result is displayed locally.

There is no need to communicate with a remote server.

Similarly, an offline note-taking application can store notes in local storage or a local database.

```
User
  |
  v
Desktop Application
  |
  v
Local Database
```

Everything happens on the `user's device`.

### Client-server applications

Now imagine you're building Facebook, Instagram, or an e-commerce application. `Can everything happen locally?`

`No`, because different users need to share information. Imagine:

- User A creates a post.
- User B should see that post.
- User C comments on that post.
- User A should receive a notification.

How can different devices share information? They need a common communication system. That's where servers come in.

#### Follow the url to understand the client-server architecture :

https://i.ibb.co.com/nN2VRr93/i-6b34d55b3d508191bbb1616ec89a04b9-attachment-0.jpg

The server provides shared functionality and coordinates access to shared data. For example:

```
Mobile Application ─────┐
                        |
Browser Application ────┼──> Backend Server
                        |         |
Desktop Application ────┘         |
                                  v
                               Database
```

Different clients communicate with the same backend.

`The important distinction` : An application doesn't need a server simply because it's an application. It needs a server when its functionality requires services or shared resources provided by another machine.

### But wait! What about browser applications?

This is where things become interesting. You might be thinking:

```
"Every website opens in my browser. Does every website need a backend server?"
```

`No`. A browser can execute JavaScript locally. Consider this simple application:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Calculator</title>
  </head>
  <body>
    <input id="num1" type="number" />
    <input id="num2" type="number" />

    <button onclick="calculate()">Calculate</button>

    <h2 id="result"></h2>

    <script>
      function calculate() {
        const a = Number(document.getElementById("num1").value);

        const b = Number(document.getElementById("num2").value);

        document.getElementById("result").innerText = a + b;
      }
    </script>
  </body>
</html>
```

You can open this HTML file directly in your browser. No Node.js backend is required. No Express server is required. No database server is required. The browser executes JavaScript and performs the calculation.

But consider a different application. You build a registration page.The user enters:

```
Name: John
Email: john@example.com
Password: 123456
```

Where should this information go? If you want to register John in a shared application, you need a trusted system to:

1. Validate the registration.
2. Verify whether the email already exists.
3. Hash the password.
4. Save the user information.
5. Make the account available across devices.

This is normally handled by a backend server. `The browser alone cannot securely perform all these responsibilities`.

### If there is no backend server, how is security maintained?

First, understand this principle:

```
Anything running on the user's device must generally be treated as untrusted.
```

`Why?` Because the user controls their device. They can potentially:

- Inspect JavaScript code.
- Modify local variables.
- Modify requests.
- Change browser storage.
- Modify application files.
- Bypass client-side validation.

Let's understand this through examples.

#### Client-side validation is not security

Imagine a registration form. You write:

```javascript
function registerUser(age) {
  if (age < 18) {
    alert("You must be 18 or older");
    return;
  }

  console.log("Registration successful");
}
```

Looks fine, right? But this validation happens inside the browser. Someone can modify the JavaScript or invoke the functionality differently. Therefore, client-side validation is primarily for user experience, not a trustworthy security boundary. For important rules, `the backend must validate the information independently`.

### What if the application has no server?

Let's use a calculator again.

```
Calculator Application
       |
       v
Local Calculation
       |
       v
Display Result
```

Does it need strong authentication? Does it need server-side authorization? Does it need protection against database manipulation? `Not necessarily`.

`Why?`

Because there may be no sensitive shared resources or privileged operations. The application still needs normal software security, such as safe handling of files and protection against malicious input, but it doesn't need a backend authentication system just to calculate numbers.

### What about offline applications that store data?

Suppose you're building an offline note-taking application. The architecture might be:

```
Desktop Application
       |
       v
Application Logic
       |
       v
SQLite Database
       |
       v
Local Device Storage
```

SQLite is an embedded database. It doesn't require a separate database server process. The application accesses its database locally. But what about security?
You can use:

- Operating system file permissions.
- Device-level authentication.
- Application-level access controls.
- Database encryption where appropriate.
- Secure key storage.

These protections depend on the application's security requirements.

`One important limitation`: if someone has sufficient control over the device, local application protections may be bypassed. Local encryption also needs careful key management.

### Can a mobile application work without a backend?

`Absolutely`. Consider an offline habit tracker.
It might:

- Allow users to create habits.
- Track completion.
- Display progress.
- Store information locally.
- Show historical data.

All this can happen locally. But if you introduce these features:

- Account registration.
- Synchronization across devices.
- Shared habit tracking.
- Cloud backup.
- Social features.

Now you need some kind of remote service. That service might be your own backend or a managed backend platform.

### Important: A browser application can have a server even when you don't write one

There is another situation worth understanding. Imagine you build a React application and deploy it to a hosting platform. Your architecture might look like this:

### Follow the url to see the browser application server :

https://i.ibb.co.com/4ZL06yKs/i-6b34de40a80c8191a5356e1d71c17bb8-attachment-0.jpg

The hosting infrastructure serves:

- HTML.
- CSS.
- JavaScript.
- Images.
- Fonts.

Your application executes inside the browser. You haven't written a backend API. But a server or CDN still delivers the static files.

This means:

`No backend application server doesn't necessarily mean no server infrastructure.`

Also, some applications use a managed backend such as Firebase or Supabase. You might not manage the server yourself, but remote services are still handling backend responsibilities.

### Now connect this to your two-tier architecture question

Remember our earlier discussion? Traditional two-tier architecture:

```
Client Application
       |
       | Direct connection
       |
       v
Database Server
```

Here, the client itself communicates with the database.
But there is something you should understand:

`A two-tier architecture still has a server. The database server is the second tier.`

The difference is that you don't have a `separate application server` between the client and database.

`The biggest takeaway`: A server is not a mandatory part of every application. It becomes necessary when your system needs centralized services, shared resources, remote communication, or trusted processing that shouldn't be `controlled by the client`.

### One final piece of advice

Don't study system design by memorizing definitions.Whenever you encounter an architecture, ask yourself these five questions:

1. What problem does this architecture solve?
2. Why was it designed this way?
3. What happens when the application grows?
4. What trade-offs does this architecture introduce?
5. Under what circumstances would I choose something else?

### Modular monolith architechture :

A modular monolithic architecture is a software development approach that combines the benefits of modular design with the simplicity of a monolithic architecture. It aims to address some of the limitations of traditional monolithic architectures while still retaining their advantages.

#### Key characteristics :

- Single codebase
- Independent modules
- Loose Coupling
- Shared resource
- Central deployment

#### Advantage of modular monolith architechture :

- `Improved maintainability` : Modular structure
  makes code easier to understand, navigate, and
  modify.

- `Increased agility` : Independent modules allow for
  faster development and deployment of individual
  features.

- `Enhanced testability` : Smaller and independent
  modules are easier to test and isolate issues.

- `Reduced complexity` : Compared to microservices, it
  retains the simplicity of a single codebase and
  deployment process.

- `Cost-effective` : Single codebase and deployment
  can lead to lower development and maintenance
  costs

#### Disadvantage of modular monolith :

- `Potential coupling issues` : Maintaining loose
  coupling between modules can be challenging
  as the application grows and complexity
  increases.

- `Limited scalability` : Scaling individual features
  is difficult due to the centralized deployment.

- `Single point of failure` : If the application
  crashes, the entire system is down.

### Microservice architecture :

Microservice architecture is a software development approach that structures an application as a collection of small, independent, and loosely coupled services.
Each service is self-contained and focuses on a single business capability. Services communicate with each other through well-defined APIs (Application Programming Interfaces).

#### Key characteristics :

- independent service
- Loose coupling
- Lightweight technologies
- Decentralized database
- Continous delivery (Agile system)

#### Advantage of Microserve architecture :

- `Improved Scalability` : Individual services can be
  scaled independently to meet specific demands.

- `Enhanced Agility` : Independent development and
  deployment of services enable faster development
  cycles and quicker innovation.

- `Increased Fault Tolerance` : Failure of one service
  doesn't affect the entire application, improving
  overall resilience. No single point of failure.

- `Simplified Maintenance` : Smaller codebases are
  easier to understand, maintain, and update.

- `Flexibility in Technology Choices` : Different
  technologies can be used for different services,
  allowing for better specialization and optimization.

#### Disadvatage of microservice architecture :

- `Increased Complexity` : Managing multiple
  services and their interactions can be more
  complex than a monolithic architecture.

- `Distributed Debugging` : Debugging issues
  across multiple services can be more difficult
  and time-consuming.

- `Infrastructure Overhead` : Maintaining and
  managing distributed infrastructure for service
  deployments can be challenging.

- `Network Latency` : Communication between
  services through APIs can introduce network
  latency, potentially impacting performance.

- `Data Consistency`: Ensuring data consistency
  across multiple services can be a complex task.

#### Suitable For

- Large and complex applications that require
  scalability and agility.

- Applications with evolving requirements and
  frequent updates.

- Teams working on large projects with
  distributed teams.

### Event Driven architecture :

Event Driven Architecture (EDA) is a software design pattern that focuses on events – significant occurrences or changes within a system – to drive application logic and communication. Instead of traditional request-response interactions, events trigger actions and updates across different
services.

#### Advantage of Event-Driven architecture:

- `Scalability` : Decoupling services allows for individual scaling based on specific needs.

- `Resilience` : Failure of one service doesn't directly impact others, improving overall resilience.

- `Loose Coupling`: Services are loosely coupled, simplifying development and maintenance.

- `Real-time processing` : Events enable real-time reactions and updates across the system.

- `Asynchronous communication` : Non-blocking communication avoids performance bottlenecks.

Disadvantage of event-driven architecture :

- `Increased complexity` : Designing and managing event flows can be complex.

- `Debugging difficulties` : Debugging issues across multiple services can be challenging.

- `Monitoring and tracing` : Monitoring event flow and tracing issues can require additional effort.

- ` Data consistency` : Ensuring consistency across different services that react to events can be complex.

#### Key elements

- Events
- Event producers
- Event consumer
- Event broker

#### Suitable For :

- Real-time applications requiring continuous updates and reactions.

- Highly distributed systems with multiple independent services.

- Applications with high scalability and resilience requirements

### Cloud Native architechture :

Cloud-native architecture refers to a methodology for designing and building software applications specifically for deployment and operation in the cloud computing environment. This approach focuses on maximizing the benefits and capabilities offered by cloud platforms and services.

#### Key characteristics :

- Microservices
- Containers
- Continuous Delivery (Agile methodology)
- Declarative APIs
- Immutable infrastructure
- Observability

### Advantage of cloud-native architecture :

- `Scalability` : Applications can be easily scaled up or down based on demand.

- `Agility` : Frequent deployments and updates enable faster innovation.

- `Resilience` : Failure of one service doesn't affect the entire application.

- `Cost-effectiveness` : Pay-as-you-go pricing model of cloud resources can be cost-efficient.

- `Accessibility` : Applications are accessible from anywhere with an internet connection.

#### Disadvantage of cloud-native architechture :

- `Increased complexity` : Managing multiple services and their interactions can be more complex than monolithic architectures.

- `Distributed debugging` : Debugging issues across multiple services can be more difficult.

- `Infrastructure management` : Maintaining and managing cloud infrastructure requires additional expertise.

- `Security considerations` : Securing applications in the cloud requires careful planning and implementation.

#### Suitable For

- Modern applications that require scalability,
  agility, and resilience.

- Applications with frequent updates and
  continuous delivery processes.

- Organizations seeking to leverage the benefits
  of cloud computing platforms.

#### Cloud Native lanscape :

https://landscape.cncf.io

### Serverless architecture :

Serverless architecture is a cloud computing execution model where the cloud provider, not the user, manages the servers that run the user's code. This means
developers can build and deploy applications without having to worry about setting up, managing, and scaling servers.

#### Key characteristics :

- No server mangagement
- Pay per use
- Scalibilty
- Event driven
- Microservices
- Stateless

#### Advantage of Serverless archtecture :

- `Reduced operational overhead` : Developers
  can focus on writing code without worrying
  about server management.

- `Improved scalability and agility`: Serverless
  applications can automatically scale to meet
  demand.

- `Cost-efficiency` : Users only pay for the
  resources they use.

- `Faster development and deployment` :
  Serverless applications can be developed and
  deployed quickly.

- `Simplified maintenance` : The cloud provider
  handles server maintenance and patching.

#### Disadvantage of serverless architecture :

- `Vendor lock-in` : Serverless applications are tied
  to a specific cloud provider's platform.

- `Limited control` : Developers have less control
  over the underlying infrastructure.

- `Debugging complexity` : Debugging issues in
  serverless applications can be more difficult.

- `Cold start issues` : Applications may take longer
  to start when they are invoked infrequently.

#### Suitable For

- Applications with unpredictable or variable
  workloads.
- Microservices applications.
- Event-driven applications.
- Applications requiring rapid development and
  deployment

### How to choose Perfect Archtecture?

- There is no definition for perfect architecture
- Start with minimum effort and budget
- Although it is difficult however you can reinvent
  your architecture upon grow

### Easy solution :

`Start with monolithic / modular monolithic architecture`

### What if i want to make a wise decision ? Focus the following fators.

#### Project Requirements

- Complexity
- Scalability
- Performance
- Maintainability
- Security
- Change Frequency

#### 2 Team Expertise

- Team Experience
- Required Skill Set

#### Budget

- Development
- Deployment

#### Timeline

- Respected Deadline

| Architecture  | Complexity | Scalibility | Performance | Maintainability | Security | Cost     | Development Time |     |
| :------------ | :--------- | :---------- | :---------- | :-------------- | :------- | :------- | :--------------- | :-- |
| Monolithic    | Low        | Moderate    | Moderate    | Easy            | Moderate | Low      | Fast             |     |
| Microservices | High       | High        | High        | Moderate        | High     | Moderate | slow             |     |
| Event Driven  | Moderate   | High        | High        | Moderate        | High     | Moderate | Moderate         |     |
| Cloud Native  | Moderate   | High        | High        | Moderate        | High     | Moderate | Moderate         |     |
| Serverless    | Moderate   | High        | High        | Moderate        | Moderate | Low      | Fast             |     |
|               |            |             |             |                 |          |          |

### Ultimately, there is no single "perfect" architecture

The best architecture for your project will depend on the specific needs and constraints of your project. Carefully evaluate your requirements and consider the advantages and disadvantages of different architectures before making a decision

### Start Fast with Modular Monolithic

We decided to move forward with the modular monolithic
architecture to make the development process fast launch the product as early as possible and make our client happy.

                              Thank You!
