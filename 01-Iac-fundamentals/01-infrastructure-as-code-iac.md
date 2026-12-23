# 01 - Infrastructure as Code (IaC) - Complete Notes

## 1. What is Infrastructure as Code (IaC)?

Infrastructure as Code (IaC) is the practice of managing and provisioning IT infrastructure using code instead of manually creating and configuring resources through a graphical user interface.

Traditionally, infrastructure engineers manually create servers, configure networks, install software and manage storage.

With IaC, we define the required infrastructure in configuration files and use automation tools to create and manage it.

### Traditional Infrastructure vs IaC

**Traditional Infrastructure Management:**

- Manually create EC2 instances.
- Manually configure VPC and subnets.
- Manually install applications.
- Manually configure load balancers.
- Difficult to reproduce consistently.

**Infrastructure as Code:**

- Define infrastructure in code.
- Automate resource creation.
- Reuse configurations.
- Maintain version history using Git.
- Reproduce infrastructure consistently.

### Example: Manual vs Automated EC2 Creation

**Manual approach:**

1. Login to AWS Console.
2. Navigate to EC2.
3. Click Launch Instance.
4. Select AMI.
5. Select instance type.
6. Configure networking.
7. Configure security groups.
8. Launch the instance.

**IaC approach using Terraform:**

```hcl
resource "aws_instance" "web_server" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"

  tags = {
    Name = "Terraform-Web-Server"
  }
}
```

Commands:

```bash
terraform init
terraform plan
terraform apply
```

Terraform creates infrastructure based on the configuration.

Note: The AMI ID is an example placeholder. Use an appropriate AMI for your AWS region.

---

## 2. Why Do We Need IaC?

Important problems IaC solves:

| Problem | How IaC Helps |
|---|---|
| Manual configuration | Automates infrastructure |
| Human errors | Consistent configurations |
| Slow provisioning | Faster deployments |
| Configuration differences | Reproducible environments |
| Difficult tracking | Git version control |
| Infrastructure duplication | Reusable templates |
| Scaling complexity | Automated resource creation |
| Disaster recovery | Rebuild infrastructure from code |

### Real-World DevOps Scenario

Imagine your company has three environments:

- Development
- Testing
- Production

Without IaC, engineers may manually create infrastructure separately in each environment. This can lead to configuration differences.

With Terraform, you can define reusable infrastructure and deploy it with environment-specific variables.

```text
                 Terraform Code
                       |
             ---------------------
             |         |         |
           Dev       QA        Prod
             |         |         |
            AWS       AWS       AWS
            VPC       VPC       VPC
            EC2       EC2       EC2
```

The infrastructure definition is reusable, while environment-specific values can differ.

---

## 3. Types of Infrastructure as Code

IaC approaches are commonly classified into two major types:

1. Declarative approach
2. Imperative approach

### 3.1 Declarative Approach

Declarative IaC means defining WHAT infrastructure you want, and the automation tool determines HOW to achieve the desired state.

You specify the final desired configuration.

Example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"

  tags = {
    Name = "WebServer"
  }
}
```

You tell Terraform:

"I need an EC2 instance with this configuration."

Terraform determines the operations needed to achieve that state.

**Tools using declarative approaches:**

- Terraform
- AWS CloudFormation
- Kubernetes
- Azure Bicep

### 3.2 Imperative Approach

Imperative IaC means specifying HOW to perform the task, step by step.

You define the sequence of commands or actions to execute.

Example using Bash:

```bash
#!/bin/bash

sudo apt update

sudo apt install nginx -y

sudo systemctl enable nginx

sudo systemctl start nginx
```

Here, you explicitly tell the machine:

1. Update packages.
2. Install Nginx.
3. Enable Nginx.
4. Start Nginx.

**Tools and approaches commonly used for imperative automation:**

- Bash scripts
- Python scripts
- PowerShell

Ansible can also execute imperative tasks, although its playbooks are commonly written to describe the desired configuration.

### Declarative vs Imperative

| Declarative | Imperative |
|---|---|
| Defines WHAT is required | Defines HOW to achieve it |
| Describes desired state | Describes execution steps |
| Tool determines required changes | Engineer specifies operations |
| Example: Terraform | Example: Bash script |
| Usually easier to maintain at scale | Useful for procedural workflows |

**Interview example:**

Declarative:

"I need Nginx installed and running."

Imperative:

"Run apt update, install Nginx, enable the service and start it."

---

## 4. What is a Declarative Language?

A declarative language allows us to describe the desired result without specifying every step required to achieve it.

Terraform uses a declarative configuration language called HCL (HashiCorp Configuration Language).

### What is HCL?

HCL is a configuration language developed by HashiCorp. Terraform uses HCL to define infrastructure resources, providers, variables, outputs and other configurations.

Example:

```hcl
provider "aws" {
  region = "ap-south-1"
}

