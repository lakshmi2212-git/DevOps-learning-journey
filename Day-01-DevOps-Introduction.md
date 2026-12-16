# DAY 01 – DEVOPS INTRODUCTION

# 1. What is DevOps?

**Ans:**

DevOps is a combination of two words:

- **Dev** – Development
- **Ops** – Operations

DevOps is a set of practices, processes, and tools that combines software development and IT operations.

It helps development and operations teams work together throughout the software development process.

The main goal of DevOps is to develop, test, and deliver software faster, with better quality and reliability.

### Main Goals of DevOps

1. Faster software delivery.
2. Better collaboration between teams.
3. Automation of manual tasks.
4. Continuous Integration and Continuous Delivery.
5. Improved software quality.
6. Faster problem detection and resolution.
7. Continuous monitoring and improvement.

### Simple Example

Suppose a company develops an online shopping application.

- Developers write the application code.
- The operations team manages the servers and infrastructure.
- Both teams work together to build, test, deploy, and maintain the application.

This collaboration is called DevOps.

---

# 2. Why Do We Need DevOps?

**Ans:**

DevOps is needed to improve collaboration between development and operations teams and to deliver software quickly and reliably.

### Problems Before DevOps

Before DevOps, development and operations teams often worked separately.

Some common problems were:

1. Lack of communication between teams.
2. Slow software releases.
3. Manual deployment processes.
4. More chances of human errors.
5. Difficulties in identifying and fixing problems.
6. Delays between development and deployment.
7. Difficulties in maintaining application stability.

### How DevOps Solves These Problems

1. **Better Collaboration:** Development and operations teams work together.
2. **Automation:** Repetitive tasks can be automated.
3. **Faster Delivery:** Software can be released more frequently.
4. **Continuous Testing:** Errors can be identified earlier.
5. **Monitoring:** Application performance can be monitored continuously.
6. **Reliability:** Automated processes help make releases more consistent.
7. **Faster Recovery:** Teams can identify and resolve issues more quickly.

### Benefits of DevOps

- Faster development and deployment.
- Improved software quality.
- Better communication.
- Reduced manual work.
- Continuous feedback.
- Improved customer satisfaction.
- More reliable applications.

---

# 3. Two Main Teams in DevOps

DevOps brings two major teams together:

1. Development Team
2. Operations Team

## 3.1 Development Team

The Development Team is responsible for developing the software application.

The main stages are:

### 1. Plan

Planning is the first stage of software development.

In this stage:

- Understand customer requirements.
- Identify project goals.
- Decide application features.
- Prepare the development plan.
- Divide tasks among team members.

**Example:** Planning the features of an online shopping application.

### 2. Code

In this stage, developers write the source code using programming languages.

Examples:

- Python
- Java
- JavaScript
- PHP

The developers use version control tools such as Git to manage code changes.

### 3. Build

In this stage, source code is converted into a usable application package or executable format.

Build tools help automate this process.

Examples:

- Maven
- Gradle

### 4. Test

In this stage, the application is tested to identify bugs and errors.

The purpose is to check whether the application works as expected.

Common types of testing include:

- Unit Testing
- Integration Testing
- System Testing
- Acceptance Testing

## 3.2 Operations Team

The Operations Team is responsible for deploying, running, maintaining, and monitoring applications.

The main stages are:

### 1. Deploy

Deployment means releasing an application into an environment where users can access it.

Examples of environments:

- Development
- Testing
- Staging
- Production

### 2. Operate

Operation means running and maintaining the application after deployment.

Responsibilities include:

- Managing servers.
- Managing infrastructure.
- Maintaining application availability.
- Handling operational issues.
- Managing system resources.

### 3. Monitoring

Monitoring means continuously observing application and infrastructure performance.

It helps identify problems and understand system health.

Examples of monitoring information:

- CPU usage.
- Memory usage.
- Disk usage.
- Network traffic.
- Application availability.
- Error rates.

Common monitoring tools include Nagios and Prometheus.

---

# 4. What is SDLC?

**Ans:**

SDLC stands for **Software Development Life Cycle**.

SDLC is a structured process used to develop high-quality software through a series of planned stages.

It explains how software is planned, developed, tested, deployed, and maintained.

### Objectives of SDLC

1. Develop high-quality software.
2. Complete projects within the planned time.
3. Control development costs.
4. Understand customer requirements.
5. Reduce development risks.
6. Make software development organized.

## 4.1 Stages of SDLC

### 1. Requirement Analysis

In this stage, the team collects and analyzes customer requirements.

Activities:

- Understand customer needs.
- Identify project requirements.
- Study technical requirements.
- Identify project limitations.

