---
term: Access Tier
slug: azure-access-tier
cluster: microsoft-azure
---
A setting on blob storage that determines the cost and retrieval latency of stored data, offered as Hot (frequent access), Cool (infrequent, 30+ day retention), and Archive (rare access, hours-long rehydration).

+++
## Access Tier

Access tiers let you pay less for storage in exchange for slower or costlier retrieval.

### Why It Matters in Production
Zerodha keeps the last 90 days of trade confirmation PDFs in Hot tier for instant download, moves 90-day to 3-year-old records to Cool, and archives anything older than 3 years to Archive tier for regulatory retention.

```bash
az storage blob set-tier --account-name zerodhaprodstorage \
  --container-name trade-confirmations \
  --name 2023/jan/confirmation-8821.pdf --tier Archive
```

> 🔴 **Common Mistake:** Setting rarely-accessed logs to Cool tier but forgetting the early-deletion penalty — Cool has a minimum 30-day retention charge even if deleted sooner.
===
---
term: App Service Plan
slug: azure-app-service-plan
cluster: microsoft-azure
---
The underlying compute resource (VM tier and instance count) that hosts one or more Azure App Service web apps, determining available features, scaling limits, and cost.

+++
## App Service Plan

An App Service Plan defines the compute tier and instance count backing your web apps — multiple apps can share the same plan to save cost.

### Why It Matters in Production
Zerodha runs its internal admin dashboards on a shared Standard-tier App Service Plan, while the customer-facing trading API sits on a dedicated Premium plan for guaranteed capacity.

```bash
az appservice plan create --name zerodha-internal-plan \
  --resource-group zerodha-prod-rg --sku S1 --number-of-workers 2
```

> 📌 **Remember:** Scaling an App Service Plan scales every app hosted on it — isolate performance-critical apps onto their own plan.
===
---
term: Application Gateway
slug: application-gateway-azure
cluster: microsoft-azure
---
A Layer 7 (HTTP/HTTPS) load balancer and web traffic manager that supports URL-based routing, SSL termination, and an integrated Web Application Firewall, used for HTTP-aware application traffic distribution.

+++
## Application Gateway

Application Gateway understands HTTP — it can route `/api/*` to one backend pool and `/static/*` to another, terminate TLS, and block common web attacks via its built-in WAF.

### Why It Matters in Production
PhonePe routes traffic through Application Gateway with WAF enabled in Prevention mode, blocking common SQLi and XSS payloads before they ever reach the application backend pool.

```bash
az network application-gateway create --resource-group phonepe-prod-rg \
  --name phonepe-appgw --sku WAF_v2 --capacity 2 \
  --vnet-name phonepe-prod-vnet --subnet appgw-subnet
```

> ⚠️ **Security:** Always enable WAF in "Prevention" mode for production — "Detection" mode only logs attacks without blocking them.
===
---
term: Availability Set
slug: azure-availability-set
cluster: microsoft-azure
---
A logical grouping of VMs within a datacenter that spreads them across separate fault domains and update domains, protecting against hardware failures and planned host maintenance taking down all instances at once.

+++
## Availability Set

An Availability Set ensures VMs in the same application tier don't all sit on the same physical rack or get rebooted for host patching at the same time.

### Why It Matters in Production
Razorpay places its payment-gateway VM pool in an Availability Set so a single rack power failure or Azure host-patching cycle never takes down every instance simultaneously.

```bash
az vm availability-set create --name payments-avset \
  --resource-group razorpay-prod-rg --platform-fault-domain-count 3 \
  --platform-update-domain-count 5
```

> 📌 **Remember:** Availability Sets protect against datacenter-level hardware/maintenance failures, not zone or region-level outages — use Availability Zones for that.
===
---
term: Availability Zone
slug: azure-availability-zone
cluster: microsoft-azure
---
A physically separate datacenter within an Azure region, each with independent power, cooling, and networking, used to distribute VMs so a single datacenter failure doesn't take down an entire application.

+++
## Availability Zone

Availability Zones give you resilience against an entire datacenter going offline — each zone is physically isolated within the region.

### Why It Matters in Production
Hotstar spreads its live-streaming ingest VMs across three Availability Zones in Central India, so a zone-level outage during an IPL final only removes a third of capacity instead of everything.

```bash
az vm create --resource-group hotstar-prod-rg --name ingest-vm-01 \
  --zone 1 --image Ubuntu2204 --size Standard_D4s_v5
```

> 💡 **Tip:** Not all Azure regions support Availability Zones — check regional zone support before designing a zone-redundant architecture.
===
---
term: Azure Bastion
slug: azure-bastion
cluster: microsoft-azure
---
A fully managed PaaS service that provides secure RDP and SSH connectivity to VMs directly through the Azure Portal over TLS, without exposing the VM's public IP or opening inbound ports to the internet.

+++
## Azure Bastion

