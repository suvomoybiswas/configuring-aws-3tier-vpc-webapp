# Routing and NAT Configuration

## Internet Gateway
Attached to VPC to allow public internet access.

## NAT Gateway
Deployed in public subnet.

## Route Tables
Public Subnet:
0.0.0.0/0 → Internet Gateway

Private Subnet:
0.0.0.0/0 → NAT Gateway