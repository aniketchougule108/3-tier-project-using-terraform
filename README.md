#  AWS 3-Tier Architecture Using Terraform  
A complete, production-ready 3-tier cloud infrastructure built with **Terraform on AWS**, including:

- 🟦 **Public tier** → Frontend EC2  
- 🟩 **Private tier** → Backend EC2  
- 🟨 **Data tier** → RDS MySQL (private)  

This project demonstrates industry-standard cloud architecture, infrastructure automation, and secure network design.

---

##  Architecture Overview

![Architecture Diagram](./img/architecture.jpeg)

---

##  What We Built

Here is everything we deployed using Terraform:

---

##  1. VPC (Virtual Private Cloud)  
Resource: `aws_vpc.vpc`  

Your entire cloud network — a secure boundary for frontend, backend, and database tiers.

![VPC](./img/Screenshot-vpc.png)

---

##  2. Subnets

### 🟦 Public Subnet → Frontend  
Resource: `aws_subnet.pub-sub`  
Used to host the frontend EC2 that needs internet access.

### 🟩 Private Subnet 1 → Backend (App) 
Resource: `aws_subnet.pvt-sub1`  
Backend EC2 is isolated and reachable only from the frontend.

### 🟨 Private Subnet 2 → Database (db) 
Resource: `aws_subnet.pvt-sub2`  
RDS stays private—cannot be accessed from internet.

![Subnets](./img/Screenshot-subnet.png)

---

##  3. Internet Gateway (IGW)  
Resource: `aws_internet_gateway.igw`

Allows internet traffic for public resources.

![IGW](./img/Screenshot-igw.png)

---

##  4. Route Tables

### Public Route Table  
Resource: `aws_default_route_table.main-rt`  
Routes → **Internet Gateway**

### Private Route Table  
Resource: `aws_route_table.private_rt`  

Subnet associations ensure traffic flows correctly.

![Route Table](./img/Screenshot-rt.png)

---

##  5. Security Groups

### 🔵 Frontend SG  
Allows HTTP (80) + SSH (22) from anywhere.

### 🟢 Backend SG  
Allows app traffic **only from frontend** SG.

### 🟡 Database SG  
Allows MySQL traffic **only from backend** SG.

---

##  6. EC2 Instances

### 🟦 Frontend EC2 (Public)  
Resource: `aws_instance.public-server`  
Has public IP + accessible over HTTP.

![Frontend EC2](./img/Screenshot-instance.png)

### 🟩 Backend EC2 (Private)  
Resource: `aws_instance.private-app-server`  
Only frontend communicates with backend.

![Backend EC2](./img/Screenshot-instance.png)

---

## 🗄️ 8. RDS MySQL Database

Resources:
- `aws_db_subnet_group.db-subnet`
- `aws_db_instance.mydb`

Private database with no public exposure.

![RDS](./img/Screenshot-rds.png)

---
## ⚖️ Load Balancer (ALB)

This project supports two types of Application Load Balancers controlled via Terraform variables.

### 🌍 Public Application Load Balancer
* Internet-facing ALB
* Deployed in public subnets
* Distributes HTTP traffic (port 80)
* Routes requests to the public EC2 instance

**Enabled using**:  
`enable_alb = true`

**Components created:**
* `aws_lb.app_alb`
* `aws_lb_target_group.app_tg`
* `aws_lb_listener.app_listener`
* `aws_lb_target_group_attachment` 
* `attach_public_instance`

![](./img/Screenshot-lb.png)

---

### 🔒 Internal Application Load Balancer
* Private ALB (not internet-facing)
* Deployed in private application subnets
* Used for internal service-to-service communication
* Routes traffic to the private app EC2 instance

**Enabled using:**  
`enable_internal_alb = true`

**Components created:**
* `aws_lb.internal_alb`
* `aws_lb_target_group.internal_tg`
* `aws_lb_listener.internal_listener`
* `aws_lb_target_group_attachment.internal_attach`

![](./img/Screenshot-lb.png)

---

## 🪣 S3 Backend (Terraform State)

Terraform state is stored securely in Amazon S3 to enable:
* Remote state management
* State locking
* Team collaboration
* Safer infrastructure changes

**📦 S3 Bucket Details**
* Bucket Name: `terraform-demo-bucket-6709`
* Region: `ap-south-1`
* State File: `terraform.tfstate`

![](./img/Screenshot-s3.png)

⚠️ The S3 bucket must be created manually before running `terraform init.`

---

## Final Outputs:

![](./img/Screenshot%20(295).png)

---

##  What We Learned (Very Important for GitHub & Interviews)

This project helped us understand:

---

##  1. Core AWS Networking
- How VPC works  
- How subnets isolate workloads  
- Public vs Private subnet usage  
- CIDR planning & IP allocation  

---

##  2. Internet Gateways vs NAT Gateways
| Component | Direction | Used By |
|----------|-----------|---------|
| IGW | Inbound + Outbound Internet | Public resources |
| NAT Gateway | Outbound Only | Private resources |

This is **one of the biggest real-world AWS concepts**.

---

##  3. Security Groups
- Principle of least privilege  
- Layer-by-layer protection  
- Allowing traffic with **security group references** instead of CIDR  

Example: Backend SG only allows traffic from Frontend SG → very secure.

---

##  4. Terraform Skills Learned
- Resource creation  
- Variables and reusability  
- Route tables and associations  
- Dependency management  
- Infrastructure-as-Code best practices  

---

##  5. 3-Tier Architecture Design
This architecture is used by real companies:

| Tier      | Description |
|-----------|-------------|
| Frontend  | Handles UI and receives public traffic |
| Backend   | Business logic |
| Database  | Stores persistent data |

You now know how to deploy all **3 layers securely**.

---

#  Project Structure
```
terraform-project/
│── main.tf
│── variables.tf
│── outputs.tf
│── terraform.tfvars
│── README.md
```

---

##  Deployment Guide

### 1️⃣ Initialize Terraform
```bash
terraform init
```

### 2️⃣ Validate
```bash
terraform validate
```

### 3️⃣ Plan
```bash
terraform plan
```

### 4️⃣ Apply
```bash
terraform apply -auto-approve
```

### 5️⃣ Destroy (Cleanup)
```bash
terraform destroy -auto-approve
```

---

##  Final Thoughts

This project is a **complete, real-world cloud deployment**.  
You now understand:

- How enterprises design secure multi-tier apps  
- How Terraform automates AWS cloud infrastructure  
- How to build robust, scalable architectures  

This repository is a perfect **portfolio project** for Cloud, DevOps, and AWS roles.

---

