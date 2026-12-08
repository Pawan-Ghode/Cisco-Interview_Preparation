Q1. Tell me about yourself.

Good morning. I'm Pawan Ghode, a 2026 B.Tech Information Technology graduate from Yeshwantrao Chavan College of Engineering, Nagpur.

I have been focusing on Java Backend Development, particularly Java, Spring Boot, REST APIs, and database management.

I have worked on two backend projects. My first project is a Fintech Payment Processing API, where I worked on payment processing, idempotency, database transactions, and asynchronous event handling using Kafka. My second project is a Movie Ticketing Backend, where I focused on booking concurrency, database locking, Redis caching, and JWT-based authentication.

I also completed a Core Java internship at UniConverge Technologies and technical training at Accenture, which helped me strengthen my programming and problem-solving skills.

I'm interested in software engineering because I enjoy solving problems and building reliable backend applications. I'm looking forward to applying my skills and contributing to real-world software products.

Q2. Explain your Fintech Payment Processing API project.
  
My project is a Fintech Payment Processing API developed using Java 17, Spring Boot, MySQL, and Apache Kafka.

The main objective was to build a reliable backend system for handling payment requests. I implemented REST APIs for payment processing, validation, payment status management, and retrieval.

One important feature is idempotency. It helps prevent duplicate payment processing when a client retries the same request using the same idempotency key.

I also worked with database transactions to maintain data consistency and Kafka for asynchronous event processing, such as payment-related notifications.

Through this project, I gained practical experience with backend architecture, REST APIs, database management, and reliable payment processing.

Q3. What is idempotency, and why is it important in payment systems?

Idempotency means that performing the same operation multiple times with the same request identifier produces the same effective result as performing it once.

In payment systems, it is important because network failures or timeouts can cause clients to retry requests.

I implemented idempotency using unique idempotency keys. When a request is received, the system checks whether the key has already been used. If the same key and payload are received again, the existing result is returned instead of processing a new payment.

This helps prevent duplicate payment processing during retries.

Q4. Explain your Movie Ticketing Backend project.

My second project is a Movie Ticketing Backend developed using Java 17, Spring Boot, PostgreSQL, Redis, and Spring Security with JWT.

The application manages movies, theatres, shows, and seat bookings through REST APIs.

One important challenge was handling concurrent booking requests. If two users try to book the same seat simultaneously, the system must prevent double booking. I addressed this using database locking and a unique constraint on the show and seat combination.

I also worked on Redis caching for frequently accessed data, such as movie listings and theatre layouts, to improve response time.

JWT-based authentication was used to secure APIs, and I also worked on Docker configuration for application containerization.

This project helped me understand database concurrency, caching, authentication, and backend system design.

Q5. How did you prevent two users from booking the same seat?

The main challenge was preventing two users from booking the same seat simultaneously.

For this, I used pessimistic locking at the database level. When a booking request is processed, the relevant show record is locked inside a transaction so that concurrent booking operations are controlled.

I also added a unique database constraint on the combination of show ID and seat ID. This provides an additional layer of protection against duplicate bookings.

The transaction ensures that the booking operation is completed consistently. If a conflicting request occurs, it cannot create another booking for the same seat.

This approach helps prevent race conditions and maintains booking consistency.

Q6. Tell me about your Core Java internship at UniConverge Technologies.
Interviewer kya check karega?

I completed a Core Java internship at UniConverge Technologies from March to April 2026.

During the internship, I worked on a Banking Management System using Core Java and a relational database.

My work involved implementing application logic, handling user inputs and validations, and integrating database operations.

I also worked on improving validation and database-related logic to make the application more reliable.

This internship helped me strengthen my understanding of Java fundamentals, object-oriented programming, exception handling, and database connectivity.

Q7. Tell me about your Accenture training and what you learned from it.

I completed Accenture's Pre-Onboarding Advance ASE technical training from June to September 2026, in the SAP Smartfield Technical Architecture and SAP Basis Administration stream.

The training focused on enterprise SAP system architecture, SAP Basis administration, SAP HANA database administration, and SAP Fiori and SAP BTP fundamentals.

I gained hands-on exposure to tools and environments such as SAP GUI, SAP HANA Studio, SAP HANA Cockpit, Amazon AppStream, and Linux.

I studied topics including SAP system architecture, high availability, application server administration, database management, user and transport management, monitoring, and backup strategies.

I also completed an end-to-end SAP Smartfield capstone project with architectural documentation and a final report.

Although this training was focused on SAP rather than Java backend development, it helped me understand enterprise system architecture, database administration, Linux environments, and system reliability. I see these as useful complementary skills for my software engineering career.

Q7. Why are you applying for Java Backend Developer roles after SAP training?

My Accenture training gave me exposure to enterprise technology and SAP infrastructure, but my primary career interest is Java backend development.

