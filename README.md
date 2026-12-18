# Secure Web Application Deployment on AWS

Production-style web deployment on AWS with HTTPS, DNS, and load balancing — live at blazingteck.online.

**Skills demonstrated:** Amazon EC2 · Application Load Balancer · Route 53 · AWS Certificate Manager (ACM) · Amazon VPC · Target-group health checks · TLS/SSL

## Architecture

```
User → Route 53 (DNS) → Application Load Balancer (HTTPS) → EC2 web server in a custom VPC
```

## What I built

- Custom VPC with an EC2 web server
- Application Load Balancer distributing traffic to the web tier
- HTTPS end to end using an ACM-issued SSL/TLS certificate
- Route 53 DNS routing the domain to the load balancer
- Target-group health checks so traffic only reaches healthy instances

## Security

- TLS encryption via ACM certificate
- Traffic enters through the load balancer, not directly to the instance
- Health checks prevent routing to unhealthy targets

## Outcome

A secure, load-balanced website served over HTTPS on a custom domain — the standard entry pattern for production workloads on AWS.

---

*Built by [Michael Onyekachukwu](https://github.com/Blazingteck) — Cloud Engineer (AWS) & Technical Support Specialist.*