Bastion sits inside your VNet and proxies RDP/SSH sessions through the browser, so target VMs never need a public IP or an open management port.

### Why It Matters in Production
Razorpay removed all public IPs from its production VMs and routes every admin session through Azure Bastion, eliminating an entire class of "exposed RDP" attack that regularly shows up in cloud security scans.

```bash
az network bastion create --name razorpay-prod-bastion \
  --public-ip-address bastion-pip --resource-group razorpay-prod-rg \
  --vnet-name razorpay-prod-vnet --location centralindia
```

> 💡 **Tip:** Bastion requires its own dedicated subnet named exactly `AzureBastionSubnet` with a minimum /26 address range.
===
---
term: Azure Container Registry
slug: azure-container-registry
cluster: microsoft-azure
---
A managed, private Docker registry service in Azure used to store and manage container images, integrated with AKS, ACI, and App Service for authenticated image pulls without exposing images publicly.

+++
## Azure Container Registry

ACR is where you push built container images before deploying them to AKS, ACI, or App Service — private by default, with fine-grained RBAC over who can push or pull.

### Why It Matters in Production
CRED's CI pipeline builds and pushes images to `credprodacr.azurecr.io`, and its AKS cluster is granted pull-only access via a Managed Identity, so no registry credentials are ever stored in cluster secrets.

```bash
az acr create --resource-group cred-prod-rg --name credprodacr --sku Premium
az aks update --name cred-prod-aks --resource-group cred-prod-rg \
  --attach-acr credprodacr
```

> ⚠️ **Security:** Enable ACR's content trust / image signing on Premium tier for production registries to prevent unsigned or tampered images from being deployed.
===
---
term: Azure Front Door
slug: azure-front-door
cluster: microsoft-azure
---
A global, edge-based entry point that provides Layer 7 load balancing, SSL offloading, and CDN caching across multiple Azure regions, routing users to the closest healthy backend for low-latency global applications.

+++
## Azure Front Door

Front Door operates at Microsoft's global edge network, routing users to the nearest healthy regional backend and failing over automatically if a region goes down.

### Why It Matters in Production
Hotstar fronts its global CDN endpoints with Azure Front Door so international users during a cricket match are routed to the nearest edge location, with automatic failover if the primary region's backend becomes unhealthy.

```bash
az afd endpoint create --resource-group hotstar-prod-rg \
  --profile-name hotstar-frontdoor --endpoint-name hotstar-global
```

> 📌 **Remember:** Front Door is for global, multi-region HTTP(S) traffic — use Traffic Manager for simpler DNS-based routing without Front Door's caching and WAF features.
===
---
term: Azure Key Vault
slug: azure-key-vault
cluster: microsoft-azure
---
A managed service for securely storing and accessing secrets, encryption keys, and certificates, integrated with RBAC and Managed Identities so applications never need to hardcode sensitive credentials.

+++
## Azure Key Vault

Key Vault centralizes secrets management behind an access-controlled, audited service instead of scattering credentials across config files.

### Why It Matters in Production
CRED's backend services authenticate to Key Vault using a Managed Identity, pulling the database password at startup rather than storing it in an environment variable that could leak via a misconfigured log line.

```bash
az keyvault secret set --vault-name cred-prod-kv \
  --name db-connection-string --value "Server=tcp:...;"
```

> ⚠️ **Security:** Never grant "Purge" permission on a production Key Vault broadly — a purge permanently deletes a secret, bypassing the soft-delete recovery window.
===
---
term: Azure Load Balancer
slug: azure-load-balancer
cluster: microsoft-azure
---
A Layer 4 (TCP/UDP) load balancing service that distributes incoming traffic across a pool of backend VMs or Scale Set instances, used for high-throughput, protocol-agnostic traffic distribution within a region.

+++
## Azure Load Balancer

Load Balancer operates at the transport layer — it doesn't inspect HTTP content, just distributes TCP/UDP connections across healthy backend instances.

### Why It Matters in Production
Swiggy's order-matching VM Scale Set sits behind a Standard Load Balancer that distributes raw TCP connections across instances, with health probes automatically removing unresponsive nodes from rotation.

```bash
az network lb create --resource-group swiggy-prod-rg \
  --name order-matching-lb --sku Standard \
  --frontend-ip-name lb-frontend --backend-pool-name order-matching-pool
```

> 📌 **Remember:** Use Application Gateway instead when you need Layer 7 features like URL-based routing or SSL termination — Load Balancer can't inspect HTTP paths.
===
---
term: Azure Monitor
slug: azure-monitor
cluster: microsoft-azure
---
A unified platform for collecting, analyzing, and acting on telemetry (metrics, logs, and traces) from Azure resources, applications, and infrastructure, forming the foundation for alerting, dashboards, and diagnostics.

+++
## Azure Monitor

Azure Monitor is the umbrella service collecting metrics and logs from every Azure resource, feeding dashboards, alerts, and Log Analytics queries.

