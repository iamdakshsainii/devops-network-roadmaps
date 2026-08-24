---
title: "EC2 and Auto Scaling - Compute for Cloud Engineers"
slug: "ec2-cloud-engineering"
tags: "EC2,AUTO-SCALING,AWS,CLOUD,LOAD-BALANCER"
description: "Master EC2 instance types, AMIs, launch templates, Auto Scaling Groups, and load balancers to build scalable, resilient cloud compute infrastructure."
primaryKeyword: "aws ec2 auto scaling cloud engineers"
---

## Understanding EC2 - Virtual Machines on Demand

Hotstar needed to handle 25 million concurrent viewers during the IPL final. Their infrastructure could not be sized for peak load year-round - it would cost crores during off-season for capacity that sits idle. Instead, they use EC2 to add capacity before the match and release it after. You pay for compute only when you use it.

**EC2 (Elastic Compute Cloud)** lets you rent virtual machines on demand. Each EC2 instance is a virtual machine running on AWS's physical hardware in your chosen region and Availability Zone. You choose the OS, the instance size, the storage, and the network configuration. AWS manages the physical layer - you manage everything above it.

### The EC2 instance lifecycle

Stopped -> Pending -> Running -> Stopping -> Stopped
                                  -> Terminated (permanent)
                                  -> Rebooting -> Running

* **Stopped** - instance is off. You are not charged for compute, but you are charged for attached EBS storage.
* **Running** - instance is on and you are charged per second.
* **Terminated** - instance is permanently deleted. All storage is removed (unless you have standalone EBS volumes).

> 🔴 **Common Mistake:** Thinking "stopped" means free. You are still charged for EBS volumes attached to stopped instances. A 500GB gp3 volume costs ~$40/month whether or not the instance is running. Terminate instances you no longer need - do not just stop them and forget.

---

## Choosing the Right EC2 Instance Type

An engineer once ran a memory-intensive Java application on a `c5.xlarge` (compute-optimized) instance. It kept getting killed by the OOM killer. The fix was switching to `r5.xlarge` (memory-optimized) - same vCPU count, 4x the RAM, similar cost. Understanding instance families saves real money and prevents performance failures.

EC2 instance types follow the naming convention: `family.size`. Example: `m6i.2xlarge`.

* `m` - family (general purpose)
* `6` - generation (6th generation, newer = better price/performance)
* `i` - processor (Intel, `a` = AMD, `g` = Graviton ARM)
* `2xlarge` - size (2x the vCPU and RAM of xlarge)

### Instance families and when to use each

| Family | :--- | Use case | Example types |
|:---|:---|:---|:---|
| `t3/t4g` | Burstable general purpose | Dev, low-traffic apps, bastion hosts | t3.micro, t4g.small |
| `m6i/m7g` | Balanced CPU/RAM | Web servers, app backends, APIs | m6i.xlarge, m7g.2xlarge |
| `c6i/c7g` | Compute-optimized | CPU-heavy workloads, batch processing | c6i.2xlarge, c7g.4xlarge |
| `r6i/r7g` | Memory-optimized | Databases, caches, in-memory analytics | r6i.2xlarge, r7g.4xlarge |
| `i3en/i4i` | Storage-optimized | High IOPS databases, Elasticsearch | i3en.xlarge, i4i.2xlarge |
| `p3/p4` | GPU | ML training, video rendering | p3.2xlarge, p4d.24xlarge |
| `g4dn/g5` | GPU (inference) | ML inference, gaming | g4dn.xlarge, g5.2xlarge |

> 💡 **Tip:** Graviton (ARM-based, indicated by `g` or `a`) instances are 10-20% cheaper than equivalent Intel/AMD instances and often perform better for web workloads. Start new workloads on Graviton (`m7g`, `c7g`, `r7g`). Most software runs without changes on ARM Linux.

### T3 burstable instances and CPU credits

T3 instances accumulate CPU credits when idle and spend them during bursts. A `t3.micro` earns 6 credits/hour at baseline, with a max bank of 144 credits. Each credit gives 1 minute of full vCPU usage.

If a t3 instance runs out of CPU credits and is in `standard` mode (default), it is throttled to its baseline (10-30% of one vCPU). This is the "my app is suddenly 10x slower" incident that happens when engineers forget t3 instances are not equivalent to full-performance instances.

