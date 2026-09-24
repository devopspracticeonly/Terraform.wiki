<html>
<body>
<!--StartFragment--><html><head></head><body><p>Absolutely. I can structure it exactly like your Docker notes: <strong>Question → Solution → Command/Code → Expected result → troubleshooting</strong>, progressing from <strong>Basic → Intermediate → Advanced → SRE/Production</strong>.</p><p>Below is a clean master version you can use as your <strong>Terraform practice notes</strong>.</p><h1>🏗️ Terraform Hands-on Practice — Questions &amp; Solutions</h1><blockquote><p><strong>Level:</strong> Basic → Intermediate → Advanced<br><strong>Focus:</strong> Terraform CLI, Providers, Resources, Variables, Outputs, State, Backend, Locking, Modules, Data Sources, Meta-Arguments, Functions, Expressions, Lifecycle, Provisioners, Import, Workspaces, Drift, Security, CI/CD &amp; Troubleshooting</p></blockquote><hr><h1>🔹 1. Check Terraform Version</h1><p><strong>Question:</strong> Check the installed Terraform version.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">terraform version</code></pre><p>Also:</p><pre><code class="language-bash">terraform -version</code></pre><hr><h1>🔹 2. Get Terraform Help</h1><p><strong>Question:</strong> Display Terraform CLI help.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">terraform -help</code></pre><p>For a specific command:</p><pre><code class="language-bash">terraform plan -help</code></pre><hr><h1>🔹 3. Create a Terraform Project</h1><p><strong>Question:</strong> Create a basic Terraform project.</p><p><strong>Structure:</strong></p><pre><code class="language-text">terraform-project/
├── provider.tf
├── main.tf
├── variable.tf
└── output.tf</code></pre><p>Terraform automatically loads all <code inline="">.tf</code> files in the directory.</p><hr><h1>🔹 4. Configure AWS Provider</h1><p><strong>Question:</strong> Configure AWS as the Terraform provider.</p><p><strong>Solution:</strong></p><pre><code class="language-hcl">terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~&gt; 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}</code></pre><hr><h1>🔹 5. Initialize Terraform</h1><p><strong>Question:</strong> Initialize a Terraform project.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">terraform init</code></pre><p>This downloads:</p><pre><code class="language-text">Provider plugins
Modules
Backend configuration</code></pre><hr><h1>🔹 6. Format Terraform Code</h1><p><strong>Question:</strong> Format all Terraform files.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">terraform fmt</code></pre><p>Recursive:</p><pre><code class="language-bash">terraform fmt -recursive</code></pre><p>Check without modifying:</p><pre><code class="language-bash">terraform fmt -check</code></pre><hr><h1>🔹 7. Validate Configuration</h1><p><strong>Question:</strong> Check whether Terraform configuration is syntactically valid.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">terraform validate</code></pre><p>Expected:</p><pre><code class="language-text">Success! The configuration is valid.</code></pre><hr><h1>🖥️ Terraform Resources</h1><h1>🔹 8. Create an EC2 Instance</h1><p><strong>Question:</strong> Create a basic EC2 instance.</p><p><strong>Solution:</strong></p><pre><code class="language-hcl">resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxxxxxxxxxxx"
  instance_type = "t3.micro"

  tags = {
    Name = "terraform-web"
  }
}</code></pre><hr><h1>🔹 9. Create an S3 Bucket</h1><p><strong>Question:</strong> Create an S3 bucket.</p><p><strong>Solution:</strong></p><pre><code class="language-hcl">resource "aws_s3_bucket" "demo" {
  bucket = "my-terraform-demo-bucket-2026"
}</code></pre><hr><h1>🔹 10. Create Multiple Resources</h1><p><strong>Question:</strong> Create multiple EC2 instances.</p><p><strong>Solution:</strong></p><pre><code class="language-hcl">resource "aws_instance" "web1" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = "web1"
  }
}

