# JAVA-OOP-CSE-331

Java Object-Oriented Programming (OOP) coursework repository for **CSE-331**.  
This project is organized as lab tasks and practice sets that cover core Java and OOP concepts progressively.

## Overview

This repository contains:

- Concept-focused Java programs (mostly one task per file)
- Lab submissions grouped by topic/folder
- Practice programs for fundamentals (arrays, loops, input/output)
- OOP-heavy tasks on inheritance, abstraction, interfaces, collections, and exception handling

> This is an educational repository. There is **no single build system** (no Maven/Gradle project setup).

## Topics Covered

- Java basics (variables, conditionals, loops, methods)
- Arrays (1D/2D), input handling with `Scanner`
- Inheritance and polymorphism
- Abstract classes and interfaces
- Constructor chaining with `super()`
- Composition and aggregation
- Java Collections (`Stack`, `Vector`)
- Checked and unchecked exception handling

## Repository Structure

```text
JAVA-OOP-CSE-331/
├── Lab-02/             # Inheritance and polymorphism exercises
├── lab task 03/        # Abstract classes and interfaces
├── Lab Task -02/       # Constructor chaining and OOP tasks
├── Final Lab 01/       # Aggregation/composition and interface tasks
├── Lab report/         # Multi-interface and class design exercises
├── Java Lab 9/         # Collections (Stack/Vector) tasks
├── Exception handling/ # Checked/unchecked exception examples
├── Self Practice /     # Fundamentals and array-focused practice
├── Theory Assignment/  # Theory-to-code assignment(s)
├── LAB MID/            # Mid-related placeholders / uppercase .JAVA files
├── Project/            # Project material (includes presentation file)
├── LICENSE
└── README.md
```

## Getting Started (Plain `javac` / `java`)

### Prerequisites

- JDK 8+ (or newer)
- Terminal/Command Prompt

Check Java installation:

```bash
javac -version
java -version
```

### Compile and Run a Single File

From repository root:

```bash
# Example without spaces in path
javac Lab-02/Q1.java
java -cp Lab-02 Mehedi
```

### Compile/Run Files in Directories with Spaces

Use quotes around file and classpath:

```bash
javac "Java Lab 9/Stack Q2.java"
java -cp "Java Lab 9" Main
```

## Suggested Learning Path (Open Course Style)

1. **Start with fundamentals**
   - `Self Practice /` (P1–P22)
2. **Move to inheritance basics**
   - `Lab-02/`
3. **Study abstraction + interfaces**
   - `lab task 03/`
4. **Practice deeper OOP design**
   - `Lab Task -02/`, `Final Lab 01/`, `Lab report/`
5. **Learn collections and exceptions**
   - `Java Lab 9/`, `Exception handling/`

## Notes and Caveats

- Many folder/file names contain spaces, so quote paths in commands.
- Some files use uppercase extension (`.JAVA`) in `LAB MID/`; these are not standard naming and may require renaming to `.java` for normal workflows.
- Some files intentionally contain multiple classes for lab-style demonstration.
- Not every source file includes a runnable `main` method.

## Example Commands by Topic

```bash
# Inheritance example
javac Lab-02/Q1.java
java -cp Lab-02 Mehedi

# Abstract class example
javac "lab task 03/q1.java"
java -cp "lab task 03" HelloWorld

# Collections example
javac "Java Lab 9/Stack Q2.java"
java -cp "Java Lab 9" Main

# Exception handling example
javac "Exception handling/Checked.java"
# Note: this file declares class Main
java -cp "Exception handling" Main
```

## For Students / Contributors

- Keep tasks in their relevant lab folder.
- Prefer clear class names and one public class per file.
- If renaming files/classes, keep consistency between file name and public class name.
- Do not remove original task statements from source files unless required.

## License

This repository is distributed under the terms of the [LICENSE](LICENSE) file.
