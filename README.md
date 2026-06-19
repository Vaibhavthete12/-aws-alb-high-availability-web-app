# 🚀 AWS Scalable Web Application with Application Load Balancer (ALB)

![AWS](https://img.shields.io/badge/AWS-Cloud-orange)
![EC2](https://img.shields.io/badge/Amazon-EC2-blue)
![ALB](https://img.shields.io/badge/Application-LoadBalancer-green)
![Nginx](https://img.shields.io/badge/WebServer-Nginx-brightgreen)
![Status](https://img.shields.io/badge/Project-Completed-success)

---

## 📌 Project Overview

This project demonstrates deployment of a **Highly Available and Scalable Web Application on AWS** using multiple EC2 instances behind an **Application Load Balancer (ALB)**.

The architecture ensures **traffic distribution, fault tolerance, health monitoring, and zero downtime** similar to real-world production systems.

---

## ❗ Problem Statement

Single server architecture creates problems:

❌ Single point of failure
❌ Downtime during traffic spikes
❌ Poor scalability
❌ No high availability

### Solution

Deploy multiple EC2 servers behind ALB.

Benefits:

✅ Load Balancing
✅ High Availability
✅ Fault Tolerance
✅ Better Performance
✅ Zero Downtime

---

## 🏗️ Architecture Diagram

```text
Internet Users
      │
      ▼
Application Load Balancer (ALB)
      │
 ┌────┴────┐
 ▼         ▼
EC2-1     EC2-2
(Nginx)   (Nginx)
      │
      ▼
Target Group + Health Checks
```

---

## 📸 Project Screenshots

### 🖼️ AWS Console / Architecture Setup

<img src="screenshots/Screenshot 2026-06-18 163013.png" width="900">

---

### 🌐 ALB DNS Testing

<img src="screenshots/alb-dns-test.png" width="900">

---

### 🖥️ EC2 Instances Running

<img src="screenshots/ec2-instance-running.png" width="900">

---

### ❤️ Health Check Monitoring

<img src="screenshots/health-check.png" width="900">

---

### 🎯 Target Group Healthy Instances

<img src="screenshots/target-group-healthy.png" width="900">

---

## ☁️ AWS Services Used

### Amazon EC2

Used to host web servers running nginx.

### Application Load Balancer (ALB)

Distributes incoming traffic across EC2 instances.

### Target Group

Manages backend EC2 instances connected to ALB.

### Health Checks

Continuously checks whether backend servers are healthy.

### Security Groups

Controls inbound traffic using firewall rules.

### Nginx

Serves static HTML/CSS web pages.

---

## ⚙️ Implementation Steps

### Step 1 — Launch EC2 Instances

Created:

• cloud-cafe-server-1
• cloud-cafe-server-2

Configuration:

• Amazon Linux 2023
• t2.micro

---

### Step 2 — Install Nginx

```bash
sudo dnf update -y
sudo dnf install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
```

---

### Step 3 — Deploy Web Pages

Created separate HTML/CSS pages on both servers.

Server 1 → Blue Theme
Server 2 → Purple Theme

Purpose:

Visually verify load balancing.

---

### Step 4 — Create Target Group

Configuration:

• Protocol HTTP
• Port 80
• Health Check Path /

Registered both EC2 instances.

---

### Step 5 — Create Application Load Balancer

Created:

cloud-cafe-alb

Configuration:

• Internet Facing
• HTTP Port 80
• Multi AZ

Connected ALB with target group.

---

### Step 6 — Verify Health Checks

Observed:

✅ EC2 Server 1 Healthy
✅ EC2 Server 2 Healthy

---

### Step 7 — Test Load Balancing

Opened ALB DNS in browser.

Traffic distributed automatically between:

• EC2 Server 1
• EC2 Server 2

---

### Step 8 — Failure Simulation

Stopped nginx service.

```bash
sudo systemctl stop nginx
```

Result:

• Instance unhealthy
• ALB removed failed server
• Traffic redirected automatically

---

### Step 9 — Recovery Test

Started nginx again.

```bash
sudo systemctl start nginx
```

Result:

• Health restored
• Traffic resumed normally

---

## 🎯 Key Learnings

✅ Application Load Balancer
✅ EC2 Deployment
✅ Nginx Configuration
✅ High Availability Architecture
✅ Fault Tolerance
✅ Health Check Monitoring
✅ AWS Networking
✅ Production Style Infrastructure

---

## 🔄 Project Workflow

```text
Users
  │
  ▼
Application Load Balancer
  │
 ┌───────┐
 ▼       ▼
EC2-1   EC2-2
  │
  ▼
Target Group + Health Checks
```

---

## 🚀 Future Improvements

• Auto Scaling Group
• Route 53 DNS
• HTTPS SSL
• Docker Deployment
• CloudWatch Monitoring
• CI/CD Pipeline
• AWS CodePipeline

---

## 🛠️ Tech Stack

AWS • EC2 • ALB • Target Group • Security Groups • Linux • Nginx • SSH

---

## 👨‍💻 Author

**Vaibhav Thete**

GitHub:
https://github.com/Vaibhavthete12

LinkedIn:
https://www.linkedin.com/in/vaibhav-thete-b27734301/

---

## 🎉 Final Conclusion

This project helped me understand how modern cloud systems handle **traffic distribution, high availability, fault tolerance, and zero downtime** using AWS infrastructure.

Application Load Balancer acts as the core traffic manager, ensuring reliable application availability even when one backend server fails.
