# Architecture

## Components

Internet
↓

AWS Security Group

↓

EC2 Instance (Amazon Linux 2023)

↓

Nginx Reverse Proxy

↓

Node.js Express Application

↓

PM2 Process Manager

↓

systemd Startup Service

---

## Deployment Flow

User sends HTTP request

↓

Nginx receives request on Port 80

↓

Nginx forwards request to localhost:8080

↓

Node.js Express processes request

↓

JSON response returned

---

## Health Check

Endpoint

/health

Returns

{
  "status":"healthy"
}

---

## Automatic Recovery

If the application crashes

↓

PM2 detects crash

↓

Application restarts automatically

---

## Reboot Recovery

EC2 reboots

↓

systemd starts PM2

↓

PM2 starts Node.js application

↓

Application becomes available automatically