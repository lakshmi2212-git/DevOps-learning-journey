# Day 02 – Software Architecture

## 1. What is Software Architecture?

Software Architecture describes the structure and design of a software application. It explains how different components, layers, and servers are organized and how they communicate with each other.

**In simple words:**

Software Architecture is the structure of an application that explains how its different parts work together.

### Why Do We Need Software Architecture?

1. To organize application components.
2. To make applications easier to develop.
3. To improve application performance.
4. To manage data properly.
5. To improve security.
6. To make applications scalable.
7. To make maintenance easier.

---

## 2. What is a Tier?

- Tier means a layer or level of an application.
- Each tier performs a particular responsibility.
- Different tiers communicate with each other.
- An application can have one or more tiers.

**Important:** In the class notes, Tier is explained as a server layer. Technically, a tier is an application layer or deployment unit, while a server is a system that provides services.

### Types of Software Architecture

There are four common types:

1. One-Tier Architecture
2. Two-Tier Architecture
3. Three-Tier Architecture
4. N-Tier Architecture

---

## 3. Types of Servers

There are three main server roles discussed in this class:

1. Web Server
2. Application Server
3. Database Server

### 3.1 Web Server

- Also called the Presentation Layer.
- It is used to show the application to users.
- It handles web requests and delivers web content.
- UI/UX and frontend developers work with this layer.
- It uses web technologies.

**Technologies Used:**
- HTML
- CSS
- JavaScript

**Example:** Displaying a website in a browser.

### 3.2 Application Server

- Also called the Logic Layer.
- It is used to process application requests.
- It handles business logic.
- It communicates with the database server.
- Backend developers work with this layer.

**Programming Languages Used:**
- Java
- Python
- C
- C++
- .NET
- Go

**Example:** Processing a user's login request.

### 3.3 Database Server

- Also called the DB Layer.
- It is used to store and retrieve data.
- It manages application information.
- Database Administrators (DBAs) work with this layer.

**Database Technologies:**
- SQL
- Oracle
- PostgreSQL
- ArangoDB

**Example:** Storing customer details and retrieving customer information.

---

## 4. One-Tier Architecture

### What is One-Tier Architecture?

One-Tier Architecture is also called Standalone Application Architecture.

**Standalone means:** An application that runs independently on a single local computer.

### Features

- The application works on a local laptop.
- All layers work locally.
- Application logic and data are handled on the same system.
- No internet connection is required for local operations.
- It is generally used by an individual user on a computer.

### How Does It Work?

1. The user opens the application on a laptop.
2. The application runs locally.
3. The user performs an operation.
4. The application processes the operation locally.
5. The result is displayed to the user.

### Example

VLC Media Player.

### Where Is It Used?

- Offline applications.
- Desktop applications.
- Media players.
- Calculator applications.
- Offline text editors.

### Advantages

1. Simple architecture.
2. Easy to use.
3. No internet required for local operations.
4. Suitable for small applications.

### Disadvantages

1. Limited scalability.
2. Data is generally stored locally.
3. Difficult to share data between multiple users.
4. Maintenance can be difficult across many computers.

**Important Points:**

- Application runs locally: YES.
- Internet required: NO.
- All layers work locally: YES.

---

## 5. Two-Tier Architecture

### What is Two-Tier Architecture?

Two-Tier Architecture is also called Client-Server Architecture.

It divides an application into two main parts:

1. Client Tier
2. Database Server Tier

### Features

- The application works on a local laptop or client computer.
- Presentation Layer works locally.
- Logic Layer works locally in the class example.
- Database is available on a separate server.
- Client communicates with the database server through a network.
- A network connection is required.

### How Does It Work?

1. The user opens the application on a client computer.
2. The user enters information.
3. The client application processes the request.
4. The client sends a database request to the database server.
5. The database server processes the request.
6. The database returns the result.
7. The application displays the result to the user.

### Simple Diagram

```text
+---------------------------+
|        CLIENT TIER        |
|                           |
|   Presentation Layer      |
|   Application Logic       |
+---------------------------+
              |
              | Network
              |
+---------------------------+
|     DATABASE SERVER       |
|                           |
|       Database Layer      |
+---------------------------+
```

### Example

Banking Applications.

### Where Is It Used?

- Banking systems.
- Office database applications.
- Client-server business applications.

### Advantages

