# edp-cluster-add-ons

GitOps Helm add-on catalog for KubeRocketCI. No compiled code.

## Layout

```
argo-cd/                    # Argo CD chart, installed manually before the add-ons
clusters/core/
  bootstrap-addons.yaml     # Root Application, applied manually
  apps/                     # App of Apps: one Application template per add-on
  addons/<name>/            # Wrapper charts
clusters/prod/              # Separate App of Apps with vault-remote-rbac only
hack/                       # update_readme.py, check_dependencies.py
```

## Rules

- All add-on configuration lives in `addons/<name>/values.yaml`, under the dependency chart name.
- `apps/values.yaml` holds deployment settings (`enable`, `namespace`, `createNamespace`), not add-on configuration.
- Application templates use `index .Values "<name>"`: add-on names contain dashes.
- Add-on READMEs are generated (`make helm-docs`); edit `README.md.gotmpl`.
- The add-on table in `README.md` is generated (`make update-readme`); CI fails on a diff.

## Docs

- Add-on steps and lint commands: [docs/add-new-addon.md](docs/add-new-addon.md)
- Install, add a cluster: [docs/quick-start-guide.md](docs/quick-start-guide.md)
