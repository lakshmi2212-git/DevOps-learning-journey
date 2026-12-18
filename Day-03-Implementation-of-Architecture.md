# DAY 03 – IMPLEMENTATION OF ARCHITECTURE

## 1. What is Implementation of Architecture?

Implementation of Architecture means practically creating, configuring, and running the infrastructure required for an application.

In this session, we learn how to create a Web Server using AWS EC2 and show the application in a Live Environment.

### Agenda

1. Create a Web Server.
2. Understand what a Server is.
3. Create an EC2 Instance in AWS.
4. Configure the required server settings.
5. Connect to the server using SSH.
6. Configure the Web Server.
7. Show the Live Environment.

---

## 2. What is a Server?

A Server is a computer or system that provides services, resources, or data to other computers called clients.

### Functions of a Server

1. It receives requests from clients.
2. It processes requests.
3. It provides services to end users.
4. It stores and manages data.
5. It hosts websites and applications.

### Example

When a user opens a website, the browser sends a request to a server. The server processes the request and sends a response.

**Simple Definition:**

A Server is a computer or system that provides services to end users.

---

## 3. What is a Web Server?

A Web Server is used to deliver web content and display websites or web applications to users.

### Functions of a Web Server

1. Receives HTTP and HTTPS requests.
2. Processes web requests.
3. Delivers web pages and files.
4. Sends responses to the browser.
5. Helps users access websites.

### Examples of Web Servers

1. Nginx
2. Apache HTTP Server
3. Microsoft IIS

### Example

When a user opens a website in a browser, the Web Server sends the required web content to the browser.

**Simple Definition:**

A Web Server handles web requests and delivers web content to users.

---

## 4. What is a Cloud Account?

A Cloud Account provides access to cloud services through a cloud service provider.

To create a cloud server, we need an account with a cloud provider such as AWS.

### What is Cloud Computing?

Cloud Computing is the delivery of computing resources such as servers, storage, databases, and networking over the internet.

### Benefits of Cloud Computing

1. Access computing resources over the internet.
2. Create virtual servers when required.
3. Increase or decrease resources based on requirements.
4. Pay according to the selected services and usage.
5. Manage infrastructure through a cloud platform.

### Examples of Cloud Providers

1. AWS – Amazon Web Services
2. Microsoft Azure
3. Google Cloud Platform (GCP)

---

## 5. What is AWS?

AWS stands for Amazon Web Services.

AWS is a cloud computing platform that provides services such as:

1. Computing
2. Storage
3. Networking
4. Databases
5. Security
6. Monitoring

In this practical session, we use AWS EC2 to create a Web Server.

---

## 6. What is Amazon EC2?

EC2 stands for Elastic Compute Cloud.

Amazon EC2 is an AWS service that provides virtual servers in the cloud.

These virtual servers are called EC2 Instances.

### Features of EC2

1. Provides virtual servers.
2. Allows us to select CPU and RAM capacity.
3. Supports different operating systems.
4. Provides storage options.
5. Supports networking configuration.
6. Can be used to host websites and applications.
7. Allows us to manage servers remotely.

### What is an EC2 Instance?

An EC2 Instance is a virtual machine running in the AWS Cloud.

**Simple Definition:**

EC2 = Elastic Compute Cloud.

EC2 Instance = Virtual Server in AWS.

---

# 7. Seven Steps to Create an EC2 Instance

According to the class notes, we perform seven configuration steps to create an EC2 Instance.

1. Tags
2. AMI
3. Instance Type
4. Key Pair
5. Network
6. Storage
7. Summary

## Step 1: Tags

### What are Tags?

Tags are labels used to identify and organize AWS resources.

A tag contains two parts:

1. Key
2. Value

### Example

```text
Key: Name
Value: My-Web-Server
```

### Uses of Tags

1. Identify EC2 instances.
2. Organize AWS resources.
3. Manage multiple resources.
4. Identify the purpose of a resource.

**Remember:** Tags = Name or labels used to identify resources.

---

## Step 2: AMI

### What is AMI?

AMI stands for Amazon Machine Image.

An AMI is a template used to launch an EC2 Instance.

It contains the information required to launch an instance, including an operating system and may include preconfigured software.

