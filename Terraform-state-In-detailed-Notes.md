Yes. Terraform State is one of the highest-value Terraform interview topics, especially for AWS/DevOps roles. Interviewers often keep drilling down:

What happens when terraform plan runs?
What happens when terraform apply runs?
Does Terraform create the resource first or update the state first?
Where is the state stored?
What happens in S3?
How does locking work?
What happens if two engineers run apply simultaneously?
What happens if apply fails halfway?
What happens if someone changes AWS manually?
What is the difference between state, backend, and lock file?

Below is a complete Terraform State interview + hands-on study guide, with an emphasis on S3 remote backend and AWS, since that matches your DevOps work.

Terraform State — Complete Detailed Notes
1. First: What problem does Terraform State solve?
Suppose you have this Terraform code:

resource "aws_instance" "web" {
  ami           = "ami-123456"
  instance_type = "t3.micro"
}
Terraform creates an EC2 instance.

But later Terraform needs to answer:

"Which EC2 instance did I create for aws_instance.web?"

That's where Terraform State comes in.

The state contains Terraform's record of the infrastructure it manages, including resource addresses and provider/resource information needed to track those objects.

Think:

Terraform Configuration
        │
        │
        ▼
   main.tf
        │
        │
        ▼
Terraform State
        │
        │
        ▼
Actual AWS Infrastructure
Terraform uses the state together with your configuration and the current remote objects to determine what needs to happen.

HashiCorp describes Terraform as reconciling configuration, state, and the actual status of resources. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/tutorials/cloud-get-started/cloud-refresh-only?utm_source=chatgpt.com)][1](https://developer.hashicorp.com/terraform/tutorials/cloud-get-started/cloud-refresh-only?utm_source=chatgpt.com))

2. The Three Things You Must Understand
For interviews, keep these three separate:

                 Terraform
                     │
       ┌─────────────┼─────────────┐
       ▼             ▼             ▼
 Configuration      State       Real Infrastructure
    main.tf       tfstate            AWS
Configuration
What you want.

instance_type = "t3.micro"
State
What Terraform remembers about what it manages.

aws_instance.web
instance ID
attributes
provider information
dependencies...
Real Infrastructure
What actually exists in AWS.

EC2 instance
i-0123456789
3. The Most Important Mental Model
Terraform constantly compares:

          Desired State
             │
             │
          main.tf
             │
             ▼
        ┌───────────┐
        │ Terraform │
        └─────┬─────┘
              │
      ┌───────┴────────┐
      ▼                ▼
 Terraform State    Real AWS
      │                │
      └────── compare ─┘
              │
              ▼
          Difference
              │
              ▼
         Plan/Changes
This is the foundation for understanding plan, apply, drift, state locking, and backend behavior.

4. What is terraform.tfstate?
With the default local backend, Terraform stores state in:

terraform.tfstate
Example project:

terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
└── terraform.tfstate
The state is normally JSON data.

Do not treat it as a normal configuration file.

You generally should not manually edit it.

5. What Does State Contain?
A state file can contain information such as:

Terraform version/state metadata
Provider/resource information
Resource addresses
Resource IDs
Resource attributes
Dependencies
Outputs
Sensitive values
For example, conceptually:

{
  "resources": [
    {
      "type": "aws_instance",
      "name": "web",
      "instances": [
        {
          "attributes": {
            "id": "i-0123456789"
          }
        }
      ]
    }
  ]
}
Don't memorize the exact JSON structure.

Understand the purpose:

State is Terraform's persistent record of managed infrastructure.

6. Why Does Terraform Need State?
Suppose you have:

resource "aws_instance" "web" {
  instance_type = "t3.micro"
}
Terraform created:

EC2
i-0123456789
Later you change:

instance_type = "t3.small"
Terraform needs to know:

aws_instance.web
        ↓
i-0123456789
Then it can determine that the existing object needs modification/replacement depending on the provider's behavior.

Without state, Terraform would have difficulty maintaining the mapping between Terraform resource addresses and remote objects.

7. Resource Address
This is extremely important.

Terraform code:

resource "aws_instance" "web" {
}
Resource address:

aws_instance.web
State tracks that resource.

If you run:

terraform state list
you might see:

aws_instance.web
aws_vpc.main
aws_subnet.public
aws_security_group.web
8. State Is Not the Same as Configuration
This is a common interview question.

Configuration
main.tf
contains:

instance_type = "t3.micro"
State
contains Terraform's record of the managed object and its observed/provider data.

Infrastructure
is the actual EC2 instance in AWS.

So:

main.tf       → Desired configuration
tfstate       → Terraform's recorded state
AWS           → Actual infrastructure
9. Local State vs Remote State
Local State
By default, state can be stored locally:

terraform.tfstate
Problem in a team:

Developer A
     │
     ▼
local state

Developer B
     │
     ▼
different local state
This creates collaboration problems.

10. Remote State
For teams, state is commonly stored in a remote backend.

For AWS:

S3
Example:

terraform {
  backend "s3" {
    bucket       = "my-company-terraform-state"
    key          = "prod/terraform.tfstate"
    region       = "ap-south-1"
    use_lockfile = true
  }
}
The S3 backend stores the state as an S3 object at the configured key. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com)][2](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com))