### Why It Matters in Production
Hotstar's on-call team relies on Azure Monitor dashboards showing real-time CPU, memory, and request latency across every encoding VM during live IPL matches, catching degradation before viewers notice buffering.

```bash
az monitor metrics list --resource <vm-resource-id> \
  --metric "Percentage CPU" --interval PT1M
```

> 📌 **Remember:** Platform metrics are collected automatically at no extra config, but application-level telemetry requires installing the Application Insights SDK or agent.
===
---
term: Azure Policy Initiative
slug: azure-policy-initiative
cluster: microsoft-azure
---
A collection of individual Azure Policy definitions grouped together and assigned as a single unit, used to enforce a broader compliance standard (such as "PCI-DSS baseline") across multiple resources at once.

+++
## Azure Policy Initiative

An Initiative bundles related policies — like "require encryption," "deny public storage," and "require tags" — so they're assigned and tracked together instead of one by one.

### Why It Matters in Production
Razorpay assigns a custom "PCI Compliance Initiative" across its payments subscription, bundling 12 individual policies, so compliance auditors get a single compliance score instead of checking 12 separate policy states.

```bash
az policy set-definition create --name pci-baseline-initiative \
  --definitions @initiative-definitions.json
```

> 💡 **Tip:** Start new policies in "Audit" mode before switching to "Deny" — this shows you what would break without actually blocking deployments.
===
---
term: Azure Private Endpoint
slug: azure-private-endpoint
cluster: microsoft-azure
---
A network interface that connects privately to an Azure PaaS service (like Storage or SQL Database) using a private IP address from your VNet, eliminating exposure of that service over the public internet.

+++
## Azure Private Endpoint

A Private Endpoint gives a PaaS service like a Storage Account or SQL Database a private IP inside your VNet, so traffic to it never traverses the public internet.

### Why It Matters in Production
Razorpay's application VMs connect to their production Storage Account exclusively through a Private Endpoint, with public network access disabled entirely on the storage account — eliminating an entire attack surface around exposed storage endpoints.

```bash
az network private-endpoint create --resource-group razorpay-prod-rg \
  --name storage-pe --vnet-name razorpay-prod-vnet --subnet pe-subnet \
  --private-connection-resource-id <storage-account-id> \
  --group-id blob --connection-name storage-connection
```

> ⚠️ **Security:** After creating a Private Endpoint, explicitly disable public network access on the PaaS resource itself — the endpoint alone doesn't block the public route unless you turn it off.
===
---
term: Azure Resource Manager
slug: azure-resource-manager
cluster: microsoft-azure
---
The deployment and management layer that all Azure tools (Portal, CLI, PowerShell, SDKs) go through to create, update, and delete resources, processing requests as declarative JSON templates with built-in dependency resolution.

+++
## Azure Resource Manager

ARM is the API layer underneath every Azure interaction — the Portal, CLI, and Terraform providers all ultimately call ARM.

### Why It Matters in Production
Zerodha's infrastructure-as-code pipeline submits ARM templates through CI/CD rather than manual Portal clicks, so every production change is version-controlled and reviewable before it reaches `zerodha-prod-rg`.

```bash
az deployment group create --resource-group zerodha-prod-rg \
  --template-file main.json --parameters params.json
```

> 📌 **Remember:** ARM operations are idempotent — re-running the same template against existing resources updates them to match, it doesn't duplicate them.
===
---
term: Azure Secure Score
slug: azure-secure-score
cluster: microsoft-azure
---
A percentage-based metric from Microsoft Defender for Cloud that measures an organization's overall security posture across identity, data, networking, and compute, with actionable recommendations to improve the score.

+++
## Azure Secure Score

Secure Score aggregates dozens of security recommendations into a single number, weighted by how much each fix actually reduces risk — it's a prioritized to-do list, not just a vanity metric.

### Why It Matters in Production
CRED's security team tracks Secure Score weekly and treats any drop as a signal that new resources were deployed without following baseline security controls, triggering a review before the next sprint.

```bash
az security secure-scores list --output table
```

> 💡 **Tip:** Don't chase 100% Secure Score blindly — some recommendations (like disabling all public IPs) may not fit every workload; evaluate each recommendation's actual risk-to-effort ratio.
===
===
---
term: Azure Tag
slug: azure-tag
cluster: microsoft-azure
---
A key-value pair attached to a resource, resource group, or subscription used for organizing resources by cost center, environment, or owner, enabling filtered billing reports and automated policy enforcement.

+++
## Azure Tag

Tags don't affect how a resource runs — they're metadata used for cost allocation, automation, and governance queries.

### Why It Matters in Production
Swiggy tags every resource with `costCenter`, `environment`, and `owner`, letting finance generate a per-team Azure spend report without needing a separate subscription per team.