```bash
## Check CPU credit balance on a T3 instance (from CloudWatch)
aws cloudwatch get-metric-statistics \
    --namespace AWS/EC2 \
    --metric-name CPUCreditBalance \
    --dimensions Name=InstanceId,Value=i-0abc123def456 \
    --start-time 2026-08-13T00:00:00Z \
    --end-time 2026-08-13T12:00:00Z \
    --period 300 \
    --statistics Average \
    --region ap-south-1
```

---

## AMIs and Launch Templates

An EC2 instance is not just a virtual machine - it boots from an image that defines the OS, pre-installed software, and initial disk state. **AMIs (Amazon Machine Images)** are those images.

**Launch Templates** define all the configuration for launching an instance - AMI, instance type, key pair, security groups, IAM role, user data, EBS volumes. They are the reusable, version-controlled definition of your server configuration.

### Finding and using AMIs

```bash
## Find the latest Amazon Linux 2023 AMI in ap-south-1
aws ec2 describe-images \
    --owners amazon \
    --filters \
        "Name=name,Values=al2023-ami-2023.*-kernel-*-x86_64" \
        "Name=state,Values=available" \
    --query 'sort_by(Images, &CreationDate)[-1].{ID:ImageId,Name:Name,Date:CreationDate}' \
    --region ap-south-1

## Find the latest Ubuntu 24.04 LTS AMI
aws ec2 describe-images \
    --owners 099720109477 \
    --filters \
        "Name=name,Values=ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*" \
        "Name=state,Values=available" \
    --query 'sort_by(Images, &CreationDate)[-1].{ID:ImageId,Name:Name}' \
    --region ap-south-1
```

### Creating a custom AMI from a running instance

```bash
## Stop the instance first for a consistent filesystem snapshot (optional but recommended)
aws ec2 stop-instances --instance-ids i-0abc123def456

## Create AMI from the instance
aws ec2 create-image \
    --instance-id i-0abc123def456 \
    --name "razorpay-app-server-$(date +%Y%m%d)" \
    --description "Pre-configured app server with Node.js 20 and nginx" \
    --no-reboot  ## remove this flag if you stopped the instance above

## Wait for AMI to become available
aws ec2 wait image-available --image-ids ami-0abc123

## Start instance again
aws ec2 start-instances --instance-ids i-0abc123def456
```

### Creating a Launch Template

```bash
## Create a launch template with all instance config
aws ec2 create-launch-template \
    --launch-template-name "razorpay-app-template" \
    --version-description "v1 - base app server" \
    --launch-template-data '{
        "ImageId": "ami-0abc123def456",
        "InstanceType": "m6i.xlarge",
        "KeyName": "prod-keypair",
        "SecurityGroupIds": ["sg-0abc123"],
        "IamInstanceProfile": {"Name": "AppServerProfile"},
        "UserData": "IyEvYmluL2Jhc2gKYXB0IHVwZGF0ZSAteQo=",
        "BlockDeviceMappings": [{
            "DeviceName": "/dev/xvda",
            "Ebs": {
                "VolumeSize": 50,
                "VolumeType": "gp3",
                "DeleteOnTermination": true,
                "Encrypted": true
            }
        }],
        "TagSpecifications": [{
            "ResourceType": "instance",
            "Tags": [{"Key": "Name", "Value": "razorpay-app-server"}, {"Key": "Environment", "Value": "production"}]
        }]
    }'
```

> **Note:** `UserData` must be base64-encoded. The value above decodes to `#!/bin/bash\napt update -y\n`. User data runs once when the instance first boots. It is the right place for initial setup - installing packages, pulling config from S3, registering with configuration management.

---

## Auto Scaling Groups - Elastic Capacity at Scale

During Diwali sales, Meesho's traffic spikes 15x. If they sized their fleet for peak, they would run 15x too many instances for the other 364 days. Auto Scaling Groups solve this - the fleet grows to handle the spike and shrinks when it passes.

**Auto Scaling Groups (ASGs)** manage a fleet of EC2 instances. You define the minimum, maximum, and desired instance count. ASGs automatically add or remove instances based on demand, health check results, or scheduled events.

    ASG: min=2, desired=4, max=20
    
    Normal load:    [instance1] [instance2] [instance3] [instance4]
    Traffic spike:  [1] [2] [3] [4] [5] [6] [7] [8]  <- scale out
    Load drops:     [1] [2] [3] [4]                    <- scale in
    Instance fails: [1] [2]      [4]                   <- ASG replaces [3]

