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


