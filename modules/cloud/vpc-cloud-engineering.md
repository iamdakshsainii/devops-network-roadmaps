---
title: "VPC - Virtual Private Cloud and Networking"
slug: "vpc-cloud-engineering"
tags: "VPC,AWS,NETWORKING,SUBNETS,CLOUD-SECURITY"
description: "Design and build secure AWS VPC architectures - subnets, gateways, route tables, security groups, NACLs, peering, and endpoints for production workloads."
primaryKeyword: "aws vpc virtual private cloud"
---

## Understanding Why VPCs Exist

Before VPCs, every EC2 instance you launched was on a shared flat network where every AWS customer's resources could theoretically reach every other customer's resources. That is obviously not acceptable for production workloads. Razorpay cannot have their payment processing servers on the same network as someone else's crypto miner.

**VPC (Virtual Private Cloud)** is a logically isolated section of AWS where you launch resources in a virtual network you define and control. Your VPC is completely isolated from other customers' VPCs and from the public internet by default - you explicitly open connectivity only where needed.

### The mental model for VPCs

Think of a VPC as your own private data center inside AWS. You own the IP address space, you define the subnets, you control the routing. AWS provides the physical infrastructure, but the logical network is entirely yours.

    Your VPC (10.0.0.0/16) - ap-south-1
    ┌──────────────────────────────────────┐
    │  ap-south-1a    ap-south-1b    1c    │
    │  ┌──────────┐  ┌──────────┐         │
    │  │  Public  │  │  Public  │  ...     │
    │  │  Subnet  │  │  Subnet  │         │
    │  └──────────┘  └──────────┘         │
    │  ┌──────────┐  ┌──────────┐         │
    │  │  Private │  │  Private │  ...     │
    │  │  Subnet  │  │  Subnet  │         │
    │  └──────────┘  └──────────┘         │
    └──────────────────────────────────────┘

> 📌 **Remember:** A VPC spans all Availability Zones in a region automatically. Subnets within the VPC are AZ-specific. When you create a subnet, you assign it to exactly one AZ. Multi-AZ high availability comes from deploying resources across multiple subnets in multiple AZs.

---

## Designing CIDR Blocks for Production VPCs

Before you create a single resource, you must decide on your IP address space. This decision is permanent - you cannot change the primary CIDR of a VPC. Get it wrong and you will eventually either run out of IPs or have non-overlapping VPCs that cannot be peered.

### Rules for VPC CIDR planning

Use RFC 1918 private ranges only:
* `10.0.0.0/8` - largest range, best for organizations with many VPCs
* `172.16.0.0/12` - medium range
* `192.168.0.0/16` - smallest private range, avoid for AWS (too small)

AWS allows VPC CIDRs from `/16` (65,536 IPs) to `/28` (16 IPs). Always use `/16` for production VPCs.

### A multi-environment CIDR strategy

```text
Production VPC:    10.0.0.0/16   (ap-south-1)
Staging VPC:       10.1.0.0/16   (ap-south-1)
Dev VPC:           10.2.0.0/16   (ap-south-1)
DR VPC:            10.10.0.0/16  (ap-southeast-1)
```

With non-overlapping CIDRs, you can create VPC peering connections between any pair. If two VPCs have overlapping CIDRs, peering is impossible.

### Subnet sizing within a VPC

For a production VPC at `10.0.0.0/16` across 3 AZs:

```text
Public subnets (for ALBs, NAT Gateways, bastion hosts):
  10.0.0.0/24   - ap-south-1a  (251 IPs)
  10.0.1.0/24   - ap-south-1b  (251 IPs)
  10.0.2.0/24   - ap-south-1c  (251 IPs)

Private app subnets (for EC2 instances, ECS tasks):
  10.0.10.0/24  - ap-south-1a  (251 IPs)
  10.0.11.0/24  - ap-south-1b  (251 IPs)
  10.0.12.0/24  - ap-south-1c  (251 IPs)

Private data subnets (for RDS, ElastiCache, isolated from app layer):
  10.0.20.0/24  - ap-south-1a  (251 IPs)
  10.0.21.0/24  - ap-south-1b  (251 IPs)
  10.0.22.0/24  - ap-south-1c  (251 IPs)
```

> 💡 **Tip:** If you plan to run EKS (Kubernetes), your pods consume IP addresses too - one per pod. A 50-node cluster running 20 pods each needs 1,000 IP addresses for pods alone. For Kubernetes workloads, use `/18` or `/19` subnets (4,094 or 2,046 IPs) instead of `/24`.

---

## Internet Gateway and Public Subnets

