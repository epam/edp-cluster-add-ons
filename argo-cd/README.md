# argo-cd

![Version: 10.11.7](https://img.shields.io/badge/Version-10.11.7-informational?style=flat-square) ![AppVersion: v3.5.7](https://img.shields.io/badge/AppVersion-v3.5.7-informational?style=flat-square)

Install: [Quick Start Guide](../docs/quick-start-guide.md).

## Repository Credentials (SSH)

```bash
kubectl create secret generic <name> -n argocd \
  --from-literal=type=git \
  --from-literal=url="ssh://git@<host>:22/<organization>" \
  --from-file=sshPrivateKey="$HOME/.ssh/id_rsa"
kubectl label secret <name> -n argocd argocd.argoproj.io/secret-type=repo-creds
```

- `<host>`: `github.com`, `gitlab.com`, `ssh.bitbucket.org` (not `bitbucket.org`).
- `url` is a prefix of the repository URLs.
- `argo-cd.configs.ssh.knownHosts` replaces the chart default host keys. Add the keys of each SSH host that is in use.

With `eso.enabled: true`, the chart creates the Secret `argocd-github` from the parameter `eso.secretPath`:

```json
{
  "sshPrivateKey": "<PEM private key, newlines as \n>",
  "url": "ssh://git@github.com:22/<organization>",
  "clientSecret": "<OIDC client secret, if OIDC is enabled>"
}
```

## GitHub App Credentials (HTTPS)

Each `githubApps` entry renders one ExternalSecret `argocd-github-app-<organization>`: a repository credential template for `https://github.com/<organization>/`.

Requirements:

- `eso.enabled: true`. Without it, the list is ignored.
- External Secrets Operator 0.16 or later. With the add-ons: sync `external-secrets` first.
- One remote parameter per App, with the PEM private key in the property `privateKey`. It must differ from `eso.secretPath`.
- Read access of the SecretStore to that parameter.

```yaml
githubApps:
  - organization: "my-org"
    appID: "123456"
    installationID: "12345678"
    secretPath: "/infra/core/addons/github-app/my-org"
```

GitHub Enterprise Server: set `enterpriseBaseUrl` to the API URL, for example `https://github.example.com/api/v3`. The credential URL takes the host of this URL and a port other than 443. The ExternalSecret name ends with `-<host>`, without the port.

Add the `https://` entry of each organization to [AppProject Source Repositories](#appproject-source-repositories). With a port other than 443, the entry contains the port: `https://github.example.com:8443/<organization>/*`.

## AppProject Source Repositories

`appProjects.krci.sourceRepos` and `appProjects.core.sourceRepos` set `sourceRepos` of the AppProjects `krci` and `core`.

- Each entry is a full URL pattern. An `ssh://` pattern does not match an `https://` URL.
- `*` does not match `/`.
- A new value replaces the whole list. Keep the SSH entries that are in use.

```yaml
appProjects:
  core:
    sourceRepos:
      - ssh://git@github.com:22/ORG/*
      - https://github.com/ORG/*
```

The AppProjects are `post-install` hooks: `helm upgrade` does not change them. On an existing install, patch each AppProject that needs the entry (`krci`, `core`):

```bash
kubectl patch appproject core -n argocd --type=json \
  -p='[{"op":"add","path":"/spec/sourceRepos/-","value":"https://github.com/ORG/*"}]'
```

## AppProject Source Namespaces

- `krci` accepts Applications from the namespaces `argocd` and `krci`.
- `core` accepts Applications from the namespace `argocd` only.

Existing install, if `core` still has `spec.sourceNamespaces`:

1. Move each Application and ApplicationSet in `krci` that uses `core` to another AppProject.

   ```bash
   kubectl get applications,applicationsets -n krci -o custom-columns=KIND:.kind,NAME:.metadata.name,PROJECT:.spec.project,TEMPLATE:.spec.template.spec.project
   ```

2. Remove the namespace list:

   ```bash
   kubectl patch appproject core -n argocd --type=json \
     -p='[{"op":"remove","path":"/spec/sourceNamespaces"}]'
   ```

## OIDC (Keycloak)

Requires keycloak-operator and a `ClusterKeycloakRealm` named `main`.

1. Set `argo-cd.configs.cm.url` and `issuer` in `argo-cd.configs.cm."oidc.config"`.
2. Set `webUrl` in `templates/oidc/keycloak-client.yaml` to the Argo CD URL.
3. Set `oidc.enabled: true` (top-level value).
4. Provide the Secret `keycloak-client-argocd-secret`:
   - With `eso.enabled: true`: add `clientSecret` to the parameter `eso.secretPath`.
   - Without ESO:

     ```bash
     kubectl create secret generic keycloak-client-argocd-secret -n argocd \
       --from-literal=clientSecret="$(openssl rand -hex 16)"
     kubectl label secret keycloak-client-argocd-secret -n argocd app.kubernetes.io/part-of=argocd
     ```

The chart creates the Keycloak client `argocd-tenant` and the groups `ArgoCDAdmins`, `ArgoCDReadOnly`, `ArgoCD-krci-users`.

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://argoproj.github.io/argo-helm | argo-cd | 10.11.7 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| appProjects.core.sourceRepos | list | `["ssh://git@github.com:22/ORG/*","https://github.com/ORG/*"]` | AppProject `core`, for platform add-ons: any namespace, all cluster-scoped resources. Allowed repository URL patterns. A new value replaces the whole list. |
| appProjects.krci.sourceRepos | list | `["ssh://git@github.com:22/ORG/*","https://github.com/ORG/*"]` | AppProject `krci`, for CD deployments: namespaces `krci-*`, cluster-scoped `Namespace` only. Allowed repository URL patterns. A new value replaces the whole list. |
| argo-cd.configs.cm."exec.enabled" | bool | `true` |  |
| argo-cd.configs.cm."oidc.config" | string | `"name: Keycloak\nissuer: https://keycloak.example/auth/realms/shared\nclientID: argocd-tenant\nclientSecret: $keycloak-client-argocd-secret:clientSecret\nrequestedScopes:\n  - openid\n  - profile\n  - email\n  - groups\n"` |  |
| argo-cd.configs.cm."resource.exclusions" | string | `"- apiGroups:\n  - \"tekton.dev\"\n  kinds:\n  - \"PipelineRun\"\n  clusters:\n  - \"*\"\n"` |  |
| argo-cd.configs.cm.url | string | `"https://argocd.example.com"` |  |
| argo-cd.configs.params."application.namespaces" | string | `"krci"` |  |
| argo-cd.configs.params."applicationsetcontroller.namespaces" | string | `"krci"` |  |
| argo-cd.configs.params."server.insecure" | bool | `true` |  |
| argo-cd.configs.rbac."policy.csv" | string | `"# default global admins\ng, ArgoCDAdmins, role:admin\n# Default global developers\ng, ArgoCDReadOnly, role:readonly\n"` |  |
| argo-cd.configs.rbac.scopes | string | `"[groups]"` |  |
| argo-cd.configs.secret.createSecret | bool | `true` | Create the argocd-secret |
| argo-cd.configs.ssh.knownHosts | string | `"# -- list of known host in format:\n# [host]:port key-type key\n# Example\n# [ssh.github.com]:443 ssh-rsa qgSdfOuiYhew/+afhQnvjfjhnhnqgSdfOuiYhew/+afhQnvjfjhnhn\n"` |  |
| argo-cd.dex.enabled | bool | `false` |  |
| argo-cd.global.domain | string | `"argocd.example.com"` | Default domain used by all components # Used for ingresses, certificates, SSO, notifications, etc. |
| argo-cd.global.networkPolicy.create | bool | `false` | Chart >= 10 defaults to true. Kept false: NetworkPolicy for the argocd namespace is managed outside this add-on. |
| argo-cd.redis.enabled | bool | `true` |  |
| argo-cd.redis.image.tag | string | `"8.6.8-alpine"` | Redis image tag; overrides the chart default |
| argo-cd.server.env[0].name | string | `"ARGOCD_API_SERVER_REPLICAS"` |  |
| argo-cd.server.env[0].value | string | `"1"` |  |
| argo-cd.server.ingress | object | `{"enabled":false,"hostname":"argocd.example.com"}` | Enable after nginx-ingress is installed |
| argo-cd.server.replicas | int | `1` |  |
| eso.aws | object | `{"region":"eu-central-1","roleArn":"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"}` | AWS configuration (if provider is `aws`). |
| eso.aws.region | string | `"eu-central-1"` | AWS region. |
| eso.aws.roleArn | string | `"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"` | AWS role ARN for the ExternalSecretOperator to assume. |
| eso.enabled | bool | `false` | Install components of the ESO. |
| eso.generic.secretStore.providerConfig | object | `{}` | Defines SecretStore provider configuration. |
| eso.provider | string | `"aws"` | Defines provider type. One of `aws`, `generic`, or `vault`. |
| eso.secretPath | string | `"/infra/core/addons/argocd"` | Path of the secret in the provider. With provider `vault`, prefix it with `secret/`. |
| eso.vault | object | `{"mountPath":"core","role":"argocd","server":"http://vault.vault:8200"}` | Vault configuration (if provider is `vault`). |
| eso.vault.mountPath | string | `"core"` | Mount path for the Kubernetes authentication method. |
| eso.vault.role | string | `"argocd"` | Vault role for the Kubernetes authentication method. |
| eso.vault.server | string | `"http://vault.vault:8200"` | Vault server URL. |
| githubApps | list | `[]` | GitHub organizations that get a GitHub App credential template. Used only with `eso.enabled`. |
| oidc.enabled | bool | `false` |  |
