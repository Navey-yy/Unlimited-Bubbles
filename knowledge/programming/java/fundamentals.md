# Java Programming Fundamentals

> A beginner-friendly guide to core Java concepts—covering how Java runs, variables, data types, operators, control flow, loops, arrays, methods, and common pitfalls.

## What is it?

**Java** is a general-purpose, class-based, object-oriented programming language designed around the principle of **"Write Once, Run Anywhere" (WORA)**. Java source code (`.java`) is compiled into platform-independent **bytecode** (`.class`), which can run on any operating system that has a compatible Java Virtual Machine (JVM).

### Key Features of Java

- **Platform independent:** Compiled bytecode runs on Windows, macOS, and Linux without rewriting the code.
- **Object-oriented:** Code is organized into classes and objects, making large applications modular and maintainable.
- **Statically typed:** Every variable must have a declared type, catching many type errors at compile time.
- **Automatic memory management:** A built-in Garbage Collector reclaims unused memory automatically.
- **Rich standard library:** Includes built-in packages for collections, I/O, networking, concurrency, and more.

## Why does it matter?

Java powers enterprise backend services (such as Spring Boot applications), Android apps, distributed systems, and large-scale cloud services. Learning Java fundamentals gives you a strong foundation in statically typed, object-oriented programming.

## Prerequisites

- Basic familiarity with using a terminal or command prompt
- A code editor (such as VS Code or IntelliJ IDEA)
- **JDK (Java Development Kit)** installed (Java 17 LTS or Java 21 LTS recommended)

## Key ideas

### 1. JDK, JRE, and JVM

Understanding how Java runs starts with three core components:

| Component | Full Name | What It Does |
| :--- | :--- | :--- |
| **JVM** | Java Virtual Machine | Executes compiled Java bytecode (`.class` files) and handles memory management / garbage collection. |
| **JRE** | Java Runtime Environment | Contains the **JVM** plus core standard libraries needed to *run* Java programs. |
| **JDK** | Java Development Kit | Contains the **JRE** plus development tools like the compiler (`javac`), debugger, and archiver (`jar`) needed to *write and compile* Java programs. |

**How a Java program runs:**

```text
HelloWorld.java  --[ javac compiler ]-->  HelloWorld.class (bytecode)  --[ JVM ]-->  Program Output
```

---

### 2. Variables and Data Types

A **variable** is a named container that stores a value in memory. Because Java is statically typed, you must declare the data type before using a variable.

#### Primitive Data Types

| Type | Size | Example | Use Case |
| :--- | :--- | :--- | :--- |
| `byte` | 1 byte | `byte age = 20;` | Small integers (-128 to 127) |
| `short` | 2 bytes | `short year = 2026;` | Medium integers |
| `int` | 4 bytes | `int count = 1000;` | Default choice for whole numbers |
| `long` | 8 bytes | `long pop = 8_000_000_000L;` | Large whole numbers (note the `L` suffix) |
| `float` | 4 bytes | `float price = 19.99f;` | Single-precision decimals (note the `f` suffix) |
| `double` | 8 bytes | `double pi = 3.14159;` | Default choice for decimal numbers |
| `char` | 2 bytes | `char grade = 'A';` | Single Unicode character (single quotes) |
| `boolean` | 1 bit* | `boolean isReady = true;` | `true` or `false` |

*\*JVM-dependent, logically represents 1 bit.*

#### Reference Types (Example: `String`)

Unlike primitives, **reference types** store a reference (memory address) to an object. `String` is the most common reference type:

```java
String language = "Java"; // Double quotes for Strings
```

---

### 3. Operators and Control Statements

#### Common Operators

- **Arithmetic:** `+`, `-`, `*`, `/`, `%` (modulo/remainder)
- **Comparison:** `==`, `!=`, `>`, `<`, `>=`, `<=`
- **Logical:** `&&` (AND), `||` (OR), `!` (NOT)
- **Assignment:** `=`, `+=`, `-=`, `*=`, `/=`

> **Important:** `5 / 2` in Java performs **integer division** and evaluates to `2`, not `2.5`. Use `5.0 / 2` if you want a `double` result (`2.5`).

#### Control Statements (`if / else` and `switch`)

```java
int score = 85;

if (score >= 90) {
    System.out.println("Grade: A");
} else if (score >= 75) {
    System.out.println("Grade: B");
} else {
    System.out.println("Grade: C");
}

int day = 3;
switch (day) {
    case 1 -> System.out.println("Monday");
    case 2 -> System.out.println("Tuesday");
    case 3 -> System.out.println("Wednesday");
    default -> System.out.println("Another day");
}
```

