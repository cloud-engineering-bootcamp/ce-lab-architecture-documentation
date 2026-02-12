# Proposed Improvements

This document outlines potential improvements that could be made to the current architecture if it were to be developed further or used in a production environment.

---

## 1. High Availability and Scalability

**Current State:**  
All EC2 instances are deployed in a single Availability Zone with no load balancing.

**Improvement:**  
Introduce an Application Load Balancer in front of the web tier and deploy instances across multiple Availability Zones.  
This would improve fault tolerance and allow the system to scale based on demand.

**Benefit:**  
- Reduced single points of failure  
- Improved availability and resilience  

---

## 2. Security Enhancements

**Current State:**  
SSH access is required for administration, and security is enforced using security groups only.

**Improvement:**  
Reduce or eliminate direct SSH access by using AWS Systems Manager Session Manager for administrative tasks.  
Further restrict security group rules where possible.

**Benefit:**  
- Reduced attack surface  
- Improved auditability of access  

---

## 3. Cost Optimisation

**Current State:**  
Multiple EC2 instances are running continuously in a development environment.

**Improvement:**  
Use smaller instance types where possible, consolidate roles for non-production environments, or introduce instance scheduling to stop resources when not in use.

**Benefit:**  
- Lower monthly AWS costs  
- More efficient resource usage  

---

## Summary

The current architecture is appropriate for a learning and development environment.  
These improvements would be necessary to support a secure, scalable, and cost-effective production deployment.
