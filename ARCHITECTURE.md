
# Detailed AWS Three-Tier Architecture Diagram

## 1. Detailed Logical Architecture

The architecture consists of **four EC2 instances** deployed inside an AWS VPC using a **defense-in-depth security model**:

* **Bastion Host** → Secure administrative access
* **Web Tier** → Public-facing HTTP/HTTPS server
* **Application Tier** → Private Node.js application server
* **Database Tier** → Private MySQL database server

---

```text
                                      INTERNET
                                          |
                                          |
                                  HTTP / HTTPS
                                   Port 80/443
                                          |
                                          ▼

                    +------------------------------------------------+
                    |                    AWS VPC                     |
                    |              CIDR: 10.0.0.0/16                 |
                    |                                                |
                    |                                                |
                    |  +------------------------------------------+  |
                    |  |          Availability Zone A              |  |
                    |  |                                          |  |
                    |  |                                          |  |
                    |  |  PUBLIC SUBNET                            |  |
                    |  |  CIDR: 10.0.1.0/24                       |  |
                    |  |                                          |  |
                    |  |        +----------------------+          |  |
                    |  |        |  Bastion Host        |          |  |
                    |  |        |  EC2 t3.small        |          |  |
                    |  |        |                      |          |  |
                    |  |        | Security Group:      |          |  |
                    |  |        | sg-bastion           |          |  |
                    |  |        +----------------------+          |  |
                    |  |                 ▲                        |  |
                    |  |                 |                        |  |
                    |  |             SSH 22                       |  |
                    |  |          YOUR_IP/32                      |  |
                    |  |                                          |  |
                    |  +------------------------------------------+  |
                    |                                                |
                    |                                                |
                    |  PRIVATE SUBNET                                |
                    |  CIDR: 10.0.2.0/24                             |
                    |                                                |
                    |        +----------------------+                |
                    |        |   Web Server         |                |
                    |        |   EC2 t3.small       |                |
                    |        |                      |                |
                    |        | Security Group:      |                |
                    |        | sg-web-tier          |                |
                    |        |                      |                |
                    |        | Public HTTP/HTTPS    |                |
                    |        +----------------------+                |
                    |                 |                              |
                    |                 | TCP 8080                     |
                    |                 | Web → Application            |
                    |                 ▼                              |
                    |                                                |
                    |        +----------------------+                |
                    |        | Application Server   |                |
                    |        | EC2 t3.medium        |                |
                    |        | Node.js Application  |                |
                    |        |                      |                |
                    |        | Security Group:      |                |
                    |        | sg-app-tier          |                |
                    |        +----------------------+                |
                    |                 |                              |
                    |                 | MySQL 3306                   |
                    |                 | App → Database               |
                    |                 ▼                              |
                    |                                                |
                    |        +----------------------+                |
                    |        | Database Server      |                |
                    |        | EC2 t3.medium        |                |
                    |        | MySQL Database       |                |
                    |        |                      |                |
                    |        | Security Group:      |                |
                    |        | sg-database          |                |
                    |        +----------------------+                |
                    |                                                |
                    +------------------------------------------------+

```

---

# 2. Component-Level Architecture

## VPC Layer

| Component         | Configuration   | Purpose                            |
| ----------------- | --------------- | ---------------------------------- |
| VPC               | 10.0.0.0/16     | Isolated AWS network               |
| Availability Zone | AZ-A            | Hosts application resources        |
| Public Subnet     | 10.0.1.0/24     | Bastion and public resources       |
| Private Subnet    | 10.0.2.0/24     | Application and database resources |
| Internet Gateway  | Attached to VPC | Provides internet access           |

---

# 3. EC2 Instance Placement

## A. Bastion Host

```
Public Subnet
      |
      |
+----------------+
| Bastion EC2    |
| t3.small       |
+----------------+
      |
      |
SSH 22
      |
      +----------------+
      |                |
      ▼                ▼
   Web EC2          App EC2
      |
      ▼
   Database EC2
```

