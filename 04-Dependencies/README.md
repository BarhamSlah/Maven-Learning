# 04 - Dependencies

## What is a dependency?

A **dependency** is an external library that your project needs.

For example, a Java application that connects to PostgreSQL needs a PostgreSQL JDBC driver. Maven can manage this library for you.

## How Maven manages dependencies

You declare a dependency in `pom.xml`. Maven resolves it from repositories configured for your project.

Maven normally stores downloaded artifacts in a local repository on your computer, so it does not need to download the same version every time.

## Example: PostgreSQL JDBC driver

The version below is an example. For a real project, choose a current version appropriate for your environment.

```xml
<dependencies>
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <version>42.7.7</version>
    </dependency>
</dependencies>
```

Place this inside the top-level `<project>` element. The three important values are:
- `groupId`: Publisher or group.
- `artifactId`: Library name.
- `version`: Version Maven should use.

## What happens after you add it?

1. Save `pom.xml`.
2. IntelliJ may ask you to load or sync Maven changes. Accept it.
3. Maven resolves the dependency and downloads it if needed.
4. Your Java code can import classes provided by the library.

## Dependency versus JAR

A JAR is a Java archive file. A dependency is a library your project relies on.

Maven often downloads a dependency as a JAR, but it also manages its coordinates, versions, and transitive dependencies.

A **transitive dependency** is another library required by a dependency you declared.

## Dependency scopes: first look

A scope tells Maven when a dependency is needed.

- `compile` (default): Needed to compile and generally available at runtime.
- `test`: Needed for compiling and running tests, not the normal application runtime.
- `provided`: Needed to compile, but expected to be provided by the runtime environment.

Understand the purpose of scopes first; you do not need to memorize every scope immediately.

## Common mistakes

- Forgetting the dependency version.
- Putting `<dependency>` outside `<dependencies>`.
- Using the wrong groupId or artifactId.
- Adding a dependency but not reloading Maven in the IDE.
- Adding libraries the project does not need.

## Key takeaway

You declare libraries in `pom.xml`; Maven resolves and manages them.

**Priority: MUST** know how to add and recognize a dependency.
