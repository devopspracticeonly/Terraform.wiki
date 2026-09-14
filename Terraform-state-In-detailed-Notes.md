# Terraform State — Interview & Hands-On Notes

## 1. What is Terraform State?

**Terraform State** is Terraform's persistent record of the infrastructure it manages.

It maintains the relationship between:

```text
Terraform Configuration
        ↓
     State
        ↓
Actual Infrastructure
```

Example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxx"
  instance_type = "t3.micro"
}
```

Terraform state remembers information such as:

```text
aws_instance.web
       ↓
EC2 Instance ID
i-0123456789
```

### Interview Answer

> Terraform state is Terraform's record of the infrastructure it manages. It maintains the mapping between Terraform resource addresses and real infrastructure resources and stores information Terraform needs to plan and manage future changes.

---

# 2. Three Things to Understand

Always keep these separate:

| Component      | Meaning                      | Example             |
| -------------- | ---------------------------- | ------------------- |
| Configuration  | What you want                | `main.tf`           |
| State          | What Terraform knows/manages | `terraform.tfstate` |
| Infrastructure | What actually exists         | AWS EC2             |

```text
main.tf
  ↓
Desired Configuration
  ↓
Terraform
  ↓
State + Current AWS Information
  ↓
AWS Infrastructure
```

---

# 3. Why Does Terraform Need State?

Suppose Terraform creates:

```text
EC2 → i-0123456789
```

Later you change:

```hcl
instance_type = "t3.small"
```

Terraform needs to know which existing EC2 belongs to:

```text
aws_instance.web
```

State provides this mapping:

```text
aws_instance.web
       ↓
i-0123456789
```

Without state, Terraform would have difficulty tracking the relationship between configuration and existing managed resources.

---

# 4. terraform.tfstate

With the default local backend, state is stored in:

```text
terraform.tfstate
```

Example project:

```text
terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
└── terraform.tfstate
```

State is normally JSON data.

### Important

❌ Don't manually edit `terraform.tfstate` unless you have a specific advanced reason.

---

# 5. What Does State Contain?

State can contain:

* Resource addresses
* Resource IDs
* Provider information
* Resource attributes
* Dependencies
* Outputs
* Sensitive values
* Terraform/state metadata

Conceptually:

```text
aws_instance.web
       ↓
ID = i-0123456789
Attributes = ...
Provider = AWS
```

### Remember

> State is Terraform's persistent record of managed infrastructure.

---

# 6. Resource Address

Example:

```hcl
resource "aws_instance" "web" {
}
```

Resource address:

```text
aws_instance.web
```

Check resources in state:

```bash
terraform state list
```

Example:

```text
aws_instance.web
aws_vpc.main
aws_subnet.public
aws_security_group.web
```

---

# 7. Local State vs Remote State

## Local State

```text
Developer
    ↓
terraform.tfstate
```

Problem in a team:

```text
Developer A → Local State
Developer B → Local State
Developer C → Local State
```

Different engineers may have different state copies.

---

## Remote State

For AWS, a common solution is:

```text
Terraform
    ↓
S3
    ↓
terraform.tfstate
```

Advantages:

* Centralized state
* Team collaboration
* State locking
* Better recovery with S3 versioning
* Controlled access using IAM

---

# 8. What is a Terraform Backend?

A **backend** determines where and how Terraform stores and manages persistent state.

Examples:

```text
Local
S3
AzureRM
GCS
PostgreSQL
HCP Terraform
```

### Backend vs State

```text
Backend
   ↓
Where/how state is managed

State
   ↓
Actual Terraform state data
```

Example:

```text
Backend → S3
State   → terraform.tfstate
```

---

# 9. S3 Remote Backend

Example:

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "production/network/terraform.tfstate"
    region       = "ap-south-1"
    use_lockfile = true
  }
}
```

Meaning:

```text
Bucket:
company-terraform-state

Key:
production/network/terraform.tfstate

Region:
ap-south-1
```

State location:

```text
S3
└── company-terraform-state
    └── production/network/terraform.tfstate
```

---

# 10. terraform init

Run:

```bash
terraform init
```

Simplified process:

```text
terraform init
      ↓
Read Terraform configuration
      ↓
Initialize backend
      ↓
Download providers/modules
      ↓
Prepare Terraform working directory
```

For an S3 backend, Terraform connects to the configured S3 backend.

---

# 11. .terraform Directory

After:

```bash
terraform init
```

You commonly see:

```text
.terraform/
```

It is Terraform's working directory.

