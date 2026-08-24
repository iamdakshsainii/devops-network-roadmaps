---
title: "Networking Fundamentals for Cloud Engineers"
slug: "networking-cloud-engineering"
tags: "NETWORKING,CLOUD,VPC,DNS,TCP-IP"
description: "Master networking concepts essential for cloud - IP addressing, CIDR, DNS, TCP/IP, HTTP, and security groups to design and debug cloud infrastructure."
primaryKeyword: "networking fundamentals for cloud engineers"
---

## Understanding IP Addressing and CIDR Notation

You are designing a new VPC for Flipkart's product search service. Someone asks: "Should we use 10.0.0.0/16 or 10.0.0.0/24?" If you cannot answer that immediately, every VPC you design in your career will have addressing mistakes that cannot be fixed without a full rebuild.

IP addressing is the foundation of every cloud network. Everything in AWS - your EC2 instances, RDS databases, Lambda functions in a VPC, ECS tasks, and Kubernetes pods - gets an IP address. How those addresses are organized determines whether your network is scalable, routable, and secure.

### How IPv4 addresses work

An **IPv4 address** is 32 bits written as four octets (groups of 8 bits), separated by dots. `10.0.1.50` is four numbers, each 0-255. The full address range is 0.0.0.0 to 255.255.255.255 - roughly 4.3 billion addresses.

Three ranges are reserved for private use (RFC 1918) - these addresses never route on the public internet:

| Range | :--- | Common use |
|:---|:---|:---|
| `10.0.0.0/8` | 10.x.x.x | Large private networks, VPCs |
| `172.16.0.0/12` | 172.16.x.x to 172.31.x.x | Medium networks |
| `192.168.0.0/16` | 192.168.x.x | Home/small office networks |

