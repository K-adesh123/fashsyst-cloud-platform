# FASHSYST Cloud Platform
An early-stage open-source DevOps reference for deploying and operating a containerized business enquiry API on AWS using Docker, Terraform, and GitHub Actions. Maintained by FASHSYST as a practical learning and reproducibility project.

[Reuse guide](docs/reuse.md) · [Architecture](docs/architecture.md) · [Contribution guide](CONTRIBUTING.md) · [Roadmap](ROADMAP.md) · [MIT License](LICENSE)

## Who this is for

Independent developers, DevOps learners, and small teams — including builders in African and other resource-constrained markets — who want a reproducible path from a local API to a tested cloud environment. The project is intended to bridge introductory tutorials and real deployment practices with documented evidence, operational checks, and cost-aware teardown. This is an intended audience, not a claim of current external adoption.

Start with the local Docker example; no AWS account is required for that workflow. Before using the infrastructure in a different AWS account, follow the [safe adaptation guide](docs/reuse.md). The historical Terraform configuration is currently account-specific rather than a portable module.

## Business purpose

The intended application will receive business enquiries, store them, and track their processing status.

The current application implements a health endpoint. Enquiry processing and database integration are planned.

## Current status

- FastAPI implements `GET /health` with an automated test.
- Docker packages the application and runs it as a non-root user.
- GitHub Actions tests the API, builds the image, and verifies container health.
- Terraform CI checks development infrastructure formatting and validity.
- Terraform provisions a VPC, two public subnets, and internet routing.
- Amazon ECR stores the application image with immutable tags.
- Amazon ECS Fargate runs the API with a container health check.
- An execution role grants access for image downloads and log delivery.
- CloudWatch collects container logs with seven-day retention.
- Inbound API access is restricted to a specified public IPv4 address.
- Development Terraform state uses S3 with versioning, encryption, and native state locking.
- AWS deployment was verified: task `RUNNING`, health `HEALTHY`, and `/health` returned `{"status":"ok"}`.
- On 19 November 2026, the AWS lab was torn down: 18 development resources and 4 bootstrap resources destroyed. The deployment is no longer live.
- The state bucket's absence was checked, and Ohio inventory checks returned no EC2 instances in pending/running/stopping/stopped states, EBS volumes, or Elastic IPs.

See [deployment and teardown evidence](docs/evidence/README.md) and the [architecture diagram](docs/architecture.md).

AWS image publishing and Terraform deployment are currently performed manually. CI does not deploy to AWS.

## Architecture

- **Region:** `us-east-2`
- **Network:** VPC with two public subnets in separate Availability Zones.
- **Registry:** Amazon ECR.
- **Runtime:** One ECS Fargate task when enabled.
- **Application:** FastAPI listening on port `8000`.
- **Access:** Direct task public IP, with inbound access restricted to an allowed `/32` address.
- **Outbound traffic:** HTTPS for image downloads and log delivery.
- **Logs:** Amazon CloudWatch Logs.
- **Infrastructure state:** S3 backend with native locking.

This development setup has no load balancer, custom domain, HTTPS endpoint, or database yet. The task public IP can change when the task is replaced.

## Repository structure

- `app/` — Application code.
- `tests/` — Automated tests.
- `.github/workflows/` — API and Terraform CI workflows.
- `infrastructure/bootstrap/` — Terraform state bucket configuration.
- `infrastructure/environments/dev/` — Development AWS infrastructure.
- `docs/` — Troubleshooting notes and project documentation.

## Run locally with Docker

Clone the repository and run commands from its root. Use a machine with Docker installed.

```bash
git clone https://github.com/K-adesh123/fashsyst-cloud-platform.git
cd fashsyst-cloud-platform
```

Build the image:

```bash
docker build -t fashsyst-api:0.1 .
```

Start the container:

```bash
docker run -d --name fashsyst-api \
  -p 127.0.0.1:8000:8000 fashsyst-api:0.1
```

Check the endpoint:

```bash
curl -i http://127.0.0.1:8000/health
```

Expected: HTTP `200` with `{"status":"ok"}`.

View logs:

```bash
docker logs --tail 20 fashsyst-api
```

Stop and remove the local container:

```bash
docker stop fashsyst-api
docker rm fashsyst-api
```

## Check Terraform configuration

Local checks can be run without an AWS account. Initialize providers with the backend disabled for local validation. Before operations that access AWS, adapt the historical configuration to your own authorized account using the [reuse guide](docs/reuse.md).

From the repository root:

```bash
terraform -chdir=infrastructure/environments/dev fmt -check -recursive
terraform -chdir=infrastructure/environments/dev init -backend=false -input=false -lockfile=readonly
terraform -chdir=infrastructure/environments/dev validate
```

These commands do not deploy AWS resources. For cloud planning and deployment, configure your own backend and account settings first; review the plan and estimated costs before applying changes.

## Rebuild after teardown

The former S3 backend bucket and ECR images have been deleted. The old restart procedure (changing desired_count alone) is insufficient.

To rebuild in an authorized sandbox after adapting the configuration for your own account, first provision the bootstrap state bucket using its separate local state, then initialize the development S3 backend. Review the development plan, recreate ECR and supporting resources, build and publish the image referenced by the task definition, and enable the ECS service only when the image is available. Recheck the allowed public IPv4 address before testing. Review each plan; do not apply infrastructure simply to inspect this project.

State backups are private and excluded from Git. The bootstrap configuration retains force_destroy = false and prevent_destroy = true as its normal safeguards.

## Scope and limitations

This milestone demonstrates a tested container and a manually deployed AWS development environment. It is not a completed business enquiry system. AWS OIDC publishing/deployment is deferred because this account restricts IAM identity provider functionality. HTTPS, enquiry endpoints, PostgreSQL, monitoring alarms, and recovery testing remain future work.

Deleting this lab does not establish that the whole AWS account has no costs. Inventory checks shown in the evidence are limited to the services and region queried; billing review and other-region checks are separate.

## Contribute

Read the [contribution guide](CONTRIBUTING.md) for setup, verification and pull request expectations. The [roadmap](ROADMAP.md) separates proposed improvements from completed work. If you reproduce the project independently, we welcome non-sensitive feedback through GitHub issues. External usage is still unverified.

## License

Original project software and associated documentation are licensed under the [MIT License](LICENSE). Third-party components, trademarks and services retain their own terms.
