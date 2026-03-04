# Application Tier Design

## EC2 Deployment

- Instances deployed in private subnets
- No public IP assignment
- Outbound internet access via NAT Gateway

## Scaling Strategy

- Can integrate Auto Scaling Group
- Can integrate Application Load Balancer

## Responsibilities

- Process user requests
- Handle business logic
- Communicate with database tier