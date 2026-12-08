# 06 - Useful Maven Commands

Run Maven commands from the directory that contains the project's `pom.xml`.

## Check Java and Maven

```bash
java -version
mvn -version
```

If `mvn` is not recognized, Maven may not be installed or its `bin` directory may not be on PATH. IntelliJ IDEA can also use its configured Maven installation.

## Common commands

### Compile

```bash
mvn compile
```

Compiles the main source code.

### Test

```bash
mvn test
```

Runs the test phase, including earlier required phases.

### Package

```bash
mvn package
```

Builds the project package, such as a JAR, after the earlier required phases.

### Clean

```bash
mvn clean
```

Removes generated build output, normally the `target/` directory.

### Clean and package

```bash
mvn clean package
```

Cleans old output and creates a fresh package.

### Install

```bash
mvn install
```

Builds the project and places its artifact in your local Maven repository, where other local Maven projects can use it.

## Where is the JAR file?

After a successful package build, look inside `target/`. The exact JAR name depends on the project's artifactId, version, and packaging configuration.

## IntelliJ IDEA

1. Open the Maven project.
2. Find the Maven tool window.
3. Expand **Lifecycle**.
4. Double-click a phase such as `compile`, `test`, or `package`.

The terminal commands are useful because they also work outside IntelliJ.

## A sensible everyday sequence

During development, you may run:

```bash
mvn test
```

When you want to create a package:

```bash
mvn clean package
```

You do not need to run every command after every small change. Choose the command that matches what you want to check or build.

## Common mistakes

- Running a command from the wrong directory.
- Assuming `mvn package` runs every possible quality check. It runs configured phases and goals up to package.
- Expecting `mvn clean` to delete source code.
- Ignoring test failures and assuming a package was created successfully.

## Key takeaway

Start with `mvn compile`, `mvn test`, `mvn package`, `mvn clean`, and `mvn install`.

**Priority: MUST** be comfortable running these commands.
