# Auto Scaling

---

## Project Description

A customer is launching a public-facing web application that must remain available during traffic spikes while minimizing infrastructure costs during normal usage. The application must automatically scale compute capacity based on CPU spikes and distribute traffic evenly across multiple servers without manual intervention.

Your task is to design and deploy a highly available, auto-scaling web tier using Amazon EC2 Auto Scaling and an Application Load Balancer (ALB) that satisfies the business and technical requirements below using AWS best practices.

**Additional customer requirements:**

- The application runs in a secure, private network with no direct inbound access to servers
- All infrastructure is provisioned using Infrastructure as Code (IaC) for repeatability and auditability
- Scaling behaviour can be visually and functionally demonstrated to stakeholders

---

## Functional Requirements

- The web application must automatically adjust the number of backend servers based on demand, providing a consistent user experience regardless of traffic volume
- End users must access the application through a single public endpoint without knowing how many servers are running behind the scenes
- User requests must be distributed evenly across available servers to prevent any single server becoming a bottleneck
- When load exceeds acceptable thresholds, the platform must automatically provision additional compute capacity
- Each server instance must be uniquely identifiable during demonstrations so stakeholders can verify traffic is being served by multiple instances and observe scaling events in real time
- Backend servers must not be directly exposed to the public internet
- The deployment must support repeatability through automated infrastructure provisioning

---

## Technical Requirements

### Auto Scaling Configuration

Create an Auto Scaling Group (ASG) with:

- Minimum capacity: **1**
- Desired capacity: **1**
- Maximum capacity: **4**

Configure scaling policies to:

- Trigger scale-out when average CPU utilization exceeds **30%**
- Use a Launch Template defined in CloudFormation

### Networking and Load Balancing

Deploy:

- Two public subnets (across two Availability Zones) for the ALB
- Private subnets for EC2 instances

The Application Load Balancer must:

- Be internet-facing
- Distribute traffic across instances using round-robin behaviour

A **Regional NAT Gateway** must be provisioned to allow private instances to access the internet for package installation and updates.

### Instance Configuration

EC2 instances must:

- Use Amazon Linux AMI
- Install and configure Apache HTTP Server using EC2 User Data
- Deploy the web application as part of instance initialization
- Have no inbound SSH access

### Infrastructure Automation

All infrastructure components must be:

- Defined in a single or modular CloudFormation template
- Deployed using **CloudFormation GitSync**

The template must include:

- VPC, subnets, routing, IGW, NAT Gateway
- ALB, target groups, and listeners
- ASG, launch template, and scaling policies

---

## Validation and Demonstration (Live Review)

During the live review session you must demonstrate:

- Access to the application via the ALB endpoint
- Requests being served by different instances (verified via instance ID or IP changes)
- Scale-out event triggered by a CPU stress test
- New instances joining the target group automatically

---

## Deliverables

- Public GitHub repository URL containing:
  - CloudFormation template(s)
  - Any supporting documentation
- ALB DNS name for testing and validation
- Live demonstration during the lab review session

---

## Architecture

```
                 Internet
                    │
            ┌───────▼────────┐
            │      ALB       │  internet-facing, 2 public subnets, round-robin
            └───────┬────────┘
                    │ HTTP (SG → SG)
       ┌────────────┼────────────┐
       │            │            │
  ┌────▼────┐  ┌────▼────┐  ┌────▼────┐
  │  EC2    │  │  EC2    │  │  EC2    │   ASG min=1 desired=1 max=4
  │ (priv-1)│  │ (priv-2)│  │ (priv-?)│   Amazon Linux 2023 + httpd + stress-ng
  └────┬────┘  └────┬────┘  └────┬────┘
       └─────► NAT Gateway (public-1) ──► IGW ──► Internet (outbound only)
```

- VPC `10.0.0.0/16`, two AZs.
- Public subnets host the ALB + the single Regional NAT Gateway.
- Private subnets host the EC2 instances — no public IP, no SSH ingress.
- Target-tracking scaling policy on **`ALBRequestCountPerTarget` = 50 req/target/min** (creates both scale-out and scale-in alarms automatically).
- Instance role attaches `AmazonSSMManagedInstanceCore` so you can shell in via **Session Manager** without SSH.