### Creating an Auto Scaling Group

```bash
## Create ASG using the launch template
aws autoscaling create-auto-scaling-group \
    --auto-scaling-group-name "razorpay-app-asg" \
    --launch-template LaunchTemplateName=razorpay-app-template,Version='$Latest' \
    --min-size 2 \
    --max-size 20 \
    --desired-capacity 4 \
    --vpc-zone-identifier "subnet-0abc123,subnet-0def456,subnet-0ghi789" \
    --health-check-type ELB \
    --health-check-grace-period 300 \
    --target-group-arns "arn:aws:elasticloadbalancing:ap-south-1:123456789012:targetgroup/razorpay-app/abc123"
```

### Scaling policies

**Target Tracking** - the simplest and most common. Keep CPU at 60%, or keep request count per instance at 1000. ASG handles the math.

```bash
## Scale out when CPU exceeds 60% (target tracking)
aws autoscaling put-scaling-policy \
    --auto-scaling-group-name "razorpay-app-asg" \
    --policy-name "cpu-target-tracking" \
    --policy-type TargetTrackingScaling \
    --target-tracking-configuration '{
        "TargetValue": 60.0,
        "PredefinedMetricSpecification": {
            "PredefinedMetricType": "ASGAverageCPUUtilization"
        },
        "ScaleInCooldown": 300,
        "ScaleOutCooldown": 180
    }'
```

**Scheduled Scaling** - add capacity before you need it. Hotstar adds capacity at 6 PM on match days before traffic arrives:

```bash
## Scale out every weekday at 9 AM IST (3:30 AM UTC)
aws autoscaling put-scheduled-update-group-action \
    --auto-scaling-group-name "razorpay-app-asg" \
    --scheduled-action-name "morning-scale-out" \
    --recurrence "30 3 * * 1-5" \
    --min-size 4 \
    --desired-capacity 8 \
    --max-size 20

## Scale back down at 10 PM IST (4:30 PM UTC)
aws autoscaling put-scheduled-update-group-action \
    --auto-scaling-group-name "razorpay-app-asg" \
    --scheduled-action-name "night-scale-in" \
    --recurrence "30 16 * * 1-5" \
    --min-size 2 \
    --desired-capacity 3
```

> 📌 **Remember:** ASG health checks use either EC2 (instance status checks) or ELB (load balancer health check). Always use ELB health checks when you have a load balancer - EC2 health checks only catch instance-level failures (hypervisor issues), not application-level failures (app crashed but instance is still running).

---

## Application Load Balancers - Routing Traffic to Your Fleet

An ALB sits in front of your ASG and distributes incoming traffic across all healthy instances. When ASG launches a new instance, it registers it with the load balancer's target group. When an instance is unhealthy, the ALB stops sending traffic to it before ASG terminates it.

### ALB components

