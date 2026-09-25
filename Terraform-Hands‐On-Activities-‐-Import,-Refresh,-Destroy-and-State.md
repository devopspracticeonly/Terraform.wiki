<html>
<body>
<!--StartFragment--><html><head></head><body><p>Absolutely. Here is a <strong>beginner-friendly Terraform hands-on lab sequence</strong> focused specifically on <strong><code inline="">import</code>, <code inline="">refresh</code>, <code inline="">destroy</code>, state-file updates, and state locking/background state processing</strong>.</p><h2>Terraform Hands-On Activities</h2><h3>1. Terraform Import – Import an Existing AWS EC2 Instance</h3><p><strong>Objective:</strong> Import an existing AWS resource into Terraform state.</p><p><strong>Tasks:</strong></p><ul><li><p>Create an EC2 instance manually from AWS Console.</p></li><li><p>Create an empty Terraform configuration.</p></li><li><p>Run:</p></li></ul><pre><code class="language-bash">terraform init
terraform import aws_instance.my_ec2 &lt;INSTANCE_ID&gt;
terraform state list
terraform state show aws_instance.my_ec2</code></pre><ul><li><p>Add matching configuration in <code inline="">main.tf</code>.</p></li><li><p>Run:</p></li></ul><pre><code class="language-bash">terraform plan</code></pre><p><strong>Learn:</strong> <code inline="">terraform import</code> adds an existing resource to the Terraform state; it does <strong>not automatically create the Terraform configuration</strong>.</p><hr><h3>2. Terraform Refresh – Detect Changes Made Outside Terraform</h3><p><strong>Objective:</strong> Understand how Terraform detects infrastructure changes.</p><p><strong>Tasks:</strong></p><ul><li><p>Create an EC2 instance using Terraform.</p></li><li><p>Change something manually from AWS Console, where supported.</p></li><li><p>Run:</p></li></ul><pre><code class="language-bash">terraform plan</code></pre><ul><li><p>Compare the actual AWS resource with <code inline="">terraform.tfstate</code>.</p></li></ul><p><strong>Try:</strong></p><pre><code class="language-bash">terraform refresh</code></pre><p>Then:</p><pre><code class="language-bash">terraform plan</code></pre><p><strong>Learn:</strong> Terraform refreshes its knowledge of real infrastructure and updates state information.</p><blockquote><p><strong>Note:</strong> In modern Terraform, <code inline="">terraform refresh</code> is deprecated. Prefer:</p></blockquote><pre><code class="language-bash">terraform plan -refresh-only
terraform apply -refresh-only</code></pre><hr><h3>3. Terraform State File – Inspect and Understand State</h3><p><strong>Objective:</strong> Understand what Terraform stores in <code inline="">terraform.tfstate</code>.</p><p><strong>Tasks:</strong></p><pre><code class="language-bash">terraform apply</code></pre><p>Then:</p><pre><code class="language-bash">terraform state list
terraform state show aws_instance.my_ec2</code></pre><p>Open:</p><pre><code class="language-text">terraform.tfstate</code></pre><p>Check:</p><ul><li><p>Resource ID</p></li><li><p>Resource attributes</p></li><li><p>Provider information</p></li><li><p>Resource dependencies</p></li></ul><p><strong>Learn:</strong> Terraform state maps Terraform configuration/resources to real infrastructure.</p><hr><h3>4. Terraform State Update – Change Resource Address</h3><p><strong>Objective:</strong> Practice modifying Terraform state without recreating infrastructure.</p><p>Create:</p><pre><code class="language-hcl">resource "aws_instance" "web" {
  # configuration
}</code></pre><p>Apply it.</p><p>Then rename the resource in configuration:</p><pre><code class="language-hcl">resource "aws_instance" "app" {
  # same configuration
}</code></pre><p>Run:</p><pre><code class="language-bash">terraform plan</code></pre><p>Terraform may show destroy/create because the address changed.</p><p>Instead use:</p><pre><code class="language-bash">terraform state mv aws_instance.web aws_instance.app</code></pre><p>Then:</p><pre><code class="language-bash">terraform plan</code></pre><p><strong>Expected:</strong> Terraform should recognize the existing resource as <code inline="">aws_instance.app</code>.</p><hr><h3>5. Terraform State Remove – Remove Resource from State</h3><p><strong>Objective:</strong> Understand the difference between removing a resource from Terraform state and destroying the actual infrastructure.</p><p>Create:</p><pre><code class="language-bash">terraform apply</code></pre><p>Check:</p><pre><code class="language-bash">terraform state list</code></pre><p>Remove from state:</p><pre><code class="language-bash">terraform state rm aws_instance.my_ec2</code></pre><p>Check:</p><pre><code class="language-bash">terraform state list</code></pre><p>Then check AWS.</p><p><strong>Important:</strong><br><code inline="">terraform state rm</code> removes the resource <strong>from Terraform management</strong>, but normally does <strong>not delete the actual AWS resource</strong>.</p><hr><h3>6. Terraform Destroy – Destroy Terraform-Managed Infrastructure</h3><p><strong>Objective:</strong> Safely practice destroying resources.</p><p>Create infrastructure:</p><pre><code class="language-bash">terraform apply</code></pre><p>Check:</p><pre><code class="language-bash">terraform state list</code></pre><p>Destroy:</p><pre><code class="language-bash">terraform destroy</code></pre><p>Confirm:</p><pre><code class="language-text">yes</code></pre><p>Then:</p><pre><code class="language-bash">terraform state list</code></pre><p><strong>Expected:</strong> Resources are deleted and removed from state.</p><hr><h3>7. Terraform Destroy Specific Resource</h3><p><strong>Objective:</strong> Destroy only one resource.</p><p>If you have:</p><pre><code class="language-text">aws_instance.web
aws_s3_bucket.logs</code></pre><p>Run:</p><pre><code class="language-bash">terraform destroy -target=aws_instance.web</code></pre><p>Then:</p><pre><code class="language-bash">terraform state list</code></pre><p><strong>Learn:</strong> Targeted operations are useful for specific troubleshooting scenarios, but shouldn't normally be your default workflow.</p><hr><h2>8. Terraform State Locking – Two Users Updating State</h2><p><strong>Objective:</strong> Understand what happens when multiple Terraform processes try to modify the same remote state.</p><h3>Setup</h3><p>Use an S3 backend with locking support.</p><p>Example:</p><pre><code class="language-hcl">terraform {
  backend "s3" {
    bucket       = "my-terraform-state-bucket"
    key          = "dev/terraform.tfstate"
    region       = "ap-south-1"
    use_lockfile = true
  }
}</code></pre><p>Run:</p><pre><code class="language-bash">terraform init</code></pre><p>Then start:</p><pre><code class="language-bash">terraform apply</code></pre><p>From another terminal/workstation, try:</p><pre><code class="language-bash">terraform apply</code></pre><p><strong>Observe:</strong></p><pre><code class="language-text">Error acquiring the state lock</code></pre><p>or equivalent locking behavior.</p><h3>What happens in background?</h3><p>Conceptually:</p><pre><code class="language-text">User A
   |
