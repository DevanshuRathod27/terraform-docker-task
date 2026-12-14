# Task 3: Infrastructure as Code (IaC) with Terraform

Provisioned and destroyed a local Nginx Docker container using Terraform and the Docker provider.

## Files
- `main.tf` - Terraform configuration for pulling `nginx:latest` and running a container on port `8080`.
- `execution.log` - Outputs from `terraform init`, `plan`, `apply`, `docker ps`, `terraform state`, and `destroy`.

