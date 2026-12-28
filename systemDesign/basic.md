# System Design

You have to look every corner of your project.

At a first glance, you may not need everything but have to gather knowledge of every corner case. You must know where to look when making large application.

- Day 1 - Application architecture
- Day 2 - Application performance
- Day 3 - Application scability
- Day 4 - Microservice architecture
- Day 5 - Application reliability
- Day 6 - Application security
- Day 7 - Technology Stack
- Day 8-10 - System design case studies

## Application Architechture

First thought should be **`what are we going to develop?`**. Then **`what architecture we need`** and **`why this architecture is best`**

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

Then we should think, `which architecture should we follow? what are the option?`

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

**`Note`** : Single Tier Architecure

Tier means `logical layer`. Logical layer means `user interface, business logic, data interface, database`. If all this layer stayed together, then its a monolithic application.

#### Key characteristics :

- Single codebase

- Centralized deployment ( even a single comma change will cause an another full deployment)

- Shared Database ( All component will use a single database)

- Tight coupling (All component are together)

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

#### Suitable for :

- `Simple application` : where the functionality is limited and unlikely to change significantly

- `Small teams` : where resources are limited and simplitcity is essential.

- `Proof of concept (POC)` : where the focus is on validating a concept before investing in a more complex architecture. Its also called `MVP` or `Prototype`

### 2 Tier architechture :

A 2-tier architecture is a software architecture pattern that divides the application into two distinct layers.

- `Presentation tier (client)` : This layer handles the user interface and interacts with the user directly

- `Data tier (server)` : This layer handles the business logic, data, storage and processing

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

#### Suitable for :

- Medium-sized applications with increasing complexity

- Applications requiring scalibilty and maintainabilty.

- Applicaitons where security and data protection are important.

- Applications needing different technologies for presantation and data processing.

### N-tier (3) architechure :

N-tier architecture, also known as multi-tie architecture, is a software architecture pattern that
separates the application into multiple layers, each with distinct responsibilities.

1. Presentation Tier
2. Business Logic Tier
3. Data Access Layer
4. Integration Tier (Optional)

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