### Examples of AMIs

1. Amazon Linux
2. Ubuntu
3. Windows Server

### Uses of AMI

1. Select an operating system.
2. Launch EC2 instances.
3. Create instances using a prepared image.
4. Launch multiple instances with a consistent base configuration.

**Remember:** AMI = Amazon Machine Image.

---

## Step 3: Instance Type

### What is Instance Type?

Instance Type determines the computing capacity of an EC2 Instance.

It defines resources such as:

1. CPU
2. Memory (RAM)
3. Network performance
4. Other instance resources

### Why Do We Need Instance Types?

Different applications need different computing resources.

For example:

- A small application may need fewer resources.
- A large application may need more CPU and RAM.

**Remember:** Instance Type = Computing capacity, including CPU and RAM.

---

## Step 4: Key Pair

### What is a Key Pair?

A Key Pair is used for secure authentication when connecting to an EC2 Instance.

It contains two keys:

1. Public Key
2. Private Key

### Public Key

- The public key is configured on the server.
- It is used as part of key-based authentication.

### Private Key

- The private key is kept securely by the user.
- It is used to prove the user's identity when connecting.
- It must not be shared with others.

### Why Do We Need a Key Pair?

1. To authenticate users.
2. To support secure server access.
3. To connect to Linux EC2 instances using SSH.

**Remember:** Key Pair = Public Key + Private Key.

---

## Step 5: Network

Networking settings allow an EC2 Instance to communicate with other resources and users.

### What is VPC?

VPC stands for Virtual Private Cloud.

A VPC is a logically isolated virtual network in AWS.

### Features of VPC

1. Provides a private network environment.
2. Allows us to define IP address ranges.
3. Supports subnets.
4. Helps organize network resources.
5. Provides network connectivity options.

### What is a Security Group?

A Security Group acts as a virtual firewall for AWS resources.

It controls inbound and outbound network traffic.

### Inbound Rules

Inbound rules control traffic coming into an EC2 Instance.

### Outbound Rules

Outbound rules control traffic going out from an EC2 Instance.

### Common Port Numbers

| Port | Service | Purpose |
|---|---|---|
| 22 | SSH | Remote server access |
| 80 | HTTP | Web traffic |
| 443 | HTTPS | Secure web traffic |

### Port Number Range

TCP and UDP port numbers range from 0 to 65535.

**Remember:**

Network = VPC + Subnets + Security Groups + Connectivity.

---

## Step 6: Storage

### What is Storage?

Storage is used to store the operating system, application files, and data.

An EC2 Instance commonly uses EBS volumes for block storage.

### What is EBS?

EBS stands for Elastic Block Store.

Amazon EBS provides block storage volumes for EC2 instances.

### Uses of Storage

1. Store operating system files.
2. Store application files.
3. Store logs and other data.
4. Provide storage for applications.

### Storage Size

The storage size depends on the application requirements and the selected volume type.

**Class Note:** The screenshot mentions storage sizes from 8 GB to 16 TB. Actual available sizes depend on the EBS volume type and AWS limits.

**Remember:** Storage = Space to store OS, application files, and data.

---

## Step 7: Summary

The Summary step is the final review step before launching an EC2 Instance.

### What Do We Check in Summary?

1. Selected AMI.
2. Instance Type.
3. Key Pair.
4. Network settings.
5. Security Group.
6. Storage configuration.
7. Other selected settings.

### Why Is Summary Important?

1. To review all configurations.
2. To identify incorrect settings.
3. To verify the instance configuration before launch.

**Remember:** Summary = Review all selected settings before launching the instance.

---

# 8. What is SSH?

SSH stands for Secure Shell.

SSH is a secure network protocol used to connect to and manage remote servers.

### Uses of SSH

1. Connect to remote Linux servers.
2. Execute commands on a server.
3. Manage servers remotely.
4. Perform server administration.
5. Communicate securely with servers.

### SSH Port Number

Default SSH Port = 22.

### SSH Authentication

SSH can use public-key authentication.

- The server has the public key configured.
- The user keeps the private key securely.
- The private key is used for authentication.

**Remember:** SSH = Secure Shell = Port 22.

---

# 9. What is a Live Environment?

