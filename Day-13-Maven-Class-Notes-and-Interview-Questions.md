# DAY – MAVEN
**Date: 05-09-2023**

## 1. What is Maven?

- Maven is a build tool.
- Its main file is `pom.xml`.
- POM stands for Project Object Model.
- XML stands for Extensible Markup Language.
- `pom.xml` contains the entire information about the project.
- It is used to create artifacts like WAR, JAR, and EAR.
- It is mostly used for Java-based projects.
- Initially released on 13 July 2004.
- Maven is written in Java.

## 2. Maven Main File – POM.xml

**POM.xml:** Project Object Model.

- It contains project information.
- It manages project dependencies.
- It contains build configuration.
- It helps Maven to build the project.

## 3. Java Build Process

```text
.java
  |
Compile
  |
.class
  |
.jar
  |
Package
  |
.war
```

### File Types

**RAW – `.java`**
- It is the source code file.

**`.class`**
- It contains compiled Java code.

**`.jar`**
- JAR means Java Archive.
- It contains a group of `.class` files.
- It is commonly used for backend applications.

**`.war`**
- WAR means Web Archive.
- It contains frontend and backend application files.
- Frontend: HTML, CSS, JavaScript.
- Backend: Java.

**`.ear`**
- EAR means Enterprise Archive.

**Libraries (libs)**
- Libraries are predefined packages used in code.

## 4. Artifacts

Artifacts are the final build products.

Types of artifacts:

| Artifact | Full Form |
|---|---|
| JAR | Java Archive |
| WAR | Web Archive |
| EAR | Enterprise Archive |

## 5. Maven Architecture

Maven follows a lifecycle and uses the `pom.xml` file to manage the project build.

## 6. Setup – Create EC2

### Install Required Tools

```bash
yum install git java-1.8.0-openjdk maven tree -y
```

### Clone the Project

```bash
git clone https://github.com/devopsbyraham/jenkins-java-project.git
```

### Go to Project Directory

```bash
cd jenkins-java-project/
```

## 7. Plugin

- A plugin is a small software component.
- It automates our work.
- With plugins, we can use tools without manually installing them in some environments.

## 8. Goal

- A goal is a command used to perform a task.
- Maven follows a lifecycle.

### Maven Commands

**1. Compile**

```bash
mvn compile
```
- Used to compile the source code.

**2. Test**

```bash
mvn test
```
- Used to test the code.

**3. Package**

```bash
mvn package
```
- Used to create an artifact in the project directory's `target` folder.

**4. Install**

```bash
mvn install
```
- Used to create and install the artifact in the local Maven repository (`.m2`).

**5. Clean Package**

```bash
mvn clean package
```
- Performs the clean phase and then builds and packages the project.

**6. Clean**

```bash
mvn clean
```
- Deletes the `target` directory.

## 9. Difference Between Maven and Ant

| Maven | Ant |
|---|---|
| Uses `pom.xml` | Uses `build.xml` |
| Follows a lifecycle | Does not have a predefined build lifecycle |
| Declarative | Procedural |
| Uses plugins | Uses tasks |
| No separate build scripts are required for standard lifecycle tasks | Build instructions are written in build files |

## 10. What If Build Fails?

Check these three things:

1. Check the Java version used by Maven.
2. Check `pom.xml`.
3. Check the source code.


## 12. Maven Interview Questions and Answers

**Q1. What is Maven?**

**Ans:** Maven is a build automation tool mainly used for Java projects.

**Q2. What is the main file of Maven?**

**Ans:** The main file is `pom.xml`.

**Q3. What is the full form of POM?**

**Ans:** Project Object Model.

**Q4. What is the full form of XML?**

**Ans:** Extensible Markup Language.

**Q5. What is the use of `pom.xml`?**

**Ans:** It contains project information and build configuration.

**Q6. What is an artifact?**

**Ans:** An artifact is the final build product, like JAR or WAR.

**Q7. What is JAR?**

**Ans:** JAR stands for Java Archive. It contains Java class files.

**Q8. What is WAR?**

**Ans:** WAR stands for Web Archive. It packages a web application.

**Q9. What is EAR?**

**Ans:** EAR stands for Enterprise Archive.

**Q10. What is a plugin?**

**Ans:** A plugin is a software component used to automate tasks.

**Q11. What is a Maven goal?**

**Ans:** A goal is a task performed by Maven.

**Q12. What is the use of `mvn compile`?**

**Ans:** It compiles the source code.

**Q13. What is the use of `mvn test`?**

**Ans:** It runs tests for the project.

**Q14. What is the use of `mvn package`?**

**Ans:** It creates the project artifact.

**Q15. What is the use of `mvn install`?**

**Ans:** It installs the artifact into the local Maven repository.

**Q16. What is the use of `mvn clean`?**

**Ans:** It deletes the `target` directory.

**Q17. What is the use of `mvn clean package`?**

**Ans:** It cleans the old build and creates a new package.

**Q18. Where does Maven install the artifact locally?**

**Ans:** In the local Maven repository, usually inside `.m2/repository`.

**Q19. What is the difference between Maven and Ant?**

**Ans:** Maven uses `pom.xml` and follows a build lifecycle. Ant uses `build.xml` and follows procedural instructions.

**Q20. What will you check if a Maven build fails?**

**Ans:** I will check the Java version, `pom.xml`, and source code.