resource "aws_instance" "web2" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = "web2"
  }
}</code></pre><hr><h1>🔹 11. Terraform Plan</h1><p><strong>Question:</strong> Preview infrastructure changes.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">terraform plan</code></pre><p>Save the plan:</p><pre><code class="language-bash">terraform plan -out=tfplan</code></pre><hr><h1>🔹 12. Terraform Apply</h1><p><strong>Question:</strong> Create infrastructure.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">terraform apply</code></pre><p>Apply a previously saved plan:</p><pre><code class="language-bash">terraform apply tfplan</code></pre><hr><h1>🔹 13. Terraform Destroy</h1><p><strong>Question:</strong> Destroy Terraform-managed infrastructure.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">terraform destroy</code></pre><p>Destroy a specific resource:</p><pre><code class="language-bash">terraform destroy -target=aws_instance.web</code></pre><blockquote><p>⚠️ <code inline="">-target</code> should generally be used only for exceptional/recovery situations, not as a normal workflow.</p></blockquote><hr><h1>📦 Terraform Variables</h1><h1>🔹 14. Create a Variable</h1><p><strong>Question:</strong> Create a variable for EC2 instance type.</p><p><strong>Solution:</strong></p><pre><code class="language-hcl">variable "instance_type" {
  type    = string
  default = "t3.micro"
}</code></pre><p>Use:</p><pre><code class="language-hcl">instance_type = var.instance_type</code></pre><hr><h1>🔹 15. Variable Types</h1><p>Terraform supports:</p><pre><code class="language-text">string
number
bool
list
set
map
object
tuple</code></pre><p>Example:</p><pre><code class="language-hcl">variable "instance_count" {
  type = number
}</code></pre><hr><h1>🔹 16. Use <code inline="">terraform.tfvars</code></h1><p><strong>Question:</strong> Provide variable values using a <code inline="">.tfvars</code> file.</p><p><strong><code inline="">terraform.tfvars</code>:</strong></p><pre><code class="language-hcl">instance_type = "t3.micro"
instance_count = 2</code></pre><p>Terraform automatically loads:</p><pre><code class="language-text">terraform.tfvars
*.auto.tfvars</code></pre><hr><h1>🔹 17. Pass Variable from CLI</h1><pre><code class="language-bash">terraform plan -var="instance_type=t3.small"</code></pre><hr><h1>🔹 18. Environment Variables</h1><p>Terraform variables can also be supplied using:</p><pre><code class="language-bash">export TF_VAR_instance_type="t3.micro"</code></pre><p>Windows PowerShell:</p><pre><code class="language-powershell">$env:TF_VAR_instance_type="t3.micro"</code></pre><hr><h1>📤 Terraform Outputs</h1><h1>🔹 19. Create an Output</h1><pre><code class="language-hcl">output "instance_id" {
  value = aws_instance.web.id
}</code></pre><p>Display:</p><pre><code class="language-bash">terraform output</code></pre><p>Specific output:</p><pre><code class="language-bash">terraform output instance_id</code></pre><hr><h1>🔹 20. Sensitive Output</h1><pre><code class="language-hcl">output "password" {
  value     = var.password
  sensitive = true
}</code></pre><blockquote><p>⚠️ <code inline="">sensitive = true</code> hides the value from normal CLI output but does <strong>not</strong> prevent the value from being stored in state when Terraform needs to store it.</p></blockquote><hr><h1>🔄 Terraform State</h1><h1>🔹 21. Check Terraform State</h1><pre><code class="language-bash">terraform state list</code></pre><hr><h1>🔹 22. Show a Resource in State</h1><pre><code class="language-bash">terraform state show aws_instance.web</code></pre><hr><h1>🔹 23. Show Complete State</h1><pre><code class="language-bash">terraform show</code></pre><hr><h1>🔹 24. Remove Resource from State</h1><p><strong>Question:</strong> Remove a resource from Terraform state without deleting the AWS resource.</p><pre><code class="language-bash">terraform state rm aws_instance.web</code></pre><p>The AWS resource remains.</p><hr><h1>🔹 25. Move Resource in State</h1><pre><code class="language-bash">terraform state mv \
  aws_instance.web \
  aws_instance.application</code></pre><p>Useful during refactoring.</p><hr><h1>🔹 26. Refresh State</h1><p>Modern Terraform workflows generally refresh state as part of planning/operations.</p><p>You can explicitly refresh:</p><pre><code class="language-bash">terraform plan -refresh-only</code></pre><p>Apply the refresh if appropriate:</p><pre><code class="language-bash">terraform apply -refresh-only</code></pre><hr><h1>☁️ Remote Backend</h1><h1>🔹 27. Configure S3 Remote Backend</h1><p><strong>Question:</strong> Store Terraform state remotely in S3.</p><pre><code class="language-hcl">terraform {
  backend "s3" {
    bucket = "my-personal-use-s3-bucket"
    key    = "company-terraform-state/terraform.tfstate"
    region = "us-east-1"
    encrypt = true
  }
}</code></pre><p>State location:</p><pre><code class="language-text">s3://my-personal-use-s3-bucket/
└── company-terraform-state/
    └── terraform.tfstate</code></pre><p>Initialize:</p><pre><code class="language-bash">terraform init</code></pre><hr><h1>🔒 28. State Locking</h1><p>For older Terraform versions/environments using DynamoDB locking:</p><pre><code class="language-hcl">terraform {
  backend "s3" {
    bucket         = "my-personal-use-s3-bucket"
    key            = "company-terraform-state/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}</code></pre><p>For Terraform versions supporting S3 native locking:</p><pre><code class="language-hcl">terraform {
  backend "s3" {
    bucket       = "my-personal-use-s3-bucket"
    key          = "company-terraform-state/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}</code></pre><p>Initialize after backend changes:</p><pre><code class="language-bash">terraform init -reconfigure</code></pre><hr><h1>🔹 29. State Migration</h1><p>Start with local state, then configure a remote backend.</p><p>Run:</p><pre><code class="language-bash">terraform init</code></pre><p>Terraform can ask:</p><pre><code class="language-text">Do you want to copy existing state to the new backend?</code></pre><p>This migrates:</p><pre><code class="language-text">Local terraform.tfstate
          ↓
         S3</code></pre><hr><h1>🔹 30. State Lock Error</h1><p>Example:</p><pre><code class="language-text">Error acquiring the state lock</code></pre><p>Check whether another Terraform process is actually running.</p><p>Only after confirming the lock is stale:</p><pre><code class="language-bash">terraform force-unlock &lt;LOCK_ID&gt;</code></pre><blockquote><p>⚠️ Never force-unlock a state that another legitimate Terraform operation is currently using.</p></blockquote><hr><h1>📥 Terraform Import</h1><h1>🔹 31. Import Existing AWS Resource</h1><p>Create an S3 bucket manually in AWS.</p><p>Define it in Terraform:</p><pre><code class="language-hcl">resource "aws_s3_bucket" "existing" {
  bucket = "existing-bucket-name"
}</code></pre><p>Import:</p><pre><code class="language-bash">terraform import \
  aws_s3_bucket.existing \
  existing-bucket-name</code></pre><p>Then:</p><pre><code class="language-bash">terraform plan</code></pre><p>Your goal is to make Terraform configuration match the imported infrastructure.</p><hr><h1>🔎 Data Sources</h1><h1>🔹 32. Find Latest Amazon Linux AMI</h1><pre><code class="language-hcl">data "aws_ami" "amazon_linux" {
  most_recent = true

  owners = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }
}</code></pre><p>Use:</p><pre><code class="language-hcl">ami = data.aws_ami.amazon_linux.id</code></pre><hr><h1>🔹 33. Get Current AWS Region</h1><pre><code class="language-hcl">data "aws_region" "current" {}</code></pre><p>Use:</p><pre><code class="language-hcl">data.aws_region.current.name</code></pre><hr><h1>🔹 34. Get Current AWS Account</h1><pre><code class="language-hcl">data "aws_caller_identity" "current" {}</code></pre><p>Use:</p><pre><code class="language-hcl">data.aws_caller_identity.current.account_id</code></pre><hr><h1>🔁 Meta-Arguments</h1><h1>🔹 35. <code inline="">count</code></h1><p>Create 3 EC2 instances:</p><pre><code class="language-hcl">resource "aws_instance" "web" {
  count = 3

  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = "web-${count.index}"
  }
}</code></pre><p>Resources:</p><pre><code class="language-text">aws_instance.web[0]
aws_instance.web[1]
aws_instance.web[2]</code></pre><hr><h1>🔹 36. <code inline="">for_each</code></h1><pre><code class="language-hcl">variable "servers" {
  default = {
    web = "t3.micro"
    app = "t3.small"
  }
}</code></pre><pre><code class="language-hcl">resource "aws_instance" "server" {
  for_each = var.servers

  ami           = var.ami_id
  instance_type = each.value

  tags = {
    Name = each.key
  }
}</code></pre><p>Resources:</p><pre><code class="language-text">aws_instance.server["web"]
aws_instance.server["app"]</code></pre><hr><h1>🔹 37. <code inline="">count</code> vs <code inline="">for_each</code></h1><h3><code inline="">count</code></h3><p>Best when resources are essentially identical:</p><pre><code class="language-hcl">count = 3</code></pre><h3><code inline="">for_each</code></h3><p>Best when resources have stable unique identities:</p><pre><code class="language-hcl">for_each = {
  web = "t3.micro"
  app = "t3.small"
}</code></pre><hr><h1>🔄 Lifecycle</h1><h1>🔹 38. <code inline="">create_before_destroy</code></h1><pre><code class="language-hcl">lifecycle {
  create_before_destroy = true
}</code></pre><p>Terraform attempts to create the replacement before destroying the old resource where the resource/API semantics allow it.</p><hr><h1>🔹 39. <code inline="">prevent_destroy</code></h1><pre><code class="language-hcl">lifecycle {
  prevent_destroy = true
}</code></pre><p>Protect important resources from accidental destruction.</p><hr><h1>🔹 40. <code inline="">ignore_changes</code></h1><pre><code class="language-hcl">lifecycle {
  ignore_changes = [
    tags
  ]
}</code></pre><p>Useful when an external system intentionally manages a specific attribute.</p><hr><h1>🧩 Terraform Modules</h1><h1>🔹 41. Create Basic EC2 Module</h1><p>Structure:</p><pre><code class="language-text">terraform-project/
│
├── main.tf
├── variable.tf
├── output.tf
├── provider.tf
│
└── modules/
    └── ec2/
        ├── main.tf
        ├── variable.tf
        └── output.tf</code></pre><hr><h1>🔹 42. EC2 Module — <code inline="">modules/ec2/main.tf</code></h1><pre><code class="language-hcl">resource "aws_instance" "this" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name = var.instance_name
  }
}</code></pre><hr><h1>🔹 43. EC2 Module Variables</h1><p><code inline="">modules/ec2/variable.tf</code></p><pre><code class="language-hcl">variable "ami_id" {
  type = string
}

