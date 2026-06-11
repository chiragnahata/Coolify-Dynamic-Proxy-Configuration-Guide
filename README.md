# Coolify Dynamic Proxy Configuration Guide

This guide explains how to expose any service running on a server using **Coolify Proxy → Dynamic Configurations** with automatic SSL certificates from Let's Encrypt.

---

# Prerequisites

## 1. DNS Configuration

Create an A record pointing your subdomain to your server.

Example:

```dns
subdomain.example.com -> SERVER_IP
```

Verify:

```bash
dig subdomain.example.com +short
```

Expected:

```text
SERVER_IP
```

---

## 2. Coolify Proxy

Navigate to:

```text
Server
└── Proxy
    └── Dynamic Configurations
```

Create a new YAML file for each service (<service-name>.yml).

---

# Template 1: HTTP Backend

Use this template when the backend service is accessible via:

```text
http://SERVER_IP:PORT
```

## Configuration

```yaml
http:
  routers:
    app:
      rule: "Host(`subdomain.example.com`)"
      entryPoints:
        - https
      service: app
      tls:
        certResolver: letsencrypt

  services:
    app:
      loadBalancer:
        servers:
          - url: "http://SERVER_IP:PORT"
```

---

# Template 2: HTTPS Backend

Use this template when the backend service is accessible via:

```text
https://SERVER_IP:PORT
```

Examples:

* Portainer
* Authentik
* Services with self-signed certificates
* Internal HTTPS applications

## Configuration

```yaml
http:
  routers:
    app:
      rule: "Host(`subdomain.example.com`)"
      entryPoints:
        - https
      service: app
      tls:
        certResolver: letsencrypt

  services:
    app:
      loadBalancer:
        servers:
          - url: "https://SERVER_IP:PORT"
        serversTransport: insecureTransport

  serversTransports:
    insecureTransport:
      insecureSkipVerify: true
```

---

# Configuration Parameters

| Parameter               | Description                           |
| ----------------------- | ------------------------------------- |
| `subdomain.example.com` | Public domain users will access       |
| `SERVER_IP`             | IP address of the backend server      |
| `PORT`                  | Port on which the application listens |
| `app`                   | Any unique service name               |

---

# Example Workflow

Suppose an application is running on:

```text
http://SERVER_IP:3000
```

and should be accessible as:

```text
https://app.example.com
```

Steps:

1. Create DNS record:

```dns
app.example.com -> SERVER_IP
```

2. Create a dynamic configuration file using the HTTP template.

3. Save the file in Coolify Proxy.

4. Wait for Let's Encrypt certificate issuance.

5. Access:

```text
https://app.example.com
```

---

# Testing

## Verify DNS

```bash
dig subdomain.example.com +short
```

---

## Verify HTTPS

```bash
curl -I https://subdomain.example.com
```

Expected:

```text
HTTP/2 200
```

or

```text
HTTP/2 302
```

depending on the application.

---

# Troubleshooting

## 404 Page Not Found

Possible causes:

* Incorrect DNS record
* Host rule mismatch
* Dynamic configuration not loaded

Check:

```bash
docker logs coolify-proxy --tail 100
```

---

## 503 Service Unavailable

Possible causes:

* Backend application is down
* Incorrect port
* Backend not reachable

Verify:

```bash
curl http://SERVER_IP:PORT
```

or

```bash
curl -k https://SERVER_IP:PORT
```

---

## TLS Verification Errors

Example:

```text
tls: failed to verify certificate
```

Use the HTTPS Backend Template with:

```yaml
serversTransports:
  insecureTransport:
    insecureSkipVerify: true
```

---

# Quick Reference

### Backend uses HTTP

```yaml
url: "http://SERVER_IP:PORT"
```

### Backend uses HTTPS

```yaml
url: "https://SERVER_IP:PORT"
```

plus:

```yaml
serversTransport: insecureTransport
```

and:

```yaml
serversTransports:
  insecureTransport:
    insecureSkipVerify: true
```

---
## File Naming Convention

Each dynamic configuration must be saved as a separate file with the extension:

```text
.yml
```

Recommended naming format:

```text
<service-name>.yml
```

### Best Practices

* Use lowercase letters.
* Use hyphens (`-`) instead of spaces.
* Use one file per service.
* Use descriptive names matching the application.
* Always use the `.yml` extension.

---

# Summary

1. Create DNS record.
2. Determine whether backend uses HTTP or HTTPS.
3. Select the appropriate template.
4. Replace domain, IP, and port values.
5. Save configuration in Coolify Proxy.
6. Access the service through HTTPS with automatic SSL.
