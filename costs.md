# Cost Analysis

This document provides an estimated monthly cost breakdown for the Week 2 AWS deployment and highlights potential cost optimisation opportunities.

---

## Cost Assumptions

- Region: EU (London)
- Environment: Development / lab environment
- EC2 pricing based on on-demand usage
- Costs are approximate and rounded

---

## Monthly Cost Breakdown

### EC2 Instances

| Instance | Type | Quantity | Est. Monthly Cost |
|--------|------|----------|------------------|
| Bastion EC2 | t3.micro | 1 | ~$8 |
| Web EC2 | t3.micro | 1 | ~$8 |
| App EC2 | t3.micro | 1 | ~$8 |
| DB EC2 | t3.micro | 1 | ~$8 |

**EC2 Subtotal:** ~$32 / month

---

### Storage & Services

| Service | Purpose | Est. Monthly Cost |
|-------|--------|------------------|
| S3 | Application storage | ~$1–3 |
| CloudWatch | Metrics & alarms | ~$1–2 |
| IAM | Role-based access | Free |
| Security Groups | Network security | Free |
| VPC | Networking | Free |

---

## Estimated Total Monthly Cost

**Total Estimated Cost:**  
➡️ **~$35–40 per month**

---

## Cost Optimisation Opportunities

- Use fewer EC2 instances in development environments
- Stop instances when not in use to reduce compute costs
- Consider smaller instance types if performance allows
- Consolidate roles where appropriate for non-production use