11. What is a Terraform Backend?
A backend determines:

Where Terraform stores state
How Terraform performs certain state operations
Think:

Terraform
    │
    ▼
Backend
    │
    ▼
State Storage
Examples include:

Local
S3
AzureRM
GCS
PostgreSQL
HCP Terraform
12. S3 Backend Architecture
Typical AWS architecture:

                Developer
                    │
                    │ terraform plan/apply
                    ▼
                Terraform
                    │
          ┌─────────┴──────────┐
          │                    │
          ▼                    ▼
       S3 Bucket            Locking
          │
          ▼
 terraform.tfstate
Modern S3 backend locking can use an S3 lock file by setting:

use_lockfile = true
HashiCorp currently documents DynamoDB-based locking as deprecated for the S3 backend; older setups may still use it during migration. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com)][2](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com))

13. Backend Example
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "production/network/terraform.tfstate"
    region       = "ap-south-1"
    use_lockfile = true
  }
}
Meaning:

Bucket:
company-terraform-state

Key:
production/network/terraform.tfstate

Region:
ap-south-1
State object:

s3://company-terraform-state/production/network/terraform.tfstate
14. What Happens During terraform init?
When you run:

terraform init
Terraform initializes the working directory.

Among other things, it:

Read configuration
      ↓
Determine required providers/modules
      ↓
Initialize backend
      ↓
Install providers/modules as needed
      ↓
Prepare Terraform working directory
If you're using an S3 backend, Terraform connects to the configured backend.

15. What is .terraform?
After initialization, you commonly see:

.terraform/
This is Terraform's working directory.

It can contain:

providers
modules
backend-related working data
Do not confuse:

.terraform/
with:

terraform.tfstate
They serve different purposes.

16. What is .terraform.lock.hcl?
This is another thing interviewers may ask about.

.terraform.lock.hcl
is the provider dependency lock file.

It records provider dependency selections/checksums so Terraform can make consistent provider selections.

HashiCorp recommends committing this file to version control. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/files/dependency-lock?utm_source=chatgpt.com)][3](https://developer.hashicorp.com/terraform/language/files/dependency-lock?utm_source=chatgpt.com))

It is not Terraform state.

Remember:

terraform.tfstate
        ↓
Infrastructure state

.terraform.lock.hcl
        ↓
Provider dependency lock information
17. Now the Most Important Question:
What Happens When I Run terraform plan?
Suppose:

terraform plan
What happens?

A simplified flow is:

terraform plan
      │
      ▼
Load configuration
      │
      ▼
Initialize/read backend and state
      │
      ▼
Read current remote resource information
      │
      ▼
Compare:
Configuration
     +
State/current remote data
      │
      ▼
Build execution plan
      │
      ▼
Show:
+ create
~ update
- destroy
-/+ replace
Normal plan operations perform an implicit refresh of existing objects in memory so Terraform can make an accurate proposal. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/tutorials/cloud-get-started/cloud-refresh-only?utm_source=chatgpt.com)][1](https://developer.hashicorp.com/terraform/tutorials/cloud-get-started/cloud-refresh-only?utm_source=chatgpt.com))

18. Does terraform plan Create Resources?
No.

Normally:

terraform plan
does not create/update/destroy your AWS resources.

It creates a proposed execution plan.

Example:

Plan: 1 to add, 0 to change, 0 to destroy.
At this point:

AWS EC2
   ↓
NOT CREATED
19. Does terraform plan Modify State?
This is a subtle interview question.

Normal planning performs an implicit refresh in memory.

That means Terraform may read current remote values and use them while generating the plan.

But the normal plan does not persist those refreshed values as a state update merely because you ran plan.

HashiCorp explicitly notes that normal plan and apply perform an implicit in-memory refresh, while the state isn't updated from that refresh unless you complete an apply; refresh-only operations are used when you specifically want to update state without changing remote resources. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/tutorials/cloud-get-started/cloud-refresh-only?utm_source=chatgpt.com)][1](https://developer.hashicorp.com/terraform/tutorials/cloud-get-started/cloud-refresh-only?utm_source=chatgpt.com))

20. terraform plan -out
You can save a plan:

terraform plan -out=tfplan
Now:

Configuration
     ↓
Plan
     ↓
tfplan
Later:

terraform apply tfplan
This is common in CI/CD pipelines.

21. What Happens During terraform apply?
This is the question you specifically asked.

Suppose you run:

terraform apply
A simplified flow is:

terraform apply
       │
       ▼
Read configuration
       │
       ▼
Read backend/state
       │
       ▼
Acquire state lock
       │
       ▼
Refresh/read remote objects
       │
       ▼
Create execution plan
       │
       ▼
Ask for approval
       │
       ▼
User says yes
       │
       ▼
Execute resource operations
       │
       ▼
Provider talks to AWS
       │
       ▼
AWS creates/updates/deletes resources
       │
       ▼
Terraform records resulting state
       │
       ▼
Write updated state to backend
       │
       ▼
Release state lock
The exact internal graph execution is more sophisticated, but this is the interview-friendly mental model.

22. Your Most Important Question:
Does Resource Get Created First or State File Gets Updated First?
The remote resource operation must happen before Terraform can record the successful resulting resource state.

For a new resource, conceptually:

Terraform
    │
    ▼
Acquire lock
    │
    ▼
Plan
    │
    ▼
Approval
    │
    ▼
Call AWS API
    │
    ▼
AWS creates EC2
    │
    ▼
AWS returns resource information
    │
    ▼
Terraform updates its state
    │
    ▼
State written to backend
So you should not think:

Update tfstate
      ↓
Create EC2
as the normal creation sequence.

Instead:

Create/modify remote object
      ↓
Record resulting information in state
23. Example: Creating an EC2
Terraform:

resource "aws_instance" "web" {
  ami           = "ami-xxxx"
  instance_type = "t3.micro"
}
Run:

terraform apply
Conceptually:

1. Terraform reads configuration

2. Terraform obtains state

3. Terraform locks state

4. Terraform refreshes existing resources

5. Terraform determines:
   aws_instance.web doesn't exist

6. Terraform creates plan:
   + aws_instance.web

7. You approve

8. Terraform calls AWS EC2 API

9. AWS creates:
   i-0123456789

10. Terraform receives the result

11. Terraform records:
    aws_instance.web
    ID = i-0123456789
    attributes = ...

12. Terraform writes updated state

13. Terraform releases lock
24. What Does "State Update" Actually Mean?
Suppose before apply:

State:
No aws_instance.web
After successful creation:

State:
aws_instance.web
ID = i-0123456789
...
Terraform now has the mapping:

Terraform address
       │
       ▼
aws_instance.web
       │
       ▼
AWS resource
i-0123456789
25. What Happens in the S3 Backend?
This is where interviewers often drill deeper.

Suppose:

backend "s3" {
  bucket       = "terraform-state"
  key          = "prod/app.tfstate"
  region       = "ap-south-1"
  use_lockfile = true
}
When Terraform needs to perform a state-writing operation:

Terraform
    │
    ▼
S3 backend
    │
    ├── Read state
    │
    ├── Acquire lock
    │
    ├── Perform operation
    │
    ├── Write updated state
    │
    └── Release lock
S3 backend stores state in the configured S3 object. With use_lockfile = true, Terraform uses a corresponding .tflock object for locking. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com)][2](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com))

