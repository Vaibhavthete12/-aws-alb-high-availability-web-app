# AWS Scalable Web Application with Application Load Balancer (ALB)

## Project Overview

This project demonstrates how to design and deploy a **highly available, fault-tolerant, and scalable web application architecture on Amazon Web Services (AWS)** using multiple EC2 instances behind an Application Load Balancer (ALB).

The main purpose of this project is to understand how cloud applications handle high traffic, distribute user requests efficiently, and maintain availability even when one server fails.

In real-world production systems, a single server can become a bottleneck when traffic increases. To solve this problem, AWS provides **Elastic Load Balancing (ELB)** services that automatically distribute incoming traffic across multiple backend servers.

This project simulates a production-grade architecture where multiple web servers are deployed and managed through a centralized Application Load Balancer.

---

## Problem Statement

Consider a scenario where an application is deployed on a single server.

Problems with single server architecture:

* Server may crash during high traffic
* Single point of failure
* No high availability
* Users experience downtime
* Poor scalability

Solution:

Deploy multiple EC2 instances and place an Application Load Balancer in front of them.

Benefits:

* Traffic distribution
* Fault tolerance
* Zero downtime architecture
* Better performance
* High availability

---

## Architecture Diagram

```text
                    Internet Users
                          │
                          │
                          ▼
            Application Load Balancer (ALB)
                   /                 \
                  /                   \
                 ▼                     ▼
        EC2 Instance 1         EC2 Instance 2
         Nginx Web Server       Nginx Web Server
        (Blue Theme UI)        (Purple Theme UI)

               Target Group + Health Checks
```

---

## AWS Services Used

### 1. Amazon EC2

Amazon Elastic Compute Cloud (EC2) provides scalable virtual servers in the cloud.

Used for:

* Hosting web application
* Deploying nginx web server
* Serving static web pages

Configuration:

* Amazon Linux 2023
* Instance Type: t2.micro

---

### 2. Application Load Balancer (ALB)

Application Load Balancer distributes incoming HTTP traffic across multiple EC2 instances.

Responsibilities:

* Route incoming user requests
* Balance traffic between backend servers
* Improve application availability
* Prevent server overload

---

### 3. Target Group

Target Group is a collection of backend servers receiving traffic from the ALB.

Used for:

* Registering EC2 instances
* Managing backend traffic routing
* Performing health checks

Configuration:

* Protocol: HTTP
* Port: 80

---

### 4. Health Checks

ALB continuously monitors backend server health.

Health Check Process:

* Sends request to web server
* Verifies application response
* Marks instance healthy/unhealthy

Configuration:

* Path: /
* Protocol: HTTP

If server becomes unhealthy:

* Traffic stops automatically

---

### 5. Security Groups

Security groups act as virtual firewalls.

Rules configured:

Inbound Rules:

* SSH Port 22
* HTTP Port 80

Purpose:

* Allow remote SSH connection
* Allow web traffic access

---

### 6. Nginx Web Server

Nginx was installed on both EC2 instances.

Purpose:

* Serve HTML/CSS application
* Display custom web page

Commands used:

```bash
sudo dnf update -y
sudo dnf install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
```

---

## Project Implementation Steps

### Step 1: Launch Two EC2 Instances

Created:

* cloud-cafe-server-1
* cloud-cafe-server-2

Configuration:

* Amazon Linux 2023
* t2.micro
* SSH and HTTP enabled

---

### Step 2: Install Nginx

Connected using SSH.

Installed web server on both EC2 instances.

Commands:

```bash
sudo dnf update -y
sudo dnf install nginx -y
```

Started service:

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

---

### Step 3: Deploy Web Pages

Created custom HTML and CSS web pages.

Server 1:

* Blue Theme UI

Server 2:

* Purple Theme UI

Purpose:

To visually verify load balancing.

---

### Step 4: Create Target Group

Created:

cloud-cafe-target-group

Configuration:

* Protocol HTTP
* Port 80
* Health Check Path /

Registered:

* EC2 Server 1
* EC2 Server 2

---

### Step 5: Create Application Load Balancer

Created:

cloud-cafe-alb

Configuration:

* Internet Facing
* IPv4
* HTTP Listener Port 80
* Multi Availability Zone

Connected ALB with target group.

---

### Step 6: Verify Health Checks

AWS continuously checked both servers.

Status:

* Server 1 → Healthy
* Server 2 → Healthy

---

### Step 7: Test Load Balancing

Copied ALB DNS name.

Opened in browser.

Observed traffic distribution across:

* EC2 Server 1
* EC2 Server 2

This confirms load balancing functionality.

---

### Step 8: Failure Simulation

Stopped nginx service on one server.

Command:

```bash
sudo systemctl stop nginx
```

Result:

* Instance marked unhealthy
* ALB removed failed server
* Traffic redirected to healthy instance

---

### Step 9: Recovery Testing

Started nginx again.

Command:

```bash
sudo systemctl start nginx
```

Result:

* Health restored
* ALB resumed traffic distribution

---


## Key Learnings

Through this project I learned:

* Cloud Architecture Design
* High Availability Architecture
* Load Balancing Concepts
* EC2 Deployment
* Nginx Configuration
* Security Groups Configuration
* Target Group Management
* Health Check Monitoring
* Fault Tolerance in AWS
* Production Style Infrastructure Design

---

## Real World Use Cases

Application Load Balancer is widely used in:

* E-commerce Applications
* Banking Systems
* Social Media Platforms
* SaaS Products
* Microservices Architecture
* Large Scale Enterprise Applications

Examples:

* Amazon
* Netflix
* Flipkart
* Instagram

---

## Future Improvements

This project can be improved by adding:

* Auto Scaling Group
* Route 53 DNS
* HTTPS SSL Certificate
* Docker Container Deployment
* CloudWatch Monitoring
* CI/CD Pipeline using GitHub Actions
* AWS CodePipeline Integration

---

## Project Outcome

Successfully designed and deployed a scalable cloud application architecture on AWS.

Architecture achieved:

* High Availability
* Fault Tolerance
* Load Distribution
* Automatic Failure Detection
* Better User Experience

Final Flow:

Users → Application Load Balancer → Multiple EC2 Servers

If one server fails:

ALB automatically redirects traffic to healthy server.

---

## Author

Vaibhav Thete

GitHub:

https://github.com/Vaibhavthete12

LinkedIn:

(https://www.linkedin.com/in/vaibhav-thete-b27734301/)

---

## Final Conclusion

Application Load Balancer acts as a smart traffic manager that distributes incoming requests across multiple servers, continuously checks server health, and ensures that applications remain available even when one server fails.

This architecture is the foundation of scalable cloud applications used in modern production environments.
