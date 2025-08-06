# Provisioning a Secure and Scalable AWS Architecture using Terraform, Bash, and AWS Free Tier resources. 

## Introduction

This project includes:
VPC with public and private subnets
Internet Gateway and NAT Gateway
Autoscaling Group with EC2 instances (Ubuntu, free-tier t2.micro)
S3 Bucket with versioning and backup support
Automated Nginx setup with a Bash script

### 1. Creating Terraform configuration files
**Note** create directory and change to that directory.
``` mkdir name of directory
    cd name of directory
```

a. Create **provider.tf** file and the following below: 

```
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "us-east-1"
  region = "us-east-1"
}

```
**Purpose: Sets the AWS provider and region (us-east-1 to stay within Free Tier)**




b. Create **main.tf** file and the following below: 

```
# Create VPC
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

# Create Internet Gateway
resource "aws_internet_gateway" "gw" {
  vpc_id = aws_vpc.main.id
}

# Create Public Subnet
resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  map_public_ip_on_launch = true
  availability_zone       = "us-east-1a"
}

# Create Route Table
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.gw.id
  }
}

# Associate Route Table
resource "aws_route_table_association" "a" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}

# Security Group
resource "aws_security_group" "web_sg" {
  name        = "web-sg"
  description = "Allow HTTP"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# Launch EC2 Instance
resource "aws_instance" "web" {
  ami                         = var.ami_id
  instance_type               = var.instance_type
  subnet_id                   = aws_subnet.public.id
  vpc_security_group_ids      = [aws_security_group.web_sg.id]
  associate_public_ip_address = true
  user_data                   = file("user-data.sh")
  tags = {
    Name = "${var.project_name}-web"
  }
}

resource "aws_s3_bucket" "backup" {
  provider = aws.us-east-1
  bucket   = var.bucket_name
  tags = {
    Name = "BackupBucket"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "backup" {
  bucket = aws_s3_bucket.backup.bucket

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_bucket_versioning" "backup" {
  bucket = aws_s3_bucket.backup.id
  versioning_configuration {
    status = "Enabled"
  }
}
```
**Purpose:**
VPC/Subnet/Gateway: Networking for EC2
Security Group: Limits access (port 80 only)
EC2 Instance: Boots up with Nginx via user-data


<img width="675" height="709" alt="Image" src="https://github.com/user-attachments/assets/a1b510da-c061-46be-995e-98861f54156c" />


c. Create and configure variables.tf file
```
variable "project_name" {
  default = "aws-bootstrap"
}

variable "instance_type" {
  default = "t2.micro"
}

variable "ami_id" {
  default = "ami-0c7217cdde317cfec" # Ubuntu 22.04 LTS us-east-1
}

variable "bucket_name" {
  type        = string
  description = "The name of the S3 bucket"
  default     = "gambola-bucket"
}
```
**Purpose: Makes your code reusable and modular (prevents hardcoding values).**

<img width="684" height="462" alt="Image" src="https://github.com/user-attachments/assets/70155a29-11a4-4de2-ba40-86aaec14681e" /><img width="675" height="297" alt="Image" src="https://github.com/user-attachments/assets/324a64c1-8f09-49b0-9a0b-866e241c01af" />

d. Create and Configure Outputs.tf file
```
output "instance_public_ip" {
  value = aws_instance.web.public_ip
}
```
**Purpose: Displays public IP after terraform apply for easy access.**

<img width="679" height="251" alt="Image" src="https://github.com/user-attachments/assets/afe85344-1fcd-48f9-a460-bfaecbcd4a12" />


e. Create and Configure user-data.sh file
```
sudo apt update -y
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
echo "<h1>Welcome to Terraform provisioned server</h1>" | sudo tee /var/www/html/index.html
```

**Purpose: Bootstraps each EC2 instance with Nginx and a welcome message.**

<img width="667" height="275" alt="Image" src="https://github.com/user-attachments/assets/2aaa7b50-2943-41d6-b8a0-149d6c0e9052" />


---

### 2. Initialize Terraform
Run

```
terraform init
```



---

### 3. Validate & Plan

Run

```
terraform validate
```

<img width="470" height="64" alt="Image" src="https://github.com/user-attachments/assets/1f314583-cb00-478e-b903-be16f46c045c" />


Run

```
terraform plan
```

<img width="677" height="721" alt="Image" src="https://github.com/user-attachments/assets/29ee089d-a764-4052-9864-b3dc62fff5c1" />


---

### 4. Deploy Resources


```
terraform apply
```
Type and enter **yes** when prompted.


<img width="686" height="656" alt="Image" src="https://github.com/user-attachments/assets/d4462f57-160b-4302-9488-d38c620466c1" />

---

### 5. Visit the Public IP
Terraform will print something like:

Outputs:
public_ip = "IP address"

**Test It**
After running terraform apply, copy the output public IP and open it in your browser. You should see the Nginx welcome page.

<img width="706" height="310" alt="Image" src="https://github.com/user-attachments/assets/736c9e29-5201-44da-941f-3e48d9fb5e66" />


---

###. 6. Confirm resources provisioned on terraform

Run

```
terraform state list
```
and
```
terraform show
```

<img width="472" height="299" alt="Image" src="https://github.com/user-attachments/assets/9b316d1b-db75-4e3c-ab96-a0d20a953026" />


---

### 7. Cleanup (Avoid Charges)
a. To destroy all provisioned infrastructure:


Run
```
terraform destroy
```

<img width="682" height="631" alt="Image" src="https://github.com/user-attachments/assets/257b628b-1e01-4eec-a362-faa991f3b810" />

b. Run the following to confirm
bash
```
terraform state list
```
and
```
terraform show
```




---

###. 6. Confirm resources provisioned and destroyed from the Console

![Image](https://github.com/user-attachments/assets/098ad6bc-a5b5-4ea3-9f4e-f40423c610bf)


![Image](https://github.com/user-attachments/assets/31779a83-76df-4933-8ff2-fe3eb58cc867)


![Image](https://github.com/user-attachments/assets/d247d213-a4a3-4cec-a97a-3cfaaa6a173e)