26. What is State Locking?
Imagine two engineers:

Rohit                     Developer B
  │                           │
  │ terraform apply           │ terraform apply
  │                           │
  └──────────┬────────────────┘
             ▼
         Same State
If both modify state simultaneously, you can have conflicting writers.

State locking prevents concurrent operations from modifying the same state.

HashiCorp says state locking happens automatically for operations that could write state when the backend supports locking. If Terraform cannot acquire the lock, it does not continue. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/state/locking?utm_source=chatgpt.com)][4](https://developer.hashicorp.com/terraform/language/state/locking?utm_source=chatgpt.com))

27. State Locking Example
Engineer A:

terraform apply
Terraform:

Acquire lock
     ↓
LOCK SUCCESS
     ↓
Perform apply
Engineer B:

terraform apply
Terraform:

Acquire lock
     ↓
LOCK ALREADY HELD
     ↓
Wait/retry or fail according to locking behavior
Engineer B should not proceed with a concurrent state-writing operation against that same locked state.

28. Why Locking Is Needed
Without locking:

Developer A
    │
    ├── Read state version 10
    │
    └── Apply changes

Developer B
    │
    ├── Read state version 10
    │
    └── Apply different changes
Potentially:

Lost updates
State corruption
Conflicting infrastructure changes
Locking serializes state writers.

29. State Lock ≠ Resource Lock
Very important.

Terraform state lock does not mean:

"Nobody can modify my EC2."

It means:

"Terraform prevents concurrent Terraform operations that could write this state."

Someone can still potentially modify AWS manually.

For example:

Terraform lock
     ↓
protects state operations

AWS resource
     ↓
can still be changed outside Terraform
That external change is called drift.

30. What Happens if Someone Changes AWS Manually?
Terraform state:

instance_type = t3.micro
AWS:

instance_type = t3.small
Now:

Terraform State
      ≠
Actual AWS
This is drift.

31. How Does Terraform Detect Drift?
During normal planning/applying, Terraform refreshes information about managed remote objects before determining changes.

Conceptually:

State
  +
AWS current data
      ↓
Refresh
      ↓
Compare with configuration
HashiCorp describes drift as resources no longer matching Terraform state because of changes outside Terraform. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/tutorials/cloud-get-started/cloud-refresh-only?utm_source=chatgpt.com)][1](https://developer.hashicorp.com/terraform/tutorials/cloud-get-started/cloud-refresh-only?utm_source=chatgpt.com))

32. Example of Drift
Terraform configuration:

instance_type = "t3.micro"
Terraform state:

t3.micro
Someone manually changes EC2:

t3.large
Now run:

terraform plan
Terraform reads the current AWS object and can detect that the remote object differs from what Terraform expects.

Depending on the resource/configuration, Terraform may propose changing it back.

33. terraform refresh
Older Terraform had:

terraform refresh
This updates Terraform state to match remote objects without intentionally modifying those remote objects.

However, the command is deprecated; HashiCorp recommends refresh-only mode instead:

terraform plan -refresh-only
or:

terraform apply -refresh-only
([[HashiCorp Developer](https://developer.hashicorp.com/terraform/cli/commands/refresh?utm_source=chatgpt.com)][5](https://developer.hashicorp.com/terraform/cli/commands/refresh?utm_source=chatgpt.com))

34. Normal Plan vs Refresh-Only Plan
Normal:
terraform plan
Question:

"What infrastructure changes should Terraform make to reconcile configuration with reality?"

Refresh-only:
terraform plan -refresh-only
Question:

"What changes are needed to update Terraform's state to match the remote infrastructure, without changing those remote resources?"

35. What Happens If Apply Fails?
This is a very important interview scenario.

Suppose Terraform needs to create:

VPC
Subnet
EC2
Security Group
Terraform begins:

VPC       → SUCCESS
Subnet    → SUCCESS
Security  → SUCCESS
EC2       → FAILED
Terraform does not simply pretend the entire operation never happened.

Successfully created resources can remain in AWS, and Terraform records successful results in state as operations complete.

The failed resource may not have the expected state entry if its creation didn't complete successfully.

Then:

terraform apply
again can determine what remains to be reconciled.

36. Terraform Is Not a Database Transaction
This is an excellent interview statement.

Don't say:

"Terraform rolls back everything if one resource fails."

That's generally incorrect.

Terraform does not provide an all-or-nothing transaction across your entire infrastructure.

For example:

VPC       CREATED
Subnet    CREATED
EC2       FAILED
Terraform does not automatically delete the VPC and subnet simply because EC2 failed.

37. What Happens If Terraform Crashes?
Suppose:

Terraform apply
      ↓
Creates resource
      ↓
Terraform process crashes
Potentially:

AWS resource exists
Terraform state may not yet reflect it
This can result in a state/remote-object mismatch.

On the next operation Terraform can refresh and may detect the resource, but the exact outcome depends on what information was persisted and how the provider operation completed.

This is one reason state and backend recovery are important.

38. What If State Is Deleted?
Suppose AWS has:

EC2
VPC
Subnet
but:

terraform.tfstate
is lost.

Terraform no longer has its normal mapping between the configuration and those existing resources.

It may attempt to create resources again because it believes they are not managed in the current state.

This is why state backup/versioning is extremely important.

39. S3 Versioning
For production Terraform state, enable S3 bucket versioning.

HashiCorp explicitly recommends S3 bucket versioning to allow recovery from accidental deletion or human error. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com)][2](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com))

Architecture:

S3 Bucket
│
├── terraform.tfstate
│       ├── Version 1
│       ├── Version 2
│       ├── Version 3
│       └── Version 4
│
└── terraform.tfstate.tflock
The lock object is separate from the state object.

40. State Lock File
With modern S3 locking:

use_lockfile = true
If your state key is:

prod/app/terraform.tfstate
the corresponding lock file is:

prod/app/terraform.tfstate.tflock
HashiCorp documents the required S3 permissions for the lock file as GetObject, PutObject, and DeleteObject. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com)][2](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com))