It may contain:

* Providers
* Modules
* Working data

### Don't confuse:

```text
.terraform/
        ↓
Working directory

terraform.tfstate
        ↓
Infrastructure state
```

---

# 12. .terraform.lock.hcl

This file is the **provider dependency lock file**.

It records provider selections/checksums so Terraform can make consistent provider selections.

```text
.terraform.lock.hcl
        ↓
Provider dependency information
```

Normally commit it to Git.

### Important Difference

```text
terraform.tfstate
        ↓
Infrastructure state

.terraform.lock.hcl
        ↓
Provider dependency lock
```

---

# 13. terraform plan

Run:

```bash
terraform plan
```

Simplified flow:

```text
Read configuration
       ↓
Read state
       ↓
Refresh/read remote resources
       ↓
Compare desired vs current
       ↓
Generate execution plan
       ↓
Show changes
```

Example:

```text
Plan: 1 to add, 0 to change, 0 to destroy
```

---

# 14. Does terraform plan Create Resources?

### No.

Normally:

```bash
terraform plan
```

does **not** create, update, or delete infrastructure.

It generates a proposed execution plan.

```text
terraform plan
      ↓
Proposed changes
      ↓
No normal infrastructure changes
```

---

# 15. Does terraform plan Update State?

Normal planning performs a refresh in memory.

Terraform reads current remote information while creating the plan.

The normal plan does not simply persist those refreshed values as a state update merely because `plan` was executed.

For specifically updating state from remote infrastructure without intentionally changing those resources, use refresh-only mode:

```bash
terraform plan -refresh-only
```

or:

```bash
terraform apply -refresh-only
```

---

# 16. terraform plan -out

Save a plan:

```bash
terraform plan -out=tfplan
```

Then apply:

```bash
terraform apply tfplan
```

Typical CI/CD flow:

```text
terraform init
      ↓
terraform validate
      ↓
terraform plan -out=tfplan
      ↓
Review/Approval
      ↓
terraform apply tfplan
```

### Important

Saved plan files can contain sensitive information.

Don't commit them to Git.

---

# 17. terraform apply

Run:

```bash
terraform apply
```

Simplified flow:

```text
Load configuration
        ↓
Read backend/state
        ↓
Acquire state lock
        ↓
Refresh remote resources
        ↓
Build execution plan
        ↓
Approval
        ↓
Execute changes
        ↓
AWS API calls
        ↓
Create/Update/Delete resources
        ↓
Update Terraform state
        ↓
Write state to backend
        ↓
Release lock
```

---

# 18. Resource First or State First?

### Important Interview Question

**Does Terraform update the state first or create the AWS resource first?**

For a newly created resource, conceptually:

```text
Terraform
   ↓
AWS API
   ↓
Create Resource
   ↓
AWS returns resource information
   ↓
Terraform records result in state
   ↓
State written to backend
```

### Interview Answer

> Terraform normally creates or modifies the remote resource first, receives the resulting information such as the resource ID, and then records that information in state. It does not normally pre-record a successfully created resource in state before creating it.

---

# 19. Detailed EC2 Apply Example

Terraform:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxx"
  instance_type = "t3.micro"
}
```

Run:

```bash
terraform apply
```

Conceptually:

```text
1. Read configuration
2. Read state
3. Acquire lock
4. Refresh existing resources
5. Determine aws_instance.web doesn't exist
6. Build plan
7. Approval
8. Call AWS EC2 API
9. AWS creates EC2
10. AWS returns instance ID
11. Terraform records the ID in state
12. State written to backend
13. Lock released
```

Result:

```text
aws_instance.web
        ↓
i-0123456789
```

---

# 20. State Locking

State locking prevents multiple Terraform processes from modifying the same state concurrently.

Example:

```text
Developer A
terraform apply
      ↓
Acquire Lock
      ↓
SUCCESS
      ↓
Apply
```

At the same time:

```text
Developer B
terraform apply
      ↓
Try Lock
      ↓
LOCK ALREADY HELD
      ↓
Cannot safely proceed
```

### Interview Answer

> State locking prevents concurrent Terraform operations from writing to the same state at the same time.

---

# 21. State Lock ≠ Resource Lock

Very important.

Terraform state lock:

```text
Protects Terraform state operations
```

It does **not** mean:

```text
Nobody can modify EC2
```

Someone can still manually modify AWS.

That creates **drift**.

---

# 22. S3 State Locking

Current S3 backend configuration can use:

```hcl
use_lockfile = true
```

For:

```text
terraform.tfstate
```

the corresponding lock file is:

```text
terraform.tfstate.tflock
```

Conceptually:

```text
S3
├── terraform.tfstate
└── terraform.tfstate.tflock
```

### Important

The lock file controls Terraform state concurrency.

It is not the actual Terraform state.

---

# 23. DynamoDB Locking

Older Terraform S3 setups commonly used:

```text
S3
 ↓