resource "aws_s3_bucket" "my_bucket" {
  bucket = "my-terraform-learning-bucket-12345"
}
```

Explanation:

- `provider` defines the AWS provider configuration.
- `resource` declares the infrastructure resource.
- `aws_s3_bucket` specifies the resource type.
- `my_bucket` is the local resource name.

Terraform interprets this configuration and communicates with AWS through the AWS provider.

### Common Declarative Languages and Formats

| Language / Format | Common Usage |
|---|---|
| HCL | Terraform |
| YAML | Ansible, Kubernetes manifests |
| JSON | CloudFormation, API configurations |
| Bicep | Azure infrastructure |

**Important:** YAML and JSON are data serialization/configuration formats, not necessarily programming languages in the conventional sense.

---

## 5. Main Categories of Infrastructure Automation Tools

Infrastructure automation involves several different activities.

Important categories:

1. Provisioning tools
2. Configuration management tools
3. Server templating tools
4. Container orchestration tools

### 5.1 Provisioning Tools

**What is provisioning?**

Provisioning means creating and preparing infrastructure resources required to run applications.

Examples:

- Creating AWS VPC.
- Creating public and private subnets.
- Creating EC2 instances.
- Creating security groups.
- Creating S3 buckets.
- Creating RDS databases.
- Creating load balancers.

#### Provisioning Tools

**Terraform**

- Multi-cloud Infrastructure as Code tool.
- Creates and manages infrastructure using HCL.
- Supports AWS, Azure, GCP and other providers.
- Declarative approach.

**AWS CloudFormation**

- AWS-native infrastructure provisioning tool.
- Uses JSON or YAML templates.
- Creates and manages AWS resources.

**Pulumi**

- Infrastructure automation using general-purpose programming languages.
- Supports Python, TypeScript, Go and others.

#### Real-World Example

Your company wants to create:

```text
AWS
 |
 +-- VPC
 |    |
 |    +-- Public Subnet
 |    +-- Private Subnet
 |
 +-- Internet Gateway
 |
 +-- EC2 Instances
 |
 +-- Application Load Balancer
 |
 +-- Security Groups
```

Terraform can provision all these resources.

---

### 5.2 Configuration Management Tools

**What is configuration management?**

Configuration management means installing, configuring and maintaining software and system settings on already provisioned servers.

After provisioning an EC2 instance, you may need to:

- Install Nginx.
- Install Docker.
- Configure SSH.
- Create Linux users.
- Configure permissions.
- Start and enable services.
- Deploy application files.
- Maintain consistent server configurations.

These tasks are handled by configuration management tools.

#### Configuration Management Tools

**Ansible**

- Agentless automation tool.
- Commonly uses SSH to configure Linux servers.
- Playbooks are written in YAML.
- Used for configuration management and automation.

**Puppet**

- Configuration management tool.
- Uses a declarative model to maintain desired system configurations.

**Chef**

- Configuration management platform.
- Uses Ruby-based recipes and cookbooks.

**Salt**

- Infrastructure automation and configuration management tool.
- Supports remote execution and state management.

#### Ansible Practical Example

Suppose you have already created an EC2 instance using Terraform.

Now use Ansible to install Nginx.

```yaml
---
- name: Configure Web Server
  hosts: webservers
  become: yes

  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
        update_cache: yes

    - name: Start Nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

**What happens?**

1. Ansible connects to the target server.
2. It checks the desired package state.
3. Installs Nginx if missing.
4. Ensures Nginx is running.
5. Enables Nginx at boot.

---

### 5.3 Server Templating Tools

**What is server templating?**

Server templating means creating a reusable machine image containing an operating system and preconfigured software.

