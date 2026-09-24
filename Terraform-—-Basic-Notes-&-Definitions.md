<html>
<body>
<!--StartFragment--><html><head></head><body><p>Absolutely. Here is a <strong>short, interview-friendly Terraform basic notes sheet</strong> covering all the major topics from above.</p><h1>Terraform — Basic Notes &amp; Definitions</h1><h2>1. Terraform</h2><p><strong>Definition:</strong><br>Terraform is an <strong>Infrastructure as Code (IaC)</strong> tool by HashiCorp used to create, modify, and manage infrastructure using configuration files.</p><p><strong>Example:</strong></p><pre><code class="language-hcl">resource "aws_instance" "web" {
  ami           = "ami-xxxx"
  instance_type = "t3.micro"
}</code></pre><hr><h1>2. Infrastructure as Code — IaC</h1><p><strong>Definition:</strong><br>Managing infrastructure using <strong>code instead of manually creating resources</strong>.</p><p><strong>Benefits:</strong></p><ul><li><p>Automation</p></li><li><p>Repeatability</p></li><li><p>Version control</p></li><li><p>Faster deployment</p></li><li><p>Easy recovery</p></li></ul><hr><h1>3. Terraform Configuration</h1><p>Terraform configuration is written mainly in <strong>HCL — HashiCorp Configuration Language</strong>.</p><p>Common files:</p><pre><code class="language-text">main.tf
provider.tf
variables.tf
terraform.tfvars
outputs.tf</code></pre><hr><h1>4. Provider</h1><p><strong>Definition:</strong><br>A provider allows Terraform to communicate with external platforms such as AWS, Azure, GCP, Kubernetes, etc.</p><p><strong>Example:</strong></p><pre><code class="language-hcl">provider "aws" {
  region = "us-east-1"
}</code></pre><p><strong>Simple meaning:</strong></p><blockquote><p>Provider = Connection between Terraform and cloud/platform.</p></blockquote><hr><h1>5. Resource</h1><p><strong>Definition:</strong><br>A resource represents an infrastructure object that Terraform creates or manages.</p><p>Examples:</p><ul><li><p>EC2</p></li><li><p>S3</p></li><li><p>VPC</p></li><li><p>RDS</p></li><li><p>Security Group</p></li><li><p>Load Balancer</p></li></ul><pre><code class="language-hcl">resource "aws_s3_bucket" "demo" {
  bucket = "my-demo-bucket"
}</code></pre><hr><h1>6. Variable</h1><p><strong>Definition:</strong><br>Variables are used to make Terraform configurations <strong>dynamic and reusable</strong>.</p><pre><code class="language-hcl">variable "instance_type" {
  type    = string
  default = "t3.micro"
}</code></pre><p>Use:</p><pre><code class="language-hcl">instance_type = var.instance_type</code></pre><hr><h1>7. Terraform.tfvars</h1><p><strong>Definition:</strong><br>A file used to provide values for Terraform variables.</p><pre><code class="language-hcl">instance_type = "t3.micro"
region        = "us-east-1"</code></pre><p>Terraform automatically loads:</p><pre><code class="language-text">terraform.tfvars
*.auto.tfvars</code></pre><hr><h1>8. Output</h1><p><strong>Definition:</strong><br>Outputs display useful information after Terraform creates infrastructure.</p><pre><code class="language-hcl">output "instance_ip" {
  value = aws_instance.web.public_ip
}</code></pre><p>Example output:</p><pre><code class="language-text">instance_ip = "54.xx.xx.xx"</code></pre><hr><h1>9. Local Variable — Locals</h1><p><strong>Definition:</strong><br>Locals store reusable calculated or fixed values inside Terraform.</p><pre><code class="language-hcl">locals {
  environment = "dev"
  project     = "payment"
}</code></pre><p>Use:</p><pre><code class="language-hcl">Name = "${local.project}-${local.environment}"</code></pre><hr><h1>10. Terraform State</h1><p><strong>Definition:</strong><br>Terraform state keeps information about the infrastructure Terraform manages.</p><p>Default:</p><pre><code class="language-text">terraform.tfstate</code></pre><p><strong>Simple meaning:</strong></p><blockquote><p>State = What Terraform KNOWS about your infrastructure.</p></blockquote><hr><h1>11. Terraform Backend</h1><p><strong>Definition:</strong><br>Backend defines <strong>where Terraform state is stored</strong>.</p><p>Example:</p><pre><code class="language-text">Local machine
S3
Terraform Cloud</code></pre><p>Example S3 backend:</p><pre><code class="language-hcl">terraform {
  backend "s3" {
    bucket = "my-terraform-state"
    key    = "terraform.tfstate"
    region = "us-east-1"
  }
}</code></pre><p><strong>Simple meaning:</strong></p><blockquote><p>Backend = Where state is stored.</p></blockquote><hr><h1>12. State Locking</h1><p><strong>Definition:</strong><br>State locking prevents multiple Terraform operations from modifying the same state simultaneously.</p><p>Example:</p><pre><code class="language-text">User A → Terraform Apply
User B → Terraform Apply ❌</code></pre><p>This helps prevent <strong>state corruption</strong>.</p><hr><h1>13. Terraform Module</h1><p><strong>Definition:</strong><br>A module is a reusable collection of Terraform configuration files.</p><p>Example:</p><pre><code class="language-text">modules/
└── ec2/
    ├── main.tf
    ├── variables.tf
    └── outputs.tf</code></pre><p><strong>Simple meaning:</strong></p><blockquote><p>Module = Reusable Terraform code.</p></blockquote><hr><h1>14. Root Module</h1><p>The main Terraform project is called the <strong>root module</strong>.</p><p>Example:</p><pre><code class="language-text">terraform-project/
