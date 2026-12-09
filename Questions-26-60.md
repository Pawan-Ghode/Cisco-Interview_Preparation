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