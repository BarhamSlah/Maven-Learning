# Maven – Introduction, Project Structure & Build Process

## 1. What is Maven?

**Apache Maven** is a tool that helps Java developers manage project dependencies and build their projects.

Maven can:
- Download and manage external libraries (dependencies).
- Compile Java code.
- Run automated tests.
- Package the application.

Maven uses the `pom.xml` file to manage project configuration and dependencies.

**Remember:** Maven helps build a Java project; it does not replace Java.

## 2. Maven Project Structure

Maven uses a standard folder structure so developers and tools can understand a project easily.

```text
my-app/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/       → Application Java code
│   │   └── resources/  → Application resource files
│   └── test/
│       ├── java/       → Test code
│       └── resources/  → Files used by tests
└── target/             → Generated build results
```

- `pom.xml` → Maven project configuration.
- `src/main/java` → Where we write the application.
- `src/test/java` → Where we write tests.
- `target/` → Where Maven stores generated files. Maven creates it when needed.

**Example:** In a banking project, `Account.java` belongs in `src/main/java`, while `AccountTest.java` belongs in `src/test/java`.

## 3. Java Compilation

Java code follows this process:

```text
.java source code → Java compiler → .class bytecode → JVM → Program runs
```

- `.java` → The source code we write.
- Java compiler (`javac`) → Converts source code into bytecode.
- `.class` → The compiled bytecode.
- JVM → Executes the bytecode.

**Why bytecode?** The same Java bytecode can run on different operating systems when a compatible JVM is available.

**Important:** `compile` creates bytecode; it does not run your application.

## 4. Maven Build Commands

| Command | What it does |
|---|---|
| `clean` | Deletes the previous `target/` folder and its generated files. |
| `compile` | Compiles application code from `src/main/java`. |
| `test` | Compiles test code and runs the tests you have written. |
| `package` | Packages the application into a JAR file (when the project is configured for JAR packaging). |

### Important points

- `clean` does not delete your source code in `src/`.
- You write the test cases; Maven runs them and reports whether they pass or fail.
- Tests do not prove that a program has no bugs; they check the behavior covered by your tests.
- `mvn package` runs the earlier required build phases too, including compilation and tests, unless tests are skipped or the build is otherwise configured differently.

## 5. What is inside `target/`?

The contents depend on which build steps have run. For example:

```text
target/
├── classes/          → Compiled application classes
├── test-classes/     → Compiled test classes
├── surefire-reports/ → Test reports (when Surefire runs)
└── my-app-1.0.jar    → Packaged JAR (after package)
```

## 6. What is a JAR?

**JAR** means **Java Archive**. Think of it as a container that can hold:

It can contain:
- .class files → Compiled Java code.
- Resources → Images, configuration files, etc.
- META-INF/ → Information about the JAR file.

**Benefit:** A JAR puts many project files into one file, making the application or library easier to distribute.

**Note:** Not every JAR can be started by double-clicking or with `java -jar`. To run it that way, it needs an appropriate main-class entry and any required dependencies must be available.

## 7. The Build Process

```text
Write Java code and tests
          ↓
clean   → Remove old build output
          ↓
compile → Create application .class files
          ↓
test    → Run your written tests
          ↓
package → Create the JAR
```

You can run the full sequence with:

```bash
mvn clean package
```

## Quick Revision

- **Maven** → Manages dependencies and the build process.
- **pom.xml** → Maven configuration.
- **src/main/java** → Application code.
- **src/test/java** → Test code.
- **target/** → Generated build output.
- **.java** → Source code.
- **.class** → Bytecode executed by the JVM.
- **clean** → Removes old build output.
- **compile** → Compiles application code.
- **test** → Runs the tests you wrote.
- **package** → Creates the JAR.

**Main idea:** You write the Java code and tests. Maven builds the project, the compiler creates bytecode, and the JVM executes that bytecode.
