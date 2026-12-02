# SafeLine WAF — Web Application Security Lab

![Lab](https://img.shields.io/badge/Environment-Isolated%20Lab-blue) ![Focus](https://img.shields.io/badge/Focus-Blue%20Team-2563eb) ![Status](https://img.shields.io/badge/Status-In%20Progress-orange)

## Project overview

This hands-on cybersecurity project explores deploying Chaitin SafeLine Web Application Firewall (WAF) as a reverse proxy in front of Damn Vulnerable Web Application (DVWA). The objective is to investigate how application-layer security controls detect and mitigate malicious HTTP traffic, while maintaining access for legitimate users.

The lab covers SQL injection, cross-site scripting (XSS), HTTP rate limiting, application-layer denial-of-service mitigation, IP access control, forwarded-header spoofing and security event investigation.

## Network architecture

![SafeLine WAF network architecture](architecture/network-diagram.png)

The diagram represents the intended architecture, not a verified network capture. Kali's address is the address used in the configured deny rule; confirm that it is the actual client address. Listener ports and backend mappings below are proposed lab values and should match the deployed configuration.

| Component | Role | Address / port |
|---|---|---|
| Kali Linux | Authorized test client | 192.168.56.101 (verify) |
| Ubuntu server | Docker host | 192.168.56.108 (example) |
| SafeLine | Protected application listener | dvwa.lab:8080 (example) |
| SafeLine management | Administration | HTTPS :9443 |
| DVWA | Private application backend | 127.0.0.1:4280 (proposed) |
| MariaDB | Application database | Private container network |

## Tools and technologies

- SafeLine WAF Community Edition — reverse proxy and web security controls
- Docker and Docker Compose — deployment and service management
- Ubuntu Server — WAF and application host
- Kali Linux — authorized client testing
- DVWA and MariaDB — intentionally vulnerable application and database
- cURL — controlled HTTP requests and response inspection
- OpenSSL — optional self-signed TLS certificate

## Implementation

### 1. Prepare the environment

Use an isolated virtual network. Install Docker Engine and the Compose plugin on Ubuntu following the [Docker installation guide](https://docs.docker.com/engine/install/ubuntu/).

```bash
sudo docker --version
sudo docker compose version
```

### 2. Deploy SafeLine

Follow the [official SafeLine installation documentation](https://docs.waf.chaitin.com/en/GetStarted/Deploy). Access the management console at `https://<server-ip>:9443` and complete administrator setup.

### 3. Deploy DVWA

```bash
git clone https://github.com/digininja/DVWA.git
cd DVWA
sudo docker compose up -d
sudo docker compose ps
curl -I http://127.0.0.1:4280
```

Verify the backend port is bound only to loopback (or otherwise restricted to the WAF). Do not expose DVWA to the public internet. Initialize the database through the application setup page once the protected route is working.

### 4. Configure the reverse proxy

Add DVWA to SafeLine using the following example configuration:

| Setting | Value |
|---|---|
| Domain | dvwa.lab |
| HTTP listener | 8080 |
| Upstream | http://127.0.0.1:4280 |
| TLS | Optional for the isolated lab |

The loopback upstream assumes the SafeLine proxy can reach the host loopback interface. Verify container networking; otherwise use a restricted, reachable private upstream. If HTTPS is enabled, import an appropriate lab certificate and private key. Never commit private keys to GitHub.

On Kali, map `dvwa.lab` to the actual Ubuntu host IP in `/etc/hosts`, then visit `http://dvwa.lab:8080` (or the configured HTTPS URL).

### 5. Configure protection policies

- Enable web attack detection and blocking for SQLi and XSS.
- Configure a bounded HTTP request-frequency policy, e.g. 10 requests per 10 seconds, with a temporary restriction if supported.
- Configure a deny rule matching the verified Kali source IP.
- Review allowlist rules and trusted proxy settings; do not trust arbitrary client-supplied forwarding headers.
- Review access and security events after each test.

## Security validation

Only test the isolated application. Use legitimate requests as a baseline before testing detection. Record the HTTP status, WAF event, observed source IP and policy hit count.

| Test | Expected outcome | Status |
|---|---|---|
| Legitimate HTTP traffic | Application accessible through WAF | To verify |
| SQL injection detection | Suspicious test input detected/blocked | Not documented |
| XSS detection | Suspicious test input detected/blocked | Not documented |
| Rate limiting | Configured threshold triggers restriction | Not documented |
| HTTP header spoofing | Untrusted forwarding header does not determine client identity | Not documented |
| IP blacklist | Matching client request denied | Troubleshooting |
| IP whitelist | Intended exception behaves as configured | Not documented |
| Backend isolation | Direct client access to DVWA unavailable | To verify |
| Event analysis | Relevant security event recorded | To verify |

### Observed issue: IP deny rule not matching

An enabled SafeLine deny rule named `blocking` was configured with `Source IP Equals 192.168.56.101`. Its displayed hit count was **0**, while access to DVWA from Kali reportedly remained possible.

Possible causes include direct backend access, a different client IP observed by SafeLine, policy scope or a conflicting allow rule. The root cause has not been confirmed.

Troubleshooting commands:

```bash
# Kali: verify network interfaces and protected endpoint
ip -br addr
curl -v http://dvwa.lab:8080/login.php

# Ubuntu: inspect container port exposure
sudo docker ps --format 'table {{.Names}}\t{{.Ports}}'
```

Compare the observed client IP in SafeLine's access logs with the rule, confirm the protected listener and verify that the deny policy applies to DVWA. Retest and record the actual outcome.

## Security lessons

A WAF is a defense-in-depth control, not a replacement for secure application development. Parameterized queries and context-aware output encoding remain essential. HTTP rate limiting can mitigate some application-layer floods, but cannot independently stop volumetric DDoS attacks that saturate upstream bandwidth. HTTP forwarding-header spoofing differs from network-layer IP spoofing. Preventing direct access to the origin is critical for effective WAF enforcement.

## Skills demonstrated / practiced

Linux administration, container deployment, reverse proxy architecture, web application security, access control, OWASP attack detection, security log analysis and defensive troubleshooting.

## Repository structure

```text
SafeLine-WAF-Lab/
├── README.md
├── architecture/
│   ├── network-diagram.png
│   ├── network-diagram.svg
│   └── network-diagram.dot
├── screenshots/
│   └── README.md
├── reports/
│   └── test-results.md
└── .gitignore
```

## References

- [SafeLine source repository](https://github.com/chaitin/SafeLine)
- [SafeLine documentation](https://docs.waf.chaitin.com/)
- [DVWA source repository](https://github.com/digininja/DVWA)
- [Docker documentation](https://docs.docker.com/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

## Disclaimer

This project is for educational, authorized defensive testing in an isolated environment. No third-party systems are targeted. Results are marked as pending until supported by actual test evidence.
