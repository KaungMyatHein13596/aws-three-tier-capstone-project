# Three-Tier Web Application Architecture on AWS

A highly available, three-tier architecture design on AWS for a web application that accepts client requests, queries a MySQL database via an application layer, and returns data to the client.

![Three-Tier AWS Architecture](./Three_Tier_AWS.gif)

## Overview

This project documents a reference three-tier architecture built on AWS best practices, covering the networking, compute, and database layers. It reflects the standard AWS Solutions Architect reference pattern for highly available, internet-facing applications.

## Architecture Components

**Networking layer**
- Amazon VPC spanning two Availability Zones (AZ1, AZ2) for fault tolerance
- Public subnets (web tier) and private subnets (app tier, database tier) in each AZ
- Internet Gateway (IGW) for inbound/outbound internet traffic
- NAT Gateways (one per AZ) to allow private subnet instances outbound internet access (e.g. patching) without being publicly reachable
- Security groups scoping traffic between tiers (web, app, database)

**Compute layer**
- External Elastic Load Balancer (ELB) in the public subnet, distributing client traffic across web tier EC2 instances in an Auto Scaling group across both AZs
- Internal Elastic Load Balancer in the private subnet, distributing traffic from the web tier to app tier EC2 instances (also in an Auto Scaling group across both AZs)

**Database layer**
- Amazon RDS (MySQL) in Multi-AZ configuration
- Primary instance (read/write) in AZ1, synchronous standby replica in AZ2
- Automatic failover to the standby in case the primary becomes unavailable

## Traffic Flow

1. Internet client sends an HTTPS request, which enters the VPC through the Internet Gateway
2. The IGW routes the request to the external ELB
3. The external ELB distributes the request to a healthy EC2 web server in the public subnet (AZ1 or AZ2)
4. The web server forwards the request to the internal ELB
5. The internal ELB routes the request to an available EC2 app server in the private subnet
6. The app server queries the RDS MySQL primary instance for the requested data
7. The response travels back: RDS → app server → internal ELB → web server → external ELB → IGW → client

## Why These Services

- **VPC with public/private subnets** isolates the database and application tiers from direct internet exposure, reducing attack surface
- **Multi-AZ deployment** ensures the application survives the failure of a single Availability Zone
- **ELB + Auto Scaling** at both the web and app tiers allows the system to scale horizontally with demand and removes unhealthy instances automatically
- **RDS Multi-AZ** provides automated failover for the database layer without requiring manual intervention, minimizing downtime
- **NAT Gateway** allows private instances to reach the internet for updates without accepting inbound connections from it

## Notes

This design follows the standard AWS reference architecture pattern commonly taught in AWS Solutions Architect Associate (SAA-C03) training materials, adapted here as a hands-on learning project.

## Possible Next Steps

- Add ElastiCache (Redis) in front of RDS to reduce read load
- Add RDS read replicas for read-heavy workloads
- Implement Infrastructure as Code (Terraform / CloudFormation) for this design
- Add CloudWatch alarms and AWS WAF in front of the external ELB
