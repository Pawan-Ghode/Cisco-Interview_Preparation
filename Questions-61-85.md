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

Q7. How does Memory Management work in Java?

Java memory management is primarily handled by the JVM.
Objects are generally allocated in the Heap, while each thread maintains its own Stack for method calls, local variables, and execution-related data.
The Garbage Collector automatically identifies objects that are no longer reachable and reclaims their memory.
This reduces the need for manual memory deallocation.

Q8. What is the difference between Stack and Heap Memory in Java?

Stack and Heap are two important memory areas in Java.
Each thread has its own Stack, which stores method frames, local variables, and execution-related information.
The Heap is shared among threads and generally stores objects and arrays.
Stack memory is automatically managed as method calls begin and complete, while Heap memory is managed by the Garbage Collector.

Q9. What is Garbage Collection in Java?

Garbage Collection is an automatic memory management mechanism provided by the JVM.
It identifies objects that are no longer reachable by the application and reclaims their memory.
Common garbage collectors include Serial GC, Parallel GC, G1 GC, and ZGC.
Garbage Collection reduces manual memory management, but it does not guarantee that memory leaks cannot occur.

Q10. What is the difference between JVM, JRE, and JDK?

JVM stands for Java Virtual Machine. It executes Java bytecode and manages runtime operations such as memory management and garbage collection.
JRE stands for Java Runtime Environment. It provides the components required to run Java applications, including the JVM and runtime libraries.
JDK stands for Java Development Kit. It provides development tools such as the Java compiler, debugger, and runtime components.
In simple terms, JDK is used to develop Java applications, while the runtime environment is used to execute them.

Q11. What is Class Loading in Java?

Class Loading is the process through which the JVM loads class bytecode into memory when required.
It involves three major phases: Loading, Linking, and Initialization.
The JVM uses different class loaders, such as Bootstrap, Platform, and Application ClassLoaders, to load classes.
During initialization, static variables and static initialization blocks are executed according to Java's initialization rules.

Q12. What is JIT Compiler in Java?

JIT stands for Just-In-Time Compiler.
It is a component of the JVM that compiles frequently executed bytecode into native machine code at runtime.
The JVM initially interprets bytecode and uses runtime profiling to identify frequently executed code.
JIT compilation improves application performance by applying runtime optimizations to frequently executed methods and code paths.

Q13. What are the four pillars of OOP?

The four pillars of Object-Oriented Programming are Encapsulation, Abstraction, Inheritance, and Polymorphism.
Encapsulation combines data and methods while controlling access to internal state.
Abstraction hides implementation details and exposes essential functionality.
Inheritance enables code reuse through parent-child relationships.
Polymorphism allows the same interface or method call to represent different implementations.
Together, these principles help build modular, reusable, and maintainable software.

Q14. What is the difference between Abstraction and Encapsulation?

Abstraction and Encapsulation are two different OOP principles.
Abstraction hides implementation details and exposes only essential functionality to the user.
Encapsulation combines data and methods into a single unit and restricts direct access to internal data.
For example, an interface provides abstraction, while private fields with controlled public methods demonstrate encapsulation.

Q15. What is the difference between Inheritance and Composition?

Inheritance represents an IS-A relationship, where a child class extends the behavior of a parent class.
Composition represents a HAS-A relationship, where a class contains and uses objects of other classes.
Inheritance promotes code reuse through class hierarchies, while composition provides flexibility by combining independent components.
In many designs, composition is preferred because it reduces tight coupling and makes components easier to replace or modify.

Q16. What is the difference between Method Overloading and Method Overriding?

Method Overloading occurs when multiple methods have the same name but different parameter lists within a class or inheritance hierarchy. It is an example of compile-time polymorphism.
Method Overriding occurs when a child class provides its own implementation of an inherited instance method with a compatible signature.
Overloading is resolved at compile time, whereas overriding uses runtime method dispatch.

Q17. What is the difference between Compile-time and Runtime Polymorphism?

Polymorphism allows the same method name or interface to represent different behaviors.
Compile-time polymorphism is achieved through method overloading, where the compiler determines the applicable method based on the method arguments.
Runtime polymorphism is achieved through method overriding, where the JVM determines the actual implementation based on the object's runtime type.
Runtime polymorphism supports flexible and extensible object-oriented design.

Q18. What is the difference between an Interface and an Abstract Class in Java?

