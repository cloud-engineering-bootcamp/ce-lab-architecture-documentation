**Security metrix**

**Security group (Inbound) Rules:**

| Security Group | Inbound Rule | Source      | Purpose                          | Justification                                      |
| -------------- | ------------ | ----------- | -------------------------------- | -------------------------------------------------- |
| sg-bastion     | SSH (22)     | YOUR_IP/32  | Administrator access             | Restricts SSH access only to trusted administrator |
| sg-bastion     | None         | -           | No public access                 | Reduces attack surface                             |
| sg-web-tier    | HTTP (80)    | 0.0.0.0/0   | Public website access            | Allows users to access application                 |
| sg-web-tier    | HTTPS (443)  | 0.0.0.0/0   | Secure web traffic               | Enables encrypted communication                    |
| sg-web-tier    | SSH (22)     | sg-bastion  | Server administration            | Prevents direct SSH exposure                       |
| sg-app-tier    | TCP 8080     | sg-web-tier | Web-to-application communication | Only web servers can access application            |
| sg-app-tier    | SSH (22)     | sg-bastion  | Administration                   | Controlled management access                       |
| sg-database    | MySQL 3306   | sg-app-tier | Database communication           | Only application layer can query database          |
| sg-database    | SSH 22       | sg-bastion  | Database maintenance             | Secure administrative access                       |



**Outbound Security Rules**

| Security Group | Destination                | Port       | Reason                          |
| -------------- | -------------------------- | ---------- | ------------------------------- |
| sg-bastion     | Web/App/DB Security Groups | SSH 22     | Administrative connections      |
| sg-web-tier    | sg-app-tier                | TCP 8080   | Forward requests to application |
| sg-web-tier    | Internet                   | HTTPS 443  | Updates/API communication       |
| sg-app-tier    | sg-database                | MySQL 3306 | Database queries                |
| sg-app-tier    | Internet                   | HTTPS 443  | Software updates                |
| sg-database    | Internet                   | HTTPS 443  | Updates and patches             |
