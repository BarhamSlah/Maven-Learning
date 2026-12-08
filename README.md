# Maven Learning

A beginner-friendly guide to **Apache Maven** for Java developers.

This repository explains Maven from the beginning, using simple English and practical Java examples. The goal is to understand how Maven helps organize, build, and manage real Java projects.

## What is Maven?

Apache Maven is a **build automation and project management tool**. It helps Java developers use a standard project structure, manage external libraries (dependencies), compile code, run tests, and package applications.

Maven does not replace Java. It manages the work around a Java project.

## Learning path

1. [Introduction to Maven](01-Introduction/README.md)
2. [Maven project structure](02-Project-Structure/README.md)
3. [Understanding pom.xml](03-pom-xml/README.md)
4. [Dependencies](04-Dependencies/README.md)
5. [Maven lifecycle](05-Maven-Lifecycle/README.md)
6. [Useful Maven commands](06-Maven-Commands/README.md)
7. [Maven plugins](07-Maven-Plugins/README.md)

## What you should know first

You do not need to be an advanced Java developer. It helps to know Java classes and packages, and how to compile and run a simple Java program.

## How to study

- Read the folders in order.
- Type the commands yourself in a terminal.
- Open the project in IntelliJ IDEA and inspect the Maven tool window.
- Focus on understanding why each file and command exists, not memorizing everything.

## Recommended environment

- A supported JDK.
- Apache Maven installed, or IntelliJ IDEA configured to use Maven.
- IntelliJ IDEA and Git.

Check your installation:

```bash
java -version
mvn -version
```

The `mvn` command works when Maven is installed and available on PATH. IntelliJ can also use its configured Maven installation.

## Scope

This repository focuses on the Maven knowledge needed before JDBC, PostgreSQL, and later Spring Boot. Advanced topics such as multi-module builds, custom plugin development, and publishing libraries are intentionally left for later.
