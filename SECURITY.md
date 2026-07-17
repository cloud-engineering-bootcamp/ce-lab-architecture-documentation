# Security Configuration

## Security Group

| Port | Protocol | Source | Purpose |
|-------|----------|---------|---------|
|22|TCP|My Public IP|SSH administration|
|80|TCP|0.0.0.0/0|Public HTTP access|

---

## Internal Ports

Port 8080

Only localhost can access it.

Reason:

Node.js should never be directly exposed to the Internet.

Only Nginx communicates with it.

---

## Reverse Proxy

Nginx listens on Port 80.

Node.js listens on Port 8080.

All external requests pass through Nginx.

---

## PM2

PM2 automatically restarts the application if it crashes.

---

## systemd

Automatically starts PM2 after reboot.

---

## Health Endpoint

GET /health

Allows monitoring tools to verify the application is running.