A Live Environment is an environment where an application is running and accessible to its intended users.

### In This Practical

1. Create an EC2 Instance.
2. Configure the server.
3. Connect to the server.
4. Install and configure a Web Server.
5. Start the Web Server.
6. Access the web page through a browser.

### Expected Result

The Web Server should respond to web requests, and the web page should be accessible through a browser when the required network configuration is in place.

---

# 10. Complete Implementation Flow

The following diagram explains the overall practical flow.

```text
          AWS CLOUD ACCOUNT
                  |
                  v
          OPEN AWS EC2 SERVICE
                  |
                  v
          CREATE EC2 INSTANCE
                  |
                  v
          CONFIGURE 7 SETTINGS
                  |
                  v
             SUMMARY
                  |
                  v
          LAUNCH EC2 INSTANCE
                  |
                  v
            CONNECT USING SSH
                  |
                  v
          CONFIGURE WEB SERVER
                  |
                  v
           START WEB SERVER
                  |
                  v
          ACCESS THROUGH BROWSER
                  |
                  v
           LIVE WEB APPLICATION
```

---

# 11. Important Terms and Full Forms

| Term | Full Form / Meaning |
|---|---|
| AWS | Amazon Web Services |
| EC2 | Elastic Compute Cloud |
| AMI | Amazon Machine Image |
| VPC | Virtual Private Cloud |
| EBS | Elastic Block Store |
| SSH | Secure Shell |
| CPU | Central Processing Unit |
| RAM | Random Access Memory |
| HTTP | Hypertext Transfer Protocol |
| HTTPS | Hypertext Transfer Protocol Secure |
| IP | Internet Protocol |
| OS | Operating System |

---

# 12. Interview Questions and Answers

## Basic Interview Questions

### Q1. What is Implementation of Architecture?

**Ans:** Implementation of Architecture means practically creating and configuring the infrastructure and components required to run an application.

### Q2. What is the agenda of this practical session?

**Ans:** The agenda is to create a Web Server and show the application in a Live Environment.

### Q3. What is a Server?

**Ans:** A Server is a computer or system that provides services, resources, or data to clients.

### Q4. What is a Web Server?

**Ans:** A Web Server handles web requests and delivers web content to users through a browser.

### Q5. Give examples of Web Servers.

**Ans:** Nginx, Apache HTTP Server, and Microsoft IIS.

### Q6. What is Cloud Computing?

**Ans:** Cloud Computing is the delivery of computing resources such as servers, storage, databases, and networking over the internet.

### Q7. What is AWS?

**Ans:** AWS stands for Amazon Web Services. It is a cloud computing platform that provides different cloud services.

### Q8. What is EC2?

**Ans:** EC2 stands for Elastic Compute Cloud. It is an AWS service that provides virtual servers in the cloud.

### Q9. What is an EC2 Instance?

**Ans:** An EC2 Instance is a virtual server running in AWS.

### Q10. Why do we use EC2?

**Ans:** We use EC2 to create virtual servers and host websites and applications in the AWS Cloud.

---

## EC2 Configuration Interview Questions

### Q11. What are the seven steps to create an EC2 Instance?

**Ans:**

1. Tags
2. AMI
3. Instance Type
4. Key Pair
5. Network
6. Storage
7. Summary

### Q12. What are Tags in AWS?

**Ans:** Tags are key-value labels used to identify and organize AWS resources.

### Q13. What are the two parts of a Tag?

**Ans:**

1. Key
2. Value

### Q14. What is AMI?

**Ans:** AMI stands for Amazon Machine Image. It is a template used to launch an EC2 Instance.

### Q15. Give examples of AMIs.

**Ans:** Amazon Linux, Ubuntu, and Windows Server.

### Q16. What is Instance Type?

**Ans:** Instance Type determines the computing capacity of an EC2 Instance, including CPU and memory.

### Q17. What is a Key Pair?

**Ans:** A Key Pair consists of a public key and a private key used for secure authentication to an EC2 Instance.

### Q18. What are the components of a Key Pair?

**Ans:**

1. Public Key
2. Private Key

### Q19. What is VPC?

**Ans:** VPC stands for Virtual Private Cloud. It provides a logically isolated virtual network in AWS.

