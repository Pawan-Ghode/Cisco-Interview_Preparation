// Docker Questions:-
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

// mongoDB Questions:-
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