41. Old Interview Question: DynamoDB Locking
You will still hear:

"Terraform S3 backend uses DynamoDB for locking."

This was a common architecture.

Historically:

S3
 ↓
State

DynamoDB
 ↓
Lock
But current HashiCorp documentation says DynamoDB-based S3 state locking is deprecated and recommends the S3 lockfile mechanism. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com)][2](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com))

So in an interview, a strong answer is:

"Historically Terraform commonly used DynamoDB for S3 backend state locking. In current Terraform S3 backend documentation, S3 lockfile-based locking using use_lockfile = true is supported, while DynamoDB locking is deprecated."

That demonstrates current knowledge.

42. What Happens If State Lock Cannot Be Acquired?
Terraform does not continue with a state-writing operation if it cannot acquire the lock when locking is supported. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/state/locking?utm_source=chatgpt.com)][4](https://developer.hashicorp.com/terraform/language/state/locking?utm_source=chatgpt.com))

You might see an error similar to:

Error acquiring the state lock
Possible reasons:

Another Terraform process is running
Stale lock
Permission issue
Backend problem
Network problem
43. What Is terraform force-unlock?
Command:

terraform force-unlock LOCK_ID
This manually removes a state lock.

Danger:

You should only use it when you're sure the lock belongs to a failed/stale operation and no other Terraform process is actively using the state.

HashiCorp explicitly warns that force-unlocking someone else's active lock can allow multiple writers and potentially corrupt state. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/state/locking?utm_source=chatgpt.com)][4](https://developer.hashicorp.com/terraform/language/state/locking?utm_source=chatgpt.com))

44. Important Interview Question
Interviewer:
What happens if Terraform is running and another engineer executes terraform apply?

Strong answer:
"Terraform first attempts to acquire the state lock for operations that can write state. If another Terraform process already holds the lock, the second operation cannot proceed until the lock is released or its locking behavior times out/fails. This prevents concurrent state writers from corrupting or conflicting over the same state."

45. State Locking During terraform plan
Be careful here.

Don't say:

"Every plan always locks the state."

The more accurate answer is:

State locking applies automatically to operations that could write state, when the backend supports locking. Normal terraform plan performs a refresh in memory, but state-writing behavior depends on the operation/options. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/state/locking?utm_source=chatgpt.com)][4](https://developer.hashicorp.com/terraform/language/state/locking?utm_source=chatgpt.com))

For interviews, avoid oversimplifying locking as "plan always locks."

46. What Is a State Backend?
Think:

Backend = where/how Terraform manages persistent state
Example:

terraform {
  backend "s3" {
    bucket = "my-state"
    key    = "prod/terraform.tfstate"
    region = "ap-south-1"
  }
}
47. Backend vs State
Another common interview question.

Backend
The mechanism/location Terraform uses to store/manage state.

State
The actual data describing Terraform's managed infrastructure.

Backend
   ↓
S3

State
   ↓
terraform.tfstate
48. State vs Lock File
Another common question.

terraform.tfstate
contains:

Infrastructure state
while:

terraform.tfstate.tflock
is used for:

Concurrency control
They are completely different.

49. State vs .terraform.lock.hcl
Don't confuse these:

terraform.tfstate
        ↓
Infrastructure state

terraform.tfstate.tflock
        ↓
State lock

.terraform.lock.hcl
        ↓
Provider dependency lock

.terraform/
        ↓
Terraform working directory
This distinction is excellent interview material.

50. Terraform State Commands
Important commands:

terraform state list
Lists resources in state.

terraform state show aws_instance.web
Shows a resource from state.

terraform state pull
Downloads/prints current state.

terraform state rm aws_instance.web
Removes the resource from Terraform state without deleting the remote object.

terraform state mv
Moves/renames a state address.

terraform state replace-provider
Replaces provider references in state.

HashiCorp documents these as advanced state management commands and notes that they work with remote state as well as local state. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/cli/commands/state?utm_source=chatgpt.com)][6](https://developer.hashicorp.com/terraform/cli/commands/state?utm_source=chatgpt.com))

51. Very Important: terraform state rm
Suppose:

AWS EC2 exists
Terraform state contains:
aws_instance.web
Run:

terraform state rm aws_instance.web
Now:

AWS EC2
   ↓
STILL EXISTS

Terraform state
   ↓
No longer tracks it
It does not destroy the EC2.

This is a frequent interview question.

52. terraform destroy vs terraform state rm
terraform destroy
Terraform
   ↓
AWS
   ↓
DELETE resource
terraform state rm
Terraform
   ↓
Remove resource from state
AWS resource:

STAYS
53. terraform import
Suppose an EC2 already exists:

AWS
i-123456789
but Terraform doesn't manage it.

You can define:

resource "aws_instance" "web" {
  # configuration
}
Then import the existing object into state using the provider's supported import workflow.

Conceptually:

Existing AWS resource
        ↓
terraform import
        ↓
Terraform state
Important:

Import primarily establishes Terraform's state tracking relationship. You still need configuration that correctly represents the resource.

54. State mv
Suppose you change:

resource "aws_instance" "web" {}
to:

resource "aws_instance" "application" {}
If you simply change the code, Terraform may think:

Destroy aws_instance.web
Create aws_instance.application
But you can move the state address:

terraform state mv \
  aws_instance.web \
  aws_instance.application
Then Terraform understands that the existing managed object now has the new address.

Modern Terraform also supports declarative moved blocks, which are often preferable for changes represented in configuration.

55. Terraform State and Modules
Suppose:

module "network" {
  source = "./modules/network"
}
Resources can have addresses such as:

module.network.aws_vpc.main
module.network.aws_subnet.public
State tracks these addresses.

56. Terraform State and count
Example:

resource "aws_instance" "web" {
  count = 3
}
State addresses:

aws_instance.web[0]
aws_instance.web[1]
aws_instance.web[2]
57. Terraform State and for_each
Example:

resource "aws_instance" "web" {
  for_each = {
    app1 = "t3.micro"
    app2 = "t3.small"
  }

  instance_type = each.value
}
State addresses:

aws_instance.web["app1"]
aws_instance.web["app2"]
This matters when discussing state movement and resource replacement.

58. Sensitive Data in State
This is extremely important.

Terraform state can contain sensitive information.

For example:

password
secret values
connection information
resource attributes
Therefore:

Protect your state file like sensitive infrastructure data.

Don't assume:

"sensitive = true"
means the value will never exist in state.

Sensitive output mainly affects display/redaction behavior; values can still be stored in state when Terraform needs them.

59. Why Should State Not Be Stored in Git?
Do not commit:

terraform.tfstate
terraform.tfstate.*
Terraform's style guidance explicitly says not to commit state because it can contain sensitive information and because normal version control doesn't provide Terraform state locking. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/style?utm_source=chatgpt.com)][7](https://developer.hashicorp.com/terraform/language/style?utm_source=chatgpt.com))

Instead:

Git
 ↓
Terraform code

S3
 ↓
Terraform state
60. Production State Architecture
For your AWS DevOps interviews, visualize:

                 Git
                  │
                  │
           Terraform Code
                  │
                  ▼
             CI/CD Pipeline
                  │
                  │ terraform plan
                  │ terraform apply
                  ▼
             Terraform CLI
                  │
          ┌───────┴────────┐
          │                │
          ▼                ▼
       S3 State          AWS APIs
          │                │
          │                ▼
          │          AWS Infrastructure
          │
          ▼
      State File

          +
     Lock Mechanism
A production S3 backend commonly adds:

S3 Versioning
Encryption
IAM access control
State locking
Restricted bucket access
HashiCorp recommends S3 versioning for state recovery and documents IAM requirements for state and lock objects. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com)][2](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com))