State

DynamoDB
 ↓
Lock
```

Current HashiCorp documentation describes DynamoDB-based S3 locking as deprecated and supports S3 lockfile locking with:

```hcl
use_lockfile = true
```

### Interview Answer

> Historically S3 backend locking commonly used DynamoDB. Current S3 backend documentation supports S3 lockfile locking with `use_lockfile = true`, while DynamoDB-based locking is deprecated.

---

# 24. What if Two Engineers Run Apply?

Scenario:

```text
Rohit → terraform apply
Amit  → terraform apply
```

First Terraform process:

```text
Acquire Lock
     ↓
SUCCESS
     ↓
Apply
```

Second process:

```text
Try Lock
     ↓
Lock Already Held
     ↓
Wait/Fail according to locking behavior
```

This prevents concurrent state writers.

---

# 25. terraform force-unlock

Command:

```bash
terraform force-unlock LOCK_ID
```

Used to manually remove a stale lock.

### ⚠️ Danger

Only use it when you are sure:

* The original Terraform process has stopped
* The lock is stale
* No other Terraform process is actively using the state

Never force-unlock an active operation.

---

# 26. State Drift

**Drift** means actual infrastructure has changed outside Terraform.

Example:

Terraform configuration:

```text
t3.micro
```

Terraform state:

```text
t3.micro
```

Someone manually changes AWS:

```text
t3.large
```

Now:

```text
Terraform Configuration → t3.micro
Terraform State         → t3.micro
AWS                     → t3.large
```

This is drift.

---

# 27. How Does Terraform Detect Drift?

During normal planning/applying, Terraform refreshes information about managed remote resources.

Conceptually:

```text
Terraform State
      +
Current AWS
      ↓
Refresh
      ↓
Compare
      ↓
Detect Difference
      ↓
Generate Plan
```

Terraform may then propose changes to reconcile infrastructure with configuration.

---

# 28. terraform refresh

Older command:

```bash
terraform refresh
```

This command is deprecated.

Use refresh-only mode instead:

```bash
terraform plan -refresh-only
```

or:

```bash
terraform apply -refresh-only
```

### Difference

Normal plan:

```text
"What infrastructure changes are required?"
```

Refresh-only:

```text
"What state changes are required to reflect remote infrastructure,
without intentionally changing those remote resources?"
```

---

# 29. What Happens If Apply Fails Halfway?

Example:

```text
VPC       → SUCCESS
Subnet    → SUCCESS
Security  → SUCCESS
EC2       → FAILED
```

Terraform does **not** automatically roll back everything.

Successfully created resources can remain in AWS and their successful results can be reflected in state.

The failed resource may require reconciliation on the next apply.

---

# 30. Terraform Is Not a Database Transaction

### Don't say:

> Terraform rolls back everything when one resource fails.

Generally, that's incorrect.

Terraform is not an all-or-nothing transaction across the entire infrastructure.

Example:

```text
VPC     → CREATED
Subnet  → CREATED
EC2     → FAILED
```

VPC and subnet can remain created.

---

# 31. What If Terraform Crashes?

Possible situation:

```text
AWS resource → CREATED
Terraform    → CRASHED
State        → Not yet updated
```

This can temporarily create a mismatch between:

```text
AWS
```

and:

```text
Terraform State
```

A later Terraform operation can refresh remote resources and reconcile the situation depending on what was persisted and what the provider reports.

---

# 32. What If State Is Deleted?

Suppose AWS contains:

```text
VPC
Subnet
EC2
```

but Terraform state is lost.

Terraform no longer has its normal mapping between:

```text
Terraform resources
        ↓
AWS resources
```

It may consider resources unmanaged/not present in the current state and could propose creating them again.

### Therefore

Protect Terraform state carefully.

---

# 33. S3 Versioning

For production state, enable S3 bucket versioning.

Example:

```text
S3 Bucket
│
├── Version 1
├── Version 2
├── Version 3
└── Version 4
```

Benefits:

* Recovery from accidental changes
* Protection against accidental deletion
* Historical state versions

### Remember

```text
State Locking → Concurrency
S3 Versioning → Recovery
```

Ideally use both.

---

# 34. State Stored in Git?

### Avoid committing:

```text
terraform.tfstate
terraform.tfstate.*
*.tfplan
```

Why?

State may contain:

* Sensitive values
* Infrastructure details
* Secrets/provider data

Git also doesn't provide Terraform state locking.

Better architecture:

```text
Git
 ↓
