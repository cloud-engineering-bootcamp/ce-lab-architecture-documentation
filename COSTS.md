# Cost Analysis

## 1. Overview

This document provides an estimate of the monthly costs associated with the deployed architecture, along with optimization opportunities.

---

## 2. Cost Breakdown

| Component     | Service | Size        | Estimated Monthly Cost |
| ------------- | ------- | ----------- | ---------------------- |
| Web Server    | EC2     | t3.small    | $15                    |
| Application   | EC2     | t3.medium   | $30                    |
| Load Balancer | ALB     | N/A         | $18                    |
| Database      | RDS     | db.t3.micro | $15–$25                |
| Data Transfer | AWS     | N/A         | ~$5                    |

---

## 3. Total Estimated Cost

**Total: ~$80 – $100 per month**

Costs may vary depending on usage, region, and traffic.

---

## 4. Cost Drivers

The main contributors to cost are:

* Compute resources (EC2 instances)
* Database service (RDS)
* Load balancing
* Data transfer

---

## 5. Cost Optimization Opportunities

### 5.1 Right-Sizing Instances

* Use smaller instances (e.g., t3.micro) for low traffic
* Avoid over-provisioning

---

### 5.2 Auto Scaling

* Scale down during low traffic
* Scale up only when needed
* Reduces unnecessary compute costs

---

### 5.3 Reserved Instances / Savings Plans

* Commit to long-term usage
* Reduce EC2 costs by up to 30–60%

---

### 5.4 Turn Off Idle Resources

* Stop unused instances during development
* Avoid paying for unused compute time

---

### 5.5 Use Managed Services Efficiently

* Optimize database size and storage
* Use lower-tier RDS where possible

---

## 6. Cost vs Performance Trade-Off

* More instances = higher availability but increased cost
* Fewer instances = lower cost but higher risk of downtime

The current setup balances reliability and cost for moderate traffic.

---

## 7. Future Cost Improvements

* Implement Auto Scaling for dynamic cost control
* Introduce serverless components (e.g., Lambda) where applicable
* Monitor usage with AWS Cost Explorer

---

## 8. Conclusion

The architecture is cost-efficient for a scalable web application while maintaining high availability. With optimization strategies, costs can be further reduced without compromising performance.

