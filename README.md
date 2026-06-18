# AWS ALB High Availability Web App

## Overview

This project demonstrates how to deploy a scalable web application using AWS Application Load Balancer and EC2 instances.

## Services Used

- Amazon EC2
- Application Load Balancer
- Target Groups
- Security Groups
- Nginx

## Architecture

Users → ALB → EC2 Server 1 / EC2 Server 2

## Features

- Load Balancing
- Health Checks
- High Availability
- Automatic Traffic Distribution

## Commands Used

```bash
sudo dnf update -y
sudo dnf install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
```

## Author

Vaibhav Thete