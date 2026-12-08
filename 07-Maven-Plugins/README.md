# 07 - Maven Plugins

## What is a Maven plugin?

A Maven **plugin** provides goals that perform build tasks.

Maven's lifecycle defines phases such as `compile` and `test`. Plugins provide much of the functionality that runs during those phases.

Examples:
- **Maven Compiler Plugin:** Compiles Java source code.
- **Maven Surefire Plugin:** Runs tests during the test phase.
- **Maven JAR Plugin:** Creates JAR packages for projects using JAR packaging.

## Phase versus goal

These terms are related, but not the same:

- **Phase:** A step in a Maven lifecycle, such as `compile`.
- **Goal:** A specific task provided by a plugin.

A lifecycle phase can have plugin goals bound to it. When you run a phase, Maven executes the goals bound to that phase.

## Run a plugin goal directly

A plugin goal can be run using this general pattern:

```bash
mvn plugin-prefix:goal
```

For example:

```bash
mvn compiler:compile
```

This asks the Maven Compiler Plugin to compile the project. In normal use, you will often run lifecycle phases such as `mvn compile` instead.

## Plugins and pom.xml

A project can configure plugins inside the `<build>` section of `pom.xml`.

For example, a project may configure the Compiler Plugin to select a Java release. Modern Maven projects commonly use the `maven.compiler.release` property for this purpose.

You do not need to configure every plugin manually. Maven's standard lifecycle already has default plugin bindings for common packaging types.

## Common mistakes

- Confusing a plugin with a dependency. A dependency is a library your application uses; a plugin performs Maven build tasks.
- Confusing a lifecycle phase with a plugin goal.
- Adding plugin configuration without a reason.
- Thinking you must manually configure every plugin.

## Key takeaway

Lifecycle phases organize the build. Plugins provide the tasks Maven executes during those phases.

**Priority: SHOULD** understand the purpose of plugins and recognize common examples. Detailed plugin configuration can come later.
