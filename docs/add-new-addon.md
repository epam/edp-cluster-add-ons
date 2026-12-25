# Add an Add-on

An add-on is a wrapper chart in `clusters/core/addons/<name>/` plus an Argo CD Application in `clusters/core/apps/`.

## Steps

1. Create `clusters/core/addons/<name>/Chart.yaml`:

   ```yaml
   apiVersion: v2
   name: <name>
   description: <description>
   type: application
   version: <upstream chart version>
   appVersion: "<upstream application version>"
   dependencies:
     - name: <upstream chart>
       version: <upstream chart version>
       repository: <upstream repository URL>
   ```

2. Create `values.yaml`. Keep all configuration here, under the dependency name:

   ```yaml
   <upstream chart>:
     key: value
   ```

3. Add `templates/` only for resources that the upstream chart does not provide.
4. Add the upstream repository to `chart-repos` in `ct.yaml`.
5. Copy `clusters/core/apps/templates/cert-manager.yaml` to `<name>.yaml` and replace `cert-manager`.
6. Add the entry to `clusters/core/apps/values.yaml`. All three keys are required:

   ```yaml
   <name>:
     createNamespace: false
     enable: false
     namespace: <namespace>
   ```

7. Run `make helm-docs` and `make update-readme`. Commit the generated files. Customize an add-on README with `README.md.gotmpl`.
8. Run `make lint-chart CHART=<name>`.

## Validate

Requires `ct`, `helm`, `yamllint`, `yamale`. Lint rules: `lint-conf.yaml`, `ct.yaml`.

| Command | Action |
|---|---|
| `make ci-lint-chart` | Lint charts changed against `main` |
| `make lint-all-charts` | Lint all charts |
| `make lint-chart CHART=<name>` | Lint one chart |
| `make test-charts-full` | Lint and install changed charts in a kind cluster |
| `make kind-delete` | Delete the kind cluster |
| `make validate-docs` | Regenerate add-on READMEs and fail on a diff |
| `make check-dependencies` | List newer upstream chart versions (requires `virtualenv`) |

CI runs `make ci-lint-chart` and checks that the root `README.md` matches `make update-readme`. CI does not install charts and does not check add-on READMEs.
