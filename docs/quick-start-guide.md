# Quick Start Guide

Prerequisites: a Kubernetes cluster, `helm`, `kubectl`, and a clone of your fork of this repository.

## 1. Configure Argo CD

In `argo-cd/values.yaml`:

1. Set the domain: `argo-cd.global.domain`, `argo-cd.configs.cm.url`, `argo-cd.server.ingress`.
2. Set your organization in `appProjects.core.sourceRepos` and `appProjects.krci.sourceRepos`.
3. For SSH to a private Git server, add its host keys to `argo-cd.configs.ssh.extraHosts`.

Details and OIDC: [argo-cd/README.md](../argo-cd/README.md).

## 2. Install Argo CD

```bash
helm dependency update argo-cd
helm install argocd argo-cd/ -n argocd --create-namespace
```

## 3. Add repository credentials

- SSH: create the [repository Secret](../argo-cd/README.md#repository-credentials-ssh).
- HTTPS: configure a [GitHub App](../argo-cd/README.md#github-app-credentials-https). It requires External Secrets Operator in the cluster. After the change, run `helm upgrade argocd argo-cd/ -n argocd`.

## 4. Bootstrap the add-ons

1. Set your repository URL in:
   - `clusters/core/apps/values.yaml`: `repoUrl`
   - `clusters/core/bootstrap-addons.yaml`: `spec.source.repoURL`
2. Commit and push.
3. Apply:

   ```bash
   kubectl apply -f clusters/core/bootstrap-addons.yaml
   ```

## 5. Enable an add-on

1. Configure `clusters/core/addons/<name>/values.yaml`.
2. Set `enable: true` for `<name>` in `clusters/core/apps/values.yaml`.
3. Commit and push.
4. In Argo CD, sync `addons-core`, then the add-on Application. Sync is manual.

## Add a cluster

1. Copy `clusters/core` to `clusters/<cluster>`.
2. In `clusters/<cluster>/apps/values.yaml`, set `clusterName: <cluster>`.
3. In `clusters/<cluster>/bootstrap-addons.yaml`, set `metadata.name: addons-<cluster>` and `spec.source.path: clusters/<cluster>/apps`.
4. Apply the manifest.

- A cluster with its own Argo CD: keep `destinationServer: "in-cluster"`.
- A cluster managed by a central Argo CD: set `destinationServer` to the registered cluster name, and add the cluster to `destinations` of the AppProject `core` (`argo-cd/templates/appProjectCore.yaml`; `helm upgrade` does not change an existing AppProject). Keep `spec.destination.server` of the bootstrap Application.
- `make` lint targets, `ct.yaml`, `hack/` and CI cover `clusters/core` only.
