# Java Programming Practice

A collection of Java learning exercises and examples covering foundational and intermediate Java concepts. The repository is organized into topic-based packages under `src/`.

## Topics in the repository

- Object-oriented programming (`Oop`)
- Java collections (`CollectionsCode`)
- Exception handling (`ExcpetionHandling`)
- JDBC examples (`JdbcCode`)
- Multithreading (`MultiThreadingCode`)
- A starter `Main.java` class

## Project structure

```text
src/
├── Main.java
├── CollectionsCode/
├── ExcpetionHandling/
├── JdbcCode/
├── MultiThreadingCode/
└── Oop/
```

The repository also contains IntelliJ IDEA project metadata. Individual exercises are grouped by topic and may have their own entry points or setup requirements.

## Requirements

- JDK (Java Development Kit)
- IntelliJ IDEA or another Java IDE
- A JDBC-compatible database and driver only for the JDBC exercises

## Run the starter class

From the repository root, compile and run the starter class:

```bash
javac -d out src/Main.java
java -cp out Main
```

For other exercises, open the relevant source file in your IDE and run its class. JDBC examples may require a database, credentials, and a JDBC driver configured locally.

## Learning goals

Use these examples to practise Java syntax, object-oriented design, collections, exception handling, database connectivity, and concurrent programming. Some folders may contain independent exercises rather than one single application.

## Contributing

Add focused examples under the appropriate topic folder. Include a short comment or example input/output when it helps explain a concept.

---

This is a learning repository and is updated as Java practice continues.
