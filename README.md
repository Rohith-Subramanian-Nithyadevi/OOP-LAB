# Object-Oriented Programming lab

Java exercises for the Object-Oriented Programming course, from basic programs to packages, exceptions and file handling. The full write-up is in `CH.SC.U4CSE24141_JAVA_COMPLETE_REPORT.pdf`.

| Folder | Topic |
|---|---|
| `EX-1`, `EX-2` | StarUML models: ATM and library management |
| `EX-3` | Basics: factorial, Fibonacci, primes, palindromes, leap year and more |
| `EX-4` | Single inheritance |
| `EX-5` | Multilevel inheritance |
| `EX-6` | Hierarchical inheritance |
| `EX-7` | Hybrid inheritance |
| `Ex-8` | Constructors |
| `EX-9` | Constructor overloading |
| `EX-10` | Method overloading |
| `EX-11` | Method overriding |
| `EX-12` | Interfaces |
| `EX-13` | Abstract classes |
| `EX-14` | Encapsulation |
| `EX-15` | Built-in and user-defined packages |
| `EX-16` | Exception handling |
| `EX-17` | File handling |
| `RAPTOR TASKS` | Three RAPTOR flowcharts |

## Run a program

You need a JDK, version 17 or newer.

```bash
cd EX-3
javac Factorial.java
java Factorial
```

For the packages in `EX-15/User Defined Packages`, compile the whole folder and run the class by its package name:

```bash
javac -d out *.java
java -cp out <package>.<ClassName>
```

The `.mdj` files open in [StarUML](https://staruml.io) and the `.rap` files in [RAPTOR](https://raptor.martincarlisle.com).
