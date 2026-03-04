# High Availability Design

## Multi-AZ Strategy

- Application layer deployed in two AZs
- Database replication across AZs

## Failure Scenarios

If AZ1 fails:
- Traffic routed to AZ2
- Read replica can be promoted

## Eliminated Single Points of Failure

- No database in public subnet
- No direct internet to EC2