# cob_cicd

**A website stack on AWS, deployed entirely through a Terraform CI/CD pipeline.**

This repo is the *consumer* of [CloudKit](https://github.com/Human-Gechi/cob_task), a library of reusable Terraform modules built for Beejan Technologies. It pulls those modules through Git source references and uses them to deploy a small web stack: a VPC, a versioned S3 assets bucket, and an EC2 web tier serving a static site. Nothing is deployed by hand. Every change goes through a pull request, a plan, and a gated apply.

**Live site:** http://13.62.223.91/

---

## Contents

- [How it works](#how-it-works)
- [Architecture](#architecture)
- [What gets deployed](#what-gets-deployed)
- [CI/CD pipeline](#cicd-pipeline)
- [Repository layout](#repository-layout)
- [Configuration](#configuration)
- [Running it](#running-it)
- [Security notes](#security-notes)
- [Author](#author)

---

## How it works

1. The infrastructure is defined in plain Terraform in this repo (`main.tf` and friends).
2. Instead of writing resources directly, `main.tf` calls the shared modules in `cob_task` (`networking`, `storage`, `compute/ec2`, `iam`, `database`) via Git source references, so naming, tagging and input validation come from the module library, not from copy-pasted code.
3. GitHub Actions runs a plan on every pull request. When the change is merged, the reviewed plan is applied. AWS access uses OIDC, so no long-lived AWS keys are stored in GitHub.
4. Terraform state is kept remotely in S3, so the pipeline and any local run share one source of truth.

## Architecture

```
 Pull request ──▶ GitHub Actions ──▶ terraform plan   (shown for review)
      │
   merge to main
      │
      ▼
 GitHub Actions ──▶ OIDC ──▶ AWS ──▶ terraform apply  (reviewed plan only)
                                          │
        ┌─────────────────────────────────┘
        ▼
 ┌──────────────────────── VPC (2 AZs) ────────────────────────┐
 │  public subnets            private subnets                  │
 │  ┌────────────┐            ┌──────────────────────┐         │
 │  │ EC2 web    │──────────▶ │ RDS (optional)       │         │
 │  │ tier       │  only the  │ reachable only from  │         │
 │  └─────┬──────┘  web SG    │ the web security grp │         │
 │        │                   └──────────────────────┘         │
 └────────┼────────────────────────────────────────────────────┘
          │ read-only (ListBucket, GetObject)
          ▼
   S3 assets bucket (versioned, old versions expire after 30 days)
```

## What gets deployed

| Component | Module (from `cob_task`) | Notes |
| --- | --- | --- |
| VPC and subnets | `modules/networking` | 2 availability zones, public and private subnets, NAT gateway disabled |
| Assets bucket | `modules/storage` | Named `site-assets`, versioning on, non-current versions expire after 30 days |
| Web tier | `modules/compute/ec2` | EC2 in the public subnets; instance type and count are variables |
| Team access | `modules/iam` | Team-scoped roles; the Engineering team gets write access to the assets bucket |
| Database (optional) | `modules/database` | Created only when `enable_database = true`; sits in private subnets and accepts traffic only from the web security group |

Extra pieces defined in this repo:

- The EC2 instances are bootstrapped with a `user_data` template that embeds `frontend/index.html`, so the site is served as soon as the instance boots.
- The web instance role has a read-only policy on the assets bucket (`s3:ListBucket` on the bucket, `s3:GetObject` on its objects, as two separate statements).
- A scoped runtime permissions policy limits actions to the project's own resources, using the `beejan-mainwebsite-<environment>-*` naming pattern, the `eu-north-1` region, and a `PassRole` condition restricted to EC2.

## CI/CD pipeline

Workflows live in `.github/workflows/`.

| Event | What runs |
| --- | --- |
| Pull request | Terraform init, validate and plan; the plan is available for review before anything changes |
| Merge to `main` | Terraform apply of the reviewed plan, gated behind the merge |

Authentication to AWS uses GitHub's OIDC provider with an IAM role, so there are no static credentials in repository secrets.

## Repository layout

```
.
├── .github/workflows/   # CI/CD pipeline definitions
├── backend/             # Backend/bootstrap resources
├── env/                 # Per-environment variable files
├── frontend/            # index.html and the user_data template
├── main.tf              # Module calls and project-level IAM
├── backend.tf           # S3 remote state configuration
├── providers.tf         # AWS provider and region
├── variables.tf         # Input variables
├── outputs.tf           # Outputs
└── versions.tf          # Terraform and provider version constraints
```

## Configuration

Main inputs (see `variables.tf` for defaults):

| Variable | Purpose |
| --- | --- |
| `organisation`, `project`, `environment`, `team` | Passed to every module for consistent naming and tagging |
| `extra_tags` | Additional tags applied to all resources |
| `vpc_cidr` | CIDR block for the VPC |
| `instance_type`, `instance_count` | Size and number of web servers |
| `enable_database` | Set to `true` to create the optional database |
| `state_bucket` | S3 bucket that holds the Terraform state |

State is stored under `cob-mainwebsite/<environment>/` in the state bucket.

## Running it

Day to day you don't need to run anything: open a pull request, review the plan, and merge. To run it locally:

**Prerequisites:** Terraform, AWS credentials with access to the target account, and the state bucket already created.

```bash
terraform init
terraform validate
terraform fmt -check
terraform plan  -var-file=env/<environment>.tfvars
terraform apply -var-file=env/<environment>.tfvars
```

Adjust the variable file name to match what is in `env/`.

## Security notes

- AWS access from CI uses OIDC; no access keys are stored in GitHub.
- IAM statements are scoped to project-prefixed resources and to the `eu-north-1` region where possible.
- `iam:PassRole` is limited to EC2, and policy attachment is limited to an approved list.
- The database, when enabled, is in private subnets and is only reachable from the web tier.
- The site is currently served over plain HTTP from an instance IP. A load balancer or CloudFront distribution with an ACM certificate would be the next step for HTTPS.

## Related

- [`cob_task`](https://github.com/Human-Gechi/cob_task): the Terraform module library (CloudKit) this repo consumes.

## Author

Built by **Human-Gechi** ([GitHub](https://github.com/Human-Gechi)).
