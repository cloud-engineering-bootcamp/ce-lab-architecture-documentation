**Component Inventory: Momthly Cost**

| Component                 | Type             | Size      | Purpose                            | Monthly Cost            |
| ------------------------- | ---------------- | --------- | ---------------------------------- | ----------------------- |
| Bastion Host              | EC2              | t3.small  | Secure administrative SSH gateway  | $15                     |
| Web Server                | EC2              | t3.small  | Public HTTP/HTTPS request handling | $15                     |
| Application Server        | EC2              | t3.medium | Runs Node.js application logic     | $30                     |
| Database Server           | EC2              | t3.medium | Stores application data (MySQL)    | $30                     |
| Security Groups           | 4 SGs            | N/A       | Network access control             | Free                    |
| Elastic IP (if used)      | Network Resource | N/A       | Public IP for Bastion/Web          | ~$3.60/month            |
| **Estimated Total** |                  |           |                                    | **~$93.60/month** |
