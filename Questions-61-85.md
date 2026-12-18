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

Q4. What is Deadlock?

Deadlock is a situation in which two or more threads are blocked indefinitely because each thread is waiting for a resource held by another thread.
The four necessary conditions for deadlock are mutual exclusion, hold and wait, no preemption, and circular wait.
Deadlocks can be prevented by acquiring locks in a consistent order, avoiding unnecessary nested locking, and using timed lock acquisition.

Q5. What is Synchronization in Java? What is the difference between synchronized and Lock?

Synchronization in Java controls access to shared resources when multiple threads execute concurrently.
The synchronized keyword uses an object's monitor lock to ensure mutual exclusion.
ReentrantLock provides more advanced locking capabilities, such as tryLock(), interruptible lock acquisition, and optional fairness.
Unlike synchronized, ReentrantLock must be explicitly released, usually inside a finally block.

Q6. Explain the Java Thread Lifecycle.

Java defines six thread states: NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, and TERMINATED.
A thread starts in the NEW state. After calling start(), it enters RUNNABLE.
During execution, it may enter other states depending on synchronization and waiting operations.
Once its run() method completes, the thread enters the TERMINATED state. A terminated thread cannot be restarted.
