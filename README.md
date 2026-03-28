# AWS Infrastructure Provisioning with Terraform & GitHub Actions

Automated AWS infrastructure provisioning using Terraform with CI/CD via GitHub Actions.

## Architecture

```
GitHub PR → terraform plan (review) → Merge to main → terraform apply (deploy)
```

## What Gets Provisioned

- **EC2 Instance** — Amazon Linux with Apache web server
- **S3 Bucket** — with versioning enabled
- **IAM Role** — for EC2 with least-privilege access
- **Security Group** — allows SSH (22) and HTTP (80) only

## Tech Stack

- **IaC:** Terraform
- **Cloud:** AWS (EC2, S3, IAM, VPC, Security Groups)
- **CI/CD:** GitHub Actions
- **Region:** ap-south-1 (Mumbai)

## Project Structure

```
├── main.tf                         # EC2, S3, IAM, Security Group resources
├── variables.tf                    # Input variables
├── outputs.tf                      # Output values (IP, bucket name, SG ID)
├── provider.tf                     # AWS provider + S3 backend config
├── .github/
│   └── workflows/
│       └── terraform.yml           # GitHub Actions workflow
├── .gitignore
└── README.md
```

## GitHub Actions Workflow

| Trigger | Action |
|---------|--------|
| Pull Request to `main` | Runs `terraform plan` (preview changes) |
| Push/Merge to `main` | Runs `terraform apply` (deploy changes) |

## Setup

### 1. Create S3 Bucket for State
```bash
aws s3 mb s3://priyanka-terraform-state --region ap-south-1
```

### 2. Add GitHub Secrets
Go to repo → Settings → Secrets → Actions, and add:
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

### 3. Push Code & Create PR
```bash
git checkout -b feature/add-ec2
# make changes
git push origin feature/add-ec2
# create PR → terraform plan runs automatically
# merge PR → terraform apply runs automatically
```

## Key Concepts

- **Remote state** — stored in S3 (not local)
- **GitHub Secrets** — IAM credentials stored securely
- **Least-privilege IAM** — only required permissions
- **Plan on PR** — review infra changes before applying
- **Auto-apply on merge** — deploy only approved changes