```bash
az resource tag --tags costCenter=orders environment=prod \
  --ids /subscriptions/<sub-id>/resourceGroups/swiggy-orders-prod-rg
```

> 🔴 **Common Mistake:** Relying on tags for security boundaries — tags are metadata only and are not enforced as access controls unless paired with Azure Policy.
===
---
term: Azure Tenant
slug: azure-tenant
cluster: microsoft-azure
---
A dedicated instance of Microsoft Entra ID representing a single organization, serving as the identity boundary that contains users, groups, and app registrations, with one or more Azure subscriptions trusting it for authentication.

+++
## Azure Tenant

A tenant is your organization's identity root — every user, group, and service principal that can authenticate into your Azure subscriptions lives inside exactly one tenant.

### Why It Matters in Production
Hotstar's engineering org operates under a single Entra ID tenant, so an employee's offboarding immediately revokes their access across every subscription trusting that tenant — no per-subscription cleanup needed.

```bash
az account show --query tenantId
```

> 📌 **Remember:** A subscription can only trust one tenant at a time, though a tenant can have many subscriptions trusting it.
===
---
term: Azure VPN Gateway
slug: azure-vpn-gateway
cluster: microsoft-azure
---
A managed service that creates an encrypted IPsec/IKE tunnel over the public internet between an on-premises network (or another VNet) and an Azure Virtual Network, used when ExpressRoute's dedicated circuit isn't required.

+++
## Azure VPN Gateway

VPN Gateway encrypts traffic over the public internet between your on-prem network and Azure — cheaper and faster to set up than ExpressRoute, but subject to internet variability.

### Why It Matters in Production
CRED's staging environment connects to its office network via a Site-to-Site VPN Gateway, since staging traffic doesn't need ExpressRoute's guaranteed low latency and dedicated bandwidth.

```bash
az network vnet-gateway create --resource-group cred-staging-rg \
  --name cred-staging-vpngw --public-ip-address vpngw-pip \
  --vnet cred-staging-vnet --gateway-type Vpn --sku VpnGw1
```

> 🔴 **Common Mistake:** Choosing VPN Gateway for latency-sensitive production workloads instead of ExpressRoute — internet-routed VPN traffic has unpredictable jitter compared to a dedicated circuit.
===
---
term: Blob Storage Container
slug: blob-storage-container
cluster: microsoft-azure
---
A logical grouping inside an Azure Storage Account that holds blobs (unstructured files like images, logs, or backups), similar to a folder but with its own access policy and public-access setting.

+++
## Blob Storage Container

A container is the organizational layer between a Storage Account and individual blobs. Every blob must live inside exactly one container, and access permissions are set per container.

### Why It Matters in Production
Swiggy stores order-invoice PDFs in a container like `invoices-prod`, kept fully private, while a separate `app-assets-prod` container serving app icons is set to public blob-level read so a CDN can fetch them directly.

```bash
az storage container create --name invoices-prod \
  --account-name swiggyprodstorage --public-access off
```

> ⚠️ **Security:** Never set a container's public access level to "Container" (full anonymous listing) for anything holding customer data.
===
---
term: Conditional Access Policy
slug: conditional-access-azure
cluster: microsoft-azure
---
An Entra ID feature that enforces access rules based on signals like user location, device compliance, and risk level, requiring conditions such as MFA or blocking sign-in entirely when those conditions aren't met.

+++
## Conditional Access Policy

Conditional Access lets you say "require MFA when signing in from outside India" or "block sign-in from non-compliant devices" — access decisions based on real-time context, not just a password.

### Why It Matters in Production
PhonePe requires MFA plus a compliant, company-managed device for any admin accessing the production Azure Portal, blocking sign-in attempts entirely from unmanaged personal laptops.

```bash
az rest --method POST --uri "https://graph.microsoft.com/v1.0/identity/conditionalAccess/policies" \
  --body @ca-policy-require-mfa.json
```

> ⚠️ **Security:** Always test new Conditional Access policies in "Report-only" mode first — a misconfigured policy can lock out your entire admin team simultaneously.
===
---
term: Deployment Slot
slug: azure-deployment-slot
cluster: microsoft-azure
---
A separate, live instance of an App Service (such as staging) that shares the same App Service Plan as production and can be swapped with it for zero-downtime deployments and instant rollback.

+++
## Deployment Slot

Deployment slots let you deploy and warm up a new version in staging, then swap it into production instantly — the swap is a routing change, not a redeploy.

### Why It Matters in Production
PhonePe deploys new backend releases to a staging slot, runs smoke tests against it, and only swaps to production once health checks pass — a bad release can be swapped back in seconds.

```bash
az webapp deployment slot swap --resource-group phonepe-prod-rg \
  --name phonepe-api --slot staging --target-slot production
```

