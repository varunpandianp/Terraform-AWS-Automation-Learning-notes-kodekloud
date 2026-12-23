# 04 - Terraform Lifecycle (terraform init to destroy)

## 1. What is Terraform Lifecycle?

Terraform lifecycle refers to the sequence of steps and commands used to initialize, validate, plan, create, manage and destroy infrastructure.

Terraform follows a workflow to manage infrastructure using configuration files.

The typical Terraform workflow:

```text
       Write Terraform Configuration
                  |
                  v
             terraform init
                  |
                  v
            terraform fmt
                  |
                  v
          terraform validate
                  |
                  v
            terraform plan
                  |
                  v
           terraform apply
                  |
                  v
          Infrastructure Created
                  |
                  v
       Manage Infrastructure Changes
                  |
                  v
          terraform destroy
                  |
                  v
        Infrastructure Destroyed
```

### Terraform Lifecycle Commands

| Command | Purpose |
|---|---|
| `terraform init` | Initialize Terraform working directory |
| `terraform fmt` | Format Terraform configuration files |
| `terraform validate` | Validate Terraform configuration |
| `terraform plan` | Preview infrastructure changes |
| `terraform apply` | Create or update infrastructure |
| `terraform show` | Display current state or saved plan |
| `terraform state list` | List resources in Terraform state |
| `terraform refresh` | Deprecated command; use refresh-only plan/apply |
| `terraform destroy` | Destroy managed infrastructure |

---

## 2. terraform init

### What is terraform init?

`terraform init` initializes the Terraform working directory.

It prepares the directory for Terraform operations by downloading the required providers and modules and initializing the configured backend.

It is generally the first command executed after writing Terraform configuration.

### Why do we need terraform init?

Suppose we write Terraform configuration to create an AWS EC2 instance.

Terraform needs the AWS provider to communicate with AWS APIs.

The provider is not automatically available in a new working directory.

When we execute:

```bash
terraform init
```

Terraform:

1. Reads the Terraform configuration.
2. Identifies required providers.
3. Downloads the required provider plugins.
4. Downloads required modules.
5. Initializes the configured backend.
6. Creates the `.terraform` directory.
7. Creates or updates `.terraform.lock.hcl`.

### Example

Terraform configuration:

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.0"
    }
  }
}

resource "local_file" "example" {
  filename = "example.txt"
  content  = "Hello Terraform"
}
```

Execute:

```bash
terraform init
```

Expected output (simplified):

```text
Initializing the backend...

Initializing provider plugins...
- Finding hashicorp/local versions matching "~> 2.0"...
- Installing hashicorp/local v2.x.x...
- Installed hashicorp/local v2.x.x

Terraform has been successfully initialized!
```

### Important files and directories created

After running `terraform init`:

```text
terraform-project/
│
├── main.tf
├── .terraform/
│   └── providers/
│
└── .terraform.lock.hcl
```

**`.terraform/`**

- Contains downloaded provider plugins and other local working-directory data.
- Usually excluded from Git.

**`.terraform.lock.hcl`**

- Records the selected provider versions and package checksums.
- Should normally be committed to Git.
- Helps ensure consistent provider installation across environments.

### Important interview question

**Q: What happens when we run terraform init?**

Answer:

Terraform initializes the working directory, installs required providers and modules, and initializes the configured backend.

**Q: Do we need to run terraform init every time?**

No. Normally, we run it when setting up a working directory or when required provider, module or backend configuration changes.

---

## 3. terraform fmt

### What is terraform fmt?

`terraform fmt` formats Terraform configuration files into a consistent style.

It improves code readability and maintains standard formatting.

Example before formatting:

```hcl
resource "local_file" "example"{
filename="example.txt"
content="Hello Terraform"
}
```

Execute:

```bash
terraform fmt
```

After formatting:

```hcl
resource "local_file" "example" {
  filename = "example.txt"
  content  = "Hello Terraform"
}
```

### Important commands

```bash
# Format current directory
terraform fmt

# Format all Terraform files recursively
terraform fmt -recursive