61. Detailed terraform apply Timeline
This is the one I want you to memorize for interviews.

Suppose you execute:

terraform apply
Think:

Step 1 — Terraform loads configuration
main.tf
variables.tf
outputs.tf
modules
↓

Step 2 — Terraform initializes/uses the backend
S3 backend
↓

Step 3 — Terraform obtains the current state
S3
 ↓
terraform.tfstate
↓

Step 4 — Terraform acquires state lock
terraform.tfstate.tflock
when S3 lockfile locking is enabled.

↓

Step 5 — Terraform refreshes existing resources
Terraform
    ↓
AWS APIs
    ↓
Current resource information
↓

Step 6 — Terraform compares
Configuration
      +
State/current remote information
↓

Step 7 — Terraform builds plan
Example:

+ aws_instance.web
↓

Step 8 — User approves
yes
↓

Step 9 — Terraform executes resource graph
VPC
 ↓
Subnet
 ↓
Security Group
 ↓
EC2
according to dependencies/parallelism.

↓

Step 10 — AWS APIs execute
Create
Update
Delete
↓

Step 11 — Terraform records results in state
aws_instance.web
ID = i-xxxx
↓

Step 12 — Updated state is written to backend
Terraform
   ↓
S3
   ↓
terraform.tfstate
↓