> 🔴 **Common Mistake:** Forgetting that some app settings are "slot-specific" and don't swap — connection strings pointing at different databases per slot need `Deployment slot setting` explicitly checked.
===
---
term: ExpressRoute
slug: expressroute
cluster: microsoft-azure
---
A dedicated, private network connection between an on-premises datacenter and Azure that bypasses the public internet entirely, offering higher reliability, lower latency, and higher throughput than a VPN.

+++
## ExpressRoute

ExpressRoute is a private circuit provisioned through a connectivity provider — traffic never touches the public internet, which matters for both performance and compliance.

### Why It Matters in Production
Zerodha connects its on-premises trading infrastructure to Azure via ExpressRoute for consistent sub-10ms latency and to keep sensitive trading data off the public internet entirely, a requirement under SEBI regulations.

```bash
az network express-route create --resource-group zerodha-prod-rg \
  --name zerodha-expressroute --peering-location "Mumbai" \
  --bandwidth 1000 --provider "Airtel" --sku-family MeteredData
```

> 💡 **Tip:** ExpressRoute doesn't encrypt traffic by default — layer IPsec on top if you're transmitting sensitive data and want encryption in addition to network isolation.
===
---
term: Fault Domain
slug: fault-domain-azure
cluster: microsoft-azure
---
A logical grouping representing shared physical infrastructure (power source and network switch) within a datacenter; VMs in different fault domains within an Availability Set won't fail together from a single hardware fault.

+++
## Fault Domain

A fault domain maps to a physical rack sharing power and networking. Spreading VMs across fault domains means one rack-level failure doesn't take out your whole application tier.

### Why It Matters in Production
Within Razorpay's payments Availability Set, VMs are automatically spread across 3 fault domains, so a single PDU failure only affects roughly a third of instances.

```bash
az vm availability-set show --name payments-avset \
  --resource-group razorpay-prod-rg --query platformFaultDomainCount
```

> 📌 **Remember:** Azure assigns fault domain placement automatically within an Availability Set — you cannot manually pin a specific VM to a specific fault domain.
===
---
term: Kusto Query Language (KQL)
slug: kql-azure
cluster: microsoft-azure
---
The read-only query language used to search, filter, and analyze log and telemetry data stored in Azure Log Analytics workspaces, using a pipe-based syntax similar to functional query languages.

+++
## Kusto Query Language (KQL)

KQL pipes data through a sequence of operators — filter, project, summarize — to turn raw log data into actionable answers, like "how many 500 errors occurred in the last hour."

### Why It Matters in Production
Swiggy's on-call engineers use a saved KQL query to instantly surface all 5xx errors grouped by service during an incident, cutting diagnosis time from manually grepping logs to seconds.

```
AppRequests
| where TimeGenerated > ago(1h)
| where ResultCode startswith "5"
| summarize ErrorCount = count() by CloudRoleName
| order by ErrorCount desc
```

> 💡 **Tip:** Always add a `TimeGenerated` filter near the top of a KQL query — without it, Log Analytics scans the entire retention window and queries run far slower.
===
---
term: Lifecycle Management Policy
slug: azure-lifecycle-management-policy
cluster: microsoft-azure
---
A rule-based policy on a Storage Account that automatically transitions blobs between access tiers or deletes them after a defined number of days, reducing storage cost without manual intervention.

+++
## Lifecycle Management Policy

Instead of manually moving old blobs to cheaper tiers, a lifecycle policy defines rules like "move to Cool after 30 days, Archive after 180, delete after 730" that run automatically.

### Why It Matters in Production
Zerodha applies a lifecycle policy to its audit-log container so logs age from Hot to Cool to Archive automatically, cutting storage cost by roughly 70% over a year.

```bash
az storage account management-policy create \
  --account-name zerodhaprodstorage --resource-group zerodha-prod-rg \
  --policy @lifecycle-policy.json
```

> 🔴 **Common Mistake:** Forgetting that lifecycle rules apply based on last-modified time, not creation time — a frequently-updated blob never ages into cheaper tiers.
===
---
term: Log Analytics Workspace
slug: log-analytics-workspace
cluster: microsoft-azure
---
The centralized data store in Azure Monitor where log and telemetry data from multiple resources is collected, retained, and queried using KQL, serving as the backend for alerts, dashboards, and diagnostics.

+++
## Log Analytics Workspace

A Log Analytics Workspace is where all your log data actually lives — VMs, App Services, and other resources send their diagnostic logs here to be queried with KQL.

### Why It Matters in Production
Razorpay routes diagnostic logs from every production resource into a single centralized Log Analytics Workspace, so a security incident spanning multiple services can be investigated with one KQL query instead of hopping between resource-specific log blades.

```bash
az monitor log-analytics workspace create \
  --resource-group razorpay-prod-rg --workspace-name razorpay-prod-logs
```

> 📌 **Remember:** Log Analytics pricing is based on data ingestion volume and retention period — set retention deliberately per table to control cost on high-volume logs.
===
---
term: Managed Disk
slug: azure-managed-disk
cluster: microsoft-azure
---
A block-level storage volume managed by Azure and attached to a virtual machine, available in Standard HDD, Standard SSD, Premium SSD, and Ultra Disk performance tiers, with Azure handling the underlying storage account.