I have independently focused on Java, Spring Boot, REST APIs, databases, and backend system design, and I have applied these skills by building projects such as my Fintech Payment Processing API and Movie Ticketing Backend.

I enjoy application development and problem-solving, so I decided to pursue software engineering roles aligned with backend development.

Q8. Why did you choose Java for Backend Development?

I chose Java for backend development because it provides a strong foundation for building reliable, scalable, and maintainable applications.

Java supports object-oriented programming, which helps organize code into reusable and manageable components.

It also provides features such as multithreading, exception handling, and a rich ecosystem of libraries and frameworks.

Another reason is its strong presence in enterprise application development. Frameworks like Spring Boot make it easier to build REST APIs and backend services.

I have been focusing on Java because I want to build a strong career in backend software engineering.

Q9. Why did you choose Spring Boot for Backend Development?
Interviewer kya check karega?

I chose Spring Boot because it simplifies Java backend development and helps developers build production-ready applications with less configuration.

It provides features like auto-configuration, starter dependencies, and embedded servers, which reduce the amount of manual setup required.

Spring Boot also supports REST API development, database integration, validation, and security through its ecosystem.

I have used it in my backend projects to organize application logic into controllers, services, and repositories.

Overall, it helps me develop maintainable backend applications more efficiently.

Q10. What is a REST API? How does it work?

A REST API is an application programming interface that follows REST architectural principles and allows different applications to communicate over HTTP.

It uses resources identified by URLs and HTTP methods such as GET, POST, PUT, PATCH, and DELETE to perform operations.

For example, in my Fintech project, a client sends a POST request to create a payment. The Spring Boot application processes the request, interacts with the database, and returns an HTTP response, usually in JSON format.

REST APIs are commonly designed to be stateless, meaning each request contains the information required to process it independently.

Q11. Explain Controller–Service–Repository architecture in Spring Boot.

In Spring Boot, I follow a layered architecture consisting of Controller, Service, and Repository layers.

The Controller layer handles incoming HTTP requests and returns responses to the client.

The Service layer contains the main business logic and coordinates operations between different components.

The Repository layer handles database interactions using Spring Data JPA or other persistence mechanisms.

For example, when a client creates a payment, the PaymentController receives the request, PaymentService performs validation and business operations, and PaymentRepository saves the payment in the database.

This separation of responsibilities makes the application easier to maintain, test, and extend.

Q12. What is Dependency Injection (DI) in Spring?

Dependency Injection is a design pattern in which an object receives its dependencies from an external source instead of creating them itself.

In Spring, the IoC container manages objects and injects their required dependencies.

For example, in my Fintech project, PaymentController depends on PaymentService. Instead of creating the service object manually, I use constructor injection, and Spring provides the required dependency.

Dependency Injection reduces tight coupling, improves testability, and makes the application easier to maintain.

Q13. What is a Spring Bean? How does Spring manage its lifecycle?
Interviewer kya check karega?

A Spring Bean is an object that is created and managed by the Spring IoC container.

Spring manages beans through mechanisms such as component scanning and configuration.

Annotations like @Component, @Service, @Repository, and @Controller allow Spring to detect and register classes as beans.

During the bean lifecycle, Spring creates the object, injects its dependencies, performs initialization, and manages its availability within the application context.

By default, Spring beans are singleton-scoped, meaning one shared instance is created per bean definition within a Spring IoC container.

Q14. What is JPA and Hibernate? What is the difference?

JPA stands for Java Persistence API. It is a specification that defines how Java applications manage relational database persistence.

Hibernate is a popular ORM framework that implements the JPA specification.

ORM stands for Object-Relational Mapping. It maps Java objects to database tables, allowing developers to work with objects instead of writing SQL for every database operation.

In my projects, I used Spring Data JPA with Hibernate to manage entities and perform database operations.

For example, the Payment entity in my Fintech project maps to the payments table in MySQL.

Q15. How does Spring Boot communicate with a relational database?

In my Spring Boot projects, I use Spring Data JPA to interact with relational databases.

First, the Controller receives the HTTP request and passes it to the Service layer. The Service layer performs business logic and calls the Repository layer.

The Repository generally extends JpaRepository, which provides built-in methods for common database operations.

Hibernate acts as the ORM implementation and translates entity operations into SQL queries. JDBC is used underneath to communicate with the relational database.

For example, in my Fintech project, PaymentRepository extends JpaRepository to perform payment-related database operations in MySQL.

Q16. What is the difference between SQL and NoSQL databases?

SQL databases are relational databases that store data in structured tables consisting of rows and columns. They generally use predefined schemas and support relationships, joins, and transactions.

NoSQL databases use different data models, such as document, key-value, column-family, and graph databases. They often provide more flexible data structures.

Examples of SQL databases are MySQL and PostgreSQL, while MongoDB and Redis are examples of NoSQL databases.

The choice depends on application requirements, data structure, consistency needs, and scalability.

