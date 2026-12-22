# Open-source roadmap

This roadmap describes proposed work for an early-stage AWS infrastructure reference. It is not a claim of current usage, production readiness, funding or a commitment to specific delivery dates.

## Completed and evidenced

- FastAPI health endpoint and automated test.
- Non-root Docker container and CI smoke test.
- Terraform configuration for VPC, ECR, ECS Fargate, CloudWatch logs and protected S3 development state.
- Successful manual development deployment and documented teardown on 19 November 2026.
- Local reproduction instructions and contribution guidelines.

See the [README](README.md), [architecture](docs/architecture.md) and [deployment evidence](docs/evidence/README.md).

## Phase 1: Independent developer reuse

- Replace maintainer-specific AWS account, profile, region, bucket and ingress settings with documented inputs and safe examples.
- Make backend configuration portable without committing account-specific values or state.
- Describe the full bootstrap, image-publish, deployment, verification and cleanup sequence; validate it in a fresh sandbox.
- Expand test coverage and add a versioned release after independent reproduction is verified.

**Acceptance:** A developer can follow the documented local workflow, configure a separate AWS sandbox and reproduce or safely tear down the reference deployment without relying on the maintainer's account.

## Phase 2: Business API and operational safety

- Implement validated enquiry endpoints and PostgreSQL persistence with migrations and tests.
- Document authentication and authorization, data protection and backup/recovery requirements.
- Add HTTPS, observability and useful alarm thresholds; test failure and recovery behavior.
- Evaluate least-privilege AWS OIDC for image publishing and deployment, or document an approved alternative where IAM functionality is restricted.

**Acceptance:** A test deployment handles synthetic enquiries with verified access controls and repeatable operational checks. No real client data is needed.

## Phase 3: Community and education

- Publish reproducible walkthroughs and troubleshooting notes for developers with limited cloud budgets.
- Invite independent feedback, documentation fixes and code contributions.
- Track real adoption using public contributions, confirmed independent reproductions and voluntarily shared case studies; report observed metrics separately from targets.

**Acceptance:** External contributors can follow the contribution workflow, reproduce the project and provide actionable feedback.

Priorities may change based on community input, security, cloud costs and available maintainer time. Open an issue for proposals or see [CONTRIBUTING.md](CONTRIBUTING.md).