variable "instance_type" {
  type = string
}

variable "instance_name" {
  type = string
}</code></pre><hr><h1>🔹 44. EC2 Module Outputs</h1><p><code inline="">modules/ec2/output.tf</code></p><pre><code class="language-hcl">output "instance_id" {
  value = aws_instance.this.id
}

output "public_ip" {
  value = aws_instance.this.public_ip
}</code></pre><hr><h1>🔹 45. Call the Module</h1><p>Root <code inline="">main.tf</code>:</p><pre><code class="language-hcl">module "web_server" {
  source = "./modules/ec2"

  ami_id        = var.ami_id
  instance_type = var.instance_type
  instance_name = "web-server"
}</code></pre><p>Access output:</p><pre><code class="language-hcl">module.web_server.instance_id</code></pre><hr><h1>🔹 46. Use the Same Module Multiple Times</h1><pre><code class="language-hcl">module "web_server" {
  source = "./modules/ec2"

  ami_id        = var.ami_id
  instance_type = "t3.micro"
  instance_name = "web-server"
}

module "app_server" {
  source = "./modules/ec2"

  ami_id        = var.ami_id
  instance_type = "t3.small"
  instance_name = "app-server"
}</code></pre><hr><h1>🧠 Expressions &amp; Functions</h1><h1>🔹 47. Conditional Expression</h1><pre><code class="language-hcl">instance_type = var.environment == "prod"
  ? "t3.medium"
  : "t3.micro"</code></pre><hr><h1>🔹 48. <code inline="">length()</code></h1><pre><code class="language-hcl">length(var.subnets)</code></pre><hr><h1>🔹 49. <code inline="">lookup()</code></h1><pre><code class="language-hcl">lookup(var.instance_types, var.environment, "t3.micro")</code></pre><hr><h1>🔹 50. <code inline="">join()</code></h1><pre><code class="language-hcl">join("-", ["web", var.environment])</code></pre><p>Result:</p><pre><code class="language-text">web-prod</code></pre><hr><h1>🔹 51. <code inline="">concat()</code></h1><pre><code class="language-hcl">concat(var.public_subnets, var.private_subnets)</code></pre><hr><h1>🔹 52. <code inline="">toset()</code></h1><pre><code class="language-hcl">toset(["web", "app", "db"])</code></pre><p>Useful with <code inline="">for_each</code>.</p><hr><h1>🔹 53. <code inline="">merge()</code></h1><pre><code class="language-hcl">locals {
  common_tags = merge(
    var.tags,
    {
      ManagedBy = "Terraform"
    }
  )
}</code></pre><hr><h1>📌 Locals</h1><h1>🔹 54. Create Local Values</h1><pre><code class="language-hcl">locals {
  project_name = "myapp"

  common_tags = {
    Project   = local.project_name
    ManagedBy = "Terraform"
  }
}</code></pre><p>Use:</p><pre><code class="language-hcl">tags = local.common_tags</code></pre><hr><h1>🔐 Security</h1><h1>🔹 55. Don't Hardcode Secrets</h1><p>❌ Avoid:</p><pre><code class="language-hcl">password = "MyPassword123"</code></pre><p>Instead practice:</p><pre><code class="language-text">Terraform
   ↓
