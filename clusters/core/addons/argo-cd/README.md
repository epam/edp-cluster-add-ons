# argo-cd

![Version: 10.11.7](https://img.shields.io/badge/Version-10.11.7-informational?style=flat-square) ![AppVersion: v3.5.7](https://img.shields.io/badge/AppVersion-v3.5.7-informational?style=flat-square)

## Secret management

There is two way for creating secret for this add-on: manual by using kubectl command and using External Secret Operator.

<details open>
<summary><b>Kubectl</b></summary>

Run following command to create a secret(s):
```bash
kubectl create secret generic keycloak-client-argocd-secret \
  --from-literal=clientSecret=<client-secret>
```

```bash
kubectl create secret generic argocd-vcs \
  --from-literal=clientSecret=<client-secret> \
  --from-literal=url=<url>
```

</details>

<details>
<summary><b>External Secret Operator</b></summary>

Update [values.yaml](values.yaml) to enable ESO:

```yaml
eso:
  # -- Install components of the ESO.
  enabled: true
```

AWS Parameter Store structure:

```json
{
  "argocd": {
    "clientSecret": "<secret>"
    },
  "argocd-vcs": {
    "sshPrivateKey": "<ssh_key>",
    "url": "<url>"
  }
}
```

</details>

## GitHub App credentials

The value `githubApps` renders one ExternalSecret `argocd-github-app-<organization>` per entry. Argo CD gets a repository credential template for `https://github.com/<organization>/` next to the SSH one.

Requirements:

- `eso.enabled: true`. Without it, the list is ignored.
- External Secrets Operator 0.16 or later.
- Sync `external-secrets` first.
- One remote parameter per App, with the PEM private key in the property `privateKey`. It must differ from `eso.secretPath`.
- Read access of the SecretStore to that parameter.

```yaml
githubApps:
  - organization: "my-org"
    appID: "123456"
    installationID: "12345678"
    secretPath: "/infra/core/addons/github-app/my-org"
```

For GitHub Enterprise Server, set `enterpriseBaseUrl` to the API URL, for example `https://github.example.com/api/v3`. The credential URL takes the host of this URL and a port other than 443. The ExternalSecret name ends with `-<host>`, without the port.

Add the `https://` entry of each organization to [AppProject source repositories](#appproject-source-repositories). With a port other than 443, the entry contains the port: `https://github.example.com:8443/<organization>/*`.

## AppProject source repositories

The value `appProject.sourceRepos` sets `sourceRepos` of the AppProject `krci`. Argo CD sync applies a change.

- Each entry is a full URL pattern. An `ssh://` pattern does not match an `https://` URL.
- `*` does not match `/`.
- A new value replaces the whole list. Keep the SSH entries that are in use.

```yaml
appProject:
  sourceRepos:
    - ssh://git@github.com:22/ORG/*
    - https://github.com/ORG/*
```

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://argoproj.github.io/argo-helm | argo-cd | 10.11.7 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| appProject.sourceRepos | list | `["ssh://git@github.com:22/ORG/*","https://github.com/ORG/*"]` | Repository URL patterns that the AppProject `krci` allows. A new value replaces the whole list. |
| argo-cd.configs.cm."exec.enabled" | bool | `true` |  |
| argo-cd.configs.cm."oidc.config" | string | `"name: Keycloak\nissuer: https://keycloak.example/auth/realms/shared\nclientID: argocd-dev\nclientSecret: $keycloak-client-argocd-secret:clientSecret\nrequestedScopes:\n  - openid\n  - profile\n  - email\n  - groups\n"` |  |
| argo-cd.configs.cm."resource.exclusions" | string | `"- apiGroups:\n  - \"tekton.dev\"\n  kinds:\n  - \"PipelineRun\"\n  clusters:\n  - \"*\"\n"` |  |
| argo-cd.configs.cm.url | string | `"https://argocd-dev.example.com"` |  |
| argo-cd.configs.params."application.namespaces" | string | `"krci"` |  |
| argo-cd.configs.params."applicationsetcontroller.namespaces" | string | `"krci"` |  |
| argo-cd.configs.params."server.insecure" | bool | `true` |  |
| argo-cd.configs.rbac."policy.csv" | string | `"# default global admins\ng, ArgoCDAdmins, role:admin\n# Default global developers\ng, ArgoCDReadOnly, role:readonly\n\n# Default role to run Terminal for krci Project\np, role:krci-exec, exec, create, krci/*, allow\n# Assign role to developer group\ng, developer, role:krci-exec\n"` |  |
| argo-cd.configs.rbac.scopes | string | `"[groups]"` |  |
| argo-cd.configs.secret.createSecret | bool | `true` | Create the argocd-secret |
| argo-cd.configs.ssh.knownHosts | string | `"# -- list of known host in format:\n# [host]:port key-type key\n# Example\n# [ssh.github.com]:443 ssh-rsa qgSdfOuiYhew/+afhQnvjfjhnhnqgSdfOuiYhew/+afhQnvjfjhnhn\n"` |  |
| argo-cd.controller.serviceAccount.annotations | object | `{}` | Annotations applied to created service account |
| argo-cd.dex.enabled | bool | `false` |  |
| argo-cd.global.domain | string | `"argocd-dev.example.com"` | Default domain used by all components # Used for ingresses, certificates, SSO, notifications, etc. |
| argo-cd.global.networkPolicy.create | bool | `false` | Chart >= 10 defaults to true. Kept false: NetworkPolicy for the argocd namespace is managed outside this add-on. |
| argo-cd.redis.enabled | bool | `true` |  |
| argo-cd.redis.image.tag | string | `"8.6.8-alpine"` | Redis image tag; overrides the chart default |
| argo-cd.server.env[0].name | string | `"ARGOCD_API_SERVER_REPLICAS"` |  |
| argo-cd.server.env[0].value | string | `"1"` |  |
| argo-cd.server.ingress | object | `{"enabled":false,"hostname":"argocd-dev.example.com"}` | Enable after nginx-ingress is installed |
| argo-cd.server.replicas | int | `1` |  |
| argo-cd.server.serviceAccount.annotations | object | `{}` | Annotations applied to created service account |
| eso.aws | object | `{"region":"eu-central-1","roleArn":"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"}` | AWS configuration (if provider is `aws`). |
| eso.aws.region | string | `"eu-central-1"` | AWS region. |
| eso.aws.roleArn | string | `"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"` | AWS role ARN for the ExternalSecretOperator to assume. |
| eso.enabled | bool | `false` | Install components of the ESO. |
| eso.generic.secretStore.providerConfig | object | `{}` | Defines SecretStore provider configuration. |
| eso.provider | string | `"aws"` | Defines provider type. One of `aws`, `generic`, or `vault`. |
| eso.secretPath | string | `"/infra/core/addons/argocd-dev"` | Defines the path to the secret in the provider. If provider is `vault`, this is the path must be prefixed with `secret/`. |
| eso.vault | object | `{"mountPath":"core","role":"argocd","server":"http://vault.vault:8200"}` | Vault configuration (if provider is `vault`). |
| eso.vault.mountPath | string | `"core"` | Mount path for the Kubernetes authentication method. |
| eso.vault.role | string | `"argocd"` | Vault role for the Kubernetes authentication method. |
| eso.vault.server | string | `"http://vault.vault:8200"` | Vault server URL. |
| githubApps | list | `[]` | GitHub organizations that get a GitHub App credential template. Used only with `eso.enabled`. |
| oidc.enabled | bool | `false` |  |
