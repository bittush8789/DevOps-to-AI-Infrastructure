# Networking for AI Infrastructure Engineers

## Complete Theory + Commands + Practice Tasks + Answers (Ubuntu 22.04/24.04)

---

# 1. TCP/IP

## What is TCP/IP?

TCP/IP is the communication protocol suite used by the Internet.

### Layers

```text
Application Layer
│
Transport Layer
│
Internet Layer
│
Network Access Layer
```

---

## TCP

Transmission Control Protocol

Features:

- Reliable
- Connection Oriented
- Error Recovery
- Ordered Delivery

### TCP Handshake

```text
Client
  |
SYN
  |
Server
  |
SYN-ACK
  |
Client
  |
ACK
```

Connection Established

Examples:

- HTTPS
- SSH
- PostgreSQL
- MySQL

---

## UDP

User Datagram Protocol

Features:

- Fast
- No Handshake
- No Reliability

Examples:

- DNS
- Streaming
- Video Calls

---

## Check Network Configuration

### Show IP

```bash
ip addr
```

### Show Routing Table

```bash
ip route
```

### Show Network Interfaces

```bash
ip link show
```

---

## Practice Task 1

Find:

- Your IP Address
- Gateway
- Interface Name

### Answer

```bash
ip addr
ip route
```

---

## Practice Task 2

Check connectivity to Google DNS.

### Answer

```bash
ping 8.8.8.8
```

---

# 2. DNS

## What is DNS?

DNS converts:

```text
google.com
↓
142.250.x.x
```

Humans use names.

Computers use IP addresses.

---

## DNS Flow

```text
Browser
 ↓
Local Resolver
 ↓
Root DNS
 ↓
TLD DNS
 ↓
Authoritative DNS
 ↓
IP Returned
```

---

## DNS Records

### A Record

```text
google.com → 142.x.x.x
```

### AAAA Record

IPv6 Address

### CNAME

Alias

```text
www.example.com
→ example.com
```

### MX

Mail Server

### TXT

Verification Records

---

## Commands

### nslookup

```bash
nslookup google.com
```

### dig

Install

```bash
sudo apt install dnsutils -y
```

Lookup

```bash
dig google.com
```

### Reverse Lookup

```bash
dig -x 8.8.8.8
```

### Check Nameservers

```bash
dig NS google.com
```

---

## Practice Task 3

Find IP address of github.com.

### Answer

```bash
nslookup github.com
```

---

## Practice Task 4

Find MX records of gmail.com.

### Answer

```bash
dig MX gmail.com
```

---

# 3. HTTP / HTTPS

## HTTP

HyperText Transfer Protocol

Default Port:

```text
80
```

Not encrypted.

---

## HTTPS

Secure HTTP

Default Port:

```text
443
```

Encrypted using TLS.

---

## HTTP Request

```http
GET /api/users HTTP/1.1
Host: api.example.com
```

---

## HTTP Methods

| Method | Purpose |
|----------|----------|
| GET | Read |
| POST | Create |
| PUT | Update |
| PATCH | Modify |
| DELETE | Remove |

---

## Curl

### GET Request

```bash
curl https://google.com
```

### Headers Only

```bash
curl -I https://google.com
```

### Verbose Mode

```bash
curl -v https://google.com
```

---

## Practice Task 5

Check HTTP response headers.

### Answer

```bash
curl -I https://github.com
```

---

# 4. Load Balancing

## What is Load Balancer?

Distributes traffic across multiple servers.

```text
          Users
            |
      Load Balancer
      /          \
 App1           App2
```

Benefits:

- High Availability
- Scalability
- Fault Tolerance

---

## NGINX Load Balancer Example

```nginx
upstream backend {

 server 10.0.0.10;
 server 10.0.0.11;

}

server {

 location / {

   proxy_pass http://backend;

 }

}
```

---

## Practice Task 6

Install NGINX.

### Answer

```bash
sudo apt install nginx -y
```

---

# 5. Reverse Proxy

## What is Reverse Proxy?

Receives requests and forwards them to backend servers.

```text
Client
  |
NGINX
  |
Backend
```

---

## Example

```nginx
server {

 listen 80;

 location / {

   proxy_pass http://localhost:5000;

 }

}
```

---

## Practice Task 7

Forward traffic from port 80 to Flask app running on port 5000.

### Answer

```nginx
location / {

 proxy_pass http://localhost:5000;

}
```

---

# 6. VPN

## What is VPN?

Virtual Private Network

Creates an encrypted tunnel.

```text
Laptop
  |
Encrypted Tunnel
  |
Company Network
```

---

## Install WireGuard

```bash
sudo apt install wireguard -y
```

---

## Practice Task 8

Verify VPN interface.

### Answer

```bash
ip addr
```

Look for:

```text
wg0
```

---

# 7. SSL / TLS

## What is SSL/TLS?

Encrypts communication.

Used in:

- HTTPS
- APIs
- Kubernetes Ingress
- Service Mesh

---

## TLS Handshake

```text
Client Hello
Server Hello
Certificate
Key Exchange
Encrypted Session
```

---

## Check Certificate

```bash
openssl s_client -connect google.com:443
```

---

## Generate Self-Signed Certificate

```bash
openssl req \
-newkey rsa:4096 \
-nodes \
-keyout key.pem \
-x509 \
-days 365 \
-out cert.pem
```

---

## Practice Task 9

Check TLS certificate expiry.

### Answer

```bash
openssl s_client -connect github.com:443
```

---

# 8. Firewalls

## What is Firewall?

Controls incoming and outgoing traffic.

---

## Install UFW

```bash
sudo apt install ufw
```

Enable:

```bash
sudo ufw enable
```

Status:

```bash
sudo ufw status
```

Allow SSH:

```bash
sudo ufw allow 22
```

Allow HTTPS:

```bash
sudo ufw allow 443
```

---

## Practice Task 10

Allow:

- SSH
- HTTP
- HTTPS

### Answer

```bash
sudo ufw allow 22
sudo ufw allow 80
sudo ufw allow 443
```

---

# Interview Questions

### TCP vs UDP?

TCP is reliable and connection-oriented.

UDP is faster and connectionless.

### HTTPS Port?

```text
443
```

### HTTP Port?

```text
80
```

### Check Open Ports

```bash
ss -tulpn
```

### Check DNS

```bash
dig google.com
```

### Check SSL Certificate

```bash
openssl s_client -connect google.com:443
```

### Check Routing Table

```bash
ip route
```