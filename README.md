# terraform-docker-starter

A small infrastructure-as-code starter: Terraform manages a Docker container running nginx.

## What it's for

Learning the Terraform workflow (init, plan, apply, destroy) locally, with no cloud account or cost. Swap the Docker provider for a cloud provider later and the same workflow applies.

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install)
- [Docker](https://docs.docker.com/get-docker/) running locally

## Usage

```bash
terraform init
terraform plan
terraform apply
```

Then open http://localhost:8080 to see nginx.

Clean up:

```bash
terraform destroy
```

## Files

- `main.tf`: the Docker provider, an nginx image and a container
