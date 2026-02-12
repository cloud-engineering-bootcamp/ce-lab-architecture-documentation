# Cloud Engineering Lab – Architecture Documentation

This repository contains architecture documentation for a Week 2 AWS cloud engineering lab.  
The purpose of this documentation is to clearly describe the deployed infrastructure, security controls, costs, and potential improvements.

The environment represents a simple multi-tier application hosted on AWS and is intended for learning and demonstration purposes.

---

## Architecture Overview

The system is composed of four EC2 instances, each with a defined role:

- Bastion host for secure administrative access
- Web server handling HTTP/HTTPS traffic
- Application server running a Node.js application
- Database server accessible only from the application tier

Only the bastion host is publicly accessible.  
All other instances are deployed in private networking and protected using security groups.

A visual representation of the architecture is provided in `architecture-diagram.png`.

---

## Repository Contents

| File | Description |
|----|------------|
| `README.md` | Repository overview |
| `ARCHITECTURE.md` | Detailed architecture description |
| `architecture-diagram.png` | Architecture diagram |
| `SECURITY.md` | Security group configuration and access controls |
| `COSTS.md` | Estimated AWS cost analysis |
| `IMPROVEMENTS.md` | Proposed architectural improvements |

---

## Scope and Assumptions

- This is a development / lab environment
- All resources are deployed in a single AWS region and availability zone
- Costs are estimated and based on on-demand p