├── main.tf
├── variables.tf
└── modules/</code></pre><hr><h1>15. Child Module</h1><p>A module called by the root module is a <strong>child module</strong>.</p><pre><code class="language-hcl">module "web" {
  source = "./modules/ec2"
}</code></pre><hr><h1>16. <code inline="">count</code></h1><p><strong>Definition:</strong><br><code inline="">count</code> creates multiple instances of the same resource based on a number.</p><pre><code class="language-hcl">resource "aws_instance" "web" {
  count = 3

  ami           = var.ami
  instance_type = "t3.micro"
}</code></pre><p>Creates:</p><pre><code class="language-text">web[0]
web[1]
web[2]</code></pre><hr><h1>17. <code inline="">for_each</code></h1><p><strong>Definition:</strong><br><code inline="">for_each</code> creates resources based on a <strong>set or map</strong>.</p><pre><code class="language-hcl">variable "servers" {
  default = {
    web = "t3.micro"
    app = "t3.small"
  }
}</code></pre><pre><code class="language-hcl">resource "aws_instance" "server" {
  for_each = var.servers

  instance_type = each.value
  ami           = var.ami
}</code></pre><h3><code inline="">count</code> vs <code inline="">for_each</code></h3>
count | for_each
-- | --
Uses number | Uses map/set
count.index | each.key, each.value
Good for identical resources | Good for uniquely named resources

