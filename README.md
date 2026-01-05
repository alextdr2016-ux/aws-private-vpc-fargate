# AWS Private VPC with EC2 GPU & ECS Fargate

Secure, isolated AWS infrastructure with zero outbound internet access.

## Architecture

- **VPC:** 10.0.0.0/16 (Private only, no IGW)
- **AZs:** 2 (us-east-1a, us-east-1b)
- **Subnets:** 4 private subnets (2 per AZ)
- **Compute:** EC2 g4dn.xlarge (GPU instances)
- **Containers:** ECS Fargate services
- **Load Balancing:** Internal ALB/NLB
- **Endpoints:** VPC Endpoints for S3, ECR, CloudWatch, KMS, STS, Secrets Manager, ECS
- **Security:** IAM least privilege, SecurityGroups
- **Monitoring:** CloudWatch logs

## Directory Structure

```
terraform/
├── main.tf              # Main VPC + resources
├── variables.tf         # Input variables
├── outputs.tf          # Outputs
├── terraform.tfvars    # Dev values
├── dev/
│   └── terraform.tfvars
├── prod/
│   └── terraform.tfvars
└── modules/
    ├── vpc/
    ├── compute/
    ├── networking/
    └── security/
```

## Prerequisites

- AWS Account
- Terraform >= 1.0
- AWS CLI configured

## Deploy

```bash
cd terraform
terraform init
terraform plan
terraform apply
```

## Cleanup

```bash
terraform destroy
```
