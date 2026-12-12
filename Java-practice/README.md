# Java Practice
## Repository Structure

```text
Java-practice/
├── README.md
├── .gitignore
├── 01-Basics/
│   ├── HelloWorld.java
│   ├── VariablesAndDataTypes.java
│   ├── ConditionalStatements.java
│   ├── Loops.java
│   └── TypeCasting.java
├── 02-Arrays-And-Strings/
│   ├── ArrayOperations.java
│   ├── ReverseArray.java
│   ├── StringOperations.java
│   └── PalindromeCheck.java
├── 03-Methods-And-Functions/
│   ├── MethodOverloading.java
│   └── Recursion.java
├── 04-OOP/
│   ├── ClassesAndObjects.java
│   ├── Constructors.java
│   ├── Inheritance.java
│   ├── Polymorphism.java
│   ├── Encapsulation.java
│   └── Abstraction.java
├── 05-Exception-Handling/
│   ├── TryCatch.java
│   └── CustomException.java
├── 06-Collections/
│   ├── ArrayListExample.java
│   ├── HashMapExample.java
│   ├── HashSetExample.java
│   └── StackAndQueue.java
└── 07-File-Handling/
    ├── ReadFile.java
    └── WriteFile.java
```

## Prerequisites

- **Java Development Kit (JDK) 11 or higher** (`javac` and `java` available in `PATH`)

Verify installation:

```bash
java -version
javac -version
```

## How to Compile and Run

Every `.java` file is self-contained with its own `main` method and can be compiled and executed independently:

```bash
# Example: Running a file from its folder
cd 01-Basics
javac HelloWorld.java
java HelloWorld
```

Or from the repository root:

```bash
javac 01-Basics/HelloWorld.java
java -cp 01-Basics HelloWorld
```

## Topic Progression (Basic to Medium)

| Module | Concepts Covered | Difficulty |
| :--- | :--- | :--- |
| `01-Basics` | Output formatting, primitive types, `if-else`/`switch`, loops, widening & narrowing type casting | Basic |
| `02-Arrays-And-Strings` | Min/max/search/average, two-pointer array reversal, string manipulation, palindrome check | Basic → Easy-Medium |
| `03-Methods-And-Functions` | Compile-time method overloading, recursion (factorial, Fibonacci, binary search, sum of digits) | Easy → Medium |
| `04-OOP` | Classes, constructors (`this`, overloading), inheritance (`super`), runtime polymorphism, encapsulation, abstract classes & interfaces | Easy → Medium |
| `05-Exception-Handling` | `try-catch-finally`, multi-catch, custom checked & unchecked exceptions | Easy → Medium |
| `06-Collections` | `ArrayList`, `HashMap` frequency counting, `HashSet` deduplication & set operations, `Stack` (balanced brackets) & `Queue` | Medium |
| `07-File-Handling` | Writing structured records with `BufferedWriter` and reading/parsing lines with `BufferedReader` | Easy → Medium |