<hr><h1>18. Data Source</h1><p><strong>Definition:</strong><br>Data sources allow Terraform to <strong>read existing information</strong> without creating the resource.</p><p>Example:</p><pre><code class="language-hcl">data "aws_ami" "amazon_linux" {
  most_recent = true
}</code></pre><p><strong>Simple meaning:</strong></p><blockquote><p>Resource = Create/manage<br>Data source = Read existing information</p></blockquote><hr><h1>19. Dependency</h1><p>Terraform determines the order in which resources should be created.</p><h3>Implicit dependency</h3><pre><code class="language-hcl">subnet_id = aws_subnet.main.id</code></pre><p>Terraform understands the dependency automatically.</p><h3>Explicit dependency</h3><pre><code class="language-hcl">depends_on = [
  aws_vpc.main
]</code></pre><hr><h1>20. Terraform Lifecycle</h1><p>Lifecycle controls how Terraform creates, updates, and destroys resources.</p><h3><code inline="">create_before_destroy</code></h3><p>Create new resource before deleting old one.</p><pre><code class="language-hcl">lifecycle {
  create_before_destroy = true
}</code></pre><p>Useful for reducing downtime.</p><hr><h1>21. <code inline="">prevent_destroy</code></h1><p>Prevents Terraform from destroying a resource.</p><pre><code class="language-hcl">lifecycle {
  prevent_destroy = true
}</code></pre><p>Useful for critical resources like databases.</p><hr><h1>22. <code inline="">ignore_changes</code></h1><p>Tells Terraform to ignore changes to selected attributes.</p><pre><code class="language-hcl">lifecycle {
  ignore_changes = [
    tags
  ]
}</code></pre><p>Useful when another system manages certain attributes.</p><hr><h1>23. Terraform Init</h1><p><strong>Command:</strong></p><pre><code class="language-bash">terraform init</code></pre><p><strong>Purpose:</strong></p><ul><li><p>Initializes Terraform</p></li><li><p>Downloads providers</p></li><li><p>Initializes backend</p></li><li><p>Downloads modules</p></li></ul><hr><h1>24. Terraform Format</h1><pre><code class="language-bash">terraform fmt</code></pre><p><strong>Purpose:</strong><br>Formats Terraform code according to standard formatting.</p><hr><h1>25. Terraform Validate</h1><pre><code class="language-bash">terraform validate</code></pre><p><strong>Purpose:</strong><br>Checks whether Terraform configuration is syntactically and structurally valid.</p><hr><h1>26. Terraform Plan</h1><pre><code class="language-bash">terraform plan</code></pre><p><strong>Purpose:</strong><br>Shows what Terraform <strong>plans to change</strong>.</p><p>Example:</p><pre><code class="language-text">+ create
~ update
- destroy</code></pre><p><strong>Simple meaning:</strong></p><blockquote><p>Plan = What Terraform WILL CHANGE.</p></blockquote><hr><h1>27. Terraform Apply</h1><pre><code class="language-bash">terraform apply</code></pre><p><strong>Purpose:</strong><br>Actually creates or modifies infrastructure.</p><hr><h1>28. Terraform Destroy</h1><pre><code class="language-bash">terraform destroy</code></pre><p><strong>Purpose:</strong><br>Deletes infrastructure managed by Terraform.</p><hr><h1>29. Terraform Import</h1><p><strong>Definition:</strong><br>Import brings an <strong>existing infrastructure resource into Terraform state</strong>.</p><p>Example:</p><pre><code class="language-bash">terraform import aws_instance.web i-123456789</code></pre><p>Important:</p><blockquote><p>Import adds the resource to state; it does not automatically create the Terraform configuration for you.</p></blockquote><hr><h1>30. Terraform Drift</h1><p><strong>Definition:</strong><br>Drift occurs when infrastructure is changed <strong>outside Terraform</strong>.</p><p>Example:</p><pre><code class="language-text">Terraform says → t3.micro
AWS manually changed → t3.small</code></pre><p>Terraform detects the difference during planning.</p><hr><h1>31. Terraform Refresh</h1><p>Terraform compares the real infrastructure with the stored state.</p><p>Modern Terraform commonly uses:</p><pre><code class="language-bash">terraform plan -refresh-only</code></pre><p>This updates state information without making infrastructure changes.</p><hr><h1>32. Terraform State Commands</h1><h3>List resources</h3><pre><code class="language-bash">terraform state list</code></pre><h3>Show resource</h3><pre><code class="language-bash">terraform state show aws_instance.web</code></pre><h3>Remove from state</h3><pre><code class="language-bash">terraform state rm aws_instance.web</code></pre><h3>Move resource in state</h3><pre><code class="language-bash">terraform state mv old new</code></pre><hr><h1>33. Terraform Graph</h1><p><strong>Definition:</strong><br>Terraform builds a dependency graph to determine the correct resource creation order.</p><pre><code class="language-text">VPC
 ↓
Subnet
 ↓
EC2
 ↓
