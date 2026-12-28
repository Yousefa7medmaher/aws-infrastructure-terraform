<p align="center"><img src="./.github/assets/header.svg" width="100%" alt="AWS 2-tier infrastructure. A public web tier and a private application tier on AWS, built from small reusable Terraform modules."/></p>

## <img src="./.github/assets/icon-overview.svg" width="30" align="top" alt=""/> Overview

This project builds a scalable AWS infrastructure using Terraform with a clear separation of modules and environments. The architecture follows a 2-tier design with a public layer for web servers and a private layer for application infrastructure.

The infrastructure is designed to be reusable, modular, and follows production-inspired patterns while maintaining simplicity for learning and development purposes.

## <img src="./.github/assets/icon-architecture.svg" width="30" align="top" alt=""/> Architecture

The 2-tier infrastructure consists of:

**Public Layer:**
- VPC with internet-facing resources
- Public subnets for web servers
- Internet Gateway for inbound traffic
- NAT Gateway for outbound traffic from private layer

**Private Layer:**
- Private subnets for application servers
- Route table with NAT Gateway for outbound internet access
- No direct internet access (secure)

**Network Flow:**
- External traffic flows through the Internet Gateway to EC2 instances in the public subnet
- EC2 instances can communicate with private subnet resources
- Private subnet resources use the NAT Gateway for outbound internet access

## <img src="./.github/assets/icon-structure.svg" width="30" align="top" alt=""/> Project Structure

```
aws-infrastructure-terraform/
├── modules/                    # Main reusable infrastructure modules
│   ├── network/
│   │   ├── vpc/                # VPC creation with configurable CIDR
│   │   ├── subnet/             # Subnet module with AZ support
│   │   └── network-module/     # Internet Gateway, NAT Gateway, and Route Tables
│   ├── compute/                # EC2 instance provisioning module
│   └── security/
│       └── sg/                 # Security Groups module
│
└── environments/                # Environment-specific configurations
    └── dev/                     # Development environment
        ├── main.tf              # Module orchestration and resource composition
        ├── variables.tf         # Environment-specific variable definitions
        ├── terraform.tfvars     # Variable values for dev environment
        ├── provider.tf          # AWS provider configuration
        └── backend.tf           # Remote state backend configuration
```

## <img src="./.github/assets/icon-services.svg" width="30" align="top" alt=""/> Modules Overview

### VPC Module (`modules/network/vpc`)

**Responsibilities:**
- Creates the base Virtual Private Cloud (VPC)
- Configures VPC CIDR block for IP addressing
- Outputs VPC ID for use by other modules

**Key Variables:**
| Variable | Description |
|---|---|
| `vpc_cidr` | CIDR block for the VPC (e.g., `10.0.0.0/16`) |

**Outputs:**
| Output | Description |
|---|---|
| `vpc_id` | The ID of the created VPC |

### Subnet Module (`modules/network/subnet`)

**Responsibilities:**
- Creates reusable subnets for both public and private use
- Supports different CIDR blocks for subnet configuration
- Supports multiple Availability Zones (AZs) for flexibility

**Key Variables:**
| Variable | Description |
|---|---|
| `vpc_id` | VPC ID where subnet will be created |
| `subnet_cidr` | CIDR block for the subnet |
| `az` | Availability Zone for subnet placement |

**Outputs:**
| Output | Description |
|---|---|
| `subnet_id` | The ID of the created subnet |

### Network Module (`modules/network/network-module`)

**Responsibilities:**
- Manages all networking components
- Configures Internet Gateway for public subnet internet access
- Provisions NAT Gateway for private subnet outbound access
- Creates and manages route tables for traffic direction
- Associates subnets with appropriate route tables

**Components:**
- **Internet Gateway** — Enables internet communication for public resources
- **NAT Gateway** — Enables outbound internet access for private resources
- **Public Route Table** — Routes `0.0.0.0/0` traffic to Internet Gateway
- **Private Route Table** — Routes `0.0.0.0/0` traffic to NAT Gateway
- **Route Table Associations** — Links subnets to their respective route tables

**Key Variables:**
| Variable | Description |
|---|---|
| `vpc_id` | VPC ID for network resources |
| `public_subnet_id` | Public subnet ID for NAT Gateway placement |
| `private_subnet_id` | Private subnet ID for routing configuration |

### Compute Module (`modules/compute`)

**Responsibilities:**
- Creates and configures EC2 instances
- Uses latest Amazon Linux 2023 AMI automatically
- Installs and configures Nginx web server via user data
- Associates instance with security group
- Assigns public IP address for internet access

