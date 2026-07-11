# Study Guide: Object-Oriented Programming (OOP) & C/C++

OOP and Programming principles (Java/C++) are Tier-2 topics that frequently appear in the BUET admission test. The questions focus on code output prediction, syntax nuances, memory models, and design patterns.

---

## 📌 Core Topics to Cover

### 1. Java Strings & Memory Pool
- **Identity vs. Equality:**
  - `==` compares references (memory addresses).
  - `.equals()` compares the actual string values.
- **String Constant Pool:**
  - Standard string literals (e.g., `String s = "hello"`) are stored in the String Constant Pool. If another literal with the same value is created, it points to the same memory reference.
  - Creating a string with `new` (e.g., `String s = new String("hello")`) forces allocation of a new object on the heap, bypassing the pool checks.

### 2. Java Inner Classes
- **Static vs. Non-Static Inner Classes:**
  - A non-static inner class holds an implicit reference to its outer class instance.
  - To instantiate a non-static inner class from outside the outer class:
    ```java
    Outer outerObj = new Outer();
    Outer.Inner innerObj = outerObj.new Inner();
    ```

### 3. Core OOP Paradigms
- **Polymorphism:**
  - **Method Overloading:** Compile-time polymorphism (same method name, different parameters).
  - **Method Overriding:** Runtime polymorphism (child class redefines parent method; resolved via dynamic binding).
- **Abstract Classes vs. Interfaces:**
  - Abstract classes can have constructors, instance fields, and concrete methods. A class can extend only one abstract class.
  - Interfaces (pre-Java 8) cannot have constructors or instance fields, and all methods are implicitly abstract. A class can implement multiple interfaces.

### 4. Design Patterns
- **Factory Pattern:** Defers instantiation of product classes to a factory method.
  - *Benefit:* Client code is decoupled from the concrete implementations and only interacts via a common interface/product class.
- **Singleton Pattern:** Ensures a class has only one instance and provides a global access point.
- **Observer Pattern:** Defines a one-to-many dependency so that when one object changes state, all its dependents are notified automatically.

### 5. C/C++ Pointer Mechanics & Memory
- **Pointers & References:** Pointer manipulation, pointer arithmetic, and pass-by-reference (`void func(int &ref)`).
- **Static Variables in Functions:** Static variables within a function persist their values between function calls and are initialized only once.

---

## 📝 Frequently Asked Question Patterns in BUET

1. **Java String Outputs:** Given a snippet of code comparing String literals and new String objects, predict the boolean outputs of `==` and `.equals()`.
2. **Inner Class Instantiation:** Write the Java statements to instantiate a non-static inner class object from outside the class.
3. **Factory Design Pattern:** Explain why new product classes can be added without modifying the client code, and why the client does not need to know the concrete class names.
4. **C/C++ Pointer Snippets:** Given C/C++ code with pointers and static variables inside a function, predict the output after calling the function multiple times.
5. **Overloading vs. Overriding:** Write C++ or Java code snippets demonstrating method overloading and overriding, explaining when they are resolved.