Step 13 — Lock is released
.tflock
   ↓
removed/released
62. The Interview Question: "When Does State Get Updated?"
A strong answer:

"Terraform uses the existing state and refreshes current remote objects while planning. During apply, after resource operations complete and Terraform has the resulting information, it updates the state and persists it to the configured backend. Terraform doesn't normally pre-write the successful resource into state before creating the resource."

63. What Happens If Resource Creation Succeeds but State Write Fails?
This is an advanced question.

Imagine:

Terraform
   ↓
AWS CreateResource
   ↓
SUCCESS
   ↓
AWS resource exists
   ↓
Terraform tries to write state
   ↓
S3 write fails
Now you potentially have:

AWS:
Resource EXISTS

Terraform state:
May NOT contain the latest resource information
This is one reason reliable backend access and state recovery are critical.

On the next Terraform operation, Terraform can refresh what it can observe, but reconciliation depends on the resulting state and configuration.

64. What Happens If Lock Is Lost?
Terraform relies on backend locking to coordinate concurrent state writers.

If the lock cannot be maintained or backend operations fail, Terraform can fail rather than safely continuing.

The important interview concept is:

Lock
 ↓
Protect concurrent state writers
not:

Lock
 ↓
Protect AWS resource from every external change
65. State Locking Interview Scenario
Interviewer:
Rohit and Amit both run terraform apply at exactly the same time. What happens?

Answer:

Rohit
 ↓
Acquire lock
 ↓
SUCCESS
 ↓
Apply

Amit
 ↓
Try lock
 ↓
LOCK ALREADY HELD
 ↓
Cannot safely proceed
Terraform locking is designed to prevent concurrent state writers. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/state/locking?utm_source=chatgpt.com)][4](https://developer.hashicorp.com/terraform/language/state/locking?utm_source=chatgpt.com))

66. What If Someone Deletes the EC2 Manually?
State:

aws_instance.web
ID = i-123
AWS:

i-123
doesn't exist
Run:

terraform plan
Terraform refreshes the remote object information.

It may detect that the resource has disappeared and propose recreating it according to configuration.

Conceptually:

State says:
EC2 exists

AWS says:
EC2 doesn't exist

Terraform:
DRIFT DETECTED

Plan:
+ recreate EC2
67. State Drift
Memorize:

Drift = difference between Terraform's expected/recorded infrastructure and the actual remote infrastructure caused by changes outside Terraform or other discrepancies.

Example:

Terraform:
t3.micro

AWS:
t3.large
68. Backend Migration
Suppose today:

Local
terraform.tfstate
and you want:

S3
terraform.tfstate
You configure:

terraform {
  backend "s3" {
    bucket = "my-state"
    key    = "prod/terraform.tfstate"
    region = "ap-south-1"
  }
}
Then run:

terraform init
Terraform can detect a backend configuration change and prompt/perform the appropriate state migration workflow.

Don't manually copy/edit the state unless you have a specific reason and understand the implications.

69. Remote State and Team Collaboration
Without remote state:

Developer A
  └── local state

Developer B
  └── local state

Developer C
  └── local state
With remote state:

Developer A ─┐
Developer B ─┼──→ S3 State
Developer C ─┘
and locking:

                 S3
                  │
              State + Lock
                  │
        ┌─────────┼─────────┐
        ▼         ▼         ▼
     Dev A      Dev B      CI/CD
This is why remote state is so important in team environments.

70. State and CI/CD
Typical pipeline:

Developer
    ↓
Git push
    ↓
CI/CD
    ↓
terraform init
    ↓
terraform plan
    ↓
Review
    ↓
terraform apply
    ↓
S3 state
    ↓
AWS
State remains centralized.

71. Plan in CI/CD
Example:

terraform init
terraform validate
terraform plan -out=tfplan
Then approval:

terraform apply tfplan
This makes the reviewed plan the input to the apply step.

72. Why Use plan -out?
Without saved plan:

plan
 ↓
later
 ↓
apply
The environment may have changed between those operations.

With:

terraform plan -out=tfplan
then:

terraform apply tfplan
you're explicitly applying the saved plan file.

Remember that saved plan files can contain sensitive information and should not be committed to Git. HashiCorp's style guidance recommends excluding saved plan files from version control. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/style?utm_source=chatgpt.com)][7](https://developer.hashicorp.com/terraform/language/style?utm_source=chatgpt.com))

73. State Lock vs Dependency Lock
Interviewers sometimes deliberately confuse these.

State lock
terraform.tfstate.tflock
Purpose:

Prevent concurrent state writers
Dependency lock
.terraform.lock.hcl
Purpose:

Remember selected provider versions/checksums
They are unrelated mechanisms.

74. State Lock vs S3 Versioning
Also different.

State Lock
Protects:

Concurrent operations
S3 Versioning
Protects:

Recovery from previous versions
So:

Locking
 ↓
Concurrency

Versioning
 ↓
Recovery
You ideally want both.

75. State Encryption
Terraform state can contain sensitive data.

With S3, configure appropriate encryption and access controls.

Conceptually:

Terraform
    ↓
S3
    ↓
Encryption
    ↓
State
Also restrict:

GetObject
PutObject
DeleteObject
to appropriate identities.

76. IAM Permissions for S3 Backend
For a basic S3 state backend, Terraform needs permissions appropriate to read/write the state object and list the relevant bucket path.

With S3 lockfile locking enabled, it also needs access to the .tflock object. HashiCorp documents GetObject, PutObject, and DeleteObject for the lock file. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com)][2](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com))