Application</code></pre><p>Command:</p><pre><code class="language-bash">terraform graph</code></pre><hr><h1>34. Terraform Console</h1><pre><code class="language-bash">terraform console</code></pre><p>Used to test Terraform expressions and functions.</p><p>Example:</p><pre><code class="language-text">&gt; length(["a","b","c"])
3</code></pre><hr><h1>35. Terraform Functions</h1><p>Functions perform operations on Terraform values.</p><p>Common functions:</p><pre><code class="language-text">length()
lookup()
join()
concat()
merge()
toset()</code></pre><p>Example:</p><pre><code class="language-hcl">length(var.servers)</code></pre><hr><h1>36. Conditional Expression</h1><p>Used for simple decisions.</p><pre><code class="language-hcl">instance_type = var.environment == "prod" ? "t3.large" : "t3.micro"</code></pre><p>Meaning:</p><pre><code class="language-text">If prod → t3.large
Otherwise → t3.micro</code></pre><hr><h1>37. Sensitive Variable</h1><p>Used for values such as passwords and tokens.</p><pre><code class="language-hcl">variable "password" {
  type      = string
  sensitive = true
}</code></pre><p><strong>Important:</strong><br>Do not hardcode secrets directly into <code inline="">.tf</code> files.</p><hr><h1>38. Terraform Provisioner</h1><p>Provisioners execute commands during resource creation/destruction.</p><p>Examples:</p><pre><code class="language-hcl">local-exec
remote-exec</code></pre><p>Example:</p><pre><code class="language-hcl">provisioner "local-exec" {
  command = "echo Server Created"
}</code></pre><p><strong>Interview point:</strong><br>Provisioners are generally a <strong>last resort</strong>; prefer native Terraform resources/configuration or configuration-management tools.</p><hr><h1>39. Terraform Workspace</h1><p><strong>Definition:</strong><br>Workspaces allow separate Terraform state files for the same configuration.</p><p>Example:</p><pre><code class="language-text">dev
qa
prod</code></pre><p>Commands:</p><pre><code class="language-bash">terraform workspace list
terraform workspace new dev
terraform workspace select dev</code></pre><hr><h1>40. Environment Structure</h1><p>A common production approach is separate configurations/state for environments:</p><pre><code class="language-text">terraform/
├── dev/
├── qa/
└── prod/</code></pre><p>This provides better isolation than relying only on workspaces.</p><hr><h1>41. Terraform Provider Version</h1><p>Providers can be version constrained.</p><pre><code class="language-hcl">terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~&gt; 5.0"
    }
  }
}</code></pre><p><strong>Purpose:</strong></p><ul><li><p>Avoid unexpected provider changes</p></li><li><p>Maintain consistency</p></li></ul><hr><h1>42. <code inline="">.terraform.lock.hcl</code></h1><p><strong>Definition:</strong><br>Stores selected provider versions/checksums.</p><p><strong>Purpose:</strong></p><ul><li><p>Consistent provider installation</p></li><li><p>Reproducible Terraform runs</p></li></ul><p>Usually <strong>commit it to Git</strong>.</p><hr><h1>43. Terraform Registry</h1><p>Terraform Registry provides reusable:</p><ul><li><p>Providers</p></li><li><p>Modules</p></li></ul><p>Example:</p><pre><code class="language-text">AWS provider
VPC modules
EKS modules</code></pre><hr><h1>44. Terraform CI/CD</h1><p>Terraform can be integrated with:</p><pre><code class="language-text">GitHub
    ↓
Jenkins
    ↓
terraform fmt
    ↓
terraform validate
    ↓
terraform plan
    ↓
Approval
    ↓
terraform apply</code></pre><hr><h1>45. Terraform + Jenkins</h1><p>Typical pipeline:</p><pre><code class="language-bash">terraform init
terraform fmt -check
terraform validate
terraform plan
terraform apply</code></pre><p><strong>Best practice:</strong></p><blockquote><p>Automatically plan → manually approve → apply.</p></blockquote><hr><h1>46. Terraform State Lock Error</h1><p>Example:</p><pre><code class="language-text">Error acquiring the state lock</code></pre><p>Meaning:</p><blockquote><p>Another Terraform process may currently be using the state.</p></blockquote><p>First check whether another Terraform operation is actually running.</p><p>If a stale lock exists, <code inline="">force-unlock</code> can be used carefully:</p><pre><code class="language-bash">terraform force-unlock LOCK_ID</code></pre><hr><h1>47. State Recovery</h1><p>State is critical because Terraform uses it to understand managed infrastructure.</p><p>Best practices:</p><ul><li><p>Remote backend</p></li><li><p>State locking</p></li><li><p>Versioning/backups</p></li><li><p>Restricted access</p></li><li><p>Never commit sensitive state to Git</p></li></ul><hr><h1>48. Remote State</h1><p>Instead of storing:</p><pre><code class="language-text">terraform.tfstate</code></pre><p>locally, teams commonly store it centrally, for example:</p><pre><code class="language-text">AWS S3</code></pre><p>Benefits:</p><ul><li><p>Team collaboration</p></li><li><p>Centralized state</p></li><li><p>Backup/versioning options</p></li><li><p>Locking support</p></li></ul><hr><h1>49. State Migration</h1><p><strong>Definition:</strong><br>Moving Terraform state from one backend/location to another.</p><p>Example:</p><pre><code class="language-text">Local State
     ↓