AWS Secrets Manager
   ↓
Application</code></pre><p>Also understand that Terraform state can contain sensitive values.</p><hr><h1>🔹 56. Sensitive Variable</h1><pre><code class="language-hcl">variable "db_password" {
  type      = string
  sensitive = true
}</code></pre><hr><h1>🔹 57. Use <code inline="">.gitignore</code></h1><p>Create:</p><pre><code class="language-text">.gitignore</code></pre><pre><code class="language-text">.terraform/
*.tfstate
*.tfstate.*
*.tfplan
crash.log
*.tfvars</code></pre><p>If a <code inline="">.tfvars</code> file contains secrets, <strong>do not commit it</strong>.</p><hr><h1>🧪 Validation &amp; Testing</h1><h1>🔹 58. Variable Validation</h1><pre><code class="language-hcl">variable "environment" {
  type = string

  validation {
    condition = contains(
      ["dev", "staging", "prod"],
      var.environment
    )

    error_message = "Use dev, staging or prod."
  }
}</code></pre><hr><h1>🔹 59. Terraform Test</h1><p>For supported Terraform versions, practice native tests using:</p><pre><code class="language-text">*.tftest.hcl</code></pre><p>Run:</p><pre><code class="language-bash">terraform test</code></pre><p>Use this to test module/resource behavior without treating <code inline="">terraform apply</code> as your only validation mechanism.</p><hr><h1>🌎 Environments</h1><h1>🔹 60. Dev/Staging/Prod Structure</h1><pre><code class="language-text">terraform/
│
├── modules/
│   ├── vpc/
│   ├── ec2/
│   └── security-group/
│
└── environments/
    ├── dev/
    ├── staging/
    └── prod/</code></pre><p>Each environment should have its own state.</p><p>Example:</p><pre><code class="language-text">dev
 ↓