Traffic from the internet cannot reach resources in your VPC by default. An **Internet Gateway (IGW)** is the door between your VPC and the public internet. Without it, nothing in your VPC can be reached from outside, and nothing inside can reach the internet.

A subnet is only "public" if:
1. An IGW is attached to the VPC
2. The subnet's route table has a route `0.0.0.0/0 -> IGW`
3. The resources in the subnet have public IP addresses

### Setting up internet connectivity

```bash
## Create the VPC
VPC_ID=$(aws ec2 create-vpc \
    --cidr-block 10.0.0.0/16 \
    --query 'Vpc.VpcId' --output text \
    --region ap-south-1)

aws ec2 modify-vpc-attribute --vpc-id ${VPC_ID} --enable-dns-hostnames

## Create public subnet in AZ-a
PUBLIC_SUBNET_1A=$(aws ec2 create-subnet \
    --vpc-id ${VPC_ID} \
    --cidr-block 10.0.0.0/24 \
    --availability-zone ap-south-1a \
    --query 'Subnet.SubnetId' --output text)

## Enable auto-assign public IP for instances in this subnet
aws ec2 modify-subnet-attribute \
    --subnet-id ${PUBLIC_SUBNET_1A} \
    --map-public-ip-on-launch

## Create and attach Internet Gateway
IGW_ID=$(aws ec2 create-internet-gateway \
    --query 'InternetGateway.InternetGatewayId' --output text)

aws ec2 attach-internet-gateway --vpc-id ${VPC_ID} --internet-gateway-id ${IGW_ID}

## Create public route table
PUBLIC_RT=$(aws ec2 create-route-table \
    --vpc-id ${VPC_ID} \
    --query 'RouteTable.RouteTableId' --output text)

## Add route to internet (0.0.0.0/0 -> IGW)
aws ec2 create-route \
    --route-table-id ${PUBLIC_RT} \
    --destination-cidr-block 0.0.0.0/0 \
    --gateway-id ${IGW_ID}

## Associate public subnet with public route table
aws ec2 associate-route-table \
    --subnet-id ${PUBLIC_SUBNET_1A} \
    --route-table-id ${PUBLIC_RT}
```

> **Note:** `--enable-dns-hostnames` is required if you want EC2 instances in the VPC to get DNS names like `ec2-52-66-10-20.ap-south-1.compute.amazonaws.com`. Without it, instances only have IP addresses, not hostnames.

---

## NAT Gateway - Private Subnets Reaching the Internet

Your app servers in private subnets need to download packages, call external APIs, and send data to S3. But they must not be directly reachable from the internet. **NAT Gateway** solves this - it allows outbound connections from private subnets while blocking inbound connections from the internet.

    App server (10.0.10.50)
          |
          | Outbound request to api.github.com
          v
    Route: 0.0.0.0/0 -> NAT Gateway
          |
    NAT Gateway (in public subnet, has Elastic IP)
          |
          | Translates source IP from 10.0.10.50 to Elastic IP
          v
    api.github.com sees the request from your Elastic IP
          |
    Response returns to Elastic IP -> NAT Gateway -> 10.0.10.50

### Setting up NAT Gateway for private subnets

```bash
## NAT Gateway needs an Elastic IP (static public IP)
ELASTIC_IP=$(aws ec2 allocate-address \
    --domain vpc \
    --query 'AllocationId' --output text)

## Create NAT Gateway in a public subnet (NOT a private subnet)
NAT_GW=$(aws ec2 create-nat-gateway \
    --subnet-id ${PUBLIC_SUBNET_1A} \
    --allocation-id ${ELASTIC_IP} \
    --query 'NatGateway.NatGatewayId' --output text)

## Wait for NAT Gateway to become available (takes 60-90 seconds)
aws ec2 wait nat-gateway-available --nat-gateway-ids ${NAT_GW}

## Create private route table and add NAT route
PRIVATE_RT=$(aws ec2 create-route-table \
    --vpc-id ${VPC_ID} \
    --query 'RouteTable.RouteTableId' --output text)

aws ec2 create-route \
    --route-table-id ${PRIVATE_RT} \
    --destination-cidr-block 0.0.0.0/0 \
    --nat-gateway-id ${NAT_GW}

## Associate private subnets with private route table
aws ec2 associate-route-table \
    --subnet-id ${PRIVATE_SUBNET_1A} \
    --route-table-id ${PRIVATE_RT}
```

> 🔴 **Common Mistake:** Creating the NAT Gateway in a private subnet instead of a public subnet. The NAT Gateway itself needs internet access to forward traffic. It must be in a subnet with an IGW route. Putting it in a private subnet creates an infinite loop with no internet connectivity.

