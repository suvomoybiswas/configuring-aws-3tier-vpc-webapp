# Security Design

## Security Groups

Load Balancer:
- Allow HTTP/HTTPS from Internet

Application Tier:
- Allow traffic only from Load Balancer

Database Tier:
- Allow MySQL/Postgres port only from Application tier

## Network ACLs

Configured for subnet-level control (optional enhancement).

## Key Security Principles

- Principle of least privilege
- Network isolation
- No public IPs on private resources