terraform apply
   |
   v
Remote State
   |
Lock acquired 🔒
   |
Infrastructure changes
   |
State updated
   |
Lock released 🔓</code></pre><p>While User A holds the lock:</p><pre><code class="language-text">User B
   |
terraform apply
   |
   v
Remote State
   |
Lock already held 🔒
   |
Wait / Lock error</code></pre><p><strong>Learn:</strong> State locking prevents concurrent Terraform operations from corrupting or conflicting over the same state.</p><hr><h2>9. Terraform State Update During Apply</h2><p><strong>Objective:</strong> Observe how Terraform updates state during an operation.</p><p>Run:</p><pre><code class="language-bash">terraform apply</code></pre><p>Terraform performs approximately:</p><pre><code class="language-text">terraform apply
       ↓
Acquire state lock
       ↓
Read current state
       ↓
Refresh infrastructure
       ↓
Calculate changes
       ↓
Create/Modify resources
       ↓
Update state
       ↓
Write remote state
       ↓
Release lock</code></pre><p>Check state:</p><pre><code class="language-bash">terraform state list</code></pre><p>And inspect:</p><pre><code class="language-bash">terraform state show &lt;resource&gt;</code></pre><hr><h1>10. Complete Mini Project – Import → Refresh → State → Destroy</h1><p>This is the <strong>best single practice lab</strong> for your interview preparation.</p><h3>Scenario</h3><p>You have an EC2 instance already running in AWS.</p><h3>Step 1 – Import</h3><pre><code class="language-bash">terraform import aws_instance.web i-xxxxxxxx</code></pre><h3>Step 2 – Check state</h3><pre><code class="language-bash">terraform state list</code></pre><h3>Step 3 – Inspect</h3><pre><code class="language-bash">terraform state show aws_instance.web</code></pre><h3>Step 4 – Create matching configuration</h3><pre><code class="language-hcl">resource "aws_instance" "web" {
  # matching configuration
}</code></pre><h3>Step 5 – Refresh-only plan</h3><pre><code class="language-bash">terraform plan -refresh-only</code></pre><h3>Step 6 – Make an external change</h3><p>Change a supported property manually in AWS.</p><p>Then:</p><pre><code class="language-bash">terraform plan</code></pre><h3>Step 7 – State movement</h3><p>Rename:</p><pre><code class="language-text">aws_instance.web</code></pre><p>to:</p><pre><code class="language-text">aws_instance.application</code></pre><p>Then:</p><pre><code class="language-bash">terraform state mv \
  aws_instance.web \
  aws_instance.application</code></pre><h3>Step 8 – Verify</h3><pre><code class="language-bash">terraform state list
terraform plan</code></pre><h3>Step 9 – Destroy</h3><pre><code class="language-bash">terraform destroy</code></pre><hr><h2>Quick Interview Memory</h2>
Command | Purpose
-- | --
terraform import | Bring existing infrastructure into state
terraform state list | List resources in state
terraform state show | Inspect a resource in state
terraform state mv | Move/rename resource address in state
terraform state rm | Remove resource from state without normally destroying it
terraform plan -refresh-only | Check state against real infrastructure
terraform apply -refresh-only | Update state based on real infrastructure
terraform destroy | Destroy managed infrastructure
terraform destroy -target | Destroy a specific targeted resource
terraform force-unlock | Manually remove a stale state lock
terraform refresh | Older/deprecated refresh workflow

<h3>⭐ Most important flow to remember</h3><pre><code class="language-text">Terraform Configuration
        ↓
      PLAN
        ↓
      APPLY
        ↓
  Real Infrastructure
        ↕
   Terraform State
        ↓
 Remote Backend
        ↓
     State Lock</code></pre><p>For your SRE/DevOps interview, I would practice <strong>Activities 1, 2, 4, 5, 6 and 8</strong> first—they cover the concepts interviewers commonly ask about around Terraform state management.</p></body></html><!--EndFragment-->
</body>
</html>