+++
## Managed Disk

Managed Disks abstract away the storage account behind a VM's disk — you choose a performance tier and size, and Azure handles placement and redundancy.

### Why It Matters in Production
Hotstar runs its encoding-farm VMs on Premium SSD managed disks for the high IOPS needed during live IPL transcoding, while archival VMs use Standard HDD to cut cost.

```bash
az disk create --resource-group hotstar-encoding-rg \
  --name encoder-node-01-osdisk --size-gb 128 --sku Premium_LRS
```

> 💡 **Tip:** Use Ultra Disks only for latency-sensitive workloads like SQL Server transaction logs — most workloads don't need the extra IOPS.
===
---
term: Managed Identity
slug: managed-identity-azure
cluster: microsoft-azure
---
An automatically managed identity in Entra ID tied directly to an Azure resource (like a VM or App Service), allowing that resource to authenticate to other Azure services without any stored credentials or secrets.

+++
## Managed Identity

A Managed Identity is created and rotated automatically by Azure — your code calls the local metadata endpoint to get a token, with no client secret to store or leak anywhere.

### Why It Matters in Production
CRED's App Service instances use a system-assigned Managed Identity to authenticate to Key Vault, meaning there's no database password or API key stored in application config at all.

```bash
az webapp identity assign --resource-group cred-prod-rg --name cred-api
az keyvault set-policy --name cred-prod-kv \
  --object-id <managed-identity-id> --secret-permissions get list
```

> 💡 **Tip:** Prefer system-assigned Managed Identities for single-resource use cases and user-assigned ones when multiple resources need to share the same identity.
===
---
term: Management Group
slug: management-group-azure
cluster: microsoft-azure
---
A container above subscriptions used to organize multiple subscriptions under a shared hierarchy, allowing RBAC roles and Azure Policies to be applied once and inherited down to every subscription and resource group beneath it.

+++
## Management Group

Management Groups let you govern many subscriptions at once — apply a policy or role assignment at the top, and it cascades down automatically.

### Why It Matters in Production
CRED groups its `prod`, `staging`, and `sandbox` subscriptions under a single management group so a company-wide policy (like "deny public IP creation") is enforced everywhere without repeating the assignment per subscription.

```bash
az account management-group create --name cred-prod-mg
```

> 💡 **Tip:** Keep the management group hierarchy shallow (3-4 levels max) — deep nesting makes policy inheritance hard to reason about during incident response.
===
---
term: Microsoft Entra ID
slug: entra-id
cluster: microsoft-azure
---
Microsoft's cloud-based identity and access management service (formerly Azure Active Directory) that handles authentication, single sign-on, and identity governance for users and applications across Azure and Microsoft 365.

+++
## Microsoft Entra ID

Entra ID is the identity backbone behind every Azure sign-in — users, groups, app registrations, and Conditional Access policies all live here.

### Why It Matters in Production
CRED enforces Entra ID as the single identity source for every internal tool (Azure Portal, GitHub, internal dashboards), so offboarding an employee in one place revokes access everywhere via SSO.

```bash
az ad user list --query "[].{Name:displayName, UPN:userPrincipalName}" --output table
```

> 📌 **Remember:** Entra ID (identity) and Azure RBAC (authorization) are separate systems — being an Entra ID user doesn't grant any Azure resource access until an RBAC role is assigned.
===
---
term: Multi-Factor Authentication (Azure)
slug: mfa-azure
cluster: microsoft-azure
---
An Entra ID security feature requiring users to verify their identity through a second factor (authenticator app, SMS, or hardware key) in addition to a password before gaining access, typically enforced through Conditional Access.

+++
## Multi-Factor Authentication (Azure)

MFA adds a second proof of identity beyond a password — even a stolen or guessed password alone can't complete sign-in without it.

### Why It Matters in Production
After a phishing attempt targeted Zerodha employees with fake login pages, MFA enforcement via Conditional Access meant the stolen passwords alone were useless to the attackers — every account remained protected.

```bash
az rest --method GET --uri "https://graph.microsoft.com/v1.0/reports/authenticationMethods/userRegistrationDetails"
```

> 🔴 **Common Mistake:** Enabling MFA only for admin roles — attackers commonly target regular user accounts first as a foothold before privilege escalation.
===
---
term: Network Security Group
slug: network-security-group
cluster: microsoft-azure
---
A firewall-like resource containing a list of allow/deny rules based on source, destination, port, and protocol, applied to a subnet or network interface to control inbound and outbound traffic.

+++
## Network Security Group

An NSG filters traffic at the subnet or NIC level using ordered priority rules — lower numbers evaluate first, and the first match wins.