> ⚠️ **Security:** NAT Gateway costs ~$32/month base plus $0.045/GB processed. If you have services making many external API calls or downloading large packages frequently, the data processing cost adds up. Use VPC endpoints for S3 and DynamoDB access from private subnets - they route traffic internally without going through NAT Gateway and have no data processing fee.

---

## Route Tables - How Traffic Moves Inside Your VPC

A **route table** is a set of rules that determines where network traffic goes. Every subnet must be associated with a route table. The route table is checked for every packet that needs to be forwarded.

### How route evaluation works

Routes are evaluated from most specific to least specific:

```text
Route Table for Private Subnets:

Destination        | Target
-------------------|-----------------
10.0.0.0/16       | local            <- VPC-internal traffic (always present)
10.1.0.0/16       | pcx-0abc123      <- peered VPC traffic
pl-63a5400a       | vpce-0abc123     <- S3 Gateway Endpoint
0.0.0.0/0         | nat-0abc123      <- all other traffic -> NAT Gateway
```

When an instance at `10.0.10.50` sends a packet to `10.0.0.100`:
* Match `10.0.0.0/16` (local) - route through the VPC fabric directly.

When the same instance sends a packet to `54.239.32.100` (an internet IP):
* No specific match - falls through to `0.0.0.0/0` - goes to NAT Gateway.

---

## Security Groups vs Network ACLs

Security groups and NACLs both control traffic, but at different layers with different behaviors. Knowing when to use each prevents security holes.

### Comparison

| Feature | :--- | Security Group | Network ACL |
|:---|:---|:---|:---|
| Scope | Resource-level | Subnet-level |
| State | Stateful | Stateless |
| Rules | Allow only | Allow and Deny |
| Evaluation | All rules evaluated | In order, stops at first match |
| Default | Deny all inbound | Allow all |

**Stateful** means the return traffic for allowed connections is automatically permitted. If you allow TCP port 80 inbound, the response on an ephemeral port is automatically allowed back out.

**Stateless** means you must explicitly allow both directions. If you allow TCP port 80 inbound in a NACL, you must also allow the ephemeral port range (1024-65535) outbound for the response to get back.

> 📌 **Remember:** For 95% of use cases, Security Groups are sufficient. NACLs are for coarse subnet-level blocking - like completely blocking an IP range from reaching an entire subnet. The stateless nature of NACLs makes them error-prone (engineers forget the return traffic rule). Use Security Groups as your primary control layer.

---

## VPC Peering and Private Connectivity

Your production VPC and your data analytics VPC need to communicate. Both are private. VPC Peering connects them over AWS's private network - no traffic leaves AWS and no internet connection is needed.

**VPC Peering** creates a direct network connection between two VPCs. Traffic routes through AWS's private network, not the internet. It works within a region (intra-region) or across regions (inter-region).

```bash
## Create a peering connection from prod VPC to analytics VPC
PEERING_ID=$(aws ec2 create-vpc-peering-connection \
    --vpc-id ${PROD_VPC_ID} \
    --peer-vpc-id ${ANALYTICS_VPC_ID} \
    --region ap-south-1 \
    --query 'VpcPeeringConnection.VpcPeeringConnectionId' \
    --output text)

## Accept the peering connection (must be done from the peer VPC's account)
aws ec2 accept-vpc-peering-connection \
    --vpc-peering-connection-id ${PEERING_ID}

## Add routes on both sides to route traffic through the peering
## From prod VPC: route analytics CIDR through peering
aws ec2 create-route \
    --route-table-id ${PROD_PRIVATE_RT} \
    --destination-cidr-block 10.1.0.0/16 \
    --vpc-peering-connection-id ${PEERING_ID}

## From analytics VPC: route prod CIDR through peering
aws ec2 create-route \
    --route-table-id ${ANALYTICS_PRIVATE_RT} \
    --destination-cidr-block 10.0.0.0/16 \
    --vpc-peering-connection-id ${PEERING_ID}
```

> ⚠️ **Security:** VPC Peering is not transitive. If VPC-A peers with VPC-B and VPC-B peers with VPC-C, VPC-A cannot reach VPC-C through VPC-B. Each pair needs its own peering connection. For hub-and-spoke topologies with many VPCs, use AWS Transit Gateway instead.

---

## Hands-on Lab - Build a Production-Grade Three-Tier VPC

Build a VPC with public, private app, and private data tiers across 2 AZs. This is the standard architecture for every production workload on AWS.

