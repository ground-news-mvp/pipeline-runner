# pipeline-runner

Automated GitHub Actions runner for **the-brief.news** (`crawler-service` + `aggregation-service` + Facebook/Instagram auto-post).

- Runs every 2 hours (`0 */2 * * *`) + manual `workflow_dispatch`.
- All credentials live exclusively in GitHub Repository Secrets (never committed).
