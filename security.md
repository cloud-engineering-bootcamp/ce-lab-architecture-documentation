# Security Architecture

This document outlines the security controls implemented in the Week 2 AWS deployment, focusing on network access and instance-level protection.

---

## Security Group Strategy

The architecture uses role-based security groups to restrict network access between system components.  
Each EC2 instance has its own security group, aligned with its function within the architecture.

This approach limits access between tiers and reduces the overall attack surface.

## Security Groups Overview

### Bastion Security Group (`sg-bastion`)
**Purpose:** Secure administrative entry point

**Inbound Rules:**
- SSH (22)
  - Source: Admin public IP
  - Justification: Allows secure administrator access

**Outbound Rules:**
- All traffic allowed (default)

---

### Web Server Security Group (`sg-web`)
**Purpose:** Handle public web traffic

**Inbound Rules:**
- HTTP (80)
  - Source: 0.0.0.0/0
  - Justification: Allow public web access
- HTTPS (443)
  - Source: 0.0.0.0/0
  - Justification: Allow encrypted web traffic
- SSH (22)
  - Source: sg-bastion
  - Justification: Admin access via bastion only

**Outbound Rules:**
- All traffic allowed

---

### Application Server Security Group (`sg-app`)
**Purpose:** Application processing layer

**Inbound Rules:**
- Application traffic (8080)
  - Source: sg-web
  - Justification: Accept traffic only from web tier
- SSH (22)
  - Source: sg-bastion
  - Justification: Admin access via bastion

**Outbound Rules:**
- All traffic allowed

---

### Database Server Security Group (`sg-db`)
**Purpose:** Data storage layer

**Inbound Rules:**
- Database traffic
  - Source: sg-app
  - Justification: Only the application server can access the database
- SSH (22)
  - Source: sg-bastion
  - Justification: Admin access via bastion

**Outbound Rules:**
- All traffic allowed

---

## Public vs Private Access

- Only the bastion host is publicly accessible
- Web, application, and database instances are private
- No direct internet access to private instances is permitted

---

## Security Considerations

This security design prioritises:
- Least-privilege access
- Reduced attack surface
- Controlled administrative access

Further improvements are documented in `IMPROVEMENTS.md`.