### Why It Matters in Production
Swiggy's NSG on the database subnet denies all inbound traffic except from the application subnet's IP range on port 5432, so even a compromised public-facing VM can't directly reach the database over unexpected ports.

```bash
az network nsg rule create --resource-group swiggy-prod-rg \
  --nsg-name db-subnet-nsg --name allow-app-postgres \
  --priority 100 --source-address-prefixes 10.20.1.0/24 \
  --destination-port-ranges 5432 --access Allow --protocol Tcp
```

> ⚠️ **Security:** Never leave RDP (3389) or SSH (22) open to `0.0.0.0/0` — use Azure Bastion or a VPN instead of exposing management ports to the internet.
===
---
term: RBAC Scope
slug: rbac-scope-azure
cluster: microsoft-azure
---
The level in the Azure hierarchy (management group, subscription, resource group, or individual resource) at which a role assignment applies, with permissions inheriting downward from broader to narrower scopes.

+++
## RBAC Scope

Scope determines how far a role assignment reaches. Assigning "Contributor" at the subscription level grants it everywhere beneath — assigning it on one resource group limits the blast radius.

### Why It Matters in Production
PhonePe assigns its CI/CD service principal "Contributor" scoped only to `phonepe-staging-rg`, not the whole subscription, so a compromised pipeline credential can't touch production resources.

```bash
az role assignment create --assignee <sp-id> \
  --role Contributor \
  --scope /subscriptions/<sub-id>/resourceGroups/phonepe-staging-rg
```

> ⚠️ **Security:** Always scope role assignments to the narrowest level that gets the job done — broad subscription-level Contributor access is one of the most common Azure security misconfigurations.
===
---
term: Resource Group
slug: resource-group-azure
cluster: microsoft-azure
---
A logical container that holds related Azure resources (VMs, storage, networking) sharing the same lifecycle, deployed and deleted together, and used as the primary boundary for RBAC and billing.

+++
## Resource Group

A Resource Group is the smallest unit of lifecycle management in Azure — deleting it deletes everything inside it.

### Why It Matters in Production
Swiggy isolates each microservice's infrastructure into its own resource group (`swiggy-orders-prod-rg`, `swiggy-payments-prod-rg`) so a team can tear down and rebuild their stack without touching anyone else's resources.

```bash
az group create --name swiggy-orders-prod-rg --location centralindia
```

> 📌 **Remember:** A resource can only belong to one resource group at a time, but the resource group and the resource itself can live in different regions.
===
---
term: Service Principal
slug: service-principal-azure
cluster: microsoft-azure
---
An identity used by applications, CI/CD pipelines, or scripts to authenticate to Azure and access resources under defined RBAC permissions, distinct from a user identity and typically authenticated via a client secret or certificate.

+++
## Service Principal

A Service Principal is how non-human callers — pipelines, apps, scripts — authenticate to Azure, with its own scoped permissions separate from any individual employee's account.

### Why It Matters in Production
CRED's GitHub Actions pipeline authenticates to Azure using a dedicated service principal scoped only to the resource groups it deploys into, so a leaked pipeline secret can't be used to access unrelated production data.

```bash
az ad sp create-for-rbac --name cred-cicd-sp \
  --role Contributor --scopes /subscriptions/<sub-id>/resourceGroups/cred-prod-rg
```

> ⚠️ **Security:** Prefer Managed Identities over service principals with client secrets wherever possible — there's no secret to leak or rotate.
===
---
term: Shared Access Signature
slug: shared-access-signature
cluster: microsoft-azure
---
A signed URI that grants temporary, scoped access (read, write, delete, list) to specific Storage Account resources without sharing the account's master access keys.

+++
## Shared Access Signature

A SAS token encodes permissions, an expiry time, and a signature directly into a URL, letting you hand out time-limited access without exposing the account key.

### Why It Matters in Production
Razorpay generates a SAS token valid for 15 minutes when a merchant needs to download a settlement report, rather than exposing the storage account key in the frontend.

```bash
az storage blob generate-sas --account-name razorpayprodstorage \
  --container-name settlements --name report-aug-2026.csv \
  --permissions r --expiry 2026-08-20T18:00:00Z --https-only
```

> ⚠️ **Security:** A leaked account access key grants full control forever until rotated. A leaked SAS token only grants the specific permission until it expires.
===
---
term: Soft Delete (Azure)
slug: soft-delete-azure
cluster: microsoft-azure
---
A data-protection feature that retains deleted blobs, containers, or Key Vault secrets in a recoverable state for a configured retention period before permanent deletion, protecting against accidental or malicious data loss.

+++
## Soft Delete (Azure)

With soft delete enabled, a delete operation doesn't immediately destroy data — it marks it deleted and keeps it recoverable for a set number of days.

### Why It Matters in Production
After a Swiggy engineer accidentally ran a script that deleted an entire blob container of restaurant menu images, soft delete meant the on-call team restored everything within minutes.