**Output:** Requirement Specification Document.

### 2. Planning

In this stage, the team prepares a plan for developing the software.

Activities:

- Estimate project cost.
- Estimate project time.
- Identify resources.
- Assign responsibilities.
- Identify possible risks.

### 3. Design

In this stage, the software architecture and system design are prepared.

Activities:

- Design system architecture.
- Prepare database design.
- Design user interfaces.
- Define application components.
- Decide how components communicate.

**Output:** Software Design Document.

### 4. Development / Coding

In this stage, developers write the actual source code.

Activities:

- Write application code.
- Follow coding standards.
- Use version control.
- Review code changes.

### 5. Testing

In this stage, the software is tested to identify defects.

Activities:

- Perform different types of testing.
- Identify bugs.
- Report defects.
- Verify fixes.
- Check whether requirements are satisfied.

### 6. Deployment

In this stage, the completed application is released into the required environment.

Activities:

- Prepare the deployment environment.
- Release the application.
- Configure required services.
- Make the application available to users.

### 7. Maintenance

After deployment, the application must be maintained.

Activities:

- Fix bugs.
- Improve performance.
- Apply updates.
- Add new features.
- Monitor application health.
- Resolve production issues.

### SDLC Flow

Requirement Analysis → Planning → Design → Development → Testing → Deployment → Maintenance

---

# 5. What is the DevOps Life Cycle?

**Ans:**

The DevOps Life Cycle is a continuous process that combines development and operations activities to deliver software faster and more reliably.

It encourages collaboration, automation, continuous feedback, and improvement.

## Stages of DevOps Life Cycle

### 1. Plan

Teams plan project requirements, features, and tasks.

### 2. Code

Developers write and manage application source code.

Git is commonly used for version control.

### 3. Build

Source code is converted into a build or application package.

Tools such as Maven and Gradle can automate the build process.

### 4. Test

Automated and manual tests are performed to check application quality.

### 5. Release

The tested application version is prepared for release.

### 6. Deploy

The application is deployed into the required environment.

### 7. Operate

The application and infrastructure are managed to keep services running.

### 8. Monitor

Application performance, infrastructure, and user experience are monitored.

The feedback collected during monitoring helps teams plan improvements.

### DevOps Life Cycle Flow

Plan → Code → Build → Test → Release → Deploy → Operate → Monitor → Continuous Feedback

**Important:** DevOps is a continuous cycle. After monitoring, feedback is used to improve the next development cycle.

---

# 6. Before DevOps – Waterfall Methodology

**Ans:**

The Waterfall Model is a traditional software development methodology.

In this model, software development is divided into sequential phases. Each phase is generally completed before the next phase begins.

It follows a step-by-step approach.

## Stages of Waterfall Model

1. Requirement Analysis
2. System Design
3. Implementation
4. Testing
5. Deployment
6. Maintenance

### Explanation of Each Stage

**1. Requirement Analysis:** Collect and document customer requirements.

**2. System Design:** Prepare the architecture and design of the application.

**3. Implementation:** Developers write the application code.

**4. Testing:** Test the application and identify defects.

**5. Deployment:** Release the application to users.

**6. Maintenance:** Fix issues and maintain the application after release.

### Advantages of Waterfall Model

- Simple and easy to understand.
- Clearly defined stages.
- Easy to manage when requirements are stable.
- Documentation is maintained throughout the process.

### Disadvantages of Waterfall Model

- Changes can be difficult after a phase is completed.
- Working software may be delivered late.
- Testing generally happens after implementation.
- Customer feedback may come late.
- It is less flexible when requirements change frequently.

---

# 7. What is Agile Methodology?

**Ans:**

Agile is an iterative and incremental software development methodology.

In Agile, the project is divided into small development cycles called iterations or sprints.

Teams develop, test, review, and improve software continuously.

Agile encourages:

- Team collaboration.
- Customer feedback.
- Continuous improvement.
- Frequent software delivery.
- Flexibility to changing requirements.

## How Agile Works

### 1. Requirement Collection

The team understands customer requirements and identifies the work to be completed.

### 2. Sprint Planning

The team selects tasks for the upcoming sprint.

### 3. Development

Developers work on the selected features.

### 4. Testing

The developed features are tested.

### 5. Sprint Review

The team demonstrates completed work and collects feedback.

### 6. Retrospective

The team discusses what went well and what needs improvement.

### 7. Next Sprint

The team uses feedback to plan the next development cycle.

### Advantages of Agile

- Flexible to changing requirements.
- Frequent delivery of working software.
- Continuous customer feedback.
- Better team collaboration.
- Problems can be identified earlier.
- Continuous improvement.

