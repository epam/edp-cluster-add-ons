# argocd-diff-preview

![Version: 0.2.1](https://img.shields.io/badge/Version-0.2.1-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 0.35.1](https://img.shields.io/badge/AppVersion-0.35.1-informational?style=flat-square)

**Homepage:** <https://docs.kuberocketci.io/>

A [vcluster](https://www.vcluster.com/) with Argo CD inside. The `argocd-diff-preview` step of the KubeRocketCI GitOps review pipelines renders the manifest diff of a merge request there and posts it as a comment. Alpha, GitLab only. If the add-on is absent or unhealthy, the step is skipped.

## Enable

| Where | Flag |
|-------|------|
| `clusters/core/apps/values.yaml` | `argocd-diff-preview.enable: true` |
| edp-tekton values | `pipelines.argocdDiffPreview.enabled: true` |

The edp-tekton chart owns the `argocd-diff-preview` namespace. Keep `createNamespace: false`.

## Repository credential

Use a dedicated git account with read access to the group of the GitOps and codebase repositories (GitLab role Reporter). Register its SSH public key.

The secret is `argocd-preview-vcs` in the add-on namespace, label `argocd.argoproj.io/secret-type: repo-creds`. With `eso.enabled: true`, store the properties at `eso.secretPath` (a dot is a JSON nesting level). Otherwise create the secret by hand.

| Key | Property | Value |
|-----|----------|-------|
| `sshPrivateKey` | `argocd-preview-vcs.sshPrivateKey` | private key, base64-encoded in the remote store |
| `url` | `argocd-preview-vcs.url` | `ssh://<gitUser>@<gitHost>:<sshPort>/` from the `GitServer` spec |

Use a `repo-creds` URL prefix, not a per-repository `repository` secret: the preview clones the GitOps and the codebase repositories.

## Site-specific configuration

- Git host keys missing in the Argo CD default `known_hosts`: set `configs.ssh.extraHosts` in the values under `vcluster.experimental.deploy.vcluster.helm`.
- Git host not resolvable from pods: add a CoreDNS override in `vcluster.experimental.deploy.vcluster.manifests`.
- Keep `vcluster.exportKubeConfig.server` and `vcluster.controlPlane.proxy.extraSANs` aligned with the release name and namespace.
- Extra credentials: create them in the add-on namespace and add a `vcluster.sync.fromHost.secrets` mapping for each. A mapping of another namespace grants read on every secret in it.

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://charts.loft.sh | vcluster | 0.35.1 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| eso.aws | object | `{"region":"eu-central-1","roleArn":"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"}` | AWS configuration (if provider is `aws`). |
| eso.aws.region | string | `"eu-central-1"` | AWS region. |
| eso.aws.roleArn | string | `"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"` | AWS role ARN for the ExternalSecretOperator to assume. |
| eso.enabled | bool | `false` | Install components of the ESO. |
| eso.generic.secretStore.providerConfig | object | `{}` | Defines SecretStore provider configuration. |
| eso.provider | string | `"aws"` | Defines provider type. One of `aws`, `generic`, or `vault`. |
| eso.secretPath | string | `"/infra/core/addons/argocd-diff-preview"` | Defines the path to the secret in the provider. If provider is `vault`, this path must be prefixed with `secret/`. |
| eso.vault | object | `{"mountPath":"core","role":"argocd","server":"http://vault.vault:8200"}` | Vault configuration (if provider is `vault`). |
| eso.vault.mountPath | string | `"core"` | Mount path for the Kubernetes authentication method. |
| eso.vault.role | string | `"argocd"` | Vault role for the Kubernetes authentication method. |
| eso.vault.server | string | `"http://vault.vault:8200"` | Vault server URL. |
| vcluster.controlPlane.proxy.extraSANs[0] | string | `"argocd-diff-preview.argocd-diff-preview.svc"` |  |
| vcluster.experimental.deploy.vcluster.helm[0].chart.name | string | `"argo-cd"` |  |
| vcluster.experimental.deploy.vcluster.helm[0].chart.repo | string | `"https://argoproj.github.io/argo-helm"` |  |
| vcluster.experimental.deploy.vcluster.helm[0].chart.version | string | `"10.20.14"` |  |
| vcluster.experimental.deploy.vcluster.helm[0].release.name | string | `"argocd"` |  |
| vcluster.experimental.deploy.vcluster.helm[0].release.namespace | string | `"argocd"` |  |
| vcluster.experimental.deploy.vcluster.helm[0].values | string | `"global:\n  networkPolicy:\n    create: false\ndex:\n  enabled: false\nnotifications:\n  enabled: false\nconfigs:\n  params:\n    server.insecure: true"` |  |
| vcluster.experimental.deploy.vcluster.manifests | string | `""` |  |
| vcluster.exportKubeConfig.server | string | `"https://argocd-diff-preview.argocd-diff-preview.svc:443"` |  |
| vcluster.rbac.clusterRole.enabled | bool | `false` |  |
| vcluster.sync.fromHost.csiDrivers.enabled | bool | `false` |  |
| vcluster.sync.fromHost.csiNodes.enabled | bool | `false` |  |
| vcluster.sync.fromHost.csiStorageCapacities.enabled | bool | `false` |  |
| vcluster.sync.fromHost.secrets.enabled | bool | `true` |  |
| vcluster.sync.fromHost.secrets.mappings.byName.argocd-diff-preview/argocd-preview-vcs | string | `"argocd/argocd-preview-vcs"` |  |
| vcluster.sync.fromHost.storageClasses.enabled | bool | `false` |  |
