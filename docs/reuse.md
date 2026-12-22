# Reuse and adapt the cloud reference

FASHSYST Cloud Platform is a learning-oriented reference for developers and small teams who want to understand the path from a local API to a tested, containerized AWS deployment. It is not a turnkey production platform. The demonstrated AWS lab was removed in November 2026.

## Start without an AWS account

```bash
git clone https://github.com/K-adesh123/fashsyst-cloud-platform.git
cd fashsyst-cloud-platform
docker build -t fashsyst-api:0.1 .
docker run -d --name fashsyst-api -p 127.0.0.1:8000:8000 fashsyst-api:0.1
curl -i http://127.0.0.1:8000/health
docker stop fashsyst-api
docker rm fashsyst-api
```

The expected response before stopping the container is HTTP 200 with `{"status":"ok"}`. Python tests and Terraform validation instructions are in [CONTRIBUTING.md](../CONTRIBUTING.md).

To adapt the code to a new API, start in `app/`, update `tests/` and retain the non-root Docker runtime and health checks. The GitHub Actions workflows provide examples for application tests, container smoke tests and Terraform validation; they do not deploy to AWS.

## Adapt the infrastructure to an independent AWS account

**Do not apply the checked-in Terraform unchanged.** The historical configuration contains settings specific to the original developer's lab. Use a separate fork or branch, your own authorized sandbox, and review the following before any planning or deployment:

| File or setting | Adaptation required |
| --- | --- |
| `infrastructure/bootstrap/main.tf` | Set your region, authorized AWS CLI profile, allowed account ID and unique state bucket name. Retain encryption, versioning and public-access blocking. |
| `infrastructure/environments/dev/providers.tf` | Use your verified region, profile and allowed account ID. |
| `infrastructure/environments/dev/backend.tf` | Use your own bootstrap bucket, region, profile and dedicated state key. Preserve encryption and native locking. |
| `infrastructure/environments/dev/network.tf` | Select suitable non-overlapping network ranges and availability zones in your region. |
| `infrastructure/environments/dev/ecs.tf` | Set an authorized client ingress CIDR, log region, desired task count and a valid published ECR image tag. Keep ingress narrowly scoped. |
| Resource names and tags | Adapt names to avoid collisions and distinguish your project and environment. |

Portable variable inputs and example configurations are planned in the [roadmap](../ROADMAP.md).

## Safe verification and deployment lifecycle

1. Review the [architecture](architecture.md) and [historical evidence](evidence/README.md).
2. Validate your configuration locally; review the intended account, region, access controls and current AWS pricing.
3. If you decide to deploy, bootstrap your own state bucket first, initialize the corresponding backend, review a development plan and provision the necessary resources with the ECS service paused.
4. Build and push the referenced container image into your own ECR repository. Only enable the ECS service after the image is available.
5. Verify task health, the API response and logging from an authorized client.
6. When finished, review a teardown plan and remove resources in dependency order. Retain state protection unless intentionally retiring your own state bucket after the development resources are gone and required state backups are secured.
7. Review AWS billing and inventory for any remaining resources; pausing the ECS service alone does not eliminate all charges.

Do not use real customer data in this lab. There is no live shared deployment, HTTPS, database integration or automated cloud delivery in the current implementation.

## Licensing and feedback

The original project code and associated documentation are available under the [MIT License](../LICENSE); third-party dependencies, services and marks retain their respective terms. AWS usage is separately subject to your own account's terms and charges.

If you reproduce or adapt this reference, a GitHub issue with non-sensitive results is welcome. It helps identify gaps in the documentation and measure real external reuse without making unsupported adoption claims.