### Q20. What is a Security Group?

**Ans:** A Security Group is a virtual firewall that controls inbound and outbound traffic for AWS resources.

### Q21. What is an Inbound Rule?

**Ans:** An Inbound Rule controls incoming network traffic to an AWS resource.

### Q22. What is an Outbound Rule?

**Ans:** An Outbound Rule controls outgoing network traffic from an AWS resource.

### Q23. What is EBS?

**Ans:** EBS stands for Elastic Block Store. It provides block storage volumes for EC2 instances.

### Q24. What is the purpose of Storage in EC2?

**Ans:** Storage is used to store the operating system, application files, and data.

### Q25. What is the Summary step?

**Ans:** The Summary step allows us to review the selected EC2 configurations before launching the instance.

---

## SSH Interview Questions

### Q26. What is SSH?

**Ans:** SSH stands for Secure Shell. It is a secure protocol used to connect to and manage remote servers.

### Q27. What is the default SSH port number?

**Ans:** The default SSH port number is 22.

### Q28. Why do we use SSH?

**Ans:** We use SSH to connect securely to remote servers, execute commands, and perform server administration.

### Q29. What is the difference between Public Key and Private Key?

**Ans:** The public key is configured on the server, while the private key is kept securely by the user and used for authentication.

### Q30. Why should we protect the Private Key?

**Ans:** The private key is used for authentication. If it is exposed, an unauthorized person may be able to access the server.

---

## Practical Interview Questions

### Q31. What is the purpose of creating an EC2 Instance?

**Ans:** The purpose is to create a virtual server in AWS that can run applications and websites.

### Q32. What is the purpose of a Web Server?

**Ans:** A Web Server receives web requests and delivers web content to users.

### Q33. How can we access a website hosted on an EC2 Instance?

**Ans:** We can access it through a browser using the server's public address when the Web Server and required network settings are configured.

### Q34. Which port is commonly used for HTTP?

**Ans:** Port 80.

### Q35. Which port is commonly used for HTTPS?

**Ans:** Port 443.

### Q36. Which port is used by default for SSH?

**Ans:** Port 22.

### Q37. What is the purpose of a Security Group when hosting a website?

**Ans:** It controls network traffic to and from the EC2 Instance and allows the required traffic according to configured rules.

### Q38. What is a Live Environment?

**Ans:** A Live Environment is an environment where an application is running and accessible to its intended users.

### Q39. What is the difference between a Server and an EC2 Instance?

**Ans:** A Server is a system that provides services to clients. An EC2 Instance is a virtual server provided by AWS.

### Q40. What happens after launching an EC2 Instance?

**Ans:** We verify that the instance is running, connect to it, configure the required software, and make the application accessible.

---

# 13. Day 03 – Quick Revision

1. Implementation of Architecture = Practical implementation of infrastructure.
2. Server = Provides services to clients.
3. Web Server = Delivers web content.
4. Cloud Account = Access to cloud services.
5. AWS = Amazon Web Services.
6. EC2 = Elastic Compute Cloud.
7. EC2 Instance = Virtual Server.
8. Tags = Identify AWS resources.
9. AMI = Amazon Machine Image.
10. Instance Type = CPU and RAM capacity.
11. Key Pair = Public Key + Private Key.
12. VPC = Virtual Private Cloud.
13. Security Group = Virtual Firewall.
14. Storage = Stores OS, application files, and data.
15. EBS = Elastic Block Store.
16. Summary = Review configuration.
17. SSH = Secure Shell.
18. SSH Port = 22.
19. HTTP Port = 80.
20. HTTPS Port = 443.
21. Live Environment = Running and accessible application.

---

# 14. Day 03 – Conclusion

In this session, we learned about the practical implementation of architecture using AWS.

We understood what a Server and Web Server are, why we need a Cloud Account, and how AWS EC2 provides virtual servers.

We also learned the seven configuration steps required to create an EC2 Instance: Tags, AMI, Instance Type, Key Pair, Network, Storage, and Summary.

Finally, we learned about SSH, its purpose, and how a Web Server can be made accessible in a Live Environment.

**End of Day 03 – Implementation of Architecture**
