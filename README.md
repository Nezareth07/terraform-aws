# Terraform AWS — Week 2

Basic AWS infrastructure provisioned with Terraform.

## Architecture
- VPC with public subnet
- Internet Gateway + Route Table
- Security Group (SSH + HTTP)
- EC2 t3.micro with Nginx

## Usage
```bash
terraform init
terraform plan
terraform apply
terraform destroy
```

## Resources created
- 1 VPC
- 1 Public Subnet
- 1 Internet Gateway
- 1 Route Table
- 1 Security Group
- 1 EC2 Instance (t3.micro)
- 1 Key Pair
