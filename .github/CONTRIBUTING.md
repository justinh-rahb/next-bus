# Contributing to Next Bus

Open an issue for a bug or proposed feature, then submit a focused pull request against `main`. Describe the problem, the resulting behavior, and the checks you performed. Support and review depend on maintainer availability.

## Local checks

Use Python 3.12 or later with uv, following the README. Reuse the existing project environment when available.
Before running Python or installing dependencies, check the repository and nearby task directories for `.venv`, `venv`, or a documented environment and reuse it when available.

```sh
uv sync --locked
uv run pytest
```

Use fixture feeds for repeatable tests. For feed or display changes, check a representative stop, service-day boundaries, and live prediction handling. The same repository serves multiple agency deployments; preserve their feed configuration and data mounts.

Keep dependency manifests and lockfiles in sync. Update the relevant documentation when behavior or configuration changes.

## Data and security

Use synthetic data in examples, tests, screenshots, and reports. Do not commit secrets, tokens, `.env` files, personal information, live data exports, databases, backups, or generated reports. Report vulnerabilities privately using the [security policy](SECURITY.md).

## Community and license

Follow the [code of conduct](CODE_OF_CONDUCT.md). Contributions are provided under the repository's [MIT license](../LICENSE).
