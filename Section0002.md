# Modern App Architecture — Client-Server, Microservices & Docker

## Introduction to Client Server 3 tier architecture for Modern Apps

![alt text](image-8.png)

![alt text](image-9.png)

![alt text](image-10.png)

# Study Notes: Monolithic Architecture vs Microservices Architecture

## **1. What is Monolithic Architecture?**

Monolithic architecture is a software architecture in which the entire application's backend business functionalities are developed and maintained within a **single codebase or project**.

All business functionalities are part of one application, generally organized into separate packages or modules.

### **Example: E-commerce application**

Consider an e-commerce application like Amazon. It may have five major business functionalities:

1. **User Profile:** User information, addresses, payment details and order history.
2. **Orders:** Creating and retrieving customer orders.
3. **Products:** Product listing and searching.
4. **Payments:** Processing payments through different payment gateways.
5. **Notifications:** Sending order and account-related notifications.

In monolithic architecture:

- All five functionalities exist in one backend project.
- Each functionality has its own package.
- APIs are exposed for frontend communication.
- All functionalities typically share one database.
- The entire backend is deployed as one application.

[Migrating from Monolith to Microservices: The Strangler Fig Pattern | by Ntepp Jean Marc | Apr, 2026 | Medium](https://images.openai.com/static-rsc-4/B4kYCzoK8y-MbqlV7iNzVQOa36qFJep-5ThB0Pg5tufPHSayJ2-n8KSINPh4EzQ4k4rP2eZRybubxztVr5MKk9sCh3x-WeeC_8xTkhI-IasSbH-4y35rEY9w_v6u5tA86F6aTopdkwTTNcGTWVlzU1Auz8NsvsMuAnEQAZTnrLQ?purpose=inline)

[medium.com](https://medium.com/%40ntepp.marcus/migrating-from-monolith-to-microservices-the-strangler-fig-pattern-7097167f8e49?utm_source=chatgpt.com)

### **How does it work?**

1. User interacts with the frontend.
2. Frontend sends an API request to the backend.
3. The relevant package processes the request.
4. Backend communicates with the shared database.
5. Backend returns the response to the frontend.

## **2. Disadvantages of Monolithic Architecture**

The lecture highlights five major problems.

### **2.1 Single Point of Failure**

Since the entire application is deployed as one application, if its server goes down, the entire website becomes unavailable.

**Example:**

If the Amazon backend server goes down:

- User Profile becomes unavailable.
- Orders become unavailable.
- Products become unavailable.
- Payments become unavailable.
- Notifications become unavailable.

### **2.2 Scalability Challenges**

All business functionalities share the same server resources.

**Example:**

During Black Friday sales, thousands of customers may place orders simultaneously.

The Orders functionality requires additional computing resources. However, scaling the monolithic application means scaling the entire application rather than independently scaling only Orders.

This can result in inefficient resource utilization.

### **2.3 Redeployment of the Entire Application**

Suppose there is a bug in the Notifications functionality.

Even though the issue is limited to Notifications, developers generally need to rebuild and redeploy the entire application.

This increases deployment complexity and the potential impact of changes.

### **2.4 Technology Stack Dependency**

All functionalities are part of one application and generally share the same technology stack.

**Example:**

Suppose the Orders functionality needs to migrate from Java to Python for performance or other technical reasons.

In a monolithic architecture, separating and independently migrating that functionality is difficult because it is tightly integrated with the rest of the application.

### **2.5 Tight Coupling**

All business functionalities are closely connected within one application.

As the application grows:

- Making changes becomes difficult.
- Upgrading technologies becomes complicated.
- Maintaining the codebase becomes challenging.
- Changes in one functionality can affect other functionalities.

## **3. What is Microservices Architecture?**

Microservices architecture is an approach in which an application is divided into multiple small, independent services.

Each service is responsible for a specific business functionality.

Instead of maintaining one large backend application, we create separate projects or codebases for individual functionalities.

Using the same e-commerce example:

| Microservice          | Responsibility                |
| --------------------- | ----------------------------- |
| User Profile Service  | User information and profile  |
| Orders Service        | Order creation and retrieval  |
| Products Service      | Product listing and searching |
| Payments Service      | Payment processing            |
| Notifications Service | Notifications and alerts      |

Each microservice generally has:

- Its own codebase.
- Its own business logic.
- Its own database (as an architectural principle).
- Independent deployment.
- Independent scalability.

[Managing Multiple APIs and Databases in a Single Frontend Using Redux - DEV Community](https://images.openai.com/static-rsc-4/ptL1ZHzmob-yPlT9lZXR-Ty4H1G_A8yJvfqk_wZ46vjnoDNiY3fBIjvpfw_TC0YoA1azkb1xsiwW67V0zAKOGWTCIxi1U4U1itsGZ-mYcpi0aPq6uCawv5gjNZ9nEe9WB5FlLjQDVuvPHPE0Y52MZlZax93Gc9MstsBTEe4ByNo?purpose=inline)

[dev.to](https://dev.to/skniyaznoor/managing-multiple-apis-and-databases-in-a-single-frontend-using-redux-1ml?utm_source=chatgpt.com)

### **How do microservices communicate?**

Unlike monolithic architecture, where functionalities communicate within the same application, microservices communicate through APIs.

For example:

- Frontend sends an HTTP request to Orders Service.
- Orders Service processes the request.
- It interacts with its database.
- It returns a response, commonly in JSON format.

The lecture introduces HTTP API communication as the mechanism for connecting independent services.

## **4. Advantages of Microservices Architecture**

### **4.1 Independent Deployment**

Each microservice can be deployed independently.

**Example:**

Suppose there is a bug in Notifications Service.

Developers can:

1. Fix the bug.
2. Deploy only Notifications Service.
3. Keep other services running.

Orders, Payments, Products and User Profile services remain unaffected by that deployment.

### **4.2 Better Fault Isolation**

If one microservice goes down, other independent services can continue functioning.

**Example:**

If Notifications Service becomes unavailable:

- User Profile can still work.
- Orders can still work.
- Products can still work.
- Payments can still work.
- Only Notifications functionality may be unavailable.

This improves the application's overall availability, assuming the services are sufficiently independent and other dependencies remain healthy.

### **4.3 Independent Scalability**

Each microservice can be scaled according to its workload.

**Example:**

During a festival sale:

- Orders Service experiences heavy traffic.
- Products Service experiences heavy traffic.
- Notifications Service experiences comparatively less traffic.

We can allocate additional resources to Orders and Products without scaling every other service.

### **4.4 Technology Independence**

Different microservices can use different programming languages and technologies.

For example:

| Service       | Technology |
| ------------- | ---------- |
| Orders        | Java       |
| Payments      | JavaScript |
| Products      | Python     |
| Notifications | Ruby       |

Since services communicate through APIs, they do not necessarily need to use the same programming language.

### **4.5 Loose Coupling**

Each service focuses on a specific business functionality.

Changes in one service are less likely to directly affect other services.

This makes large and complex applications easier to evolve independently.

## **5. Monolithic vs Microservices: Comparison**

| Parameter       | Monolithic                     | Microservices                   |
| --------------- | ------------------------------ | ------------------------------- |
| Codebase        | Single codebase                | Multiple codebases              |
| Deployment      | Entire application             | Individual services             |
| Database        | Typically shared               | Generally independent           |
| Coupling        | Tightly coupled                | Loosely coupled                 |
| Scalability     | Application-level              | Service-level                   |
| Fault isolation | Limited                        | Better isolation                |
| Technology      | Generally common stack         | Different stacks possible       |
| Maintenance     | Difficult as complexity grows  | Independent service maintenance |
| Communication   | Internal method/function calls | APIs and service communication  |
| Complexity      | Simpler initially              | More complex infrastructure     |

## **6. When Should We Use Which Architecture?**

**Monolithic Architecture**

Suitable when:

- The application is relatively small.
- Business functionalities are limited.
- The development team is small.
- The application does not require independent service scaling.
- Simplicity is a priority.

**Microservices Architecture**

Suitable when:

- The application has multiple complex business domains.
- Different functionalities have different scaling requirements.
- Independent deployment is important.
- Multiple development teams work on different services.
- Technology flexibility is required.

**Important observation from the lecture:** Microservices should not be adopted blindly. A simple application may not benefit from the additional complexity of multiple independent services.

## **7. Practical QA / Software Testing Perspective**

Understanding architecture is important for QA engineers because the architecture influences the testing strategy.

Based on the architectural differences discussed in the lecture, consider these testing scenarios:

| Testing Area        | Monolithic Architecture                       | Microservices Architecture                            |
| ------------------- | --------------------------------------------- | ----------------------------------------------------- |
| Functional Testing  | Test application functionalities              | Test individual services                              |
| Regression Testing  | Validate the entire application after changes | Focus on affected services and dependent integrations |
| Integration Testing | Validate interactions between modules         | Validate communication between services               |
| API Testing         | Validate application APIs                     | Validate individual service APIs                      |
| Performance Testing | Evaluate overall application performance      | Evaluate individual services and service interactions |
| Failure Testing     | Test application-level failures               | Test service-level failures and recovery              |
| Deployment Testing  | Validate complete application deployment      | Validate independent service deployment               |

### **Important QA scenarios to understand**

1. Verify that the Orders Service works when Notifications Service is unavailable.
2. Verify that a failure in one microservice does not unnecessarily affect other services.
3. Verify that API communication between Orders and Payments works correctly.
4. Verify that scaling Orders Service does not affect other services.
5. Verify that deploying a new version of Notifications Service does not break other services.
6. Verify that each microservice handles its own database operations correctly.

## **8. Key Takeaways**

1. Monolithic architecture maintains all business functionalities within one application and codebase.
2. Microservices architecture divides an application into smaller, independent services.
3. Monolithic architecture is generally tightly coupled, whereas microservices promote loose coupling.
4. Independent deployment is one of the biggest advantages of microservices.
5. Microservices provide better fault isolation and independent scalability.
6. Different microservices can use different programming languages and databases.
7. Microservices communicate through APIs, commonly using HTTP.
8. Microservices are not always the best choice; architectural decisions depend on application complexity and requirements.

## **9. Quick Revision – Test Your Understanding**

**Knowledge Check**

**Q1. In monolithic architecture, how many primary backend codebases are maintained?**

One
Five
One per functionality
One per database

**Q2. What happens when the single monolithic application server goes down?**

Only Orders stops
Entire application may become unavailable
Only database stops
Notifications continue independently

**Q3. What is the biggest deployment advantage of microservices?**

One database for everything
No APIs required
Independent service deployment
No testing required

**Q4. How do independent microservices typically communicate?**

Only internal function calls
HTTP APIs or other service communication mechanisms
Shared memory only
Direct frontend database access

**Q5. Which architecture is generally more suitable for a simple application with limited functionality?**

Microservices always
Monolithic
Both are mandatory
Neither


**Next lecture topics mentioned in the transcript:**

- How microservices communicate with each other.
- Disadvantages of microservices architecture.
- Advantages of monolithic architecture.

*Study recommendation:* Understand the e-commerce example thoroughly. If you can explain how Orders, Payments and Notifications work independently in microservices versus within a single monolithic application, you have understood the core concept.



> Now if you are if you want to be a good architectural aware guy you should know how your back end components are connected. That is very very important.  

## Introduction to Microservices driven backend Architecture and its advantages

![alt text](image-11.png)


### Notes: Monolithic Architecture vs Microservices Architecture
1. Introduction
When building a backend application, one of the fundamental architectural decisions is how to organize the application's business functionalities.

Two common architectural approaches are:
1. Monolithic Architecture
2. Microservices Architecture
Traditionally, many applications were built using monolithic architecture. However, as applications became larger and more complex, microservices gained popularity.

The key difference is how business functionalities are organized, deployed, scaled, and maintained.

2. Monolithic Architecture
Definition: Monolithic architecture is an approach in which all the backend business functionalities are developed and maintained within a single codebase or project.

Consider an e-commerce application similar to Amazon.

**It may contain five major business functionalities:**

Business functionality	Responsibility
User Profile	User details, addresses, account information
Orders	Creating and retrieving orders
Products	Product listing and searching
Payments	Payment processing and gateways
Notifications	Order and account notifications

### How does it work?
1. The user interacts with the frontend.
2. The frontend sends an API request to the backend.
3. The backend processes the request using the relevant package or module.
4. The backend interacts with the database.
5. The response is returned to the frontend.

**Important characteristics:**  
- One backend codebase.
- Different business functionalities organized into packages/modules.
- Usually one shared database in the lecture's example.
- Entire backend application deployed as one unit.
- All modules belong to the same application.

**Example**  
Suppose the frontend needs to retrieve an order.

It calls an API:
GET /orders/12345


The Orders package processes the request and retrieves the relevant information from the database.

1. Disadvantages of Monolithic Architecture
The lecture identifies five major challenges.
3.1 Single Point of Failure
All business functionalities are deployed together.

If the application server goes down, the entire application becomes unavailable.

For example:
- User Profile: Unavailable
- Orders: Unavailable
- Products: Unavailable
- Payments: Unavailable
- Notifications: Unavailable
3.2 Scalability Challenges
Suppose an e-commerce platform experiences heavy traffic during Black Friday sales.

Thousands of customers are placing orders simultaneously.

The application needs additional computing resources.

However, because all functionalities are part of one application, scaling the backend also means scaling the entire application rather than independently scaling only the Orders functionality.

This can result in inefficient resource utilization.
3.3 Deployment Challenges
Suppose developers identify a bug in the Notifications module.

After fixing the bug, they need to redeploy the entire backend application.

Even though the change is limited to Notifications, the deployment affects the complete application.
3.4 Technology Stack Limitations
Suppose the Orders functionality needs better performance.

The development team decides to rewrite it using Python instead of the existing Java technology stack.

In a traditional monolithic architecture, separating and independently replacing one module's technology stack is difficult because all functionalities are part of one application.
3.5 Tight Coupling
All business functionalities are closely integrated within the same application.

Consequently:  
- Changes in one module can affect other modules.
- Independent development becomes harder as complexity increases.
- Maintenance and upgrades become increasingly difficult.
Core takeaway: Monolithic architecture becomes challenging when an application grows in complexity and requires independent scaling, deployment, and technology choices.

4. **Microservices Architecture**
Definition: Microservices architecture is an approach in which an application is divided into smaller, independently developed and deployed services. Each service focuses on a specific business functionality.

Instead of keeping everything in one backend project, we separate the business functionalities into independent services.

blog.algomaster.io

For our e-commerce example, we can create five independent microservices.
Microservice	Responsibility
User Profile Service	Manages user information
Orders Service	Manages customer orders
Products Service	Manages products
Payments Service	Manages payment transactions
Notifications Service	Manages notifications

**Key characteristics**  
- Separate codebase for each service.
- Independent deployment.
- Independent scaling.
- Services can use different technology stacks.
- Each service can own its database.
- Services communicate through APIs.

**How does it work?**  
Suppose a customer places an order.
1. The frontend sends an API request.
2. The Orders Service receives and processes the request.
3. The Orders Service interacts with its database.
4. It may communicate with other services when required.
5. The response is returned to the frontend.
Each service is responsible for its own business functionality.

5. **Advantages of Microservices Architecture**  

**5.1 Independent Deployment**  
Suppose there is a bug in the Notifications Service.

The development team fixes and redeploys only the Notifications Service.

Other services continue running.

For example:
Service	Status  
User Profile	Running  
Orders	Running  
Products	Running  
Payments	Running  
Notifications	Unavailable  

Users can still access their profiles, products, orders, and payments.

Only the notification functionality is affected.

**5.2 Independent Scalability**  
Suppose the Orders Service experiences heavy traffic during a festival sale.

We can increase the resources allocated to the Orders Service without unnecessarily scaling the other services.

This allows more efficient resource utilization.
**5.3 Technology Independence**  
Different services can use different programming languages and technologies.

For example:  
Service	Technology  
Orders	Java + Spring Boot  
Payments	JavaScript + Node.js  
Products	Python  
Notifications	Ruby  
User Profile	Java  

The services communicate using APIs, so they do not necessarily need to share the same programming language.
**5.4 Database Independence**  
Each microservice can own its database.

For example:
- Orders Service → SQL database
- Products Service → MongoDB
- Payments Service → SQL database
- User Profile Service → SQL database
The Orders Service can migrate its database without directly changing the databases of other services.
5.5 Loose Coupling
Each service has its own responsibility and can be developed, maintained, and deployed independently.

This makes it easier to manage large and evolving applications.

1. **Monolithic vs Microservices: Comparison**
This is the most important comparison to remember from the lecture.
Parameters	Monolithic	Microservices
Codebase	Single codebase	Multiple codebases
Architecture	One application	Multiple independent services
Deployment	Entire application	Individual services
Scalability	Generally application-level	Independent service-level
Database	Often shared	Independently owned
Technology stack	Generally shared	Can differ between services
Failure impact	Can affect entire application	Can be isolated to a service
Maintenance	More difficult as complexity grows	Independent service maintenance
Coupling	Generally tighter	Generally looser
Complexity	Relatively simple initially	More operational complexity


7. **When Should We Use Which Architecture?**
Choose Monolithic Architecture when:
- The application is relatively small.
- There are limited business functionalities.
- The development team is small.
- The application does not require independent service scaling.
- Simplicity is more important than distributed architecture.
**Choose Microservices Architecture when:**
- The application has multiple complex business domains.
- Different functionalities have different scaling requirements.
- Independent deployment is important.
- Different teams work on different business functionalities.
- Different technology stacks are required for different services.
Important observation from the lecture:

Not every application needs microservices. Blindly adopting microservices simply because large technology companies use them is not a good architectural decision.

8. Practical System Design Example: E-commerce Application
Let's connect the concepts to an actual product.

linkedin.com


Imagine we are building an e-commerce platform.

Monolithic approach:
E-Commerce Application
│
├── User Module
├── Product Module
├── Order Module
├── Payment Module
└── Notification Module
        |
    Database


Everything is maintained and deployed as one backend application.

Microservices approach:
E-Commerce Application
│
├── User Service
│      └── User Database
│
├── Product Service
│      └── Product Database
│
├── Order Service
│      └── Order Database
│
├── Payment Service
│      └── Payment Database
│
└── Notification Service
       └── Notification Database


Each service is independently maintained and communicates with other services through APIs.

9. Important Concepts to Remember
Concept	Meaning
Codebase	Collection of source code belonging to a project
Deployment	Making an application or service available in an environment
Scalability	Ability to handle increasing workload
Independent scaling	Increasing resources for a particular service
Tight coupling	Components have strong dependencies on each other
Loose coupling	Components have fewer direct dependencies
Microservice	Small, independently deployable business service
API	Interface through which software components communicate
Database ownership	A service manages its own data and database interactions


10. My Key Takeaways from This Lecture
1. Monolithic architecture is not necessarily bad. It is often a good starting point for smaller applications.
2. The major limitation of monolithic architecture is that all business functionalities are deployed and scaled together.
3. Microservices divide an application based on business functionalities.
4. Independent deployment and independent scalability are major benefits of microservices.
5. Different microservices can use different programming languages and databases.
6. Microservices reduce direct coupling but introduce distributed-system complexity.
7. Architectural decisions should be based on business requirements rather than technology trends.

11. Questions to Explore in the Next Stage of Learning
These are the concepts worth investigating after understanding this lecture.
- How do microservices communicate with each other?
- What is synchronous vs asynchronous communication?
- What is an API Gateway, and why is it needed?
- How does service discovery work?
- What happens when one microservice calls another and the second service is unavailable?
- How do we maintain data consistency across multiple databases?
- What are distributed transactions?
- How do Docker and Kubernetes help deploy microservices?
- How do we monitor and troubleshoot a distributed application?
12. Practical Exercise: Build an E-commerce Application
Rather than just memorizing architectural definitions, try applying them.
Exercise: Design the same application in two architectures.
Recommended learning activity
0 of 8 completed
0%



[ ] Identify five business functionalities of an e-commerce application.
[ ] Create a single backend project with separate modules.
[ ] Connect the modules to a database.
[ ] Identify how the application behaves when one module has a bug.
[ ] Separate the modules into independent microservices.
[ ] Give each service ownership of its data.
[ ] Implement API communication between services.
[ ] Compare deployment, scalability and failure scenarios.