Instead of installing and configuring everything each time a new server is created, you prepare a machine image once and reuse it.

#### Why Do We Need Server Templating?

Imagine your company needs 20 identical web servers.

Without server templating:

- Launch 20 EC2 instances.
- Install operating systems and dependencies.
- Install application software.
- Configure each machine.
- Repeat the process.

With server templating:

1. Create one base machine.
2. Install required software.
3. Configure the application.
4. Build a machine image.
5. Launch multiple servers from that image.

#### Server Templating Tools

**Packer**

- HashiCorp tool used to build machine images.
- Supports AWS AMIs and other platforms.
- Automates image creation.

**Docker**

- Builds reusable container images containing application code, dependencies and runtime configuration.
- Related to image templating but is not a traditional VM image builder.

#### Example: Packer and AWS AMI

```text
Base Operating System
         |
         v
Install Nginx
         |
         v
Install Dependencies
         |
         v
Configure Application
         |
         v
      Packer
         |
         v
      AWS AMI
         |
         v
  Launch Multiple EC2
```

Terraform can then use the AMI created by Packer to launch EC2 instances.

---

### 5.4 Container Orchestration Tools

Container orchestration means automating the deployment, scaling, networking and management of containers.

Example:

Your application runs inside Docker containers. You need to deploy hundreds of containers across multiple servers.

Manually managing them becomes difficult.

Container orchestration tools help manage this complexity.

**Popular Tools:**

- Kubernetes – Container orchestration platform.
- Amazon ECS – AWS container orchestration service.
- Amazon EKS – Managed Kubernetes service on AWS.

---

## 6. Difference Between Infrastructure Automation Categories

| Category | Main Responsibility | Example Tools |
|---|---|---|
| Provisioning | Create infrastructure | Terraform, CloudFormation |
| Configuration management | Configure servers | Ansible, Puppet, Chef |
| Server templating | Build reusable machine images | Packer |
| Container orchestration | Manage container workloads | Kubernetes, ECS |

### Real-World DevOps Workflow

Imagine a company wants to deploy an application on AWS.

```text
1. Terraform - Provisioning
          |
          v
Create VPC, Subnets, EC2, ALB,
Security Groups and Networking
          |
          v
2. Ansible - Configuration
          |
          v
Install Docker, configure services,
deploy software
          |
          v
3. Packer - Image Building
          |
          v
Build reusable preconfigured
machine images
          |
          v
4. Kubernetes - Container Orchestration
          |
          v
Deploy, scale and manage
container workloads
```

**Note:** These tools do not have to be used in this exact sequence. For example, Packer can build an image before Terraform deploys EC2 instances from it.

---

## 7. Getting Started with Terraform

### 7.1 What is Terraform?

Terraform is an open-source Infrastructure as Code tool developed by HashiCorp.

It allows engineers to define, provision and manage infrastructure across cloud platforms and other services using configuration files.

Official documentation:

https://developer.hashicorp.com/terraform/docs

### 7.2 Why Terraform?

- Automates infrastructure creation.
- Supports multiple cloud providers.
- Uses declarative configuration.
- Supports reusable modules.
- Maintains infrastructure state.
- Provides execution plans before changes.
- Integrates with Git and CI/CD pipelines.

### 7.3 Terraform Architecture

Important components:

| Component | Responsibility |
|---|---|
| Terraform CLI | Executes Terraform commands |
| Configuration files | Define desired infrastructure |
| Terraform Core | Reads configuration and calculates changes |
| Providers | Communicate with infrastructure APIs |
| State file | Tracks Terraform-managed resources |
| Backend | Stores Terraform state |

### 7.4 How Terraform Works

```text
Terraform Configuration
        |
        v
    terraform init
        |
        v
  Download Providers
        |
        v
    terraform plan
        |
        v
 Compare desired state
 with current state
        |
        v
    terraform apply
        |
        v
 Terraform Provider
        |
        v
      AWS API
        |
        v
 AWS Infrastructure Created
        |
        v
   Update State File
```

### Important Terraform Commands