S3/dev/terraform.tfstate

prod
 ↓
S3/prod/terraform.tfstate</code></pre><hr><h1>🔹 61. Terraform Workspace</h1><p>Create:</p><pre><code class="language-bash">terraform workspace new dev
terraform workspace new staging
terraform workspace new prod</code></pre><p>List:</p><pre><code class="language-bash">terraform workspace list</code></pre><p>Switch:</p><pre><code class="language-bash">terraform workspace select dev</code></pre><p>Check current:</p><pre><code class="language-bash">terraform workspace show</code></pre><hr><h1>🐛 Troubleshooting</h1><h1>🔹 62. Resource Already Exists</h1><p>Error:</p><pre><code class="language-text">already exists</code></pre><p>Possible solution:</p><pre><code class="language-bash">terraform import ...</code></pre><hr><h1>🔹 63. State Lock Error</h1><pre><code class="language-text">Error acquiring the state lock</code></pre><p>Check:</p><pre><code class="language-bash">terraform plan</code></pre><p>Verify whether another Terraform operation is running.</p><p>If genuinely stale:</p><pre><code class="language-bash">terraform force-unlock &lt;LOCK_ID&gt;</code></pre><hr><h1>🔹 64. Provider Error</h1><p>Run:</p><pre><code class="language-bash">terraform providers</code></pre><p>Then:</p><pre><code class="language-bash">terraform init -upgrade</code></pre><p>Check provider constraints in:</p><pre><code class="language-text">terraform {
  required_providers {}
}</code></pre><hr><h1>🔹 65. State Does Not Match AWS</h1><p>Practice <strong>drift detection</strong>.</p><p>Manually modify infrastructure in AWS.</p><p>Then:</p><pre><code class="language-bash">terraform plan</code></pre><p>Terraform compares:</p><pre><code class="language-text">Configuration
      ↓
