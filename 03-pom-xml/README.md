# 03 - Understanding pom.xml

## What is pom.xml?

`pom.xml` means **Project Object Model**. It is the main configuration file of a Maven project.

It tells Maven important information, such as the project's identity, Java compiler settings, external libraries, and build plugins.

## A small example

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>bank-app</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>
</project>
```

Java 17 is only an example. Choose a release supported by your installed JDK and project.

## Important elements

- **modelVersion:** Identifies the POM model version. It is not your Java version.
- **groupId:** Identifies the organization or group, often using reverse-domain style such as `com.example`.
- **artifactId:** The project or artifact name, such as `bank-app`.
- **version:** Your project's version. `SNAPSHOT` commonly indicates a development version that may still change.
- **properties:** Reusable configuration values, such as the Java release and text encoding.

Together, `groupId`, `artifactId`, and `version` identify a Maven artifact.

## Why is pom.xml important?

Imagine your project uses a PostgreSQL driver and a testing library. You declare them in `pom.xml`, and Maven resolves them instead of requiring you to manage JAR files manually.

## Common mistakes

- Thinking `modelVersion` means the Java version.
- Confusing the project's `version` with the Java version.
- Writing invalid XML, such as forgetting a closing tag.
- Adding a dependency outside `<dependencies>`.
- Selecting a Java release unsupported by the installed JDK.

## Key takeaway

`pom.xml` is the configuration center of a Maven project. Learn its project coordinates, properties, dependencies, and build configuration.

**Priority: MUST** understand the basic structure before adding dependencies.