Terraform Code

S3
 ↓
Terraform State
```

---

# 35. Sensitive Information in State

Terraform state can contain sensitive information.

For example:

```text
Passwords
Secrets
Connection information
Sensitive resource attributes
```

Important:

```text
sensitive = true
```

doesn't necessarily mean the value is absent from state.

### Rule

> Treat Terraform state as sensitive infrastructure data.

---

# 36. Terraform State Commands

## List resources

```bash
terraform state list
```

---

## Show resource

```bash
terraform state show aws_instance.web
```

---

## Pull remote state

```bash
terraform state pull
```

---

## Remove resource from state

```bash
terraform state rm aws_instance.web
```

This does **NOT** delete the AWS resource.

```text
Terraform State → Resource removed
AWS              → Resource remains
```

---

## Move resource in state

```bash
terraform state mv \
  aws_instance.web \
  aws_instance.application
```

This changes the Terraform state address.

Modern Terraform also supports declarative `moved` blocks.

---

## Replace provider

```bash
terraform state replace-provider
```

Used for changing provider references in state.

---

# 37. terraform state rm vs terraform destroy

### terraform destroy

```bash
terraform destroy
```

Means:

```text
Terraform
   ↓
Delete AWS resource
```

### terraform state rm

```bash
terraform state rm aws_instance.web
```

Means:

```text
Remove from Terraform state
        ↓
AWS resource remains
```

### Memorize

```text
destroy → Delete infrastructure

state rm → Stop tracking infrastructure
```

---

# 38. Terraform Import

Suppose EC2 already exists:

```text
AWS
└── i-123456789
```

but Terraform doesn't manage it.

Import establishes the Terraform state relationship with that existing resource.

Conceptually:

```text
Existing AWS Resource
        ↓
Import
        ↓
Terraform State
```

You still need appropriate Terraform configuration for the resource.

---

# 39. Terraform State Move

Suppose your resource changes from:

```hcl
resource "aws_instance" "web" {
}
```

to:

```hcl
resource "aws_instance" "application" {
}
```

Without moving state, Terraform may interpret this as:

```text
Destroy web
Create application
```

State movement can tell Terraform:

```text
aws_instance.web
       ↓
aws_instance.application
```

Modern Terraform can also use:

```hcl
moved {
  from = aws_instance.web
  to   = aws_instance.application
}
```

---

# 40. State with Modules

Example:

```hcl
module "network" {
  source = "./modules/network"
}
```

Resource addresses can become:

```text
module.network.aws_vpc.main

module.network.aws_subnet.public
```

State tracks these complete addresses.

---

# 41. State with count

Example:

```hcl
resource "aws_instance" "web" {
  count = 3
}
```

State addresses:

```text
aws_instance.web[0]
aws_instance.web[1]
aws_instance.web[2]
```

---

# 42. State with for_each

Example:

```hcl
resource "aws_instance" "web" {
  for_each = {
    app1 = "t3.micro"
    app2 = "t3.small"
  }

  instance_type = each.value
}
```

State addresses:

```text
aws_instance.web["app1"]
aws_instance.web["app2"]
```

---

# 43. State Lineage

Terraform state contains metadata used to identify the state lineage.

This helps protect against accidentally using or pushing an unrelated state into the wrong backend.

### Interview keyword

```text
State lineage → Helps identify the state history/identity
```

---

# 44. State Serial

Terraform state also has a serial/version concept.

Conceptually:

```text
State 10
   ↓
Apply
   ↓
State 11
   ↓
Apply
   ↓
State 12
```

It helps Terraform track successive state revisions.

---

# 45. Terraform Workspace and State

Workspaces allow multiple states for a configuration.

Example:

```text
dev
prod
```

Conceptually:

```text
Terraform Configuration
        │
        ├── Dev State
        │
        └── Prod State
