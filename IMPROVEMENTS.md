**Cost Optimization Opportunities**

**1. Replace Bastion EC2 with AWS Systems Manager Session Manager**

    Current: Bastion server costs ~$15/month

    Optimization: Use AWS Systems Manager Session Manager and Remove bastion instance

    Savings: Approximately $15/month

    Benefits: No exposed SSH port, better auditing and IAM-controlled access

**2. Use Reserved Instances/Savings Plans**

    Current: EC2 pricing is on-demand.

    Optimization: Purchase 1-year or 3-year Savings Plan

    Potential savings: 30–50% reduction in EC2 costs

**3. Move Database to Amazon RDS**

    Current:  Self-managed database EC2

    Improvement:  Use Amazon RDS MySQL

    Benefits:  Automated backups, monitoring, automatic patching and  high availability



# Architectural Improvement Plan

## Improvement 1: Add Load Balancer and Auto Scaling

    Current Issue: Single web server creates a single point of failure.

    Benefits: High availability, automatic traffic distribution and improved reliability

## Improvement 2: Implement Multi-AZ Architecture

    Current Issue: All servers are in one Availability Zone.

    Benefits: Disaster recovery, reduced downtime and better fault tolerance

## Improvement 3: Strengthen Security Monitoring

    Implement: AWS CloudTrail for API auditing, AWS GuardDuty for threat detection, AWS WAF for web attacks and Enable MFA for administrators

    Benefits: Better compliance, faster incident detection and reduced security risk
