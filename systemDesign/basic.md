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