```

For an S3 backend, non-default workspace state uses a workspace-specific path.

### Important

```bash
terraform workspace select dev
```

uses:

```text
Dev State
```

while:

```bash
terraform workspace select prod
```

uses:

```text
Prod State
```

---

# 46. Backend Migration

Suppose you currently use local state:

```text
terraform.tfstate
```

and want S3:

```hcl
terraform {
  backend "s3" {
    bucket = "my-state"
    key    = "prod/terraform.tfstate"
    region = "ap-south-1"
  }
}
```

Run:

```bash
terraform init
```

Terraform detects the backend configuration change and can perform the appropriate state migration workflow.

---

# 47. What Happens if State Write to S3 Fails?

Advanced scenario:

```text
Terraform
   ↓
AWS Create Resource
   ↓
SUCCESS
   ↓
Resource exists
   ↓
Write state to S3
   ↓
FAIL
```

Potential result:

```text
AWS → Resource EXISTS

State → May not contain latest information
```

This is why:

* Reliable backend access
* S3 versioning
* Correct IAM permissions
* State recovery procedures

are important.

---

# 48. Production Terraform Architecture

Recommended mental model:

```text
                Git
                 │
                 ▼
         Terraform Code
                 │
                 ▼
             CI/CD
                 │
                 ▼
          Terraform CLI
           /          \
          /            \
         ▼              ▼
       S3              AWS APIs
       │                 │
       ▼                 ▼
 terraform.tfstate   AWS Resources
       │
       ▼
 terraform.tfstate.tflock
```

Production S3 backend should consider:

```text
✓ S3 Versioning
✓ Encryption
✓ IAM Access Control
✓ State Locking
✓ Restricted Bucket Access
✓ Backup/Recovery
```

---

# 49. CI/CD Terraform Flow

Typical pipeline:

```text
Developer
    ↓
Git Push
    ↓
CI/CD
    ↓
terraform init
    ↓
terraform validate
    ↓
terraform plan -out=tfplan
    ↓
Review / Approval
    ↓
terraform apply tfplan
    ↓
S3 State Updated
    ↓
AWS Infrastructure
```

---

# 50. Most Important Interview Flows

## terraform plan

```text
Read Configuration
      ↓
Read State
      ↓
Refresh Remote Objects
      ↓
Compare
      ↓
Generate Plan
      ↓
Show Changes
```

### Remember:

> `terraform plan` normally does not change infrastructure.

---

## terraform apply

```text
Read Configuration
      ↓
Read State
      ↓
Acquire Lock
      ↓
Refresh
      ↓
Build Plan
      ↓
Approval
      ↓
Execute Changes
      ↓
AWS API
      ↓
Create/Update/Delete
      ↓
Record Results in State
      ↓
Write State
      ↓
Release Lock
```

---

# 51. Most Important Interview Question

### Q: What happens internally when terraform apply runs?

### Answer:

> Terraform loads the configuration and accesses the configured backend. It reads the current state and refreshes information about managed remote resources. It compares the configuration with the current state and remote information to create an execution plan. For operations that can write state, Terraform acquires the backend lock if supported. After approval, Terraform executes the resource graph through provider APIs. Once the operations return their results, Terraform updates the state and persists it to the backend, then releases the lock.

---

# 52. Resource First or State First?

### Q: Does Terraform create the resource first or update state first?

### Answer:

> For a newly created resource, Terraform normally creates or modifies the remote resource first. After the provider returns information such as the resource ID, Terraform records the resulting information in state and persists the updated state.

### Advanced point:

Terraform updates state incrementally during an apply, so successfully completed resources can already be reflected in state even if a later resource fails.

---

# 53. What Happens in S3 During Apply?

### Answer:

> Terraform reads the current state from the S3 backend. For a state-writing operation, it acquires the state lock if configured. It refreshes resources, creates the plan, executes the approved changes through AWS APIs, updates the state with the results, writes the updated state back to S3, and releases the lock. With S3 lockfile locking enabled, the corresponding `.tflock` object is used for locking.

---

# 54. What if Apply Fails Halfway?

### Answer:

> Terraform does not provide an all-or-nothing transaction across all resources. Resources that were successfully created or updated can remain in place and can be reflected in state. Terraform can then reconcile the remaining changes on the next operation.

---

# 55. What if Someone Manually Changes AWS?

### Answer:

> That creates infrastructure drift. During normal planning/applying, Terraform refreshes managed remote objects and can detect differences between configuration and the current infrastructure. Terraform may then propose changes to reconcile the infrastructure.

---

# 56. What if Two Engineers Run Apply?

### Answer:

> Terraform uses state locking for operations that can write state when the backend supports locking. The first process acquires the lock. The second process cannot safely proceed while that lock is held, preventing concurrent state writers.

---

# 57. Difference Between Important Files

| File                       | Purpose                        |
| -------------------------- | ------------------------------ |
| `main.tf`                  | Terraform configuration        |
| `terraform.tfstate`        | Terraform infrastructure state |
| `terraform.tfstate.tflock` | State lock                     |
| `.terraform.lock.hcl`      | Provider dependency lock       |
| `.terraform/`              | Terraform working directory    |
| `tfplan`                   | Saved execution plan           |

### Easy Memory Trick

```text
main.tf
   ↓
