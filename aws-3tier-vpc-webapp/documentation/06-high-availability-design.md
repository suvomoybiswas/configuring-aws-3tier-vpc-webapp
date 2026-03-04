# High Availability Strategy

## Multi-AZ Deployment
Application and database tiers span two Availability Zones.

## Database Replication
Read replica configured in secondary AZ.

## Fault Tolerance
If AZ1 fails:
- Traffic routed to AZ2
- Read replica can be promoted