**Features:**
- **AMI:** Automatically fetches latest Amazon Linux 2023
- **Instance Type:** Configurable (default: `t2.micro` for free tier)
- **User Data:** Automated Nginx installation and startup
- **Networking:** Public IP assignment for SSH and HTTP access

**Key Variables:**
| Variable | Description |
|---|---|
| `instance_type` | EC2 instance type |
| `key_name` | EC2 Key Pair name for SSH access |
| `subnet_id` | Subnet ID where instance will be launched |
| `sg_id` | Security Group ID for network access control |
| `name` | Name tag for the instance |

**Outputs:**
| Output | Description |
|---|---|
| `instance_id` | The ID of the created EC2 instance |

### Security Module (`modules/security/sg`)

**Responsibilities:**
- Creates security groups for network access control
- Defines ingress rules for inbound traffic
- Defines egress rules for outbound traffic

**Allowed Inbound Traffic:**
- SSH (Port 22) — For remote server management
- HTTP (Port 80) — For web server access

**Allowed Outbound Traffic:**
- All traffic (protocol `-1`) — For system updates and external communication

**Key Variables:**
| Variable | Description |
|---|---|
| `vpc_id` | VPC ID where security group will be created |

**Outputs:**
| Output | Description |
|---|---|
| `sg_id` | The ID of the created security group |

## <img src="./.github/assets/icon-config.svg" width="30" align="top" alt=""/> Environments

### Development Environment (`environments/dev`)

**Purpose:** Development and testing of infrastructure changes

**Deployed Resources:**
- VPC with `10.0.0.0/16` CIDR block
- Public subnet (`10.0.1.0/24`) for web servers
- Private subnet (`10.0.2.0/24`) for application layer foundation
- Internet Gateway for public internet access
- NAT Gateway for private subnet outbound access
- EC2 instance running Nginx web server
- Security Group allowing SSH and HTTP access

**Use Cases:**
- Testing infrastructure changes before production
- Development and staging environments
- Learning and experimentation with AWS infrastructure

## <img src="./.github/assets/icon-usage.svg" width="30" align="top" alt=""/> How to Use

### Prerequisites

- Terraform 1.0 or higher installed
- AWS CLI configured with credentials
- EC2 Key Pair created in AWS console (for SSH access)
- S3 bucket for remote state (needs to be created manually first)
- DynamoDB table for state locking (needs to be created manually first)

### Step 1: Navigate to Development Environment

Open terminal and change to the dev environment directory:

```bash
cd environments/dev
```

### Step 2: Configure Remote State Backend

Before initializing, ensure your S3 bucket and DynamoDB table exist in AWS:

**S3 Bucket:**
- Name: `my-terraform-state-9090` (or update `backend.tf` with your bucket name)
- Versioning: Enabled
- Encryption: Enabled

**DynamoDB Table:**
- Name: `terraform-locks` (or update `backend.tf` with your table name)
- Primary Key: `LockID` (String)

### Step 3: Initialize Terraform

Initialize Terraform in the dev environment. This downloads required providers and prepares the backend:

```bash
terraform init
```

Output will show backend initialized and plugin installation.

### Step 4: Review Plan

Preview all infrastructure changes before applying:

```bash
terraform plan
```

This command will:
- Validate configuration syntax
- Show all resources that will be created
- Display any errors or warnings
- Allow review before making changes

### Step 5: Apply Configuration

Deploy the infrastructure to AWS:

```bash
terraform apply
```

When prompted, review the plan and type `yes` to confirm deployment.

### Step 6: Retrieve Outputs

After successful apply, Terraform displays outputs. Retrieve them anytime with:

```bash
terraform output
```

Key outputs include:
- **VPC ID:** Identifier for your Virtual Private Cloud
- **Public IP:** EC2 instance public IP address for access

## <img src="./.github/assets/icon-usage.svg" width="30" align="top" alt=""/> Accessing the Application

After deployment completes:

### 1. Obtain EC2 Instance Public IP

**From AWS Console:**
- Navigate to EC2 Dashboard
- Find instance named `joo-ec2-213214e`
- Copy the Public IPv4 address

**From Terraform:**
```bash
terraform output
```
Look for the `ec2_public_ip` value.

### 2. Access Web Server

Open your web browser and navigate to:

```
http://<EC2-PUBLIC-IP>
```

You should see the message:

```
Hello from Terraform EC2
```

### 3. SSH Access (Optional)