State
      ↓
Actual infrastructure</code></pre><hr><h1>🔹 66. Debug Terraform</h1><p>Linux/macOS:</p><pre><code class="language-bash">export TF_LOG=DEBUG
terraform plan</code></pre><p>Windows PowerShell:</p><pre><code class="language-powershell">$env:TF_LOG="DEBUG"
terraform plan</code></pre><p>Disable:</p><pre><code class="language-bash">unset TF_LOG</code></pre><hr><h1>🔹 67. Inspect Providers</h1><pre><code class="language-bash">terraform providers</code></pre><p>Useful for understanding which modules depend on which providers.</p><hr><h1>🔹 68. Dependency Graph</h1><pre><code class="language-bash">terraform graph</code></pre><p>You can pipe it to Graphviz if installed:</p><pre><code class="language-bash">terraform graph | dot -Tpng &gt; graph.png</code></pre><hr><h1>🔹 69. Terraform Console</h1><p>Start:</p><pre><code class="language-bash">terraform console</code></pre><p>Practice:</p><pre><code class="language-text">&gt; 2 + 3
&gt; length(["web", "app"])
&gt; upper("terraform")
&gt; var.environment</code></pre><p>Exit:</p><pre><code class="language-text">exit</code></pre><hr><h1>🏗️ Provisioners</h1><h1>🔹 70. <code inline="">local-exec</code></h1><pre><code class="language-hcl">provisioner "local-exec" {
  command = "echo EC2 created"
}</code></pre><hr><h1>🔹 71. <code inline="">remote-exec</code></h1><p>Practice executing commands remotely through SSH.</p><pre><code class="language-hcl">provisioner "remote-exec" {
  inline = [
    "sudo yum update -y",
    "sudo systemctl start nginx"
  ]
}</code></pre><blockquote><p>⚠️ Provisioners are generally a last resort. Prefer cloud-init/user data, configuration management, or other purpose-built mechanisms where possible.</p></blockquote><hr><h1>🔗 Dependencies</h1><h1>🔹 72. Implicit Dependency</h1><pre><code class="language-hcl">resource "aws_instance" "web" {
  subnet_id = aws_subnet.public.id
}</code></pre><p>Terraform automatically understands:</p><pre><code class="language-text">Subnet
 ↓
