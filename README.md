<div align="center">

# 🏗️ AWS 3-Tier Web Application Architecture

**A production-style, highly available AWS infrastructure with isolated Web, Application, and Database layers.**

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![Status](https://img.shields.io/badge/Status-Deployed%20%26%20Verified-brightgreen?style=flat-square)
![NGINX](https://img.shields.io/badge/Web%20Tier-NGINX-009639?style=flat-square&logo=nginx&logoColor=white)
![Node.js](https://img.shields.io/badge/App%20Tier-Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![MySQL](https://img.shields.io/badge/Database-RDS%20MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

![AWS 3-Tier Architecture](architecture/architecture.png)

</div>

---

## Table of Contents
- [Project Overview](#project-overview)
- [AWS Services Used](#aws-services-used)
- [Network Design](#network-design)
- [Traffic Flow](#traffic-flow)
- [Key Features](#key-features)
- [Infrastructure Components](#infrastructure-components)
- [Deployment Guide](#deployment-guide)
- [Screenshots — Live on the AWS Console](#screenshots--live-on-the-aws-console)
- [Security Highlights](#security-highlights)
- [Challenges Solved](#challenges-solved)
- [Cost Awareness](#cost-awareness)
- [Skills Demonstrated](#skills-demonstrated)
- [Future Enhancements](#future-enhancements)
- [Author](#author)

---

## Project Overview

Designed and deployed a production-style **AWS 3-Tier Architecture** implementing secure networking, application hosting, load balancing, and database integration. The architecture follows industry best practices by physically and logically separating the **Web**, **Application**, and **Database** layers across public and private subnets in multiple Availability Zones — improving scalability, security, and fault tolerance.

The infrastructure was built and validated end-to-end: from VPC and subnet design, through EC2 provisioning and load balancer health checks, to a confirmed working connection between the application tier and Amazon RDS.

---

## AWS Services Used

| Service | Role in this Architecture |
|---|---|
| **Amazon VPC** | Isolated network foundation (10.0.0.0/16) |
| **EC2** | Hosts for Web (NGINX) and Application (Node.js) tiers |
| **Application Load Balancer (ALB)** | Public-facing and internal traffic distribution + health checks |
| **Amazon RDS (MySQL, Multi-AZ)** | Managed, highly available relational database |
| **Internet Gateway** | Public internet access for the web tier |
| **NAT Gateway** | Outbound-only internet access for private subnets |
| **Route Tables** | Traffic routing between public/private subnets and gateways |
| **Security Groups** | Layer-by-layer, least-privilege network access control |
| **AWS Systems Manager** | Secure, keyless shell access to EC2 instances |

---

## Network Design

**VPC CIDR:** `10.0.0.0/16` — spread across two Availability Zones for high availability.

| Layer | Subnet | CIDR Block | Availability Zone |
|---|---|---|---|
| Public (Web) | Public Subnet 1 / 2 | `10.0.1.0/24` / `10.0.2.0/24` | AZ-A / AZ-B |
| Private (App) | App Subnet 1 / 2 | `10.0.11.0/24` / `10.0.12.0/24` | AZ-A / AZ-B |
| Private (DB) | DB Subnet 1 / 2 | `10.0.21.0/24` / `10.0.22.0/24` | AZ-A / AZ-B |

Every tier is duplicated across two AZs, so the loss of a single Availability Zone does not take down the application.

---

## Traffic Flow

```
Internet
   │
   ▼
Public ALB (internet-facing)
   │
   ▼
Web Tier — NGINX on EC2 (Public Subnet)
   │
   ▼
Internal ALB (private, health-checked)
   │
   ▼
App Tier — Node.js on EC2, managed by PM2 (Private App Subnet)
   │
   ▼
Amazon RDS MySQL, Multi-AZ (Private DB Subnet)
```

Private-subnet resources (App and DB tiers) have **no public IP and no route to the Internet Gateway**. Outbound-only needs (patching, package installs) are handled through the **NAT Gateway**. Inbound access at every layer is restricted by **security-group chaining** — each tier only accepts traffic from the security group of the tier directly above it, never from an open CIDR range.

---

## Key Features

- Multi-tier AWS infrastructure spanning two Availability Zones
- Public and private subnet separation for Web, App, and DB layers
- Secure, SG-chained communication between application and database layers
- Internal Application Load Balancer with active health monitoring
- NGINX-based web tier acting as the public entry point
- Node.js application tier managed as a persistent process with PM2
- Amazon RDS MySQL (Multi-AZ) for durable, managed data storage
- End-to-end connectivity validated — from public internet to database

---

## Infrastructure Components

| Component | Purpose |
|---|---|
| **Web Tier (NGINX)** | Handles incoming requests and forwards traffic to the application layer |
| **Internal ALB** | Distributes traffic across application servers and performs health checks |
| **Application Tier (Node.js)** | Hosts backend APIs and business logic |
| **Amazon RDS MySQL** | Provides persistent, Multi-AZ database storage |
| **NAT Gateway** | Enables outbound-only internet access for private resources |
| **Security Groups** | Controls and secures communication between infrastructure components |

---

## Deployment Guide

> High-level steps to reproduce this architecture.

1. **Create the VPC** (`10.0.0.0/16`) with public, private-app, and private-db subnets across two AZs — see [Network Design](#network-design).
2. **Attach an Internet Gateway** to the VPC and a **NAT Gateway** in a public subnet for private-subnet egress.
3. **Configure route tables**: public subnets route `0.0.0.0/0` → IGW; private subnets route `0.0.0.0/0` → NAT Gateway.
4. **Launch Web Tier EC2 instances** in the public subnets; install and configure **NGINX**.
5. **Launch App Tier EC2 instances** in the private app subnets; deploy the **Node.js** application and run it under **PM2**.
6. **Create an Internal ALB** targeting the App Tier on their application port, with a `/health` check path.
7. **Create a Public ALB** targeting the Web Tier, internet-facing.
8. **Provision Amazon RDS MySQL (Multi-AZ)** in the private DB subnets; restrict inbound access to the App Tier's security group only.
9. **Lock down Security Groups** end-to-end (see [Security Highlights](#security-highlights)).
10. **Validate connectivity**: confirm ALB health checks pass, and confirm the App Tier can read/write to RDS.

---

## Screenshots — Live on the AWS Console

<table>
<tr>
<td width="50%">

**VPC — 3-Tier Subnet Layout**
![VPC Subnet Layout](screenshots/vpc-subnet-layout.jpg)

</td>
<td width="50%">

**Route Tables, NAT Gateway & Internet Gateway**
![Route Tables](screenshots/route-tables-nat-igw.jpg)

</td>
</tr>
<tr>
<td width="50%">

**EC2 Instances Running Across AZs**
![EC2 Instances](screenshots/ec2-instances.jpg)

</td>
<td width="50%">

**Security Group — Web Traffic Rules**
![Security Groups](screenshots/security-groups.jpg)

</td>
</tr>
<tr>
<td width="50%">

**Target Group — Healthy App Server**
![Target Group Health](screenshots/target-group-health.jpg)

</td>
<td width="50%">

**Load Balancer Health Check Response**
![ALB Health Check](screenshots/alb-health-check-response.jpg)

</td>
</tr>
</table>

---

## Security Highlights

- **Database tier is fully private** — no public IP, and no route to the Internet Gateway.
- **Security groups follow least privilege**, chained by source security group rather than open CIDR ranges (e.g., the DB security group only accepts MySQL traffic from the App Tier's security group).
- **App Tier is unreachable directly from the internet** — it only accepts traffic from the Internal ALB.
- **Access to instances is keyless**, using AWS Systems Manager Session Manager instead of exposed SSH.

---

## Challenges Solved

- **ALB health checks were failing on the App Tier.** Root cause: the target group was configured for a different port than the one the Node.js app was actually listening on. Fixed by aligning the target group port (`4000`) with the application's real listen port — confirmed healthy in the target group console.
- **Application and database could not communicate.** Root cause: the RDS security group did not permit inbound traffic from the App Tier's security group. Fixed by adding an explicit SG-to-SG inbound rule scoped to the MySQL port.
- **Diagnosed and resolved security group misconfigurations** that were silently blocking inter-tier traffic between the Web and App layers.
- Validated **application-to-database connectivity** end-to-end after the fix.
- Managed **Node.js application process lifecycle** (start, restart, persistence across reboots) using PM2.
- Performed full **end-to-end traffic flow validation**, from public internet request through to a confirmed `/health` response.

---

## Cost Awareness

All EC2 instances were run on **t3.micro** to stay within AWS Free Tier limits. The main recurring cost in this design is the **NAT Gateway** (hourly + data processing charges) — a deliberate trade-off for realistic private-subnet networking rather than using free but less secure alternatives (e.g., NAT instances or public app-tier IPs).

---

## Skills Demonstrated

`AWS` `Linux` `Networking` `EC2` `VPC` `Load Balancing` `NGINX` `Node.js` `MySQL` `PM2` `Security Groups` `Troubleshooting` `Cloud Architecture`

---

## Future Enhancements

- [ ] Infrastructure as Code using **Terraform**
- [ ] CI/CD pipeline with **Jenkins** or **GitHub Actions**
- [ ] **Docker** containerization of the application tier
- [ ] Migration to **Amazon EKS** (Kubernetes)
- [ ] **CloudWatch** monitoring, dashboards, and alerting

---

## Author

**Afeeza Sadiq**
DevOps Engineer — building and breaking cloud infrastructure, one troubleshooting session at a time.

[![GitHub](https://img.shields.io/badge/GitHub-Afeeza--sadiq-181717?style=flat-square&logo=github)](https://github.com/Afeeza-sadiq)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Afeeza%20R-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/afeeza-r-2bba9434a)

---

<div align="center">

*If you found this project useful, consider ⭐ starring the repo.*

</div>