### Security Group

**sg-bastion**

Inbound:

| Protocol | Port | Source     |
| -------- | ---- | ---------- |
| SSH      | 22   | YOUR_IP/32 |

Outbound:

| Protocol | Port | Destination |
| -------- | ---- | ----------- |
| SSH      | 22   | sg-web-tier |
| SSH      | 22   | sg-app-tier |
| SSH      | 22   | sg-database |

Purpose:

* Prevent direct SSH access
* Provide controlled administration point

---

# 4. Web Tier Architecture

```
Internet
    |
    |
 HTTP/HTTPS
    |
    ▼

+-----------------------+
| Web EC2 Instance      |
| t3.small              |
| Apache/Nginx          |
+-----------------------+

Security Group:
sg-web-tier
```

### Incoming Traffic

Allowed:

| Source     | Port | Purpose        |
| ---------- | ---- | -------------- |
| 0.0.0.0/0  | 80   | Website access |
| 0.0.0.0/0  | 443  | Secure HTTPS   |
| sg-bastion | 22   | Administration |

Blocked:

* Direct database access
* Direct application SSH

---

# 5. Application Tier Architecture

```
             Web Server
                 |
                 |
             TCP 8080
                 |
                 ▼

       +--------------------+
       | Node.js Server     |
       | EC2 t3.medium      |
       +--------------------+

       Security Group:
       sg-app-tier
```

### Incoming Traffic

Allowed:

| Source      | Port | Purpose              |
| ----------- | ---- | -------------------- |
| sg-web-tier | 8080 | Application requests |
| sg-bastion  | 22   | Management           |

Blocked:

* Internet access
* Web users directly accessing application

---

# 6. Database Tier Architecture

```
             Application Server
                     |
                     |
                  MySQL
                  3306
                     |
                     ▼

          +----------------+
          | Database EC2   |
          | MySQL Server   |
          | t3.medium      |
          +----------------+

          Security Group:
          sg-database
```

### Incoming Traffic

Allowed:

| Source      | Port | Purpose          |
| ----------- | ---- | ---------------- |
| sg-app-tier | 3306 | Database queries |
| sg-bastion  | 22   | Administration   |

Blocked:

* Internet users
* Web servers
* Unauthorized applications

---

# 7. Complete Network Flow

## User Request Flow

```
User Browser
      |
      |
HTTPS 443
      |
      ▼
Web Server
      |
      |
TCP 8080
      |
      ▼
Node.js Application
      |
      |
MySQL 3306
      |
      ▼
Database
```

---

## Administrator Access Flow

```
Administrator Laptop

       |
       |
   SSH 22
       |
       |
       ▼

Bastion Host

       |
       |
   SSH 22
       |
       |
       +--------------+
       |              |
       ▼              ▼

   Web Server     Application Server
                       |
                       |
                       ▼

                 Database Server
```

---

# 8. Security Isolation Model

```
                 PUBLIC INTERNET
                       |
                       |
              +----------------+
              | Web Tier       |
              | Public Access  |
              +----------------+
                       |
                  Only 8080
                       |
              +----------------+
              | Application    |
              | Private Tier   |
              +----------------+
                       |
                  Only 3306
                       |
              +----------------+
              | Database       |
              | Private Tier   |
              +----------------+
```

---

# 9. Architecture Characteristics

| Feature                | Implementation                            |
| ---------------------- | ----------------------------------------- |
| Network Isolation      | Separate security groups per tier         |
| Least Privilege        | Only required ports opened                |
| SSH Security           | Bastion-based access                      |
| Database Protection    | No public access                          |
| Application Protection | Only Web Tier communication allowed       |
| Scalability            | Additional EC2 instances can be added     |
| Availability           | Can be enhanced using Multi-AZ deployment |

---

This represents the **complete detailed architecture design** of the AWS environment described in the scenario.
