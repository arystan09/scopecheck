# ScopeCheck

A local sandbox for evaluating authorization decisions on simulated tool calls. It runs scripted fixtures against synthetic order data and lets reviewers inspect each decision and compare completed runs. The API and a separate worker use PostgreSQL to store runs and reports.

[Walkthrough](docs/walkthrough.md) · [Architecture](docs/architecture.md) · [Evaluation notes](docs/evaluation.md)

## Run the synthetic demo

Requires Docker Compose and OpenSSL. Run from the repository root:

```sh
export POSTGRES_PASSWORD="$(openssl rand -hex 24)"
docker compose up --build -d
docker compose exec app scopecheck db bootstrap --workspace local
docker compose exec app scopecheck demo seed
```

Open [the local UI](http://127.0.0.1:8000/ui) and connect with the operator token returned by bootstrap. Select a seeded run to see its report, or compare two completed runs. Keep the token out of logs and version control. The synthetic demo does not need a model API key.

## Verification

The examples use scripted responses, not a live model or a hosted deployment. See [the Checks workflow](https://github.com/arystan09/scopecheck/actions) for CI results and [experiment notes](docs/experiment.md) for what was measured.

[Development](docs/development.md) · [Operations](docs/operations.md) · [Licenses and provenance](docs/licenses.md)