# Check formatting without changing files
terraform fmt -check
```

**Interview question:**

Q: What is the purpose of terraform fmt?

Answer: It automatically formats Terraform configuration files according to standard HCL formatting conventions.

---

## 4. terraform validate

### What is terraform validate?

`terraform validate` checks whether Terraform configuration files are syntactically valid and internally consistent.

It identifies configuration errors before provisioning infrastructure.

Example of invalid configuration:

```hcl
resource "local_file" "example" {
  filename = "example.txt"
  contents = "Hello Terraform"
}
```

Here, `contents` is not the correct argument for this Local provider resource. The correct argument is `content`.

Execute:

```bash
terraform validate
```

Terraform reports an unsupported argument.

Correct configuration:

```hcl
resource "local_file" "example" {
  filename = "example.txt"
  content  = "Hello Terraform"
}
```

Execute again:

```bash
terraform validate
```

Expected output:

```text
Success! The configuration is valid.
```

### Important points

- Checks Terraform configuration syntax.
- Identifies unsupported arguments.
- Checks configuration consistency.
- Does not create infrastructure.
- Does not verify that AWS resources can actually be created.

**Interview question:**

Q: What is the difference between terraform fmt and terraform validate?

Answer:

- `fmt` formats Terraform code.
- `validate` checks whether the configuration is valid.

---

## 5. terraform plan

### What is terraform plan?

`terraform plan` generates an execution plan showing what Terraform intends to create, update or destroy.

It compares:

1. Desired infrastructure defined in configuration files.
2. Current infrastructure information recorded in Terraform state.
3. Infrastructure observations from providers during planning.

It previews the proposed changes without applying them.

### Example

Configuration:

```hcl
resource "local_file" "example" {
  filename = "example.txt"
  content  = "Hello Terraform"
}
```

Execute:

```bash
terraform plan
```

Expected output (simplified):

```text
Terraform will perform the following actions:

  + resource "local_file" "example" {
      + filename = "example.txt"
      + content  = "Hello Terraform"
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```

### Understanding Terraform plan symbols

| Symbol | Meaning |
|---|---|
| `+` | Create resource |
| `~` | Update resource in-place |
| `-` | Destroy resource |
| `-/+` | Destroy and recreate resource |

### Important points

- Does not apply changes.
- Helps review infrastructure modifications.
- Detects differences between desired and observed infrastructure.
- Useful before production deployments.

**Interview question:**

Q: Does terraform plan create infrastructure?

Answer: No. It previews the changes Terraform intends to make.

---

## 6. terraform apply

### What is terraform apply?

`terraform apply` executes the Terraform execution plan and creates, updates or destroys infrastructure according to the approved configuration changes.

It communicates with the relevant provider APIs to perform the required operations.

### Example

Execute:

```bash
terraform apply
```

Terraform displays a plan and asks for confirmation.

```text
Do you want to perform these actions?

  Enter a value:

  yes
```

Enter:

```text
yes
```

Expected output:

```text
local_file.example: Creating...
local_file.example: Creation complete

Apply complete!

Resources: 1 added, 0 changed, 0 destroyed.
```

Terraform creates:

```text
example.txt
```

File content:

```text
Hello Terraform
```

### What happens behind the scenes?

1. Terraform reads configuration.
2. Terraform calculates required changes.
3. The Local provider receives the resource operation.
4. The provider creates the file.
5. Terraform records the managed resource information in the state file.

### Apply without interactive confirmation

```bash
terraform apply -auto-approve
```

This skips the interactive approval prompt.

**Important:** Use `-auto-approve` carefully, especially in production pipelines.

### Interview question

Q: What is the difference between terraform plan and terraform apply?

Answer:

`terraform plan` previews the changes, whereas `terraform apply` executes those changes.

---

## 7. Terraform State File

### What is Terraform state?

Terraform state is a file that tracks information about resources managed by Terraform.

By default, Terraform stores state locally in:

```text
terraform.tfstate
```

### Why does Terraform need state?

Terraform uses state to:

- Track managed resources.
- Map configuration resources to real infrastructure.
- Store resource attributes.
- Determine required infrastructure changes.
- Manage dependencies between resources.

Example:

After creating a local file using Terraform:

```text
terraform-project/
│
├── main.tf
├── terraform.tfstate
├── .terraform.lock.hcl
└── .terraform/
```

Inspect state:

```bash
terraform show
```

List managed resources:

```bash
terraform state list
```

Expected:

```text
local_file.example
```

### Important security point

Terraform state can contain sensitive values.

Never commit local state files to a public GitHub repository.

Add these entries to `.gitignore`:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
```

Keep `.terraform.lock.hcl` in Git.

---

## 8. Managing Infrastructure Changes

Terraform does not only create infrastructure. It also manages changes to existing resources.

Suppose we initially create a file:

```hcl
resource "local_file" "example" {
  filename = "example.txt"
  content  = "Hello Terraform"
}
```

After applying, modify the configuration:

```hcl
resource "local_file" "example" {
  filename = "example.txt"
  content  = "Welcome to Terraform Learning"
}
```

Execute:

```bash
terraform plan
```

Terraform identifies the content change and previews the required operation.

Then execute:

```bash
terraform apply
```

The Local provider updates the file.

Verify:

```bash
cat example.txt
```

Expected output:

```text
Welcome to Terraform Learning
```

### Important concept

Terraform continuously compares the desired configuration with the current infrastructure information to determine which changes are necessary.

---

## 9. terraform destroy

### What is terraform destroy?

`terraform destroy` destroys infrastructure resources managed by the current Terraform configuration and state.

It is useful when infrastructure is no longer required.

### Example

We previously created:

```hcl
resource "local_file" "example" {
  filename = "example.txt"
  content  = "Hello Terraform"
}
```

Execute:

```bash
terraform destroy
```

Terraform generates a destruction plan and asks for confirmation.

```text
Do you really want to destroy all resources?

  Enter a value:

  yes
```

Enter:

```text
yes
```

Expected output:

```text
local_file.example: Destroying...
local_file.example: Destruction complete

Destroy complete!

Resources: 0 added, 0 changed, 1 destroyed.
```

The file `example.txt` is removed.

### What happens behind the scenes?

1. Terraform reads the state file.
2. Identifies managed resources.
3. Generates a destruction plan.
4. Requests confirmation.
5. Calls the relevant provider to delete resources.
6. Updates the state file.

### Important points

- Destroys resources tracked in the current Terraform state.
- Does not delete the Terraform configuration files.
- Does not delete the `.terraform` directory.
- Does not delete the Git repository.
- Does not necessarily delete every resource in your cloud account.

**Interview question:**

Q: Does terraform destroy delete the Terraform state file?

Answer: Terraform normally updates the state to reflect that the managed resources have been destroyed. It does not simply delete the entire state file.

---

## 10. Complete Terraform Practical - Local File Provider

### Objective

Create a local text file using Terraform, update its content and destroy it using Terraform lifecycle commands.

### Project structure

```text
terraform-lifecycle-practical/
│
├── main.tf
└── README.md
```

### Step 1: Create main.tf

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

  content = <<-EOT
    Hello! I am learning Terraform.

    Terraform is an Infrastructure as Code tool.

    This file is created using Terraform.
  EOT
}
```

### Step 2: Initialize Terraform

```bash
terraform init
```

Purpose:

Download the required Local provider and initialize the working directory.

### Step 3: Format Terraform code

```bash
terraform fmt
```

Purpose:

Format the configuration file.

### Step 4: Validate Terraform configuration

```bash
terraform validate
```

Purpose:

Check the configuration for syntax and consistency errors.

### Step 5: Preview infrastructure changes

```bash
terraform plan
```

Expected:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

### Step 6: Create the file

```bash
terraform apply
```

Enter `yes`.

Verify:

```bash
cat terraform-learning.txt
```

### Step 7: Check Terraform state

```bash
terraform state list
```

Expected:

```text
local_file.learning
```

### Step 8: Update the file content

Modify `main.tf`:

```hcl
resource "local_file" "learning" {
  filename = "terraform-learning.txt"

  content = "Updated Terraform learning content!"
}
```

Execute:

```bash
terraform plan