## Files

- `template.yaml` — full CloudFormation template (single file, modular sections).
- `deployment.yaml` — CloudFormation Git sync deployment file (points at `template.yaml`, holds parameters + tags).
- `README.md` — this file.

## Deployment (CloudFormation Git sync)

One-time setup in the AWS console (per region / account):

1. Connect this GitHub repo to AWS via CodeStar / AWS Connections.
2. **CloudFormation → Create stack → Sync from Git**.
3. Pick this repo, branch `main`, and set the deployment file path to `Auto Scaling web tier with ALB/deployment.yaml`.
4. Choose / create a service role with permissions to provision the listed resources (VPC, EC2, ELBv2, IAM, AutoScaling).
5. Confirm — CloudFormation creates the stack.

After that, **any push that touches `deployment.yaml` or `template.yaml` automatically rolls out a change set**. Pushes anywhere else in the repo (other subprojects) do not trigger this stack — Git sync only watches the configured deployment file.

## Validation / live demo

After the stack reaches `CREATE_COMPLETE`, grab the `AlbUrl` from the stack Outputs.

1. **Single endpoint** — open the ALB URL in a browser; the page shows the serving instance's ID, AZ, and private IP.
2. **Traffic distribution** — once the ASG has ≥2 instances, refresh repeatedly (or `for i in {1..20}; do curl -s "$ALB" | grep Instance; done`) and watch the instance ID rotate.
3. **Scale-out** — generate sustained HTTP load from your laptop (or any shell):
   ```
   ALB=$(aws cloudformation describe-stacks --stack-name <stack> \
     --query "Stacks[0].Outputs[?OutputKey=='AlbDnsName'].OutputValue" --output text)
   # 50 concurrent workers hammering the ALB:
   for i in $(seq 1 50); do
     ( while true; do curl -s "http://$ALB/" >/dev/null; done ) &
   done
   ```
   With one instance live, `ALBRequestCountPerTarget` quickly passes 50 req/min, the target-tracking policy provisions more instances, and the per-target average drops back toward 50. Watch `EC2 Auto Scaling → Activity` and the `ALBRequestCountPerTarget` CloudWatch metric.

   (If you also want to demonstrate CPU pressure, every instance still has `stress-ng` installed — `curl http://localhost/cgi-bin/stress.cgi` via SSM Session Manager.)
4. **Auto-registration** — new instances appear in the target group as `healthy` within ~30–60s and start serving traffic.
5. **Scale-in** — stop the load (`kill %1 %2 ...` or close the shell). Once the per-target request rate drops, the same policy scales back down to `MinSize=1` (covers the extra-credit scale-in requirement).

## Cost / cleanup

The NAT Gateway and the ALB are the main cost drivers (~hourly each). When done demonstrating: delete the stack in CloudFormation — every resource is owned by the stack and removed cleanly.

---

## Rubrics

| Category | Criteria | Points |
|----------|----------|--------|
| **Infrastructure and high availability design** | Correct multi-AZ VPC and subnet configuration | 10 |
| | Provisioning of ALB, Regional NAT Gateway, and routing setup | 15 |
| | Well-defined ASG, launch template, and scaling policies | 10 |
| | Infrastructure follows security and cost optimization best practices | 10 |
| **Application behaviour and auto scaling** | Web application correctly displays instance-specific information | 10 |
| | CPU stress mechanism functions as intended | 10 |
| | Scale-out event successfully triggered and observed | 10 |
| | New instances register with ALB target group automatically | 5 |
| **Load balancing and traffic distribution** | ALB distributes traffic across multiple instances | 10 |
| **Extra credit** | Clean, modular, well-documented CloudFormation template; clear explanation of scaling policies and thresholds; optional scale-in behaviour implemented and demonstrated | Up to 10 |
| **Total** | | **100 pts** |