EC2</code></pre><hr><h1>🔹 73. Explicit Dependency</h1><pre><code class="language-hcl">resource "aws_instance" "web" {

  depends_on = [
    aws_iam_role_policy.example
  ]
}</code></pre><p>Use <code inline="">depends_on</code> when Terraform cannot infer a required dependency from resource references.</p><hr><h1>🔄 Advanced State Operations</h1><h1>🔹 74. Rename a Resource Safely</h1><p>Instead of destroying/recreating:</p><pre><code class="language-bash">terraform state mv \
  aws_instance.web \
  aws_instance.application</code></pre><hr><h1>🔹 75. List State Resources</h1><pre><code class="language-bash">terraform state list</code></pre><p>Filter:</p><pre><code class="language-bash">terraform state list | grep aws_instance</code></pre><hr><h1>🔹 76. Pull Remote State</h1><pre><code class="language-bash">terraform state pull</code></pre><p>This retrieves the current state representation from the configured backend.</p><hr><h1>🔹 77. Push State</h1><pre><code class="language-bash">terraform state push terraform.tfstate</code></pre><blockquote><p>⚠️ Extremely dangerous in a shared environment. Practice only in a disposable lab.</p></blockquote><hr><h1>🚀 Terraform + Jenkins CI/CD</h1><h1>🔹 78. Basic Terraform Pipeline</h1><p>Practice this flow:</p><pre><code class="language-text">GitHub
   ↓
Jenkins
   ↓
Checkout
   ↓
terraform fmt
   ↓
terraform init
   ↓
terraform validate
   ↓
terraform plan
   ↓
Manual Approval
   ↓
terraform apply</code></pre><hr><h1>🔹 79. Jenkins Terraform Commands</h1><pre><code class="language-bash">terraform init
terraform fmt -check
terraform validate
terraform plan -out=tfplan
terraform apply tfplan</code></pre><hr><h1>🔹 80. Production-Style Pipeline</h1><p>Practice:</p><pre><code class="language-text">Pull Request
     ↓
Terraform fmt
     ↓
Terraform validate
     ↓
Security Scan
     ↓
Terraform plan
     ↓
Plan artifact
     ↓
Code Review
     ↓
Merge
     ↓
Manual Approval
     ↓
Terraform Apply</code></pre><hr><h1>🔥 Real-World Terraform Scenarios</h1><h2>🔹 81. Terraform Drift</h2><p><strong>Scenario:</strong></p><p>Terraform created an EC2 instance.</p><p>Someone changes its configuration manually in AWS.</p><p><strong>Task:</strong></p><pre><code class="language-bash">terraform plan</code></pre><p>Determine:</p><pre><code class="language-text">What changed?
Who changed it?
What does Terraform want to do?</code></pre><hr><h2>🔹 82. Broken State</h2><p><strong>Scenario:</strong></p><p>Terraform state says:</p><pre><code class="language-text">aws_instance.web</code></pre><p>but the EC2 instance was manually deleted.</p><p>Run:</p><pre><code class="language-bash">terraform plan</code></pre><p>Understand why Terraform proposes recreation.</p><hr><h2>🔹 83. State Lock Incident</h2><p><strong>Scenario:</strong></p><p>Jenkins pipeline is running.</p><p>Another engineer runs:</p><pre><code class="language-bash">terraform apply</code></pre><p>Expected:</p><pre><code class="language-text">State lock
     ↓
Second operation blocked</code></pre><p>Understand why state locking prevents concurrent modifications.</p><hr><h2>🔹 84. Failed Apply</h2><p><strong>Scenario:</strong></p><p>Terraform creates:</p><pre><code class="language-text">VPC
Subnet
Security Group
EC2</code></pre><p>EC2 creation fails.</p><p>Investigate:</p><pre><code class="language-bash">terraform plan
terraform state list
terraform state show &lt;resource&gt;</code></pre><p>Determine what was successfully created and what remains to be reconciled.</p><hr><h2>🔹 85. Module Refactoring</h2><p>Start with:</p><pre><code class="language-text">main.tf</code></pre><p>containing:</p><pre><code class="language-hcl">resource "aws_instance" "web" {}</code></pre><p>Move it into:</p><pre><code class="language-text">modules/ec2/</code></pre><p>Then practice moving the existing state:</p><pre><code class="language-bash">terraform state mv ...</code></pre><p>Your goal:</p><pre><code class="language-text">Before:

root → aws_instance.web

After:

root → module.ec2 → aws_instance.this</code></pre><p>without unnecessarily recreating the EC2.</p><hr><h1>🏆 Final Terraform Capstone</h1><p>Build this complete environment:</p><pre><code class="language-text">                         GitHub
                            |
                            ↓
                         Jenkins
                            |
                 +----------+----------+
                 |                     |
              Validate                Plan
                                       |
                                   Approval
                                       |
                                      Apply
                                       |
                                       ↓
                                AWS Environment
                                       |
                    +------------------+----------------+
                    |                  |                |
                   VPC               IAM              S3
                    |
          +---------+---------+
          |                   |
      Public Subnet       Private Subnet
          |                   |
         ALB              Application
                              |
                             EC2</code></pre><h3>Requirements</h3><pre><code class="language-text">☑ AWS Provider
☑ Variables
☑ Outputs
☑ Locals
☑ Data Sources
☑ VPC
☑ Public/Private Subnets
☑ Route Tables
☑ Internet Gateway
☑ NAT Gateway
☑ Security Groups
☑ IAM Role
☑ EC2
☑ S3
☑ Terraform Modules
☑ for_each
☑ count
☑ Dynamic Blocks
☑ Lifecycle
☑ Remote Backend
☑ State Locking
☑ State Versioning
☑ Import
☑ State Migration
☑ State Recovery
☑ Drift Detection
☑ Workspace/Environment Isolation
☑ Terraform Validation
☑ Terraform Test
☑ Jenkins CI/CD
☑ Plan Artifact
☑ Manual Approval
☑ Troubleshooting</code></pre><h1>🎯 Quick Terraform Interview Revision</h1>
Task | Command / Concept
-- | --
Initialize | terraform init
Reconfigure backend | terraform init -reconfigure
Upgrade providers | terraform init -upgrade
Format | terraform fmt
Validate | terraform validate
Preview | terraform plan
Save plan | terraform plan -out=tfplan
Apply | terraform apply
Destroy | terraform destroy
State list | terraform state list
State details | terraform state show
State remove | terraform state rm
State move | terraform state mv
Import | terraform import
Refresh-only | terraform plan -refresh-only
Providers | terraform providers
Graph | terraform graph
Console | terraform console
Output | terraform output
Workspace | terraform workspace
Lock recovery | terraform force-unlock
Debug | TF_LOG=DEBUG
Test | terraform test
Remote state | Backend
State locking | S3 lockfile / DynamoDB legacy
Reusable infrastructure | Modules
Existing AWS resource | Import
Detect manual changes | Drift detection
Multiple resources | count / for_each
Resource replacement behavior | lifecycle

<h2>🧠 Terraform Mental Model</h2><pre><code class="language-text">                 TERRAFORM
                     |
        +------------+------------+
        |            |            |
   Configuration   Provider      Backend
        |            |            |
      .tf files      AWS          S3
        |                         |
        ↓                         ↓
     Resources                  State
        |                         |
        +------------+------------+
                     |
                  Plan
                     ↓
                  Apply
                     ↓
               AWS Infrastructure</code></pre><p>And the <strong>5 concepts I'd memorize first for your SRE interviews</strong> are:</p><pre><code class="language-text">1. Configuration → What I WANT
2. State         → What Terraform KNOWS
3. Plan          → What Terraform WILL CHANGE
4. Provider      → HOW Terraform talks to AWS
5. Backend       → WHERE Terraform state is stored</code></pre><p>This gives you a progression from <strong>basic Docker-style command practice → real Terraform infrastructure → production/SRE troubleshooting → Jenkins automation</strong>.</p></body></html><!--EndFragment-->
</body>
</html>