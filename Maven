 MAVEN PRACTICAL
 --------------------------
**Topic:** Maven Installation, Configuration and Practical Goals

## 1. MAVEN INTRODUCTION

- Maven is a Build Automation Tool.
- It is mostly used for Java-based projects.
- Maven uses `pom.xml` as its main configuration file.
- POM stands for Project Object Model.
- Maven helps compile, test and package Java applications.
- Maven creates artifacts such as JAR and WAR.

## 2. EC2 INSTANCE SETUP

We used an AWS EC2 instance with Amazon Linux 2023.

### Install Git, Java and Maven

```bash
sudo dnf install git java-17-amazon-corretto-devel maven -y
```

### Install Java 21

Our sample project requires Java 21.

```bash
sudo dnf install java-21-amazon-corretto-devel -y
```

### Select Java version

```bash
sudo alternatives --config java
```

### Configure JAVA_HOME

```bash
export JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto.x86_64
export PATH=$JAVA_HOME/bin:$PATH
```

### Verify Java

```bash
java -version
javac -version
```

## 3. MAVEN VERSION UPGRADE

The project required Maven 3.9.0 or later because its Maven Enforcer Plugin required that version.

We upgraded Maven to 3.9.16.

```bash
cd /tmp

curl -fLO https://dlcdn.apache.org/maven/maven-3/3.9.16/binaries/apache-maven-3.9.16-bin.tar.gz

sudo tar -xzf apache-maven-3.9.16-bin.tar.gz -C /opt
```

### Configure Maven

```bash
export JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto.x86_64

export M2_HOME=/opt/apache-maven-3.9.16

export PATH=$M2_HOME/bin:$JAVA_HOME/bin:$PATH
```

### Verify Maven

```bash
mvn -version
```

**Note:** These export commands configure the current terminal session. They need a persistent shell configuration to survive a new login.

## 4. CLONE JAVA PROJECT

We used the Jenkins sample Maven project.

```bash
git clone https://github.com/jenkins-docs/simple-java-maven-app.git
```

Enter the project directory:

```bash
cd simple-java-maven-app
```

Check project files:

```bash
ls
```

Important files and folders:

- `pom.xml`
- `src/`
- `README.md`
- `LICENSE.txt`

## 5. UNDERSTANDING POM.XML

POM stands for Project Object Model.

It contains project information and build configuration.

Important elements:

| Element | Description |
|---|---|
| groupId | Identifies the project or organization |
| artifactId | Project/artifact name |
| version | Project version |
| packaging | Artifact type |
| dependencies | External libraries required by project |
| plugins | Tools used to perform Maven tasks |

Our project details:

```xml
<groupId>com.mycompany.app</groupId>
<artifactId>my-app</artifactId>
<packaging>jar</packaging>
<version>1.0-SNAPSHOT</version>
```

The project uses JUnit for testing.

The compiler plugin is configured for Java 21.

The JAR plugin creates the JAR artifact.

## 6. MAVEN GOALS – PRACTICAL

### A. mvn compile

**Purpose:** Compiles Java source code into `.class` files.

Command:

```bash
mvn compile
```

Important output:

```text
Compiling 1 source file with javac
to target/classes

BUILD SUCCESS
```

Generated file:

```text
target/classes/com/mycompany/app/App.class
```

Useful commands:

```bash
ls target
find target/classes -type f
```

### B. mvn test

**Purpose:** Executes test cases of the project.

Command:

```bash
mvn test
```

Our output:

```text
Running com.mycompany.app.AppTest

Tests run: 2
Failures: 0
Errors: 0
Skipped: 0

BUILD SUCCESS
```

Result: Both test cases passed.

### C. mvn package

**Purpose:** Packages compiled code into an artifact such as JAR or WAR.

Command:

```bash
mvn package
```

Generated artifact:

```text
target/my-app-1.0-SNAPSHOT.jar
```

Check generated files:

```bash
ls -lh target/
```

Check file type:

```bash
file target/my-app-1.0-SNAPSHOT.jar
```

Output:

```text
Zip archive data
```

JAR files use ZIP archive format.

### D. mvn install

**Purpose:** Installs the project artifact into the local Maven repository.

Command:

```bash
mvn install
```

Important output:

```text
Installing pom.xml to
/home/ec2-user/.m2/repository/com/mycompany/app/my-app/1.0-SNAPSHOT/my-app-1.0-SNAPSHOT.pom

Installing my-app-1.0-SNAPSHOT.jar to
/home/ec2-user/.m2/repository/com/mycompany/app/my-app/1.0-SNAPSHOT/my-app-1.0-SNAPSHOT.jar

BUILD SUCCESS
```

Local Maven repository:

```text
/home/ec2-user/.m2/repository/
```

Verify installed files:

```bash
ls -l ~/.m2/repository/com/mycompany/app/my-app/1.0-SNAPSHOT/
```

Important files:

- `my-app-1.0-SNAPSHOT.jar`
- `my-app-1.0-SNAPSHOT.pom`
- `maven-metadata-local.xml`
- `_remote.repositories`

**Important:** `mvn install` copies the artifact into the local Maven repository, not the Maven installation directory.

### E. mvn clean

**Purpose:** Deletes the previous build output directory.

Command:

```bash
mvn clean
```

Important output:

```text
Deleting /home/ec2-user/simple-java-maven-app/target

BUILD SUCCESS
```

Verify:

```bash
ls target
```

Output:

```text
No such file or directory
```

The `target/` folder is deleted.

It does not delete:

- `src/`
- `pom.xml`
- `.m2/repository/`

### F. mvn clean package

**Purpose:** Cleans previous build output and builds the project again.

Command:

```bash
mvn clean package
```

It performs:

1. Clean
2. Compile
3. Test
4. Package

Generated artifact:

```text
target/my-app-1.0-SNAPSHOT.jar
```

Result:

```text
BUILD SUCCESS
```

## 7. MAVEN COMMANDS SUMMARY

| Command | Purpose |
|---|---|
| `mvn -version` | Checks Maven version |
| `mvn compile` | Compiles source code |
| `mvn test` | Executes test cases |
| `mvn package` | Creates JAR/WAR artifact |
| `mvn install` | Installs artifact in local repository |
| `mvn clean` | Deletes target directory |
| `mvn clean package` | Cleans and builds project |

## 8. MAVEN BUILD FLOW

```text
Java Source Code
       |
       v
   mvn compile
       |
       v
   .class files
       |
       v
    mvn test
       |
       v
   Test Execution
       |
       v
  mvn package
       |
       v
   JAR Artifact
       |
       v
   mvn install
       |
       v
 Local Maven Repository
```

## 9. IMPORTANT MAVEN DIRECTORIES

| Directory | Purpose |
|---|---|
| `src/` | Source code |
| `target/classes/` | Compiled application classes |
| `target/test-classes/` | Compiled test classes |
| `target/surefire-reports/` | Test reports |
| `target/` | Build output |
| `~/.m2/repository/` | Local Maven repository |
| `/opt/apache-maven-3.9.16/` | Maven installation directory |

## 10. ERRORS AND TROUBLESHOOTING

### Error 1: tree command not found

```text
-bash: tree: command not found
```

Alternative commands:

```bash
ls
find target/classes -type f
```

### Error 2: Maven version compatibility

```text
maven-enforcer-plugin:3.8.0 requires Maven version 3.9.0
```

Solution: Upgrade Maven to a compatible version.

### Warning: Invalid cookie header

```text
Invalid cookie header
```

This warning came from repository cookie handling. It was not the cause of the Maven build failure.

## 11. INTERVIEW QUESTIONS

**Q1. What is Maven?**

Maven is a build automation tool mainly used for Java projects.

**Q2. What is POM.xml?**

POM.xml is the main configuration file of a Maven project.

**Q3. What is the use of mvn compile?**

It compiles Java source code into class files.

**Q4. What is the use of mvn test?**

It executes test cases.

**Q5. What is the use of mvn package?**

It creates an artifact such as JAR or WAR.

**Q6. What is the use of mvn install?**

It installs the artifact into the local Maven repository.

**Q7. What is the use of mvn clean?**

It deletes the target directory.

**Q8. What is a JAR file?**

JAR stands for Java Archive.

**Q9. What is the local Maven repository?**

It stores downloaded dependencies and locally installed artifacts.

**Q10. What is the difference between package and install?**

Package creates the artifact in target. Install also copies it into the local Maven repository.

