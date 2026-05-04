Architecture Documentation

Project: Online Reservation Platform
Environment: AWS Cloud

1. Overview

This document describes the architecture of a cloud-based web application designed to support an online reservation platform. The system is built using a multi-tier architecture to ensure scalability, security, and high availability.

The application enables users to browse availability and make reservations through a web interface, supported by a backend service and database.

2. Architecture Summary

The system follows a three-tier architecture:

Presentation Layer (Web Tier): Handles HTTP requests and serves static content
Application Layer (App Tier): Processes business logic and API requests
Data Layer (Database Tier): Stores persistent data

Traffic flows from users through a load balancer to web servers, then to application servers, and finally to the database.

3. System Components
3.1 Networking
VPC: 10.0.0.0/16
Availability Zones: 2 (for high availability)
Public Subnets: Host web servers
Private Subnets: Host application servers and database

This structure isolates public-facing components from internal services.

3.2 Load Balancer
Type: Application Load Balancer (ALB)
Purpose: Distributes incoming HTTP traffic across multiple EC2 instances
Benefit: Improves availability and fault tolerance
3.3 Web Tier
Service: EC2
Instance Type: t3.small
Purpose:
Serve HTTP requests
Deliver static content

Web servers are deployed across multiple availability zones for redundancy.

3.4 Application Tier
Service: EC2
Instance Type: t3.medium
Runtime: Node.js
Purpose:
Execute business logic
Handle API requests
Process reservation data

This tier is isolated in private subnets for security.

3.5 Database Tier
Service: Amazon RDS (MySQL)
Deployment: Multi-AZ
Purpose: Store application data securely

The database is not publicly accessible and only accepts traffic from the application tier.

3.6 Security Groups

Security groups act as virtual firewalls controlling traffic between components.

ALB Security Group: Allows inbound HTTP (port 80) from the internet
Web Tier Security Group: Allows traffic only from ALB
App Tier Security Group: Allows traffic only from web tier (port 3000)
Database Security Group: Allows traffic only from app tier (port 3306)
SSH Access: Restricted to administrator IP

4. Data Flow
User sends request via browser
Request reaches Application Load Balancer
ALB routes request to web server
Web server forwards request to application server
Application server processes logic and queries database
Database returns data to application server
Response is returned to the user

5. High Availability Design
Resources are distributed across two availability zones
Multiple EC2 instances ensure redundancy
Load balancer automatically routes traffic to healthy instances

This design eliminates single points of failure.

6. Scalability

The architecture supports horizontal scaling:

Additional EC2 instances can be added to handle increased traffic
Auto Scaling Groups can dynamically adjust capacity

7. Security Design

Key security principles implemented:

Least privilege access: Each tier only communicates with required components
Network isolation: Private subnets protect backend services
Controlled access: SSH restricted to a specific IP
Layered security: Multiple security groups enforce boundaries

8. Cost Considerations

Primary cost drivers include:

EC2 instances (compute)
Load balancer
RDS database

Estimated monthly cost: ~$60–$120, depending on usage and scaling.

9. Assumptions
Traffic is moderate and suitable for t3 instance types
Application is stateless at the web/app layer
Database size and usage are within free/low-tier limits

10. Future Improvements
Implement Auto Scaling Groups for dynamic scaling
Enable HTTPS using SSL/TLS certificates
Introduce monitoring (CloudWatch) for performance insights
Optimize costs using Reserved Instances or smaller instance types

11. Conclusion

This architecture provides a secure, scalable, and highly available foundation for a web-based reservation system. The use of layered design, controlled network access, and distributed resources ensures reliability while allowing future growth and optimization.