When you create an AWS VPC, you always use one of these private ranges. AWS assigns a public IP separately (from AWS's own public IP pool) when you need internet connectivity.

### CIDR notation - reading the slash number

**CIDR (Classless Inter-Domain Routing)** notation adds a slash and a number to an IP address to define a network range. The number (called the prefix length) tells you how many bits are fixed (the network part) and how many are variable (the host part).

    10.0.0.0/16

    Binary:  00001010.00000000.00000000.00000000
    Fixed:   ----------------  (first 16 bits)
    Free:                    ----------------  (last 16 bits)
    Hosts:   2^16 = 65,536 addresses

    10.0.1.0/24

    Fixed:   00001010.00000000.00000001  (first 24 bits)
    Free:                                --------  (last 8 bits)
    Hosts:   2^8 = 256 addresses

| CIDR | :--- | Total IPs | Usable IPs | Typical use |
|:---|:---|:---|:---|:---|
| `/16` | 10.0.0.0 - 10.0.255.255 | 65,536 | 65,531 | VPC CIDR block |
| `/24` | 10.0.1.0 - 10.0.1.255 | 256 | 251 | Subnet in a VPC |
| `/28` | 10.0.1.0 - 10.0.1.15 | 16 | 11 | Small subnet for load balancers |

> **Note:** AWS reserves 5 IP addresses per subnet - the network address, the VPC router, the DNS server, a reserved address, and the broadcast address. A /24 subnet gives you 256 - 5 = 251 usable IPs.

### Subnet planning for AWS

In AWS, you divide your VPC CIDR block into subnets across multiple Availability Zones. A well-designed VPC for a production app looks like:

    VPC: 10.0.0.0/16 (65,536 IPs total)
    
    ap-south-1a:
      Public subnet:   10.0.0.0/24  (251 IPs)
      Private subnet:  10.0.10.0/24 (251 IPs)
    
    ap-south-1b:
      Public subnet:   10.0.1.0/24  (251 IPs)
      Private subnet:  10.0.11.0/24 (251 IPs)
    
    ap-south-1c:
      Public subnet:   10.0.2.0/24  (251 IPs)
      Private subnet:  10.0.12.0/24 (251 IPs)

> 📌 **Remember:** Always design VPCs with room to grow. A `/16` gives you 256 possible `/24` subnets. If you start with a `/24` VPC, you can never expand it - you would need to rebuild. Start big, divide into small subnets.

---

## Understanding DNS - How Names Become IP Addresses

Your application calls `api.payments.razorpay.com`. Somewhere between that function call and a TCP connection to a server, a name becomes an IP address. When DNS breaks, everything breaks - and you need to know exactly what is happening to fix it.

**DNS (Domain Name System)** is a globally distributed database that maps human-readable names to IP addresses. It works as a hierarchy: your browser asks a resolver, which asks root servers, which direct it to the authoritative name server for that domain.

### The DNS lookup flow

Browser: "What's the IP for api.payments.razorpay.com?"
          |
          v
    Your OS resolver (checks local cache first)
          |
          v (cache miss)
    Recursive resolver (your ISP or 8.8.8.8)
          |
          v
    Root nameserver (.com zone)
          |
          v
    TLD nameserver (razorpay.com zone)
          |
          v
    Authoritative nameserver (returns: 52.66.10.20)
          |
          v
    Browser: connects to 52.66.10.20

### DNS record types for cloud engineers

| Record | :--- | Example | Purpose |
|:---|:---|:---|:---|
| `A` | Maps name to IPv4 | `app.zerodha.com -> 52.66.10.20` | Most common |
| `AAAA` | Maps name to IPv6 | `app -> 2406:da1a::1` | IPv6 |
| `CNAME` | Alias to another name | `www -> app.zerodha.com` | Redirects |
| `MX` | Mail server | `zerodha.com -> mail.zerodha.com` | Email |
| `TXT` | Arbitrary text | SPF, DKIM records | Verification |
| `NS` | Nameserver delegation | Delegates zone to Route 53 | DNS management |
| `SOA` | Start of Authority | Zone metadata | Required for every zone |

### Debugging DNS from the command line

```bash
## Look up A record for a domain
dig api.zerodha.com

## Query a specific DNS server (useful when testing Route 53 changes)
dig @8.8.8.8 api.zerodha.com

## Get all DNS records for a domain
dig api.zerodha.com ANY

## Trace the full DNS lookup chain from root servers
dig +trace api.zerodha.com

## Simple lookup (like nslookup but more informative)
host api.zerodha.com

## Check which nameservers are authoritative for a domain
dig NS zerodha.com
```

> **Note:** `dig +trace` starts from the root DNS servers and shows you every step of the resolution. This is the definitive tool when debugging DNS propagation issues or when you need to confirm a Route 53 record change has propagated globally.

### Private DNS in AWS VPCs

When you create a VPC, AWS provides a built-in DNS resolver at the base VPC CIDR + 2 address. For a VPC at `10.0.0.0/16`, the resolver is at `10.0.0.2`.

AWS uses this resolver for:
* Private DNS hostnames for EC2 instances (`ip-10-0-1-50.ap-south-1.compute.internal`)
* RDS endpoint resolution within the VPC
* Route 53 Private Hosted Zones - your own internal domains

```bash
## Check the hostname assigned to an EC2 instance
hostname -f
## ec2-ip-10-0-1-50.ap-south-1.compute.internal

## Resolve an RDS endpoint from within the VPC
dig mydb.cxxxxxxx.ap-south-1.rds.amazonaws.com
## Returns a private IP like 10.0.10.15
```

> 🔴 **Common Mistake:** RDS endpoints always resolve to private IPs when accessed from within the same VPC. If you try to connect to an RDS endpoint from outside the VPC without proper peering or VPN, the IP returned is private and your connection will fail. This is a feature, not a bug.

---

## How TCP/IP Works and Why It Matters for Cloud

Swiggy's order service sends a request to the payment service. That request travels through TCP. When it fails - timeout, connection refused, packet loss - the symptoms are different for each failure mode. Cloud engineers who understand TCP can diagnose these failures. Those who do not spend hours guessing.

**TCP/IP** is the protocol stack that powers almost all internet and cloud communication. IP handles addressing and routing. TCP handles reliable, ordered delivery with retransmission.

### The TCP three-way handshake

Before any data is sent, TCP establishes a connection:

    Client                    Server
      |                         |
      |------- SYN ------------>|  "I want to connect"
      |<------ SYN-ACK ---------|  "OK, I acknowledge your SYN"
      |------- ACK ------------>|  "I acknowledge your SYN-ACK"
      |                         |
      |===== data flows ========|

If the SYN never gets a SYN-ACK back, you get a **connection timeout**. If the server sends a RST (reset) instead of SYN-ACK, you get **connection refused**. These two error messages tell you completely different things.

### Connection refused vs connection timeout

* **Connection refused** - the server received the packet and actively rejected it. The port is not listening. This means the service is not running or the port is wrong.
* **Connection timeout** - the packet never reached the server, or the response never came back. This means a security group is blocking, there is no route, or the server is dead.

```bash
## Test if a port is open and listening (connection refused = port closed, timeout = blocked)
curl -v --connect-timeout 5 http://10.0.1.50:3000

## More direct TCP check
nc -zv 10.0.1.50 3000
## nc: succeeded - port is open
## nc: Connection refused - port is closed
## (hangs for timeout) - port is firewalled

## Check which ports a process is listening on
ss -tlnp | grep node
## LISTEN 0 511 0.0.0.0:3000 *:* users:(("node",pid=12345))

## See all active TCP connections
ss -tnp
```

> **Note:** `ss` is the modern replacement for `netstat`. It is faster and always available on current Linux distributions. `ss -tlnp` shows Listening TCP sockets with process names.

### Common ports every cloud engineer knows

| Port | :--- | Protocol | Service |
|:---|:---|:---|:---|
| 22 | TCP | SSH | Remote server access |
| 80 | TCP | HTTP | Web traffic (unencrypted) |
| 443 | TCP | HTTPS | Web traffic (encrypted) |
| 3306 | TCP | MySQL | MySQL/Aurora connections |
| 5432 | TCP | PostgreSQL | Postgres connections |
| 6379 | TCP | Redis | Redis/ElastiCache |
| 8080 | TCP | HTTP-alt | App servers, Kubernetes API |
| 9200 | TCP | Elasticsearch | ES HTTP API |
| 27017 | TCP | MongoDB | MongoDB connections |

---

## Understanding HTTP and Load Balancers

Every API call your application makes uses HTTP. Understanding what happens at the HTTP layer - headers, status codes, methods - is fundamental to debugging application issues, configuring load balancers, and reading access logs.

### HTTP fundamentals for cloud engineers

**HTTP (HyperText Transfer Protocol)** is a request-response protocol. Every interaction is: client sends a request with a method, path, headers, and optional body. Server responds with a status code, headers, and optional body.

```text
GET /api/v1/orders/ORD-12345 HTTP/1.1
Host: api.swiggy.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Content-Type: application/json

---

HTTP/1.1 200 OK
Content-Type: application/json
X-Request-ID: req-abc123
Cache-Control: no-cache

{"order_id": "ORD-12345", "status": "DELIVERED"}
```

### HTTP status codes you will debug constantly

| Code | :--- | Meaning | What to check |
|:---|:---|:---|:---|
| 200 | OK | Success | Nothing |
| 201 | Created | Resource created | Normal for POST |
| 301/302 | Redirect | URL moved | Check redirect chain |
| 400 | Bad Request | Invalid request body | Client bug |
| 401 | Unauthorized | Missing or invalid auth | Check tokens |
| 403 | Forbidden | Auth OK but no permission | IAM/RBAC issue |
| 404 | Not Found | Path does not exist | Route missing |
| 429 | Too Many Requests | Rate limited | Check limits |
| 500 | Internal Server Error | App crashed | Check app logs |
| 502 | Bad Gateway | Load balancer can't reach backend | App down |
| 503 | Service Unavailable | No healthy backends | All pods down |
| 504 | Gateway Timeout | Backend too slow | App hung/overloaded |

> 📌 **Remember:** 502 means the load balancer (ALB/nginx) received an invalid response from the backend. 504 means the backend did not respond in time. These two are the most common ALB errors in production - they almost always mean the app is down or overloaded, not a load balancer problem.

### How AWS Application Load Balancers work

Internet User
          |
          v
    ALB (in public subnets, across 2+ AZs)
          |
          | Health checks every 30s
          |
          v
    Target Group (EC2 instances or ECS tasks in private subnets)
          |
          +--- Instance 10.0.10.20 (HEALTHY)
          +--- Instance 10.0.10.21 (HEALTHY)
          +--- Instance 10.0.10.22 (UNHEALTHY - removed from rotation)

The ALB continuously health-checks each target by sending an HTTP GET to a configured path (like `/health`). If a target fails 2 consecutive checks, it is marked unhealthy and traffic stops routing to it.

```bash
## Curl with headers - see exactly what the ALB returns
curl -v https://api.razorpay.com/health

## Test the health check endpoint directly on a backend instance
curl http://10.0.10.20:3000/health
## Expected: HTTP 200 with {"status": "ok"}

## Check ALB access logs (requires S3 logging enabled)
## Each line has: timestamp, client-ip, target-ip, request, status, response-time
aws s3 cp s3://razorpay-alb-logs/2026/08/13/ ./logs/ --recursive
```

---

## Security Groups and Network ACLs

Security groups are stateful virtual firewalls that control traffic to and from AWS resources. Every EC2 instance, RDS database, ECS task, and Lambda in a VPC has at least one security group. Misconfiguring them is the most common cause of "I can't connect" issues in AWS.

### How security groups work

A security group has inbound rules and outbound rules. Each rule specifies:
* Protocol (TCP, UDP, ICMP)
* Port or port range
* Source (for inbound) or destination (for outbound) - an IP range, another security group, or anywhere

**Security groups are stateful.** If you allow inbound traffic on port 80, the response traffic is automatically allowed back out - you do not need an outbound rule for the response. This is different from NACLs.

```bash
## Check what security groups are attached to your EC2 instance (run on the instance)
curl -s http://169.254.169.254/latest/meta-data/security-groups

## Using AWS CLI - describe a security group's rules
aws ec2 describe-security-groups \
    --group-ids sg-0abc123def456 \
    --region ap-south-1 \
    --query 'SecurityGroups[0].IpPermissions'
```

### Correct security group design

Instead of allowing IP ranges, use **security group references** to allow traffic between services. This is more secure and maintenance-free:

    ALB Security Group (sg-alb):
      Inbound:  443 from 0.0.0.0/0 (internet traffic)
      Outbound: 3000 to sg-app (only to app security group)
    
    App Security Group (sg-app):
      Inbound:  3000 from sg-alb (only from ALB)
      Outbound: 5432 to sg-db (only to database)
    
    DB Security Group (sg-db):
      Inbound:  5432 from sg-app (only from app tier)
      Outbound: (nothing needed - stateful)

> ⚠️ **Security:** Never set inbound `0.0.0.0/0` (all traffic) on security groups for RDS, Redis, or your app's backend port. These must only accept traffic from your ALB or app security group. The only resource that should have `0.0.0.0/0` on port 443 is your load balancer.

### Quick connectivity debug workflow

When you cannot connect from Service A to Service B in AWS:

```bash
## Step 1: Is the target service running and listening?
## SSH to the target instance and check:
ss -tlnp | grep <port>

## Step 2: Is there a route? Check if the subnets can talk
## (same VPC = routable by default, different VPC = needs peering)

## Step 3: Check security groups on BOTH ends
## Source: Does it allow outbound on that port?
## Destination: Does it allow inbound from the source SG?

## Step 4: Check NACLs - are there stateless deny rules?
## NACLs are processed in order - a DENY at rule 100 blocks all following ALLOWs

## Step 5: Test directly with nc or curl from the source instance
nc -zv <target-ip> <port>
```

---

## Hands-on Lab - Network Debugging on a Two-Tier AWS Setup

Work through these steps to practice networking debugging. You need two EC2 instances in the same VPC - a "web" instance in a public subnet and a "db" instance in a private subnet.

1. From your local machine, verify the public instance is reachable:
```bash
nc -zv <web-instance-public-ip> 22
## Expected: Connection to xx.xx.xx.xx 22 port [tcp/ssh] succeeded!
```

2. SSH into the web instance and try to reach the db instance on port 5432:
```bash
ssh -i cloud-lab-key.pem ubuntu@<web-public-ip>

## From inside the web instance:
nc -zv 10.0.10.50 5432
## If this hangs -> security group on db instance is blocking
## If "Connection refused" -> port 5432 not listening on db instance
```

3. Check the db instance's security group via AWS CLI:
```bash
aws ec2 describe-security-groups \
    --filters "Name=tag:Name,Values=db-security-group" \
    --region ap-south-1 \
    --query 'SecurityGroups[0].{ID:GroupId,Rules:IpPermissions}'
```

4. From the web instance, run a DNS lookup to validate internal DNS works:
```bash
## Resolve the private DNS name of the db instance
dig ip-10-0-10-50.ap-south-1.compute.internal
## Should return 10.0.10.50

## Confirm the VPC DNS resolver is at VPC CIDR + 2
cat /etc/resolv.conf
## nameserver 10.0.0.2
```

5. Test HTTP connectivity and inspect headers:
```bash
## Test your ALB endpoint
curl -v https://your-alb-dns.ap-south-1.elb.amazonaws.com/health

## Look for these in the response:
## < HTTP/1.1 200 OK
## < X-Amzn-Trace-Id: Root=1-...
```

**Expected result:** You can reach the web instance on port 22, the web instance can reach the db instance on port 5432 (once security groups are correct), and DNS resolves internal hostnames correctly.

---

## Quick Reference and Common Mistakes

| Command | :--- | Purpose |
|:---|:---|:---|
| `dig @8.8.8.8 domain.com` | Query Google's DNS for a record | |
| `dig +trace domain.com` | Trace full DNS resolution chain | |
| `nc -zv host port` | Test if a TCP port is open | |
| `ss -tlnp` | Show all listening ports with processes | |
| `ss -tnp` | Show all established TCP connections | |
| `curl -v URL` | Make HTTP request with full headers | |
| `ip route show` | Show routing table | |
| `ip addr show` | Show all network interfaces and IPs | |

**Using /24 for a VPC and running out of IPs.** A /24 gives 251 usable IPs. An EKS cluster with 50 nodes and 10 pods each needs 550 IPs just for pods. Start VPCs at /16, subnets at /24. You cannot expand a VPC CIDR after creation.

**Confusing security groups with NACLs.** Security groups are stateful and attached to resources. NACLs are stateless and attached to subnets. For most use cases, security groups are all you need. NACLs are for coarse subnet-level blocking - adding an extra layer is usually complexity without benefit unless you have compliance requirements.

**Diagnosing timeouts without checking both security groups.** When you cannot connect from A to B, engineers check B's inbound rules but forget A's outbound rules. By default, new security groups have an outbound allow-all rule. If that was removed, A cannot initiate connections to anything.

**Hard-coding IP addresses instead of DNS names.** EC2 instances can get new IPs if they stop and start. RDS failovers change which instance is primary. Always use DNS names - never hard-code IPs in application config. Use Route 53, service discovery, or RDS endpoint hostnames.

**Forgetting that RDS endpoints resolve to private IPs.** If you try to connect to an RDS endpoint from your laptop without a VPN or bastion, it will either fail to resolve or return a private IP your machine cannot route to. RDS should only be accessible from within the VPC.

