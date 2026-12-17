//////////// Core Technical Fundamentals ////////////

Q1. What is an Operating System (OS) ?

An Operating System is system software that acts as an interface between application programs and computer hardware.
It manages system resources such as CPU, memory, files, and input/output devices.

Q2. What is the difference between Process and Thread?

A Process is an independent program in execution with its own virtual address space and operating system resources.
A Thread is a smaller unit of execution within a process.
Multiple threads of the same process share memory and resources, but each thread has its own stack and execution state.
Threads are generally lighter than processes and are useful for concurrent execution.

Q3. What is Multithreading?

Multithreading is a programming technique in which multiple threads execute within the same process.
It improves application responsiveness and allows multiple tasks to make progress concurrently.
In Java, multithreading can be implemented using the Thread class, Runnable interface, and ExecutorService.
However, shared mutable data must be handled carefully to avoid race conditions and thread-safety issues.