---

### 4. Loops and Arrays

#### Loops (`for`, `while`, `do-while`)

- **`for` loop:** Best when you know how many times to repeat.
- **`while` loop:** Best when repeating until a condition becomes false.
- **`do-while` loop:** Always runs the body at least once before checking the condition.

```java
// for loop
for (int i = 1; i <= 3; i++) {
    System.out.println("Step " + i);
}

// while loop
int count = 3;
while (count > 0) {
    System.out.println("Countdown: " + count);
    count--;
}
```

#### Arrays

An **array** stores a fixed-size sequence of elements of the same type, indexed starting at `0`.

```java
int[] numbers = {10, 20, 30, 40};

// Access by index
System.out.println(numbers[0]); // 10

// Enhanced for-each loop
for (int num : numbers) {
    System.out.println(num);
}
```

---

### 5. Methods and Basic Examples

A **method** is a reusable block of code that performs a specific task. Every standalone Java application starts in the `main` method.

```java
public class FundamentalsDemo {

    // A method that takes two integers and returns their sum
    public static int add(int a, int b) {
        return a + b;
    }

    // A void method does not return a value
    public static void greet(String name) {
        System.out.println("Hello, " + name + "!");
    }

    public static void main(String[] args) {
        greet("Developer");

        int total = add(15, 27);
        System.out.println("15 + 27 = " + total);
    }
}
```

**Expected output:**

```text
Hello, Developer!
15 + 27 = 42
```

## How it works

To compile and run `FundamentalsDemo.java` from your terminal:

```bash
javac FundamentalsDemo.java
java FundamentalsDemo
```

1. `javac` checks your syntax and types, then produces `FundamentalsDemo.class`.
2. `java` launches the JVM, loads `FundamentalsDemo.class`, and executes `main(String[] args)`.

## Example

Below is a complete, runnable program combining variables, arrays, a loop, a conditional, and a helper method:

```java
public class StudentScores {

    public static double calculateAverage(int[] scores) {
        int sum = 0;
        for (int score : scores) {
            sum += score;
        }
        return (double) sum / scores.length;
    }

    public static void main(String[] args) {
        String studentName = "Aarav";
        int[] scores = {88, 92, 79, 95};

        double average = calculateAverage(scores);
        System.out.println("Student: " + studentName);
        System.out.println("Average: " + average);

        if (average >= 80) {
            System.out.println("Status: Passed with distinction");
        } else {
            System.out.println("Status: Passed");
        }
    }
}
```

## Common mistakes and best practices

### Common Beginner Mistakes

1. **Comparing `String` values with `==` instead of `.equals()`:**
   - `==` checks if two variables point to the *same object* in memory, not whether their text is identical.
   - **Fix:** Always use `str1.equals(str2)` to compare string contents.
2. **Array `IndexOutOfBoundsException`:**
   - Valid indices for an array of length `n` are `0` through `n - 1`. Accessing `arr[n]` crashes at runtime.
3. **Integer division truncation:**
   - `int result = 5 / 2;` produces `2`, not `2.5`. Cast one operand to `double` when decimal precision is needed: `(double) 5 / 2`.
4. **Class name vs. filename mismatch:**
   - A `public class MyApp` must be saved in a file named `MyApp.java` (case-sensitive).
5. **Forgetting semicolons `;` or `break` in classic `switch` statements:**
   - Classic `switch (x) { case 1: ... }` falls through to the next case unless you include `break;` (or use modern arrow syntax `case 1 -> ...`).

### Best Practices

- Use meaningful variable and method names in `camelCase` (`calculateAverage`, `studentName`) and class names in `PascalCase` (`StudentScores`).
- Prefer `int` for integers and `double` for decimals unless you have a specific memory/precision requirement.
- Keep methods small and focused on one task.

## Limitations

- Arrays in Java have a **fixed size** once created. When you need a resizable list, use `ArrayList` from the Java Collections Framework (`java.util.ArrayList`).
- Java requires explicit boilerplate (`class`, `main` method) compared to scripting languages like Python, though newer Java versions simplify small programs.

## Further learning

- [Oracle Java Tutorials — Learning the Java Language](https://docs.oracle.com/javase/tutorial/java/index.html)
- [Dev.java — Official Java Learning Portal](https://dev.java/learn/)
- [OpenJDK Documentation](https://openjdk.org/)

## Metadata

- **Category:** Programming
- **Audience:** Beginner
- **Relevant language or technology:** Java
- **Version/context:** Java 17 LTS / Java 21 LTS
- **Last checked:** 2026-12-29
