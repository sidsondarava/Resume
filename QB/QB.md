# C++ Interview Question Bank

A consolidated, deduplicated question bank organized by topic and difficulty level.

---

## Table of Contents

1. [C++ Fundamentals & OOP](#1-c-fundamentals--object-oriented-programming-oop)
2. [Memory Management, Pointers & Resource Ownership](#2-memory-management-pointers--resource-ownership)
3. [Modern C++ & Template Metaprogramming](#3-modern-c--template-metaprogramming)
4. [STL Containers, Iterators & Algorithms](#4-stl-containers-iterators--algorithms)
5. [Multithreading & Concurrency](#5-multithreading--concurrency)
6. [Design Patterns & Software Architecture](#6-design-patterns--software-architecture)
7. [Hands-On Coding & System Implementation](#7-hands-on-coding--system-implementation)
8. [Debugging, Performance, Build Toolchain & OS Internals](#8-debugging-performance-build-toolchain--os-internals)
9. [Windows Platform: Win32 API, MFC & COM](#9-windows-platform-win32-api-mfc--com-role-specific)
10. [Behavioral & Project Readiness](#10-behavioral--project-readiness)

---

## 1. C++ Fundamentals & Object-Oriented Programming (OOP)

### Basic
1. What is OOP, and what are its four core principles (encapsulation, abstraction, inheritance, polymorphism)?
2. What is the difference between a `class` and a `struct` in C++, including their default access specifiers and inheritance defaults?
3. What is the difference between a pointer and a reference?
4. What is the difference between a static member variable, a static member function, and a global variable?
5. What are the different types of constructors in C++ (default, parameterized, copy, move, delegating)?
6. What is the difference between default initialization and value initialization?
7. What is the purpose of the `explicit` keyword on constructors and conversion operators?
8. Why does an empty class in C++ have a size of at least 1 byte?
9. What is the difference between an abstract class and an interface in C++, and how do you implement an interface?
10. What is the difference between `override`, `final`, and `virtual`?

### Intermediate
11. What is the difference between compile-time (static) polymorphism and runtime (dynamic) polymorphism?
12. What is a copy constructor, and how does it differ from a copy assignment operator?
13. Can a constructor be `private` or `virtual`? When would you use a private constructor, and why can't a constructor be virtual?
14. Can a destructor be `private` or overloaded? What are the consequences of a private destructor?
15. What happens when a derived-class object is deleted through a base-class pointer without a virtual destructor?
16. What is object slicing, and how do you prevent it?
17. What happens when a virtual function is called inside a constructor or destructor?
18. What is the diamond problem in multiple inheritance, and how does `virtual` inheritance solve it?
19. What is the Rule of Zero, Rule of Three, and Rule of Five?

### Advanced
20. How do `vtable` (virtual table) and `vptr` (virtual pointer) implement runtime polymorphism internally, and how does their layout change under virtual inheritance?
21. What does the linker error `"undefined reference to vtable"` mean, and how do you resolve it?
22. What happens when an exception is thrown during object construction or inside a destructor during stack unwinding?

---

## 2. Memory Management, Pointers & Resource Ownership

### Basic
1. What is the difference between stack memory and heap memory?
2. What is the difference between `nullptr`, `NULL`, and `0` in C++?
3. What is the difference between a null pointer, an uninitialized pointer, and a dangling pointer?
4. What is the difference between `new` and `operator new`, and between `delete` and `free()`?
5. What is the difference between `delete` and `delete[]`?
6. What is the difference between shallow copy and deep copy?
7. What is a memory leak, and how do you prevent it in modern C++?
8. What is RAII (Resource Acquisition Is Initialization), and how does it ensure exception safety?
9. What are `std::unique_ptr`, `std::shared_ptr`, and `std::weak_ptr`, and when should each be used?

### Intermediate
10. How do you decide object ownership (owning vs. non-owning pointers) when designing APIs?
11. What is a circular reference in `std::shared_ptr`, and how does `std::weak_ptr` break it?
12. How does `std::make_shared` improve performance and exception safety over constructing `std::shared_ptr` with `new`, and why is `std::make_unique` preferred?
13. What is a function pointer, and how does it differ from a pointer to a member function?
14. How do you safely convert a `void*` back to a typed pointer?
15. What are copy semantics versus move semantics, and when is copying preferable to moving?
16. What are lvalue references (`T&`) and rvalue references (`T&&`), and how do move constructors and move assignment operators improve performance?
17. What is the difference between `std::move()` and `std::forward()`?

### Advanced
18. How does `delete[]` know how many array elements to destroy and free?
19. What is placement `new`, when would you use it, and how do you properly destroy an object constructed with it?
20. When and why would you overload `operator new` and `operator delete`?
21. How do `std::unique_ptr` and `std::shared_ptr` work internally from a memory layout and control-block perspective?
22. How do you detect memory leaks and memory corruption using tools (Valgrind, AddressSanitizer) or custom allocation tracking?

---

## 3. Modern C++ & Template Metaprogramming

### Basic
1. How does the `static` keyword behave across different contexts (local variable, global/namespace variable, class member)?
2. What is `const` correctness, and when should you use `mutable` versus `volatile`?
3. What is an `inline` function, and does the `inline` keyword guarantee inline expansion?
4. What is the difference between `enum` and `enum class` (scoped enumerations)?
5. What are the four C++ cast operators (`static_cast`, `dynamic_cast`, `const_cast`, `reinterpret_cast`), and why should C-style casts be avoided?
6. What are lambda expressions, capture modes, and generic lambdas (including return-type deduction)?
7. When should a function parameter be passed as `T`, `const T&`, `T&`, or `T&&`?
8. What is the difference between returning by value and returning by reference, and what happens if you return a reference to a local variable?

### Intermediate
9. What is the difference between `const`, `constexpr`, and `consteval`?
10. What is the difference between `typename` and `class` in template parameter lists and dependent names?
11. What are function templates, class templates, full template specialization, and partial template specialization?
12. What are variadic templates and fold expressions, and where are they commonly used?
13. What is perfect forwarding, and how do forwarding (universal) references work with reference collapsing rules?
14. What is name mangling, why do C++ compilers perform it, and how does `extern "C"` disable it?
15. What is the difference between undefined behavior, unspecified behavior, and implementation-defined behavior? Give concrete examples.

### Advanced
16. What is SFINAE (Substitution Failure Is Not An Error), and how is `std::enable_if` used to constrain templates?
17. How do you implement custom type traits using template specialization and `decltype`?
18. What are C++20 Concepts and Coroutines, and how do Concepts improve upon SFINAE?
19. How do you prevent code bloat caused by heavy template instantiation?

---

## 4. STL Containers, Iterators & Algorithms

### Basic
1. What is the difference between `std::vector`, `std::array`, and a C-style array?
2. What is the difference between `std::vector`, `std::list`, and `std::deque` in memory layout and performance?
3. What is the difference between `push_back()` and `emplace_back()` (or `insert()` and `emplace()`)?
4. When should you use `std::map` versus `std::unordered_map`, and `std::set` versus `std::unordered_set` (or `std::multiset`)?
5. What is the difference between `std::string` and `std::string_view`, and what lifetime pitfalls exist with `std::string_view`?
6. What are iterators, and what are the standard iterator categories (input, output, forward, bidirectional, random-access, contiguous)?

### Intermediate
7. How does `std::vector` manage and reallocate its memory internally when capacity is exceeded?
8. What are the underlying data structures and average/worst-case time complexities (`insert`, `search`, `erase`) for `std::map`, `std::unordered_map`, `std::set`, and `std::priority_queue`?
9. How does `std::unordered_map` handle hash collisions and rehashing internally?
10. How do you define and use custom comparators and custom hash functions in `std::map`, `std::unordered_map`, and `std::priority_queue`?
11. What is iterator invalidation, and which operations invalidate iterators in `vector`, `deque`, `list`, and `map`?
12. How do you safely erase elements from a `std::vector` or `std::map` while iterating over it?
13. What is the difference between `std::find()` and a container's member `.find()` method?
14. How does `std::sort()` work internally (Introsort), and what is its time and space complexity?

### Advanced
15. What are custom allocators in STL containers, and when would you write one?
16. How does `std::next_permutation()` work algorithmically?

---

## 5. Multithreading & Concurrency

### Basic
1. What is a thread, how does it differ from a process, and what are the trade-offs of multithreading?
2. How do you create a `std::thread` in C++11, and how do you pass arguments (by value vs. `std::ref`) to a thread function?
3. What is the difference between `join()` and `detach()`, and what happens if a joinable `std::thread` goes out of scope without either being called?
4. Can a `std::thread` be restarted after finishing execution?
5. How can you return values or propagate exceptions from a worker thread (`std::promise`/`std::future`, `std::packaged_task`, `std::async`)?
6. What is the difference between `std::async` and manually launching a `std::thread`?
7. What is a thread-safe function, and what is thread-local storage (`thread_local`)?

### Intermediate
8. What is the difference between a race condition and a data race, and how do you prevent them?
9. What is a mutex, and what are the differences between `std::mutex`, `std::recursive_mutex`, `std::timed_mutex`, and `std::shared_mutex`?
10. What is the difference between `std::lock_guard`, `std::unique_lock`, and `std::scoped_lock`? When should you prefer `std::unique_lock`?
11. What is the difference between `mutex.lock()` and `mutex.try_lock()`?
12. What is the difference between a mutex, a binary semaphore, a counting semaphore, and an atomic variable?
13. What is a deadlock, what are its four necessary conditions, and how do you prevent, avoid, or detect deadlocks?
14. How does `std::condition_variable` work internally (`wait()`, `notify_one()`, `notify_all()`), and why must `wait()` always use a predicate to guard against spurious wakeups?
15. When would you use `std::condition_variable_any` instead of `std::condition_variable`?

### Advanced
16. What is `std::atomic`, how does it compare to a `std::mutex`, and what are lock-free vs. wait-free algorithms?
17. Explain C++ memory ordering (`memory_order_relaxed`, `memory_order_acquire`, `memory_order_release`, `memory_order_acq_rel`, `memory_order_seq_cst`).
18. What is a spinlock, and when is it preferable to a sleeping OS mutex?
19. What is priority inversion in multithreading, and how can mutexes cause or mitigate it?
20. What is false sharing (cache-line bouncing), how does it degrade multithreaded performance, and how do you prevent it (`alignas(64)`)?
21. How does the OS schedule threads, and how do you ensure multithreaded code scales efficiently across CPU cores without excessive lock contention?
22. How do you test and debug concurrency bugs (race conditions, deadlocks, multithreaded core dumps) using GDB, ThreadSanitizer (TSan), and Helgrind?

---

## 6. Design Patterns & Software Architecture

### Basic
1. What are the SOLID principles (Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion)?
2. When should you favor composition over inheritance?
3. What are the advantages of Dependency Injection, and how does it improve unit testability?
4. What is the Singleton pattern, and what are its architectural drawbacks?

### Intermediate
5. How do you implement a thread-safe Singleton in Modern C++ (Meyers' Singleton vs. `std::call_once` / `std::unique_ptr` + `std::mutex`)?
6. Explain the Factory Method, Abstract Factory, Prototype, and Observer design patterns with C++ use cases.
7. Which design patterns are embodied by C++ smart pointers and iterators (RAII, Proxy, Iterator)?
8. How do you reduce coupling between modules and select the right design pattern for a given problem?

### Advanced
9. How would you design an extensible plugin architecture in C++ using abstract base classes or C-style function pointers across shared libraries?

---

## 7. Hands-On Coding & System Implementation

### Core C++ & Data Structures
1. **Custom `String` class:** Implement a class managing dynamic memory with full Rule of Five support (copy/move constructors and assignment operators).
2. **Custom `Vector` class:** Implement a dynamic array supporting `push_back`, `emplace_back`, resizing, and move semantics.
3. **Custom `unique_ptr` and `shared_ptr`:** Implement smart pointers with RAII ownership, custom deleters, and thread-safe atomic reference counting.
4. **Thread-Safe LRU Cache:** Implement an $O(1)$ LRU cache using `std::list` and `std::unordered_map` (and make it thread-safe).
5. **Memory Pool Allocator:** Design a fixed-block memory pool allocator to minimize heap fragmentation and allocation overhead.
6. **Single-Instance Executable:** Write cross-platform or OS-specific logic to ensure only one instance of an application runs at a time.

### Concurrency Coding Problems
7. **Print Odd and Even Numbers Alternately:** Synchronize two threads using `std::mutex` and `std::condition_variable`.
8. **Print `"ABCABC..."` Sequence:** Coordinate three threads in strict round-robin order.
9. **Producer–Consumer & Thread-Safe Queue:** Implement a bounded/unbounded blocking queue supporting graceful shutdown.
10. **Thread-Safe Stack (Linked-List Based):** Implement a thread-safe stack avoiding race conditions between `empty()`/`top()` and `pop()`.
11. **Reader–Writer Problem:** Implement concurrent readers and exclusive writers using `std::shared_mutex`.
12. **Thread Pool:** Build a fixed-size worker thread pool accepting arbitrary callable tasks and returning `std::future` results.
13. **Barrier / Countdown Latch Simulation:** Synchronize $N$ threads at a rendezvous point before proceeding.
14. **Thread-Safe Logger:** Design an asynchronous or mutex-guarded logger class that minimizes caller blocking.

---

## 8. Debugging, Performance, Build Toolchain & OS Internals

### Basic
1. What happens during the four stages of building a C++ program (preprocessing, compilation, assembly, linking)?
2. What is the difference between a header file and a source file, and between a declaration and a definition?
3. What is the One Definition Rule (ODR)?
4. What is the difference between a compile-time error, a linker error, and a runtime error?
5. What is the difference between Debug and Release build configurations, and how do compiler optimizations (`-O2` vs. `-O3`) affect debugging and binary size?
6. What is CMake, and what is the difference between `PRIVATE`, `PUBLIC`, and `INTERFACE` target properties?

### Intermediate
7. What is the difference between static libraries (`.a`/`.lib`) and shared/dynamic libraries (`.so`/`.dll`) in linking, memory footprint, and deployment?
8. How do you diagnose and fix a segmentation fault (or access violation) and analyze a multithreaded core dump in GDB?
9. How do you investigate a bug or crash that reproduces only in Release mode or intermittently in production?
10. How do CPU cache locality and data layout (e.g., `std::vector` vs. `std::list`, AoS vs. SoA) affect application performance?
11. What is the difference between latency and throughput, and how do you profile a slow C++ application before optimizing?
12. What is the difference between unit testing, integration testing, TDD, BDD, and mocking hardware/external dependencies (e.g., with Google Mock)?

### Advanced
13. What is the difference between source compatibility, API compatibility, and ABI compatibility?
14. Why can passing STL objects across DLL/shared-library boundaries cause crashes, and how do you design an ABI-stable C++ library interface?
15. On Linux, how do virtual memory, `fork()`/`exec()`, signals, user space vs. kernel space, and IPC mechanisms (pipes, shared memory, message queues) work?
16. What is priority inversion in operating systems, and how do priority inheritance and priority ceiling protocols prevent it?

---

## 9. Windows Platform: Win32 API, MFC & COM *(Role-Specific)*

### Basic
1. What is the difference between the Win32 API and MFC (Microsoft Foundation Classes)?
2. What is the Windows message loop (`GetMessage` vs. `PeekMessage`), and what is the difference between `SendMessage()` and `PostMessage()`?
3. What is a Windows handle (`HANDLE`/`HWND`), how does it differ from a pointer, and what happens if handles leak?
4. What is the role of `CObject` and `CWinApp` in MFC, and which major MFC classes do not derive from `CObject`?
5. What is the difference between SDI (Single Document Interface) and MDI (Multiple Document Interface), and how does MFC's Document/View architecture work?
6. What is the difference between a modal dialog (`DoModal()`) and a modeless dialog (`Create()`), and how are their lifetimes managed?

### Intermediate
7. How do MFC message maps work under the hood compared to standard C++ virtual functions?
8. What is `WM_PAINT`, and what is the difference between `Invalidate()`, `InvalidateRect()`, and `UpdateWindow()`?
9. What is the difference between `ASSERT` and `VERIFY` in MFC, and how do you detect memory leaks in an MFC application?
10. How do Win32 synchronization primitives (`CRITICAL_SECTION`, Mutex, Semaphore, Event) and IPC mechanisms (anonymous/named pipes, memory-mapped files) compare to standard C++ equivalents?
11. What is the difference between implicit and explicit DLL loading (`LoadLibrary` / `GetProcAddress`), and what pitfalls exist inside `DllMain()`?

### Advanced
12. What is COM (Component Object Model), how does `IUnknown` (`QueryInterface`, `AddRef`, `Release`) manage lifetime and interface discovery, and how does a COM interface differ from a C++ abstract class?
13. What is the difference between an in-process COM server and an out-of-process COM server, and between Single-Threaded Apartments (STA) and Multithreaded Apartments (MTA)?

---

## 10. Behavioral & Project Readiness

1. **Git & Version Control:** Explain your daily Git workflow (branching, rebasing vs. merging, resolving conflicts, `git bisect`, `cherry-pick`, `stash`).
2. **Project Architecture & Ownership:** Walk through a recent C++ system you designed or maintained—your role, key architectural trade-offs, concurrency or memory challenges you solved, and measurable performance/reliability impact.