terraform apply
```

Verify:

```bash
cat terraform-learning.txt
```

### Step 9: Destroy the file

```bash
terraform destroy
```

Enter `yes`.

Verify:

```bash
ls
```

The managed file should no longer exist.

---

## 11. Terraform Workflow - Quick Reference

| Order | Command | Purpose |
|---|---|---|
| 1 | `terraform init` | Initialize directory |
| 2 | `terraform fmt` | Format code |
| 3 | `terraform validate` | Validate configuration |
| 4 | `terraform plan` | Preview changes |
| 5 | `terraform apply` | Create/update resources |
| 6 | `terraform show` | Inspect state or plan |
| 7 | `terraform state list` | List managed resources |
| 8 | `terraform destroy` | Destroy managed resources |

### Complete command sequence

```bash
terraform init

terraform fmt

terraform validate

terraform plan

terraform apply

terraform show

terraform state list

terraform destroy
```

---

## 12. Important Interview Questions and Answers

**Q1. What is terraform init?**

It initializes the Terraform working directory, installs providers and modules, and initializes the configured backend.

**Q2. What is terraform plan?**

It previews the infrastructure changes Terraform intends to perform without applying them.

**Q3. What is terraform apply?**

It executes the planned infrastructure changes.

**Q4. What is terraform destroy?**

It destroys infrastructure resources managed by the current Terraform configuration and state.

**Q5. What is the difference between terraform validate and terraform plan?**

Validate checks configuration syntax and consistency. Plan previews the changes Terraform intends to make.

**Q6. What is the purpose of the .terraform.lock.hcl file?**

It records selected provider versions and checksums to ensure consistent provider installation.

**Q7. What is the purpose of terraform.tfstate?**

It stores information about resources managed by Terraform.

**Q8. Does terraform init create AWS infrastructure?**

No. It initializes the working directory and installs required dependencies. It does not provision AWS resources.

**Q9. Can we run terraform apply without terraform plan?**

Yes. Terraform apply automatically generates and displays an execution plan before asking for confirmation, unless approval is bypassed.

**Q10. What happens when we modify Terraform configuration after applying it?**

Terraform detects the configuration differences during planning and determines whether resources need to be created, updated or replaced.

**Q11. Does terraform destroy remove the main.tf file?**

No. It destroys managed infrastructure resources, not the Terraform configuration files.

**Q12. What happens if we run terraform init again?**

Terraform checks the working directory and initializes dependencies and backend configuration as necessary. Existing initialization is generally reused if nothing has changed.

---

## 13. Practical Assignments

- [ ] Create a Terraform project directory.
- [ ] Configure the Local provider.
- [ ] Run terraform init.
- [ ] Understand the .terraform directory.
- [ ] Understand the .terraform.lock.hcl file.
- [ ] Run terraform fmt.
- [ ] Run terraform validate.
- [ ] Run terraform plan.
- [ ] Create a local file using terraform apply.
- [ ] Verify the created file and its content.
- [ ] Inspect terraform.tfstate.
- [ ] List managed resources using terraform state list.
- [ ] Modify the file content in main.tf.
- [ ] Apply the updated configuration.
- [ ] Destroy the resource using terraform destroy.
- [ ] Verify that the file is removed.

---

## 14. Important Takeaways

1. `terraform init` initializes the working directory.
2. `terraform fmt` formats Terraform configuration.
3. `terraform validate` checks configuration validity.
4. `terraform plan` previews infrastructure changes.
5. `terraform apply` creates or updates infrastructure.
6. Terraform state tracks managed infrastructure.
7. Terraform detects configuration changes.
8. `terraform destroy` removes managed infrastructure.

## 15. Next Learning Topic

**Terraform Providers and Provider Configuration**

Topics:

- What is a Terraform provider?
- Why do we need providers?
- How Terraform providers work internally.
- Required providers.
- Provider source and version.
- Provider configuration.
- Multiple provider configurations.
- Provider aliases.
- Provider version constraints.
- Terraform Registry.

### Learning Resources

- KodeKloud - Terraform for Beginners
- Official Terraform documentation: https://developer.hashicorp.com/terraform/docs
- Local Provider documentation: https://registry.terraform.io/providers/hashicorp/local/latest/docs

---

**Repository:** terraform-learning-journey

**Chapter:** 04 - Terraform Lifecycle