```bash
az storage account blob-service-properties update \
  --account-name swiggyprodstorage --enable-delete-retention true \
  --delete-retention-days 14
```

> 💡 **Tip:** Soft delete only protects against delete operations — pair it with versioning if you also need to recover from accidental overwrites.
===
---
term: Storage Redundancy
slug: azure-storage-redundancy
cluster: microsoft-azure
---
The replication strategy applied to a Storage Account to protect against data loss, ranging from LRS (three copies in one datacenter) to ZRS (copies across availability zones) to GRS (copies replicated to a secondary region).

+++
## Storage Redundancy

Redundancy options trade cost for durability and availability. LRS is cheapest but vulnerable to a datacenter-level failure; GRS protects against a full regional outage.

### Why It Matters in Production
PhonePe stores transaction logs with GRS so a full outage of the primary Indian region doesn't result in data loss, while temporary build artifacts use LRS since losing them is a minor inconvenience.

```bash
az storage account create --name phonepetxnlogs \
  --resource-group phonepe-prod-rg --sku Standard_GRS
```

> 📌 **Remember:** GRS replicates data to the secondary region but does not make it readable there by default — enable RA-GRS if you need to read from it during an outage.
===
---
term: Subscription
slug: subscription-azure
cluster: microsoft-azure
---
A billing and access-management boundary in Azure that groups resource groups together, tied to an Azure AD/Entra ID tenant, and used to apply spending limits, quotas, and top-level access policies.

+++
## Subscription

A Subscription is the container above resource groups — it's where billing, quotas, and top-level RBAC assignments live.

### Why It Matters in Production
Razorpay runs separate subscriptions for `razorpay-prod-sub` and `razorpay-nonprod-sub` so a runaway dev/test cost spike can never touch the production billing account or quota limits.

```bash
az account list --output table
az account set --subscription "razorpay-prod-sub"
```

> 🔴 **Common Mistake:** Assuming subscriptions provide network isolation — they don't. Use VNets and NSGs for that; subscriptions are a billing and access boundary only.
===
---
term: Update Domain
slug: update-domain-azure
cluster: microsoft-azure
---
A logical grouping used by Azure to sequence planned host maintenance and reboots, ensuring VMs in different update domains within an Availability Set are not patched or rebooted simultaneously.

+++
## Update Domain

Update domains control the order Azure applies planned maintenance in. Only one update domain is rebooted at a time, so the rest of your Availability Set keeps serving traffic.

### Why It Matters in Production
When Azure schedules host OS patching, CRED's API-gateway VMs (spread across 5 update domains) never all restart together — at most 20% of capacity is offline during any single maintenance window.

```bash
az vm availability-set show --name api-gateway-avset \
  --resource-group cred-prod-rg --query platformUpdateDomainCount
```

> 🔴 **Common Mistake:** Assuming update domains protect against unplanned hardware failure — that's the fault domain's job.
===
---
term: Virtual Network
slug: virtual-network-azure
cluster: microsoft-azure
---
An isolated, private network space within Azure that provides the foundation for deploying VMs, containers, and other resources with controlled IP addressing, subnetting, and connectivity to other networks.

+++
## Virtual Network

A VNet is your private slice of the Azure network — subnets, IP ranges, and routing all get defined within it, and it's the boundary NSGs and peering operate on.

### Why It Matters in Production
Hotstar runs a dedicated VNet per environment (`hotstar-prod-vnet`, `hotstar-staging-vnet`) with non-overlapping CIDR ranges, so peering or connecting to on-prem systems never causes IP conflicts.

```bash
az network vnet create --resource-group hotstar-prod-rg \
  --name hotstar-prod-vnet --address-prefix 10.20.0.0/16 \
  --subnet-name app-subnet --subnet-prefix 10.20.1.0/24
```

> 📌 **Remember:** VNet address space cannot be changed after resources are deployed into its subnets without significant rework — plan CIDR ranges carefully upfront.
===
---
term: VM Scale Set
slug: vm-scale-set
cluster: microsoft-azure
---
A group of identical, load-balanced virtual machines that can automatically increase or decrease in count based on demand or a defined schedule, used to run scalable, stateless workloads.

+++
## VM Scale Set

A Scale Set manages a fleet of identical VMs as a single resource, handling creation, load balancing, and autoscaling based on rules you define.

### Why It Matters in Production
Swiggy runs its order-matching service on a VM Scale Set that autoscales from 10 to 80 instances during the dinner-hour rush, then scales back down overnight to control cost.

```bash
az vmss create --resource-group swiggy-prod-rg --name order-matching-vmss \
  --image Ubuntu2204 --instance-count 10 --vm-sku Standard_D4s_v5 \
  --load-balancer swiggy-lb
```

> 💡 **Tip:** Use a custom VM image with your app pre-baked in the Scale Set to cut instance boot-to-ready time during scale-out events.
===