What I WANT

terraform.tfstate
   ↓
What Terraform KNOWS

AWS
   ↓
What ACTUALLY EXISTS

.tflock
   ↓
WHO CAN WRITE

.lock.hcl
   ↓
WHICH PROVIDER VERSION
```

---

# 58. State Lock vs Versioning

| Feature       | Purpose                         |
| ------------- | ------------------------------- |
| State Lock    | Prevent concurrent operations   |
| S3 Versioning | Recover previous state versions |

Remember:

```text
Locking  → Concurrency
Versioning → Recovery
```

---

# 59. State Lock vs Dependency Lock

| Feature         | File                  | Purpose                            |
| --------------- | --------------------- | ---------------------------------- |
| State Lock      | `.tflock`             | Prevent concurrent state writers   |
| Dependency Lock | `.terraform.lock.hcl` | Lock provider selections/checksums |

They are completely different.

---

# 60. 20 Must-Know Interview Questions

Before an interview, make sure you can answer these quickly:

1. What is Terraform state?
2. Why does Terraform need state?
3. What does `terraform.tfstate` contain?
4. What is a resource address?
5. Local state vs remote state?
6. What is a Terraform backend?
7. Why use S3 as a backend?
8. What happens during `terraform init`?
9. What happens during `terraform plan`?
10. Does `terraform plan` create resources?
11. What happens during `terraform apply`?
12. Resource first or state first?
13. What is state locking?
14. Why is state locking required?
15. What is `.tflock`?
16. What happens if two engineers run `apply`?
17. What happens if apply fails halfway?
18. What is state drift?
19. What does `terraform state rm` do?
20. Why enable S3 versioning?

---

# 61. Advanced Questions

Once the basics are strong, prepare:

```text
What happens if state is deleted?

How do you recover state?

How do you migrate local state to S3?

What is terraform state pull?

What is terraform state push?

What is terraform state mv?

What is terraform import?

What is state lineage?

What is state serial?

What is refresh-only mode?

What is .terraform.lock.hcl?

How do you secure an S3 backend?

What happens if S3 state write fails?

What happens if Terraform crashes?

How do you handle stale locks?

What is the difference between state lock and resource lock?
```

---

# 62. One-Page Revision

## TERRAFORM STATE

```text
                 TERRAFORM
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
   Configuration    State      AWS Reality
      main.tf     tfstate        EC2/VPC
        │            │            │
        └────────────┼────────────┘
                     ▼
                  Compare
                     │
                     ▼
                    Plan
                     │
                     ▼
                   Apply
                     │
                     ▼
                 AWS APIs
                     │
                     ▼
              Update State
                     │
                     ▼
                    S3
```

## PLAN

```text
Config
  ↓
State
  ↓
Refresh
  ↓
Compare
  ↓
Plan
  ↓
No normal infrastructure change
```

## APPLY

```text
Config
  ↓
State
  ↓
Lock
  ↓
Refresh
  ↓
Plan
  ↓
Approval
  ↓
AWS API
  ↓
Create/Update/Delete
  ↓
Update State
  ↓
S3
  ↓
Unlock
```

## S3

```text
S3 Bucket
│
├── terraform.tfstate
│
├── terraform.tfstate.tflock
│
└── Previous Versions
```

## DRIFT

```text
Terraform Configuration
        ≠
Actual AWS
        ↓
      Drift
        ↓
terraform plan
```

## FAILURE

```text
Resource A → SUCCESS
Resource B → SUCCESS
Resource C → FAILED

A/B may remain created.

Terraform does NOT automatically
roll back everything.
```

---

# 63. Final Memory Line

> **Configuration tells Terraform what you want. State tells Terraform what it knows about the infrastructure it manages. The provider communicates with the real infrastructure. The backend stores persistent state and can provide locking to prevent concurrent state writers.**

## The 5 words to remember

```text
CONFIGURATION
     ↓
STATE
     ↓
REFRESH
     ↓
PLAN
     ↓
APPLY
```

And for AWS production:

```text
S3
+
Versioning
+
Locking
+
Encryption
+
IAM
```
