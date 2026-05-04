# Security Documentation

## 1. Overview

This document outlines the security design and configurations implemented in the cloud architecture. The system follows a layered security approach using network isolation, controlled access, and least privilege principles.

---

## 2. Security Principles

The architecture is designed based on:

* **Least Privilege Access:** Components only communicate where necessary
* **Network Segmentation:** Public and private subnets isolate resources
* **Defense in Depth:** Multiple layers of security controls
* **Restricted Access:** Administrative access limited to trusted IPs

---

## 3. Security Groups Configuration

### 3.1 Load Balancer Security Group

| Rule Type | Protocol | Port | Source    | Purpose                  |
| --------- | -------- | ---- | --------- | ------------------------ |
| Inbound   | HTTP     | 80   | 0.0.0.0/0 | Allow public web traffic |

**Justification:**
Public access is required for users to reach the application.

---

### 3.2 Web Server Security Group

| Rule Type | Protocol | Port | Source           | Purpose                      |
| --------- | -------- | ---- | ---------------- | ---------------------------- |
| Inbound   | HTTP     | 80   | Load Balancer SG | Accept traffic from ALB      |
| Inbound   | SSH      | 22   | Admin IP         | Secure administrative access |

**Justification:**
Web servers should only accept traffic from the load balancer, not directly from the internet.

---

### 3.3 Application Server Security Group

| Rule Type | Protocol | Port | Source        | Purpose                     |
| --------- | -------- | ---- | ------------- | --------------------------- |
| Inbound   | TCP      | 3000 | Web Server SG | Allow backend communication |

**Justification:**
Application servers are internal and should not be publicly accessible.

---

### 3.4 Database Security Group

| Rule Type | Protocol | Port | Source        | Purpose                    |
| --------- | -------- | ---- | ------------- | -------------------------- |
| Inbound   | MySQL    | 3306 | App Server SG | Allow database connections |

**Justification:**
Database access is restricted to the application layer only.

---

## 4. Network Security

* **VPC Isolation:** Entire system runs within a private network
* **Public Subnets:** Only web layer is exposed
* **Private Subnets:** Application and database layers are protected
* **No direct internet access** to backend systems

---

## 5. Access Control

* SSH access restricted to a **specific IP address**
* No public access to application or database servers
* Role-based access can be implemented using IAM (future improvement)

---

## 6. Data Protection

* Data stored in **Amazon RDS** (managed service)
* Database not publicly accessible
* Backup and recovery supported via AWS

---

## 7. Identified Risks

| Risk                  | Mitigation Strategy                |
| --------------------- | ---------------------------------- |
| Unauthorized access   | Restrict ports and IP ranges       |
| DDoS / traffic spikes | Use load balancer                  |
| Instance compromise   | Isolate tiers with security groups |
| Data exposure         | Keep database in private subnet    |

---

## 8. Future Security Improvements

* Enable **HTTPS (SSL/TLS)** for encrypted communication
* Implement **IAM roles** instead of SSH keys where possible
* Add **AWS WAF** for protection against web attacks
* Enable **logging & monitoring (CloudWatch, CloudTrail)**

---

## 9. Conclusion

The architecture applies strong foundational security practices by isolating system layers, restricting access, and minimizing exposure. Future improvements can further enhance protection and compliance.

