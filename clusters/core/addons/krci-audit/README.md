# krci-audit

![Version: 0.3.0](https://img.shields.io/badge/Version-0.3.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 0.3.0](https://img.shields.io/badge/AppVersion-0.3.0-informational?style=flat-square)

A Helm chart for the KubeRocketCI krci-audit add-on — admission audit capture, store, and read API

**Homepage:** <https://docs.kuberocketci.io/>

## Database credentials

The chart reads the Secret `krci-audit-db-access` and never creates it. Before enabling the add-on, enable the `krci-audit.eso` block in [values.yaml](values.yaml) (AWS only) or create the Secret:

```bash
kubectl -n krci-audit create secret generic krci-audit-db-access \
  --from-literal=db-owner-username=krci-audit \
  --from-literal=db-owner-password="$(openssl rand -base64 24)" \
  --from-literal=writer-password="$(openssl rand -base64 24)" \
  --from-literal=reader-password="$(openssl rand -base64 24)"
```

| Key | Required |
|-----|----------|
| `db-owner-username`, `db-owner-password` | `db.mode: simple` |
| `writer-password` | Always |
| `reader-password` | Read API enabled (default) |

- `db.mode: external`: set `krci-audit.db.host` and `krci-audit.db.owner.secretName`.
- `db.mode: pgo`: owner credentials come from the Secret of the Postgres operator.

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://epam.github.io/edp-helm-charts/stable | krci-audit | 0.3.0 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| krci-audit.db.mode | string | `"simple"` | Provisioning mode for the component's PostgreSQL (external | pgo | simple). `simple` runs a self-contained in-cluster Postgres (dev/small installs); use `external` (set db.host + db.owner.secretName) or `pgo` for production. Credentials are a prerequisite in every mode (see the header note) — the chart provisions the DB in simple/pgo, never its Secret. |
