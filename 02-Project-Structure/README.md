# Maven Project Structure

Maven uses a standard folder structure so developers can easily understand and work with Java projects.

## 1. Main folders

```text
First_Project/
├── pom.xml
└── src/
    ├── main/
    │   └── java/
    │       └── ... Java application code
    └── test/
        └── java/
            └── ... Java test code
```

- `src/main/java`: Put your application Java classes here.
- `src/test/java`: Put your test classes here. These tests check whether your code works.
- `pom.xml`: Maven's project configuration file. We will study it in the next lesson.

## 2. What is the target folder?

After Maven builds your project, it creates a `target/` folder.

It can contain:
- `.class` files: compiled Java code.
- Test reports: results from tests.
- `.jar` file: the packaged application, when you run the package phase.

**Important:** You normally do not write your source code inside `target/`. Maven generates this folder.

## 3. What does clean do?

The Maven `clean` command deletes the old `target/` folder.

It does not delete your Java source code inside `src/`.

## 4. Try it in IntelliJ IDEA

1. Create or open a Maven project.
2. Open `src/main/java` and create a Java class.
3. Notice that `src/test/java` is where test classes belong.
4. Run Maven's `clean` command.
5. Run a build command such as `package` and look at the generated `target/` folder.

## Remember

- `src/main/java` = application code you write.
- `src/test/java` = tests you write.
- `target/` = build files Maven generates.
- `pom.xml` = Maven project configuration.

**Next:** [Understanding pom.xml](../03-pom-xml/README.md)