ALB Listener (port 443 HTTPS)
          |
          | Rules (path-based routing)
          |
          +-- /api/*  --> API Target Group (EC2 instances on port 3000)
          +-- /admin/* --> Admin Target Group (EC2 instances on port 8080)
          +-- /*       --> Frontend Target Group (EC2 instances on port 80)

```bash
## Create an ALB
ALB_ARN=$(aws elbv2 create-load-balancer \
    --name razorpay-app-alb \
    --subnets subnet-public-1a subnet-public-1b subnet-public-1c \
    --security-groups sg-alb \
    --region ap-south-1 \
    --query 'LoadBalancers[0].LoadBalancerArn' \
    --output text)

## Create a target group
TG_ARN=$(aws elbv2 create-target-group \
    --name razorpay-app-tg \
    --protocol HTTP \
    --port 3000 \
    --vpc-id vpc-0abc123 \
    --health-check-path /health \
    --health-check-interval-seconds 30 \
    --healthy-threshold-count 2 \
    --unhealthy-threshold-count 3 \
    --query 'TargetGroups[0].TargetGroupArn' \
    --output text)

## Create HTTPS listener
aws elbv2 create-listener \
    --load-balancer-arn ${ALB_ARN} \
    --protocol HTTPS \
    --port 443 \
    --certificates CertificateArn=arn:aws:acm:ap-south-1:123456789012:certificate/abc123 \
    --default-actions Type=forward,TargetGroupArn=${TG_ARN}
```

---

## Hands-on Lab - Deploy a Scalable Web App on EC2 with Auto Scaling

1. Create a security group for the ALB:
```bash
ALB_SG=$(aws ec2 create-security-group \
    --group-name "lab-alb-sg" \
    --description "ALB security group" \
    --vpc-id <your-vpc-id> \
    --query 'GroupId' --output text)

aws ec2 authorize-security-group-ingress --group-id ${ALB_SG} --protocol tcp --port 80 --cidr 0.0.0.0/0
```

2. Create a security group for EC2 instances (only allow traffic from ALB):
```bash
APP_SG=$(aws ec2 create-security-group \
    --group-name "lab-app-sg" \
    --description "App server security group" \
    --vpc-id <your-vpc-id> \
    --query 'GroupId' --output text)

aws ec2 authorize-security-group-ingress --group-id ${APP_SG} \
    --protocol tcp --port 3000 --source-group ${ALB_SG}
```

3. Create a launch template with user data that starts a Node.js app:
```bash
USER_DATA=$(base64 << 'EOF'
#!/bin/bash
apt update -y
apt install -y nodejs npm
mkdir -p /opt/webserver
cat > /opt/webserver/app.js << 'APPEOF'
const http = require('http');
const os = require('os');
http.createServer((req, res) => {
  if (req.url === '/health') {
    res.writeHead(200); res.end('OK');
  } else {
    res.writeHead(200, {'Content-Type': 'text/html'});
    res.end(`<h1>Hello from ${os.hostname()}</h1><p>Instance: ${process.env.INSTANCE_ID || 'unknown'}</p>`);
  }
}).listen(3000);
APPEOF
node /opt/webserver/app.js &
EOF
)

aws ec2 create-launch-template \
    --launch-template-name "lab-template" \
    --launch-template-data "{
        \"ImageId\": \"<your-ubuntu-ami-id>\",
        \"InstanceType\": \"t3.micro\",
        \"SecurityGroupIds\": [\"${APP_SG}\"],
        \"UserData\": \"${USER_DATA}\"
    }"
```

4. Create the ALB, target group, and ASG (using values from above steps), then verify scaling works by checking instance count.

5. Test load balancing by requesting the ALB DNS multiple times:
```bash
ALB_DNS="<your-alb-dns>.ap-south-1.elb.amazonaws.com"
for i in {1..10}; do
    curl -s http://${ALB_DNS}/ | grep "Hello from"
done
## Each request may return a different hostname - confirming load balancing works
```

**Expected result:** Different `hostname` values appear across requests, proving traffic is distributed across multiple EC2 instances behind the ALB.

---

## Quick Reference and Common Mistakes

| Command | :--- | Purpose |
|:---|:---|:---|
| `aws ec2 describe-instances` | List all EC2 instances | |
| `aws autoscaling describe-auto-scaling-groups` | List all ASGs | |
| `aws autoscaling set-desired-capacity` | Manually set ASG size | |
| `aws ec2 stop-instances` | Stop instance (keeps data) | |
| `aws ec2 terminate-instances` | Permanently delete instance | |
| `aws elbv2 describe-target-health` | Check which targets are healthy | |

**Running production workloads on t3 instances.** T3 instances throttle when CPU credits run out. Web API servers, databases, and anything needing consistent performance should run on `m6i` or `c6i` families. T3 is for dev/test or genuinely low-traffic apps.

**Setting min-size to 1 in production ASGs.** A single-instance setup has no high availability. If that one instance fails, your app is down until ASG launches a replacement (takes 2-3 minutes). Minimum viable production is min=2 across 2 AZs.

**Not configuring a health check grace period.** When a new instance launches and starts registering with the target group, the app may need 60-90 seconds to start. If the health check grace period is too short, the ALB marks the instance unhealthy before the app is ready and ASG terminates it - causing a launch loop.

**Using launch configurations instead of launch templates.** Launch configurations are the legacy way to configure ASGs. They are immutable - every change requires creating a new one. Launch templates support versioning and are AWS's current recommendation. All new ASGs should use launch templates.

**Forgetting to terminate test instances.** EC2 instances charge per second while running. A forgotten `m6i.4xlarge` costs ~$600/month. Always set up billing alerts in AWS Cost Explorer and tag all resources with environment and owner.