1. Simple client-server communication.
2. Easy to understand.
3. Centralized database management.
4. Suitable for small applications.

### Disadvantages

1. Client applications may need individual updates.
2. Direct database connections need proper security.
3. Scaling can become difficult with many clients.
4. Database server can become a bottleneck.

**Important Points:**

- Application works on local laptop: YES, in the class example.
- Presentation Layer: Local.
- Logic Layer: Local.
- Database: Separate server.
- Network required: YES.
- Internet: May be used, but a local network can also connect the client and server.

---

## 6. Three-Tier Architecture

### What is Three-Tier Architecture?

Three-Tier Architecture is commonly used for web applications.

It divides an application into three separate layers:

1. Presentation Layer
2. Application Layer
3. Database Layer

### 6.1 Presentation Layer

- Also called the Web Layer.
- It displays the application to users.
- It collects user input.
- It interacts with the user.
- It communicates with the Application Layer.

**Technologies:**
- HTML
- CSS
- JavaScript

### 6.2 Application Layer

- Also called the Logic Layer.
- It processes application requests.
- It performs business logic.
- It communicates with the Database Layer.

**Programming Languages:**
- Java
- Python
- C
- C++
- .NET
- Go

### 6.3 Database Layer

- Also called the DB Layer.
- It stores application data.
- It retrieves requested information.
- It manages database records.

**Examples:**
- SQL
- Oracle
- PostgreSQL

### How Does It Work?

1. The user opens a web application using a browser.
2. The Presentation Layer displays the application.
3. The user performs an action.
4. The Presentation Layer sends the request to the Application Layer.
5. The Application Layer processes the request.
6. The Application Layer communicates with the Database Layer.
7. The Database Layer returns the required data.
8. The Application Layer sends the result back.
9. The Presentation Layer displays the result to the user.

### Simple Diagram

```text
+---------------------------+
|     PRESENTATION LAYER    |
|                           |
|        Web Server         |
|       HTML, CSS, JS       |
+---------------------------+
              |
              v
+---------------------------+
|      APPLICATION LAYER    |
|                           |
|     Application Server    |
|       Business Logic      |
+---------------------------+
              |
              v
+---------------------------+
|       DATABASE LAYER      |
|                           |
|      Database Server      |
|   SQL, Oracle, PostgreSQL |
+---------------------------+
```

### Features

- It is a Web Application Architecture.
- The application does not need to be installed or run completely on the user's local laptop.
- Users can access it through the internet.
- The servers can run on separate systems.
- Each layer has a separate responsibility.

### Examples

- WhatsApp
- YouTube
- Instagram

### Where Is It Used?

- Social media applications.
- Online shopping.
- Online banking.
- Email services.
- Online learning platforms.

### Advantages

1. Easy to maintain.
2. Better separation of responsibilities.
3. Individual layers can be developed independently.
4. Easier to scale individual layers.
5. Better control over database access.

### Disadvantages

1. More complex than One-Tier Architecture.
2. Requires communication between layers.
3. Deployment and maintenance can be more complicated.
4. Infrastructure costs may increase.

**Important Points:**

- Application runs locally on the user's laptop: NOT necessarily.
- Presentation Layer: Accessed through a browser.
- Application Layer: Runs on an application server.
- Database Layer: Runs on a database server.
- Internet required: Usually YES for public web applications.

---

## 7. N-Tier Architecture

### What is N-Tier Architecture?

N-Tier Architecture divides an application into multiple layers or tiers.

The letter N represents any number of tiers.

It contains more than three tiers depending on the application design.

### Possible Layers

1. Presentation Layer
2. Web Layer
3. Application Layer
4. Business Logic Layer
5. Database Layer

### Features

- Divides an application into multiple layers.
- Each layer performs a separate responsibility.
- Different layers communicate with each other.
- Suitable for large and complex applications.

### Where Is It Used?

- Enterprise applications.
- Large business applications.
- Complex web applications.

### Advantages

1. Better separation of responsibilities.
2. Easier maintenance of individual components.
3. Individual layers can be scaled independently.
4. Suitable for large applications.

### Disadvantages

1. Complex architecture.
2. Requires more planning.
3. More communication between layers.
4. Infrastructure and maintenance costs may increase.

**Important Points:**

- It contains more than three tiers.
- It can use multiple servers.
- Application layers may run on separate systems.
- Network communication is generally required between distributed layers.