In my projects, I primarily used relational databases because payment and booking systems require structured data, relationships, and reliable transactions.

Q17. Why did you choose MySQL for Fintech and PostgreSQL for Movie Ticketing?

I used MySQL in my Fintech Payment Processing API because it provides relational data management, transaction support, constraints, and indexing, which are important for maintaining payment data consistency.

For my Movie Ticketing Backend, I used PostgreSQL because it provides strong relational database capabilities, transaction management, and locking mechanisms that are useful for handling concurrent seat-booking requests.

Both databases are reliable relational database systems. My selection was based on the project setup and the database features required by each application, rather than considering one universally better than the other.

Q18. What is Apache Kafka and why is it used?

Apache Kafka is a distributed event-streaming platform used for asynchronous communication between services and applications.

It allows producers to publish events to topics, while consumers independently read and process those events.

Kafka helps decouple services, handle high-throughput event streams, and build event-driven architectures.

In my Fintech Payment Processing API, I used Kafka to publish payment-related events, which are consumed asynchronously by a separate consumer for event processing and auditing.

This reduces direct dependency between the payment flow and downstream event processing.

Q19. How did you implement asynchronous event processing in your Fintech project?

In my Fintech project, I integrated Apache Kafka for asynchronous payment-event processing.

When payment-related operations occur, the application publishes events to a Kafka topic called payment-events.

A separate Kafka consumer listens to this topic and processes the incoming events independently of the REST API request.

I also implemented event-consumption tracking using event IDs and a database uniqueness constraint to identify duplicate events.

This helped me understand producer-consumer communication, asynchronous processing, and duplicate-event handling in distributed applications.

Q20. What is Redis and why is caching used in backend applications?
Interviewer kya check karega?

Redis is an in-memory data store commonly used for caching in backend applications.

Caching means storing frequently accessed data in a faster storage layer so that repeated requests do not always need to access the primary database.

When an application requests data, it first checks the cache. If the data is available, it is returned directly. Otherwise, the application fetches it from the database and may store it in the cache for future requests.

Redis helps reduce database load and improve response time for frequently accessed data.

In my Movie Ticketing Backend, I used Redis caching for frequently accessed movie-related information.

Q21. How did you implement Redis caching in your Movie Ticketing Backend?

In my Movie Ticketing Backend, I integrated Redis with Spring Boot caching support.

I enabled caching using @EnableCaching and configured caches such as movies and movieById.

I used @Cacheable on frequently accessed movie-related operations so that the application could reuse cached results instead of repeatedly querying PostgreSQL.

I also configured a cache expiration time of 10 minutes using TTL.

This helped me understand cache integration, cache hits and misses, and how caching can reduce repeated database access.

Q22. What is JWT authentication and how does it work?

JWT stands for JSON Web Token. It is a compact token format commonly used for stateless authentication.

When a user logs in with valid credentials, the server generates a signed JWT containing claims such as the user's identity and roles.

The client sends this token with subsequent requests using the Authorization header with the Bearer scheme.

The server validates the token's signature and expiration before allowing access to protected resources.

JWT-based authentication helps build stateless applications because the server does not need to maintain a traditional session for every authenticated client.

Q23. How did you implement Spring Security and JWT in your Movie Ticketing Backend?

In my Movie Ticketing Backend, I implemented JWT-based authentication using Spring Security.

I configured security rules to distinguish between public and protected endpoints. For example, movie-related public APIs can be accessed without authentication, while booking APIs require a valid JWT.

I also implemented a JWT authentication filter that extracts the token from the Authorization header, validates it, and sets the authenticated user in Spring Security's SecurityContext.

The filter runs before the UsernamePasswordAuthenticationFilter in the security filter chain.

This approach provides stateless authentication and protects sensitive booking operations.

Q24. What was the biggest technical challenge you faced in your projects?

One of the biggest technical challenges I faced was handling concurrent seat bookings in my Movie Ticketing Backend.

The problem was that two users could try to book the same seat for the same show at nearly the same time. Without proper concurrency control, this could result in duplicate bookings.

To address this, I implemented pessimistic locking within a database transaction and added a unique constraint on the combination of show ID and seat ID.

This provided database-level protection against duplicate bookings.

Through this challenge, I learned the importance of concurrency control, transaction management, and handling race conditions in backend applications.

Q25. If you had to improve or rebuild your projects, what would you change?

If I had to improve my projects further, I would focus on reliability, observability, testing, and scalability.

In my Fintech Payment Processing API, I would strengthen failure recovery for asynchronous event processing, improve monitoring, and add more comprehensive integration and failure-scenario testing.

In my Movie Ticketing Backend, I would focus on cache invalidation, performance testing under concurrent booking requests, and improving monitoring.

I would also work on CI/CD automation and production-level deployment practices.

These improvements would help make the applications more reliable, maintainable, and closer to real-world production systems.

