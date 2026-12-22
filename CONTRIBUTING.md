# Contributing to FASHSYST Cloud Platform

Thank you for helping make practical AWS deployment and operations easier to learn, reproduce and adapt.

This is an early-stage, maintainer-led reference project. The application currently exposes only a health endpoint; the historical AWS environment is no longer live. Contributions should improve the reusable reference, not imply that a production service or a large user community already exists.

## Good first contributions

- Improve or verify local setup and troubleshooting instructions on your operating system.
- Add a focused test for API health or container behavior.
- Propose parameterized Terraform inputs and safe examples for independent AWS accounts.
- Improve documentation for cost review, teardown, secure configuration or CI verification.
- Suggest a small, clearly scoped task from the [roadmap](ROADMAP.md).

For larger architectural changes, open an issue first to agree on scope and acceptance criteria.

## Development workflow

1. Fork the repository and clone your fork.
2. Create a descriptive branch, such as `feature/add-health-test` or `docs/improve-local-setup`.
3. Keep the change small and include tests or documentation appropriate to the change.
4. Run the relevant local checks below.
5. Open a pull request against `main` describing the problem, solution, verification and any remaining limitations.

### Python checks (no AWS account required)

Use Python 3.12 from the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest -v
```

On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1` instead. See the [README](README.md) for the Docker smoke test.

### Terraform checks (no deployment required)

Install a Terraform version compatible with the configuration and run:

```bash
terraform -chdir=infrastructure/environments/dev fmt -check -recursive
terraform -chdir=infrastructure/environments/dev init -backend=false -input=false -lockfile=readonly
terraform -chdir=infrastructure/environments/dev validate -no-color
```

Provider initialization requires network access, but these commands do not create AWS resources. See the [reuse guide](docs/reuse.md) before planning or deploying into your own account.

## Security and cost

- Never commit credentials, access tokens, private keys, state files, saved plans, real client information or personal IP addresses.
- Do not run `terraform apply` in the maintainer's account. Use your own authorized isolated sandbox if cloud testing is necessary; confirm account, region and estimated costs before applying.
- Do not weaken access controls, broaden ingress unnecessarily or disable state protections to make an example work.
- Report suspected sensitive security issues privately via GitHub's private vulnerability reporting if enabled, rather than posting exploit details or secrets publicly. If private reporting is unavailable, open a minimal issue requesting a private contact channel without disclosing the vulnerability.

## Pull request checklist

- Describe the user need or issue addressed.
- Include reproducible validation steps and report which checks passed or were not run.
- Update relevant documentation and distinguish implemented features from proposed work.
- Keep secrets, generated artifacts and infrastructure state out of the diff.
- Disclose third-party material and retain applicable notices; submit only work you are authorized to contribute under the project's [MIT License](LICENSE).

Review is maintainer-led and there is no guaranteed response or merge time. Be respectful and constructive.
