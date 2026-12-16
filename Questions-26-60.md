//////////// Docker Questions ////////////

Q1. What is Docker and why do we use it?

Docker is an open-source platform used to build, package, and run applications inside containers.
It packages an application along with its dependencies and configuration, helping it run consistently across different environments.
Docker simplifies application deployment, improves portability, provides isolation, and makes development and testing environments easier to manage.

Q2. What is a container? How is it different from a Virtual Machine?

A container is an isolated environment that packages an application with its required dependencies.
The main difference between a virtual machine and a container is that a VM runs a separate guest operating system, while containers share the host operating system kernel.
Containers are generally more lightweight, start faster, and use fewer resources than virtual machines.

Q3. What is the difference between a Docker Image and a Docker Container?

A Docker image is a read-only template that contains the application code, dependencies, and configuration required to run an application.
A Docker container is a runnable instance of that image.
We can create multiple containers from the same image, and each container maintains its own runtime state.

Q4. What is a Dockerfile?

A Dockerfile is a text file containing a set of instructions used to build a Docker image.
It defines the base image, working directory, application files, dependencies, exposed ports, and the command required to start the application.
Docker reads these instructions during the image build process and creates an image that can be used to run containers.

Q5. Explain the important Dockerfile instructions: FROM, RUN, COPY, WORKDIR, CMD and ENTRYPOINT.

FROM specifies the base image.
RUN executes commands during image building.
COPY copies files from the host into the image.
WORKDIR sets the working directory.
CMD defines the default command or arguments for the container.
ENTRYPOINT defines the main executable that runs when the container starts.
RUN is executed during the image build process, whereas CMD and ENTRYPOINT define container startup behavior.

Q6. How do you build a Docker image and run a container?

First, I create a Dockerfile containing the application setup instructions.
Then I use the docker build command to create an image from that Dockerfile.
Next, I use docker run to create and start a container from the image. I can map ports using the -p option and run the container in detached mode using -d.
Finally, I use docker ps to check running containers and docker logs to inspect application logs.

//////////// mongoDB Questions ////////////

Q1. What is MongoDB? How is it different from SQL databases?

MongoDB is a NoSQL, document-oriented database that stores data in BSON documents.
Unlike relational databases such as MySQL and PostgreSQL, which organize data into tables and rows, MongoDB stores data in collections containing documents.
It supports flexible document structures and is useful when applications need a flexible data model and efficient document-based data access.

Q2. What are Database, Collection and Document in MongoDB?

In MongoDB, a database contains collections, and each collection contains documents.
A collection is similar to a table in a relational database, while a document is similar to a row.
Documents store data as field-value pairs and can also contain nested objects and arrays.
For example, a payments collection can contain multiple payment documents with fields such as paymentId, amount, and status.

Q3. How do you create or switch to a database in MongoDB?

In MongoDB Shell, we use the "use" command to switch to a database.
For example, "use fintech_db" selects the fintech_db database.
However, selecting a database does not immediately create it. MongoDB creates the database when data is first stored or a collection is explicitly created.
For example, inserting a document into db.payments can automatically create the collection and the database if they do not already exist.

Q4. What are CRUD operations in MongoDB? Explain with examples.

CRUD stands for Create, Read, Update, and Delete. These are the four basic operations used to manage data in MongoDB.
We use insertOne() or insertMany() to create documents, find() or findOne() to retrieve documents, updateOne() or updateMany() to modify documents, and deleteOne() or deleteMany() to remove documents.
For example, we can insert a payment document, retrieve payments by status, update a payment status using $set, and delete a payment using a filter condition.

Q5. How do you filter, sort, and limit documents in MongoDB?

MongoDB provides query operators to filter documents based on specific conditions.
We can use comparison operators such as $gt, $lt, $gte, and $lte for filtering.
The sort() method orders documents, where 1 represents ascending order and -1 represents descending order. The limit() method restricts the number of returned documents.
These methods can be combined to implement filtering, sorting, and pagination-related data retrieval.

Q6. What is the difference between insert(), insertOne(), and insertMany()?

insertOne() is used to insert a single document, while insertMany() is used to insert multiple documents into a collection.
The older insert() method can also perform document insertion in legacy MongoDB shell contexts.
MongoDB can automatically create a database and collection when a document is inserted into a previously non-existing database and collection.

////////////// REST API Questions /////////////

Q1. What is a REST API? Explain its main principles.

REST stands for Representational State Transfer. It is an architectural style used to design web APIs.
REST APIs allow clients and servers to communicate using HTTP methods and resource-based URLs.
Its important principles include client-server separation, stateless communication, cacheability, a uniform interface, and layered architecture.
For example, a payment API can expose endpoints to create, retrieve, and update payment resources using HTTP methods.

Q2. Explain HTTP methods: GET, POST, PUT, PATCH and DELETE.

GET is used to retrieve resources, POST is generally used to create resources, PUT replaces a resource, PATCH partially updates a resource, and DELETE removes a resource.
GET is a safe and idempotent method. PUT and DELETE are also idempotent, whereas POST is generally non-idempotent by default.
The appropriate HTTP method should be selected based on the operation being performed on the resource.

Q3. Explain important HTTP status codes used in REST APIs.

HTTP status codes indicate the result of an API request.
The 2xx category represents successful requests, such as 200 OK and 201 Created.
The 4xx category represents client errors, such as 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, and 409 Conflict.
The 5xx category represents server errors, such as 500 Internal Server Error and 503 Service Unavailable.
Choosing the correct status code helps API clients understand the outcome of their requests.

