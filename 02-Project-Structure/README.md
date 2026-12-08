# 02 - Maven Project Structure

## Why does structure matter?

Maven uses a standard folder layout. When developers follow the same structure, other developers and tools can understand the project more easily.

A basic Maven project looks like this:

```text
my-app/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/
    │   │   └── com/example/App.java
    │   └── resources/
    └── test/
        ├── java/
        └── resources/
```

## What do these folders mean?

- `pom.xml`: Main Maven project configuration.
- `src/main/java`: Application Java source code.
- `src/main/resources`: Application resources, such as configuration files.
- `src/test/java`: Java test code.
- `src/test/resources`: Files needed by tests.
- `target/`: Generated build output, such as compiled classes, reports, and JAR files. Maven creates this folder when needed.

## Example: a banking application

```text
bank-app/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/
    │   │   └── com/bank/Account.java
    │   └── resources/
    │       └── application.properties
    └── test/
        └── java/
            └── com/bank/AccountTest.java
```

- `Account.java` is part of the application.
- `AccountTest.java` contains tests.
- `application.properties` is a resource file, not a Java class.

## Where do packages fit?

The package declaration:

```java
package com.bank.account;
```

normally belongs in:

```text
src/main/java/com/bank/account/
```

## Common mistakes

- Putting application source files inside `target/`.
- Putting test classes under `src/main/java`.
- Confusing `src/main/resources` with the Java source folder.
- Thinking you must create `target/` yourself.

## Key takeaway

Remember:
- `src/main` = application code and resources.
- `src/test` = test code and test resources.

**Priority: MUST** recognize this structure in every Maven project.