An abstract class is a partially implemented class that can contain abstract methods, concrete methods, instance variables, and constructors.
An interface defines a contract that implementing classes must follow. It can also contain default, static, and private methods.
A class can extend only one class but can implement multiple interfaces.
I would use an abstract class when related classes need shared state or common implementation, and an interface when I want to define a common capability or contract across different classes.

Q19. What is Exception Handling in Java?

Exception handling in Java is a mechanism used to handle runtime errors and maintain the normal flow of an application.
Java provides keywords such as try, catch, finally, throw, and throws.
The try block contains risky code, catch handles exceptions, and finally is generally used for cleanup operations.
It helps build reliable applications by preventing unexpected failures from propagating unnecessarily.

Q20. What is the difference between Checked and Unchecked Exceptions?

Checked exceptions are checked by the compiler, so a method must either handle them using try-catch or declare them using throws.
Examples include IOException and SQLException.
Unchecked exceptions occur at runtime and do not require mandatory handling or declaration.
Examples include NullPointerException and ArithmeticException.
The main difference is whether the compiler enforces exception handling.

Q21. Difference between throw, throws, and finally?

The throw keyword is used to explicitly throw an exception from a method or block of code.
The throws keyword is used in a method declaration to specify exceptions that the method may propagate to its caller.
The finally block is used to execute cleanup code, regardless of whether an exception occurs or not, under normal execution conditions.
In short, throw generates an exception, throws declares it, and finally handles cleanup.

Q22. What is the Java Collections Framework?

The Java Collections Framework is a unified architecture that provides interfaces, classes, and utility methods to store and manipulate groups of objects.
It includes interfaces such as List, Set, and Queue, along with implementations such as ArrayList, LinkedList, and HashSet.
It improves code reusability and provides efficient data management using different underlying data structures.

Q23. Difference between List, Set and Map?

List stores ordered elements and allows duplicates. Set stores unique elements and generally does not allow duplicates. Map stores data in key-value pairs where keys must be unique.
The choice depends on whether the application requires positional ordering, uniqueness, or key-based lookup.

Q24. Difference between ArrayList and LinkedList?

ArrayList uses a dynamic array internally, whereas LinkedList uses a doubly linked list.
ArrayList provides constant-time random access but may require shifting elements during insertion or deletion.
LinkedList provides constant-time insertion and deletion at known nodes, but accessing an element by index takes linear time.
ArrayList is generally preferred for read-heavy operations, while LinkedList can be useful for frequent operations at the ends.

Q25. How does HashMap work internally in Java?  

HashMap internally uses an array of buckets to store key-value pairs. When a key is inserted, its hash code is calculated and used to determine the bucket index.
If multiple keys map to the same bucket, collisions are handled using linked nodes or balanced trees.
HashMap provides average constant-time insertion and retrieval and automatically resizes when the load threshold is exceeded.

Q26. Difference between HashMap and ConcurrentHashMap?  

HashMap is not thread-safe and should not be used for concurrent modifications without external synchronization.
ConcurrentHashMap is designed for concurrent access and uses fine-grained synchronization and atomic operations to improve performance.
It allows multiple threads to access the map safely without locking the entire collection for every operation.

Q27. Difference between Comparable and Comparator?  

Comparable is used to define the natural ordering of objects by implementing the compareTo method inside the class.
Comparator is used to define external and customizable sorting logic using the compare method.
Comparable is suitable for a default ordering, while Comparator is preferred when multiple sorting criteria are required.

Q28. What is String Pool in Java?

The String Pool is a special area inside the Java heap that stores reusable String objects.
When we create a String using a literal, Java checks whether an equivalent String already exists in the pool. If it exists, the existing reference is reused.
This improves memory efficiency. Using the new keyword creates a separate String object.

Q29. Difference between String, StringBuilder and StringBuffer?

String is immutable, meaning its value cannot be changed after creation.
StringBuilder is mutable and provides efficient String modifications without synchronization.
StringBuffer is also mutable but provides synchronized methods for thread-safe individual operations.
For frequent String modifications in a single-threaded environment, StringBuilder is generally preferred.

Q30. Difference between == and equals() in Java?

The double equals operator compares primitive values or object references.
The equals method is used to compare logical equality between objects when it is properly overridden.
For example, two different String objects can contain the same value. In that case, the double equals operator returns false, while equals returns true.