| Command | Purpose |
|---|---|
| `terraform init` | Initialize working directory |
| `terraform fmt` | Format Terraform code |
| `terraform validate` | Validate configuration |
| `terraform plan` | Preview infrastructure changes |
| `terraform apply` | Apply infrastructure changes |
| `terraform destroy` | Destroy managed infrastructure |
| `terraform show` | Display current state or plan |
| `terraform state list` | List resources in state |

---

## 8. Terraform Installation and First Practical

### Step 1: Install Terraform

Official installation guide:

https://developer.hashicorp.com/terraform/install

Verify installation:

```bash
terraform version
```

### Step 2: Create Your First Project

Inside your GitHub repository:

```text
terraform-learning-journey/
│
├── 01-terraform-fundamentals/
│   ├── 01-what-is-iac.md
│   ├── 02-terraform-introduction.md
│   └── 03-terraform-installation.md
│
└── first-terraform-practical/
    └── main.tf
```

### Step 3: Create main.tf

This practical uses the Local provider, so AWS credentials are not required.

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.0"
    }
  }
}

resource "local_file" "learning" {
  filename = "terraform-learning.txt"
  content  = "Hello! I am learning Terraform."
}
```

### Step 4: Execute Terraform

```bash
terraform init

terraform fmt

terraform validate

terraform plan

terraform apply
```

Type `yes` when Terraform asks for confirmation.

### Step 5: Verify the File

```bash
cat terraform-learning.txt
```

Expected output:

```text
Hello! I am learning Terraform.
```

### Step 6: Destroy the Resource

```bash
terraform destroy
```

This removes the file managed by Terraform.

---

## 9. Important Interview Questions and Answers

### Q1. What is Infrastructure as Code?

IaC is the practice of managing and provisioning infrastructure using machine-readable configuration files instead of manually creating resources.

### Q2. What are the two main IaC approaches?

Declarative and imperative.

### Q3. What is the difference between declarative and imperative?

Declarative defines the desired final state, whereas imperative defines the steps required to achieve that state.

### Q4. What is HCL?

HashiCorp Configuration Language. Terraform uses HCL to define infrastructure configurations.

### Q5. What is provisioning?

Provisioning is creating infrastructure resources such as EC2 instances, VPCs, subnets and databases.

### Q6. What is configuration management?

Configuration management is installing, configuring and maintaining software and system settings on servers.

### Q7. What is server templating?

Server templating is creating reusable machine images containing preconfigured operating systems and software.

### Q8. What is the difference between Terraform and Ansible?

Terraform is primarily an infrastructure provisioning and management tool, while Ansible is primarily used for configuration management and automation. They can complement each other.

### Q9. What is Packer?

Packer is a tool used to build automated, reusable machine images.

### Q10. Why do we use Terraform instead of manually creating AWS resources?

Terraform makes infrastructure repeatable, version-controlled, automated and easier to maintain.

---

## 10. Practical Assignments

Complete these assignments before moving to the next course section.

- [ ] Explain IaC in your own words with a real-world example.
- [ ] Compare manual infrastructure creation with IaC.
- [ ] Explain declarative vs imperative approaches.
- [ ] Write a Terraform HCL configuration using the Local provider.
- [ ] Install Terraform and verify its version.
- [ ] Run init, fmt, validate, plan and apply.
- [ ] Create a file using Terraform.
- [ ] Destroy the resource and verify its removal.
- [ ] Explain provisioning vs configuration management.
- [ ] Explain how Terraform, Ansible and Packer work together.

---

## 11. Important Takeaways

Before starting the next Terraform lesson, make sure you understand these concepts:

1. IaC means managing infrastructure through code.
2. Declarative means defining WHAT you want.
3. Imperative means defining HOW to achieve it.
4. HCL is Terraform's configuration language.
5. Terraform is primarily used for provisioning infrastructure.
6. Ansible is primarily used for configuration management.
7. Packer is used for machine image building.
8. Kubernetes is used for container orchestration.

## 12. Next Learning Topic

**Terraform Architecture – Deep Dive**

Topics to study:

- Terraform Core
- Terraform Providers
- Provider Plugins
- Terraform Configuration Files
- Terraform State Files
- Terraform Workflow
- Terraform Execution Lifecycle

---

**Learning Resource:** KodeKloud – Terraform for Beginners

**Documentation:** https://developer.hashicorp.com/terraform/docs

**Repository:** terraform-learning-journey