1. Create the VPC and enable DNS:
```bash
VPC_ID=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 --region ap-south-1 --query 'Vpc.VpcId' --output text)
aws ec2 modify-vpc-attribute --vpc-id ${VPC_ID} --enable-dns-hostnames
aws ec2 create-tags --resources ${VPC_ID} --tags Key=Name,Value=prod-vpc
echo "VPC: ${VPC_ID}"
```

2. Create subnets across 2 AZs:
```bash
## Public subnets
PUB_1A=$(aws ec2 create-subnet --vpc-id ${VPC_ID} --cidr-block 10.0.0.0/24 --availability-zone ap-south-1a --query 'Subnet.SubnetId' --output text)
PUB_1B=$(aws ec2 create-subnet --vpc-id ${VPC_ID} --cidr-block 10.0.1.0/24 --availability-zone ap-south-1b --query 'Subnet.SubnetId' --output text)

## Private app subnets
APP_1A=$(aws ec2 create-subnet --vpc-id ${VPC_ID} --cidr-block 10.0.10.0/24 --availability-zone ap-south-1a --query 'Subnet.SubnetId' --output text)
APP_1B=$(aws ec2 create-subnet --vpc-id ${VPC_ID} --cidr-block 10.0.11.0/24 --availability-zone ap-south-1b --query 'Subnet.SubnetId' --output text)

## Data subnets
DB_1A=$(aws ec2 create-subnet --vpc-id ${VPC_ID} --cidr-block 10.0.20.0/24 --availability-zone ap-south-1a --query 'Subnet.SubnetId' --output text)
DB_1B=$(aws ec2 create-subnet --vpc-id ${VPC_ID} --cidr-block 10.0.21.0/24 --availability-zone ap-south-1b --query 'Subnet.SubnetId' --output text)

echo "Public: ${PUB_1A} ${PUB_1B}"
echo "App: ${APP_1A} ${APP_1B}"
echo "Data: ${DB_1A} ${DB_1B}"
```

3. Create and attach Internet Gateway, configure public route table.
4. Create NAT Gateway in `${PUB_1A}`, configure private route table.
5. Create 3 security groups: `alb-sg` (80/443 from 0.0.0.0/0), `app-sg` (3000 from alb-sg), `db-sg` (5432 from app-sg).
6. Verify routing by launching instances and testing connectivity:
```bash
## From a public instance - should reach internet
curl -s https://api.github.com/zen

## From a private app instance - should reach internet via NAT
curl -s https://api.github.com/zen
## Should return a random quote if NAT routing works

## From private app instance - RDS in data subnet should be reachable
nc -zv 10.0.20.50 5432
```

**Expected result:** Internet is reachable from private instances through NAT Gateway. RDS in data subnets is reachable from app instances via security group rules. The public internet cannot reach app or data instances directly.

---

## Quick Reference and Common Mistakes

| Resource | :--- | Key fact |
|:---|:---|:---|
| IGW | One per VPC | Needed for public subnets |
| NAT Gateway | One per AZ (for HA) | In public subnet, routes private outbound |
| Route Table | One per subnet | Most specific route wins |
| Security Group | Resource-level | Stateful, allow only |
| NACL | Subnet-level | Stateless, allow and deny |

**Using one NAT Gateway for all AZs.** A single NAT Gateway has no cross-AZ redundancy. If `ap-south-1a` has an outage and your NAT Gateway is there, instances in `ap-south-1b` and `1c` lose internet access too. In production, create one NAT Gateway per AZ and associate each AZ's private subnets with their local NAT Gateway.

**Not separating app and data tiers into different subnets.** Putting your EC2 app servers and RDS databases in the same subnet makes security group isolation impossible - you cannot use SG references to restrict DB access. Always use distinct subnets (and ideally distinct route tables) for each tier.

**Forgetting to update route tables after creating NAT Gateway.** The NAT Gateway exists but traffic keeps going nowhere because the private route table still has no `0.0.0.0/0` route. Always create the route immediately after creating the NAT Gateway.

**Using NACLs as the primary security control.** Engineers add NACL deny rules to block individual IPs (like a brute-force attacker). But NACLs are stateless - you must also add outbound deny rules for ephemeral ports to prevent return traffic. This gets complex and error-prone. Use AWS WAF to block IPs at the ALB layer instead.

**Overlapping VPC CIDRs preventing peering.** If your production VPC uses `10.0.0.0/16` and you later realize your on-premise network also uses `10.0.0.0/16`, you cannot peer them or create a VPN. Plan CIDR allocations centrally at the start using an IP Address Management (IPAM) tool - AWS provides one natively in the VPC console.

