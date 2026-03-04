# 3-Tier Highly Available Web Application on AWS

## 📖 Project Summary

This project demonstrates how to design and deploy a secure, highly available 3-tier web application architecture inside an Amazon VPC.

The architecture separates presentation, application, and database layers across multiple Availability Zones for fault tolerance.

---

## 🏗 Architecture Components

- Amazon VPC
- Public and Private Subnets
- Internet Gateway
- NAT Gateway
- EC2 (Application Layer)
- Amazon RDS (Primary + Read Replica)

---

## 🔒 Security Design

- Database deployed in private subnet
- No direct internet access to EC2
- NAT Gateway for controlled outbound traffic
- Multi-AZ deployment for high availability

---

## 🚀 Key Features

- Multi-AZ architecture
- Private database isolation
- Controlled internet access
- Horizontal scalability capability