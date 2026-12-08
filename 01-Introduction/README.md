# 01 - Introduction to Maven

## What is Maven?

**Apache Maven** is a build automation and project management tool commonly used with Java.

A Java project needs more than source code. It may need external libraries, compilation, tests, and packaging. Maven helps manage these tasks consistently.

Think of Maven as a project assistant: you describe your project and its dependencies, then Maven performs the requested build steps.

## Why do Java developers use Maven?

Imagine a banking application that connects to PostgreSQL. The project needs a PostgreSQL JDBC driver.

Without a dependency manager, you might download the JAR manually, add it to the project, and repeat this when the library changes.

With Maven, you declare the library in `pom.xml`. Maven downloads it from a configured repository and makes it available to your project.

Maven also helps you:
- Use a standard folder structure.
- Keep dependency versions in one place.
- Compile the project consistently.
- Run automated tests.
- Package the application.

## What Maven does and does not do

| Maven does | Maven does not |
|---|---|
| Manage project dependencies | Replace Java |
| Compile Java source code | Teach Java syntax |
| Run configured tests | Guarantee that code is correct |
| Package build output | Replace your IDE |
| Coordinate build plugins | Replace your database |

## Important terms

- **Build:** Preparing a project, for example compiling and packaging it.
- **Dependency:** An external library your project needs.
- **Repository:** A place where Maven can find dependencies and plugins.
- **Plugin:** A component that provides a Maven task.
- **Artifact:** A build output, such as a JAR file.

## Maven and IntelliJ IDEA

IntelliJ IDEA can create and open Maven projects. It can download dependencies and run lifecycle tasks. Learning the terminal commands helps you understand what the IDE is doing.

## Key takeaway

Maven manages the build of a Java project and its external libraries. It does not replace Java; it makes Java projects easier to build and maintain.

**Priority: MUST** understand this before learning Maven configuration.