Q4. Explain the structure of an HTTP Request and Response.

An HTTP request generally consists of a method, URL, headers, and an optional body.
The method defines the operation, the URL identifies the resource, headers provide metadata, and the body carries data sent by the client.
An HTTP response contains a status code, headers, and an optional response body.
For example, when creating a payment, the client sends a POST request with JSON data, and the server may return 201 Created with the payment details.

Q5. What is Pagination in REST APIs? Why is it important?

Pagination is a technique used to divide large datasets into smaller pages instead of returning all records in a single API response.
For example, an API can accept page and size parameters to retrieve a specific subset of records.
Pagination improves response efficiency, reduces unnecessary data transfer, and helps manage database and server load.
In Spring Boot, we can implement pagination using Pageable and PageRequest from Spring Data JPA.

Q6. What is Filtering and Sorting in REST APIs?

Filtering and sorting are common REST API features used to retrieve relevant data efficiently.
Filtering selects records based on conditions such as city, category, or maximum cost.
Sorting arranges the filtered records based on fields such as rating, price, or creation date.
For example, a restaurant API can filter restaurants by city and maximum cost, then sort them by average rating in descending order and cost in ascending order to handle ties.

Q7. How can a Java application consume an external REST API?

A Java application can consume external REST APIs using HTTP clients such as Java 11 HttpClient, Spring RestClient, WebClient, or RestTemplate.
We create an HTTP request with the required URL, method, and headers, send it to the external service, and process the HTTP response.
The response usually contains a status code, headers, and a body, which can be converted into Java objects using JSON libraries such as Jackson.

Q8. Explain Controller-Service-Repository architecture in Spring Boot.

The Controller-Service-Repository architecture separates an application's responsibilities into different layers.
The Controller handles incoming HTTP requests and sends responses.
The Service layer contains business logic and coordinates application operations.
The Repository layer handles database interactions, commonly using Spring Data JPA.
This separation improves maintainability, testability, code organization, and separation of concerns.

//////////// DSA Theory ////////////

Q1. What is Time Complexity and Space Complexity?

Time complexity describes how an algorithm's execution time grows with input size, while space complexity describes how its memory requirements grow.
We commonly express both using Big-O notation, which represents the upper bound of an algorithm's growth rate.
For example, linear search has O(n) time complexity, while binary search has O(log n) time complexity.

Q2. What are Arrays and Strings in Java?

An array is a linear data structure that stores elements of the same type and provides constant-time access using an index.
A Java String is an immutable sequence of characters. Any modification creates a new String object.
For repeated string modifications, StringBuilder is preferred because it is mutable and avoids creating multiple intermediate String objects.

Q3. What is HashMap in Java?

HashMap is a data structure in Java that stores data in key-value pairs.
It uses hashing to determine the bucket where an entry should be stored. It provides average O(1) time complexity for insertion, retrieval, and deletion.
HashMap allows one null key, multiple null values, and does not guarantee insertion order. It uses hashCode() and equals() to manage keys and handle collisions.

Q4. What are Sorting Algorithms?

Sorting algorithms arrange elements in a specific order, usually ascending or descending.
Common sorting algorithms include Bubble Sort, Selection Sort, Insertion Sort, Merge Sort, and Quick Sort.
Merge Sort guarantees O(n log n) time complexity, while Quick Sort provides O(n log n) average-case performance but can take O(n²) in the worst case.
In Java, Arrays.sort() and Collections.sort() are commonly used for sorting.

Q5. What is Binary Search?

Binary Search is an efficient searching algorithm that works on sorted data.
It compares the target element with the middle element and eliminates half of the remaining search space in each iteration.
Its time complexity is O(log n), and its iterative implementation uses O(1) auxiliary space.
The main requirement is that the input data must be sorted.

Q6. What is Two Pointer Technique?

The Two Pointer technique uses two indices to traverse an array or string efficiently.
The pointers can move toward each other or in the same direction depending on the problem.
It is commonly used in sorted array problems, pair-sum problems, palindrome checking, and removing duplicates.
It can often reduce a brute-force O(n²) solution to O(n) time.

Q7. What is Recursion?

Recursion is a programming technique in which a function calls itself to solve a problem by breaking it into smaller subproblems.
Every recursive solution must have a base case to terminate the recursive calls.
For example, factorial can be calculated recursively by multiplying n with factorial(n-1).
Recursion is commonly used in tree traversal, divide-and-conquer algorithms, and backtracking problems.

Q8. What are Stack and Queue?

Stack and Queue are linear data structures.
Stack follows LIFO (Last In, First Out), where the last inserted element is removed first.
Queue follows FIFO (First In, First Out), where the first inserted element is removed first.
Stacks are commonly used in recursion and expression evaluation, while queues are used in scheduling and Breadth-First Search.

Q9. What is a Tree Data Structure?

A Tree is a non-linear hierarchical data structure consisting of nodes connected through parent-child relationships.
The topmost node is called the root, and nodes without children are called leaf nodes.
A Binary Tree allows each node to have at most two children.
A Binary Search Tree maintains an ordering property where smaller values are stored in the left subtree and larger values in the right subtree.
Common tree traversals include Preorder, Inorder, Postorder, and Level Order Traversal.