S3 Remote State</code></pre><p>Typically done using:</p><pre><code class="language-bash">terraform init</code></pre><p>and confirming the migration when Terraform prompts.</p><hr><h1>50. Terraform Drift Detection</h1><p>Typical process:</p><pre><code class="language-bash">terraform plan</code></pre><p>Terraform compares:</p><pre><code class="language-text">Configuration
      +
State
      +
Real Infrastructure</code></pre><p>and identifies differences.</p><hr><h1>51. Terraform Error Troubleshooting</h1><h3>Provider error</h3><p>Check:</p><pre><code class="language-bash">terraform init
terraform providers</code></pre><h3>Syntax error</h3><p>Run:</p><pre><code class="language-bash">terraform fmt
terraform validate</code></pre><h3>Resource already exists</h3><p>Possible solution:</p><pre><code class="language-bash">terraform import</code></pre><h3>State mismatch</h3><p>Check:</p><pre><code class="language-bash">terraform state list
terraform state show</code></pre><h3>Lock issue</h3><p>Check active Terraform operations before considering:</p><pre><code class="language-bash">terraform force-unlock</code></pre><h3>Debug logging</h3><pre><code class="language-bash">TF_LOG=DEBUG terraform plan</code></pre><hr><h1>52. Terraform Security</h1><p>Basic rules:</p><pre><code class="language-text">❌ Don't hardcode passwords
❌ Don't commit terraform.tfstate
❌ Don't commit secrets</code></pre><p>Use:</p><pre><code class="language-text">AWS Secrets Manager
SSM Parameter Store
Environment variables
CI/CD secret stores</code></pre><hr><h1>53. Terraform Architecture</h1><p>Think of Terraform like this:</p><pre><code class="language-text">             Terraform
                 |
        +--------+--------+
        |                 |
 Configuration          Provider
   (What I want)       (How to connect)
        |                 |
        +--------+--------+
                 |
               Plan
                 |
               Apply
                 |
          Infrastructure
                 |
               State</code></pre><hr><h1>⭐ Most Important Interview Mental Model</h1><p>Remember these <strong>5 lines</strong>:</p><pre><code class="language-text">Configuration → WHAT I WANT

Provider → HOW Terraform talks to AWS/Azure/etc.

State → WHAT Terraform KNOWS

Plan → WHAT Terraform WILL CHANGE

Backend → WHERE Terraform STATE is stored</code></pre><h3>Terraform workflow</h3><pre><code class="language-text">Write Code
   ↓
terraform init
   ↓
terraform fmt
   ↓
terraform validate
   ↓
terraform plan
   ↓
terraform apply
   ↓
Infrastructure
   ↓
terraform destroy</code></pre><h3>🔥 SRE Interview Priority</h3><p>If the interviewer asks Terraform, focus especially on:</p><ol><li><p><strong>State &amp; Remote Backend</strong></p></li><li><p><strong>State Locking</strong></p></li><li><p><strong>Modules</strong></p></li><li><p><strong>Variables &amp; Outputs</strong></p></li><li><p><strong>count vs for_each</strong></p></li><li><p><strong>Data Sources</strong></p></li><li><p><strong>Lifecycle</strong></p></li><li><p><strong>Import</strong></p></li><li><p><strong>Drift</strong></p></li><li><p><strong>Terraform + Jenkins CI/CD</strong></p></li><li><p><strong>Troubleshooting</strong></p></li><li><p><strong>Security &amp; Secrets</strong></p></li></ol></body></html><!--EndFragment-->
</body>
</html>