---

## 8. Difference Between One-Tier, Two-Tier, Three-Tier and N-Tier Architecture

| Feature | One-Tier | Two-Tier | Three-Tier | N-Tier |
|---|---|---|---|---|
| Other name | Standalone | Client-Server | Web Application | Multi-Tier |
| Layers | One | Two | Three | More than three |
| Application location | Local | Client side in class example | Not necessarily local | Depends on design |
| Database | Local | Separate server | Separate layer | Separate layer |
| Network | Not required | Required | Required | Generally required |
| Internet | Not required | Not always | Usually required | Depends on design |
| Complexity | Low | Medium | Higher | High |
| Example | VLC | Banking application | YouTube | Enterprise applications |

---

## 9. Local Laptop vs Internet – Important Points

### One-Tier Architecture

- Application runs on the local laptop.
- All layers work locally.
- Internet is not required.
- Example: VLC Media Player.

### Two-Tier Architecture

- Client application runs on the local laptop.
- Presentation and Logic work locally in the class example.
- Database is on a separate server.
- Network connection is required.
- Example: Banking Applications.

### Three-Tier Architecture

- Application does not need to run completely on the local laptop.
- Users access it through a browser.
- Web, Application, and Database layers may run on separate servers.
- Internet is usually required for public web applications.
- Examples: WhatsApp, YouTube, Instagram.

### N-Tier Architecture

- Application is divided into more than three layers.
- Different layers may run on separate servers.
- Network communication is generally required between distributed layers.
- Used in large and complex applications.

---

## 10. Important Interview Questions and Answers

### Q1. What is Software Architecture?

**Ans:** Software Architecture describes the structure and design of an application and how its components communicate with each other.

### Q2. What is a Tier?

**Ans:** A tier is a layer or level of an application that performs a specific responsibility.

### Q3. What are the types of Software Architecture?

**Ans:**
1. One-Tier Architecture
2. Two-Tier Architecture
3. Three-Tier Architecture
4. N-Tier Architecture

### Q4. What is Standalone Application?

**Ans:** A standalone application runs independently on a local computer and usually does not require an internet connection.

### Q5. What is Client-Server Architecture?

**Ans:** Client-Server Architecture is a model where a client requests services or data from a server through a network.

### Q6. What is Three-Tier Architecture?

**Ans:** Three-Tier Architecture divides an application into Presentation, Application, and Database layers.

### Q7. What are the three main server roles?

**Ans:**
1. Web Server
2. Application Server
3. Database Server

### Q8. What is a Web Server?

**Ans:** A Web Server delivers web content and handles web requests from users.

### Q9. What is an Application Server?

**Ans:** An Application Server processes application logic and handles business operations.

### Q10. What is a Database Server?

**Ans:** A Database Server stores, manages, and retrieves application data.

### Q11. Which architecture does not require the internet for local operations?

**Ans:** One-Tier Architecture.

### Q12. Which architecture is also called Client-Server Architecture?

**Ans:** Two-Tier Architecture.

### Q13. Which architecture has three layers?

**Ans:** Three-Tier Architecture.

### Q14. What is the Presentation Layer?

**Ans:** The Presentation Layer is responsible for displaying the application and interacting with users.

### Q15. What is the Logic Layer?

**Ans:** The Logic Layer processes requests and performs business logic.

### Q16. What is the Database Layer?

**Ans:** The Database Layer stores and retrieves application data.

### Q17. What is N-Tier Architecture?

**Ans:** N-Tier Architecture divides an application into more than three layers or tiers.

---

## 11. Day 02 – Final Summary

1. Software Architecture describes the structure of an application.
2. Tier means a layer or level of an application.
3. Four common types are One-Tier, Two-Tier, Three-Tier, and N-Tier.
4. Web Server is associated with the Presentation Layer.
5. Application Server is associated with the Logic Layer.
6. Database Server is associated with the Database Layer.
7. One-Tier is also called Standalone Architecture.
8. Two-Tier is also called Client-Server Architecture.
9. Three-Tier contains Presentation, Application, and Database layers.
10. N-Tier contains more than three layers.
11. One-Tier works locally without internet for local operations.
12. Two-Tier uses a client and a separate database server.
13. Three-Tier is commonly used in web applications.

**End of Day 02 – Software Architecture**