Connect to the instance via SSH:

```bash
ssh -i /path/to/your/key.pem ec2-user@<EC2-PUBLIC-IP>
```

Where:
- `/path/to/your/key.pem` — Path to your EC2 Key Pair
- `<EC2-PUBLIC-IP>` — Public IP address from step 1

## <img src="./.github/assets/icon-features.svg" width="30" align="top" alt=""/> Key Concepts Covered

This project demonstrates the following infrastructure and cloud concepts:

**Terraform Concepts:**
- Infrastructure as Code (IaC) — Define infrastructure in code
- Modules — Reusable infrastructure components
- Variables — Parameterized configuration
- Outputs — Exposing values from modules
- Remote Backend — Centralized state management
- State Locking — Preventing concurrent modifications

**AWS Concepts:**
- VPC — Virtual Private Cloud for network isolation
- Subnets — Network segmentation within VPC
- Internet Gateway — Internet connectivity for VPC
- NAT Gateway — Outbound internet access for private resources
- Route Tables — Traffic direction and routing
- Security Groups — Firewall rules for resources
- EC2 — Elastic Compute Cloud instances
- AMI — Machine images for instances
- EIP — Elastic IP addresses for NAT Gateway

**Infrastructure Design:**
- Network Architecture — Multi-tier network design
- High Availability — Foundation for distributed systems
- Security — Network isolation and access control
- Scalability — Modular design for growth

## <img src="./.github/assets/icon-warning.svg" width="30" align="top" alt=""/> Destroying Infrastructure

When finished with testing or development, remove all AWS resources to avoid charges:

```bash
cd environments/dev
terraform destroy
```

When prompted, type `yes` to confirm destruction.

> **Warning:** This will delete all infrastructure created by Terraform. Ensure this is intentional before confirming.

## <img src="./.github/assets/icon-roadmap.svg" width="30" align="top" alt=""/> Future Improvements

The following enhancements are recommended for production-ready infrastructure:

**High Availability:**
- Application Load Balancer (ALB) for traffic distribution
- Auto Scaling Groups (ASG) for dynamic scaling
- Multi-AZ deployment across availability zones
- Health checks and automatic recovery

**State Management:**
- Remote Backend — Already implemented with S3 and DynamoDB
- State Locking — Already enabled via DynamoDB
- Team Access — Configure IAM policies for team members

**Environment Management:**
- Multi-Environment Support — staging and production environments
- Separate tfvars files — Environment-specific configurations
- Terraform Workspaces — Alternative environment management approach

**Security Enhancements:**
- Restrict SSH access to specific IP ranges
- HTTPS/TLS support for web traffic
- Systems Manager Session Manager for bastion-less access
- VPC Security Best Practices documentation

**Monitoring and Logging:**
- CloudWatch Integration — CPU, network, disk metrics
- VPC Flow Logs — Network traffic analysis
- Application Logging — Centralized log aggregation
- Performance Monitoring — Infrastructure metrics

**Infrastructure Expansion:**
- Relational Database Service (RDS) — Database layer
- ElastiCache — Caching layer for applications
- S3 — Object storage for static content
- CloudFront — Content delivery network

**CI/CD Integration:**
- GitHub Actions — Automated infrastructure deployment
- Terraform Plan in CI — Automatic plan on pull requests
- Terraform Apply in CI — Automated deployment on merge
- Plan Review Process — Team approval workflows

## <img src="./.github/assets/icon-warning.svg" width="30" align="top" alt=""/> Troubleshooting

### Common Issues and Solutions

**Error:** The Terraform AWS provider version requirement is not met

**Solution:** Update AWS provider configuration in `provider.tf` or run:
```bash
terraform init -upgrade
```

---

**Error:** `AccessDenied` when accessing S3 backend

**Solution:** Verify AWS credentials and IAM permissions for S3 and DynamoDB access

---

**Error:** Resource already exists

**Solution:** Either destroy existing infrastructure first or check AWS console for conflicting resources

---

**Error:** EC2 instance not accessible via HTTP

**Solution:** Verify security group allows port 80, check instance is running, verify EC2 Key Pair is set correctly

---

For additional troubleshooting, check:
- AWS CloudTrail for API call logs
- EC2 instance system logs in AWS console
- Terraform state file for resource configuration

## <img src="./.github/assets/icon-people.svg" width="30" align="top" alt=""/> Author

This project was created as part of a DevOps and Cloud Infrastructure learning journey to demonstrate infrastructure as code practices and AWS networking fundamentals.
