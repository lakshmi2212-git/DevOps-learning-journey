# JENKINS

Jenkins is a CI/CD tool.

**CI – Continuous Integration**
- Continuous Build + Continuous Test.
- Old code with new code.
- Before CI, time was wasted because everything was manual.
- After CI, everything is automated.

**CD – Continuous Delivery**
- Deployment manually to Production Environment.

**CD – Continuous Deployment**
- Deployment automatically to Production Environment.

## PIPELINE

Step-by-step execution of a particular process.

Series of events interconnected with each other.

```text
CODE --> BUILD --> TEST --> DEPLOY
```

## ENVIRONMENTS

DEV : Developers  
QA  : Testers  
UAT : Client  

The above environments are called Pre-Prod or Non-Prod.

PROD : Users

PROD Environment is also called Live Environment.

## JENKINS

- It is a free and open-source tool.
- It is platform independent.
- It is built on Java.
- Original name was Hudson.
- It consists of lots of plugins.
- Default port number for Jenkins is 8080.

# PRACTICAL – JENKINS SETUP

## STEP 1: INSTALLING GIT, JAVA AND MAVEN

**Install Git**

```bash
sudo yum install git -y
git --version
```

**Install Java 17**

```bash
sudo dnf install java-17-amazon-corretto-devel -y
java -version
```

**Install Maven**

```bash
sudo dnf install maven -y
mvn -version
```

## STEP 2: GETTING THE JENKINS REPOSITORY

```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
```

Import Jenkins GPG key:

```bash
sudo rpm --import https://pkg.jenkins.io/rpm-stable/jenkins.io-2026.key
```

## STEP 3: INSTALLING JAVA 21 AND JENKINS

**Install Java 21**

```bash
sudo dnf install java-21-amazon-corretto-devel -y
```

**Select default Java version**

```bash
sudo alternatives --config java
```

**Check Java version**

```bash
java -version
```

**Install Jenkins**

```bash
sudo dnf install jenkins -y
```

## STEP 4: STARTING JENKINS

```bash
sudo systemctl start jenkins
```

Check Jenkins status:

```bash
sudo systemctl status jenkins
```

## STEP 5: ACCESSING JENKINS

Copy EC2 Public IP and open in browser:

```text
http://PUBLIC-IP:8080
```

Get initial admin password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

- Unlock Jenkins.
- Install Suggested Plugins.
- Create Admin User.
- Login to Jenkins Dashboard.

## STEP 6: DISK SPACE CHECK

```bash
df -h
```

Used to check available disk space.

Jenkins Built-In Node was offline because of the temporary space monitoring threshold.

Changed Free Temp Space Threshold to 400 MiB in Jenkins Node Configuration.

## STEP 7: INTEGRATION OF GIT AND MAVEN WITH JENKINS

1. New Item
2. Name: NETFLIX-JOB
3. Select Freestyle Project
4. Click OK.

**Source Code Management**

Select Git.

Initially used repository:

```text
https://github.com/devopsbyraham/jenkins-java-project.git
```

Branch:

```text
*/master
```

**Build Steps**

Add Build Step --> Execute Shell

```bash
mvn clean package
```

Click Save.

## STEP 8: BUILD EXECUTION

Click Build Now.

Check Console Output to understand build results.

**First Build Error:**

```text
Source option 5 is no longer supported.
Target option 5 is no longer supported.
```

Updated Java compiler properties in pom.xml:

```xml
<properties>
    <docker.image.prefix>kammana</docker.image.prefix>
    <maven.compiler.source>1.8</maven.compiler.source>
    <maven.compiler.target>1.8</maven.compiler.target>
</properties>
```

## STEP 9: GITHUB FORK AND JENKINS INTEGRATION

Forked repository:

```text
https://github.com/lakshmi2212-git/jenkins-java-project.git
```

Updated pom.xml in the fork's master branch and committed the changes.

Changed Jenkins Repository URL to:

```text
https://github.com/lakshmi2212-git/jenkins-java-project.git
```

## STEP 10: SECOND BUILD

Executed:

```bash
mvn clean package
```

New error:

```text
maven-war-plugin:2.2
Cannot access defaults field of Properties
API incompatibility
```

This is a Maven WAR Plugin compatibility issue.

**NEXT PRACTICAL:**

Fix Maven WAR Plugin compatibility and generate the WAR package successfully.

## STEP 11: USEFUL COMMANDS

Check command history:

```bash
history
```

Disconnect from EC2 SSH:

```bash
exit
```

Note: exit disconnects SSH only. It does not stop the EC2 instance.