### Disadvantages of Agile

- Requires regular communication.
- Frequent changes can affect planning.
- Project cost and timeline can be harder to predict.
- Requires active customer and team involvement.

---

# 8. Difference Between Waterfall and Agile

**Ans:**

| Waterfall | Agile |
|---|---|
| Sequential development approach. | Iterative and incremental approach. |
| Work is divided into fixed phases. | Work is divided into small iterations or sprints. |
| Requirements are generally defined early. | Requirements can evolve during development. |
| Changes can be difficult after a phase is completed. | Changes can be included during development. |
| Testing generally follows the development phase. | Testing happens frequently throughout development. |
| Customer feedback may come later. | Customer feedback is collected regularly. |
| Delivery is generally at the end. | Working software can be delivered frequently. |
| Suitable for projects with stable requirements. | Useful for projects with changing requirements. |

### Simple Example

**Waterfall:** A team plans and completes all major development phases before delivering the application.

**Agile:** A team develops a few features, tests them, collects feedback, and then works on the next set of features.

---

# 9. History of DevOps

**Ans:**

DevOps developed as an approach to improve collaboration between software development and IT operations.

To understand DevOps history, it is useful to understand how software development and operations practices evolved.

## 9.1 Traditional Software Development

In earlier software development practices:

- Development and operations teams often worked separately.
- Developers focused mainly on writing application code.
- Operations teams focused on servers and infrastructure.
- Communication gaps could create deployment problems.
- Software releases could take a long time.

## 9.2 Agile Movement

Agile became an important approach to software development.

It focused on:

- Iterative development.
- Frequent feedback.
- Collaboration.
- Delivering working software in smaller increments.

However, development and operations coordination was still a challenge in many organizations.

## 9.3 Need for Better Collaboration

Organizations needed a better way to connect development and operations.

They wanted to:

- Release software faster.
- Reduce deployment problems.
- Automate repetitive tasks.
- Improve collaboration.
- Maintain reliable applications.

## 9.4 Beginning of the DevOps Movement

The term DevOps became widely associated with the movement that emerged around 2009.

Patrick Debois organized the first DevOpsDays event in Ghent, Belgium, in 2009.

The DevOps movement encouraged development and operations teams to collaborate and share responsibility for software delivery.

## 9.5 Growth of DevOps

DevOps practices grew with the adoption of:

- Cloud Computing.
- Infrastructure Automation.
- Configuration Management.
- Continuous Integration.
- Continuous Delivery.
- Containerization.
- Monitoring and Observability.

## 9.6 Modern DevOps

Today, DevOps practices are used to improve the complete software delivery process.

Modern DevOps commonly includes:

- CI/CD pipelines.
- Cloud platforms.
- Infrastructure as Code.
- Containers.
- Container orchestration.
- Automated testing.
- Monitoring.
- Security integration.

**Important:** DevOps is not just a tool or a technology. It is a combination of culture, practices, processes, and tools.

---

## DevOps Tools Summary

| Tool | Main Purpose |
|---|---|
| Git | Version Control |
| GitHub | Code Hosting and Collaboration |
| Maven | Build Automation |
| Gradle | Build Automation |
| Jenkins | CI/CD Automation |
| Ansible | Configuration Management |
| Docker | Containerization |
| Kubernetes | Container Orchestration |
| Nagios | Monitoring |
| Terraform | Infrastructure as Code |
| Nexus | Artifact Repository |
| Sonar| Code Quality Analysis |
## AWS Services

1. **EC2** – Virtual servers in AWS.
2. **S3** – Object storage service.
3. **VPC** – Creates a private virtual network.
4. **IAM** – Manages users and permissions.
5. **RDS** – Managed relational database service.
6. **CI/CD** – Automates build, test, and deployment.
7. **SNS** – Sends notifications.
8. **SQS** – Message queuing service.
9. **EBS** – Block storage for EC2.
10. **Elastic Load Balancer** – Distributes incoming traffic.
11. **Auto Scaling Group** – Automatically adjusts EC2 instances.
---

# 11. Final Summary – Day 01

Today I learned:

1. What is DevOps?
2. Why do we need DevOps?
3. Development and Operations teams.
4. Development stages: Plan, Code, Build, Test.
5. Operations stages: Deploy, Operate, Monitoring.
6. Software Development Life Cycle (SDLC).
7. DevOps Life Cycle.
8. Waterfall Methodology.
9. Agile Methodology.
10. Difference between Waterfall and Agile.
11. History of DevOps.
12. Tools used in DevOps.

**End of Day 01 – DevOps Introduction**
