# Modern App Architecture — Client-Server, Microservices & Docker

## Introduction to Client Server 3 tier architecture for Modern Apps

![alt text](image-8.png)

![alt text](image-9.png)

![alt text](image-10.png)

# Study Notes: Monolithic Architecture vs Microservices Architecture

Topic: Software Architecture | Based on the provided lecture transcript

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