This is a useful AWS interview topic.

77. State File Backup
With local state, Terraform can create state backup files during certain state operations.

With remote state, the backend manages persistent state storage.

For S3, bucket versioning is particularly useful:

Version 1
Version 2
Version 3
Version 4
If an accidental overwrite/deletion happens, previous versions can support recovery.

78. Terraform State Push
Advanced command:

terraform state push terraform.tfstate
It uploads a local state file to the configured backend.

HashiCorp recommends this only when you have a specific need to manually modify remote state and performs safety checks such as checking state lineage. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/cli/commands/state/push?utm_source=chatgpt.com)][8](https://developer.hashicorp.com/terraform/cli/commands/state/push?utm_source=chatgpt.com))

Don't use this casually.

79. Terraform State Pull
You can retrieve current state:

terraform state pull
This is particularly useful when working with remote state.

Conceptually:

S3
 ↓
terraform state pull
 ↓
Terminal/local output
80. State Lineage
Terraform state contains metadata used to identify the state lineage.

This helps protect against accidentally pushing an unrelated state into the wrong backend.

This is one of the reasons you should not randomly copy one project's state over another project's state.

81. State Serial
Terraform state also has a serial/versioning concept used to track successive state updates.

Conceptually:

State version 10
      ↓
Apply
      ↓
State version 11
      ↓
Apply
      ↓
State version 12
This helps Terraform recognize newer state revisions.

82. Workspace and State
Terraform workspaces allow multiple states for a configuration.

For example:

dev
prod
can have separate state.

Conceptually:

S3
│
├── dev
│    └── terraform.tfstate
│
└── prod
     └── terraform.tfstate
Terraform's workspace state storage depends on the backend. For the S3 backend, non-default workspace state uses a workspace-prefixed path. ([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com)][2](https://developer.hashicorp.com/terraform/language/backend/s3?utm_source=chatgpt.com))

83. State Is Per Workspace
Very important.

If:

terraform workspace select dev
Terraform works with the dev state.

If:

terraform workspace select prod
Terraform works with the prod state.

So:

Same Terraform configuration
        │
        ├── dev state
        │
        └── prod state
84. Complete Terraform State Architecture
Memorize this:

                         Git
                          │
                          │
                    Terraform Code
                          │
                          ▼
                    Terraform CLI
                          │
             ┌────────────┴────────────┐
             │                         │
             ▼                         ▼
       Configuration                 Backend
         main.tf                       │
                                       ▼
                                  S3 Bucket
                                       │
                           ┌───────────┴───────────┐
                           │                       │
                           ▼                       ▼
                    terraform.tfstate       terraform.tfstate.tflock
                           │                       │
                           │                       │
                      State data                Lock
                           │
                           ▼
                       AWS APIs
                           │
                           ▼
                  AWS Infrastructure
85. The Most Important Flow to Memorize
terraform plan
terraform plan
      ↓
Read configuration
      ↓
Read state
      ↓
Refresh/read remote objects
      ↓
Compare desired vs current
      ↓
Build plan
      ↓
Display changes
No normal infrastructure changes are made.

86. terraform apply
terraform apply
      ↓
Read configuration
      ↓
Read state/backend
      ↓
Acquire state lock if supported/needed
      ↓
Refresh remote objects
      ↓
Build plan
      ↓
Approval
      ↓
Execute changes
      ↓
AWS API calls
      ↓
Resources created/updated/destroyed
      ↓
Terraform records resulting state
      ↓
Write updated state to backend
      ↓
Release lock
87. The Exact Interview Answer You Should Give
If the interviewer asks:

"When I run terraform apply, what happens internally?"

Say:

"First Terraform loads the configuration and initializes or accesses the configured backend. It reads the current state and, for normal operations, refreshes information about managed remote objects. Terraform then compares the configuration with the current state and remote object information and creates an execution plan. For operations that can write state, Terraform acquires the backend's state lock if supported. After approval, Terraform executes the resource graph through the provider APIs. Once resource operations return their results, Terraform updates its state with the resulting resource information and persists the updated state to the backend. Finally, Terraform releases the state lock."

That's a strong interview answer.

88. If They Ask: "Resource First or State First?"
Say:

"For a newly created resource, Terraform does not normally record the successful resource in state before creating it. It calls the provider to create the remote resource, receives the resulting resource information such as its ID and attributes, and then records that information in state and persists the updated state."

Then add:

"Terraform does maintain state incrementally during an apply, so if several resources are created and one later fails, successfully completed operations can already be reflected in state."

That second sentence demonstrates deeper understanding.

89. If They Ask: "What Happens in S3 During Apply?"
Say:

"Terraform accesses the S3 backend to retrieve the current state. When a state-writing operation requires locking, Terraform acquires the state lock. It then refreshes and plans the infrastructure changes, executes the approved changes through the provider, and after successful operations updates the state and writes the new state back to the S3 object. With the current S3 backend locking mechanism, use_lockfile = true creates a corresponding .tflock object. After the operation, Terraform releases the lock."

([[HashiCorp Developer](https://developer.hashicorp.com/terraform/language/state/locking?utm_source=chatgpt.com)][4](https://developer.hashicorp.com/terraform/language/state/locking?utm_source=chatgpt.com))

90. 20 State Questions You Should Master
For your interviews, make sure you can answer all of these:

What is Terraform state?
Why does Terraform need state?
What information does state contain?
Local state vs remote state?
What is a backend?
Why use an S3 backend?
What happens during terraform init?
What happens during terraform plan?
Does terraform plan create resources?
What happens during terraform apply?
Does Terraform update state before or after creating a resource?
What is state locking?
Why is state locking required?
How does S3 state locking work?
What is terraform.tfstate.tflock?
What happens if two engineers run terraform apply simultaneously?
What is terraform force-unlock?
What happens if apply fails halfway?
What happens if someone manually changes AWS?
What is state drift?
91. Advanced State Questions
Then move to these:

What happens if the state file is deleted?

How do you recover state?

Why enable S3 versioning?

Why shouldn't state be stored in Git?

How do you move state from local to S3?

What is terraform state list?

What is terraform state show?

What does terraform state rm do?

What does terraform state mv do?

What does terraform import do?

What is state lineage?

What is state serial?

How does Terraform detect drift?

What is refresh-only mode?

What is .terraform.lock.hcl?

Difference between .terraform.lock.hcl and terraform.tfstate?

Difference between state locking and S3 versioning?

Difference between state lock and resource lock?

What happens if the state write to S3 fails after AWS successfully creates a resource?

How would you design a secure production Terraform backend?

92. One-Page Revision Sheet
Before your interview, remember this:

                    TERRAFORM STATE
                           │
        ┌──────────────────┼─────────────────┐
        ▼                  ▼                 ▼
   Configuration        State             AWS
      main.tf        tfstate             Actual
        │                  │                 │
        └──────────────────┼─────────────────┘
                           │
                       Terraform
PLAN
Read config
     ↓
Read state
     ↓
Refresh remote objects
     ↓
Compare
     ↓
Generate plan
     ↓
NO normal infrastructure changes
APPLY
Read config
     ↓
Read state
     ↓
Lock
     ↓
Refresh
     ↓
Plan
     ↓
Approve
     ↓
Create/Update/Delete AWS resources
     ↓
Record results in state
     ↓
Write state
     ↓
Unlock
S3
S3 Bucket
   │
   ├── terraform.tfstate
   │
   └── terraform.tfstate.tflock
Lock
Engineer A → Lock → Apply → Unlock
Engineer B → Wait/Fail while lock is held
Drift
Terraform State ≠ AWS
       ↓
     Drift
       ↓
terraform plan
       ↓
Detect/reconcile
Failure
Resource A → SUCCESS
Resource B → SUCCESS
Resource C → FAILED

A/B can remain created.
Terraform does NOT automatically roll everything back.
Important files
main.tf
    ↓
Terraform configuration

terraform.tfstate
    ↓
Infrastructure state

terraform.tfstate.tflock
    ↓
State locking

.terraform.lock.hcl
    ↓
Provider dependency lock

.terraform/
    ↓
Terraform working directory
The one sentence I want you to remember
Terraform configuration tells Terraform what you want, state tells Terraform what it knows about the infrastructure it manages, the provider reads/changes the real infrastructure, and the backend stores the persistent state and can provide locking so multiple Terraform processes don't write the same state concurrently.

For your AWS DevOps interviews, the next level after this is to practice a real S3 backend scenario end-to-end: create an S3 state bucket, enable versioning, configure use_lockfile, run init → plan → apply, inspect the state object, deliberately run two applies, simulate drift, recover an old state version, and troubleshoot a stale lock. That hands-on flow will make these interview questions much easier to answer.