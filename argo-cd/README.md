# argo-cd

![Version: 10.11.7](https://img.shields.io/badge/Version-10.11.7-informational?style=flat-square) ![AppVersion: v3.5.7](https://img.shields.io/badge/AppVersion-v3.5.7-informational?style=flat-square)

## Secret Management for VCS Integration

1. <b>GitHub</b>

To create a secret for connecting to GitHub:

```bash
kubectl create secret generic github-credentials -n argocd \
  --from-literal=type=git \
  --from-literal=url="ssh://git@github.com:22/organization-name" \
  --from-file=sshPrivateKey="$HOME/.ssh/id_rsa"
kubectl label secret github-credentials -n argocd argocd.argoproj.io/secret-type=repo-creds
```

2. <b>GitLab</b>

To create a secret for connecting to GitLab:

```bash
kubectl create secret generic gitlab-credentials -n argocd \
  --from-literal=type=git \
  --from-literal=url="ssh://git@gitlab.com:22/organization-name" \
  --from-file=sshPrivateKey="$HOME/.ssh/id_rsa"
kubectl label secret gitlab-credentials -n argocd argocd.argoproj.io/secret-type=repo-creds
```

3. <b>Bitbucket</b>

To create a secret for connecting to Bitbucket:

```bash
kubectl create secret generic bitbucket-ssh-credentials -n argocd \
  --from-literal=type=git \
  --from-literal=url="ssh://git@ssh.bitbucket.org:22/organization-name" \
  --from-file=sshPrivateKey="$HOME/.ssh/id_rsa"
kubectl label secret bitbucket-ssh-credentials -n argocd argocd.argoproj.io/secret-type=repo-creds
```

Bitbucket Cloud SSH host: `ssh.bitbucket.org`. SSH to `bitbucket.org` is refused after 2026-12-10.

- Add the [Bitbucket host keys](https://bitbucket.org/site/ssh) for `ssh.bitbucket.org` to `argo-cd.configs.ssh.knownHosts`.
- Use `ssh://git@ssh.bitbucket.org:22/...` in `repoURL` of Applications created outside the platform.

Important:

- The label `argocd.argoproj.io/secret-type: repo-creds` is mandatory. Without it, Argo CD ignores the secret.
- Argo CD reads the SSH key only from the `sshPrivateKey` key. See [Repository Credentials](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/#repository-credentials).
- `url` is a prefix: the credentials apply to every repository URL that starts with it.
- Use the SSH private key that has access to your GitHub, GitLab, or Bitbucket repositories.

## GitHub App Credentials

The value `githubApps` renders one ExternalSecret `argocd-github-app-<organization>` per entry. Argo CD gets a repository credential template for `https://github.com/<organization>/` next to the SSH one.

Requirements:

- `eso.enabled: true`. Without it, the list is ignored.
- External Secrets Operator 0.16 or later.
- With the add-ons: sync `external-secrets` first.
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

Add the `https://` entry of each organization to [AppProject Source Repositories](#appproject-source-repositories). With a port other than 443, the entry contains the port: `https://github.example.com:8443/<organization>/*`.

## AppProject Source Repositories

The values `appProjects.krci.sourceRepos` and `appProjects.core.sourceRepos` set `sourceRepos` of the AppProjects `krci` and `core`.

- Each entry is a full URL pattern. An `ssh://` pattern does not match an `https://` URL.
- `*` does not match `/`.
- A new value replaces the whole list. Keep the SSH entries that are in use.

New install:

```yaml
appProjects:
  krci:
    sourceRepos:
      - ssh://git@github.com:22/ORG/*
      - https://github.com/ORG/*
```

Existing install: the AppProjects are `post-install` hooks, `helm upgrade` does not change them. Run one command for each AppProject that needs the entry, and run it again for each organization that you add:

```bash
kubectl patch appproject krci -n argocd --type=json \
  -p='[{"op":"add","path":"/spec/sourceRepos/-","value":"https://github.com/ORG/*"}]'
```

```bash
kubectl patch appproject core -n argocd --type=json \
  -p='[{"op":"add","path":"/spec/sourceRepos/-","value":"https://github.com/ORG/*"}]'
```

## AppProject Source Namespaces

The AppProject `krci` accepts Applications from the namespaces `argocd` and `krci`. The AppProject `core` accepts Applications from the namespace `argocd` only.

Existing install: `helm upgrade` does not change the AppProject `core`.

1. List the Applications and ApplicationSets in `krci`. Move each one that uses `core` to another AppProject.

   ```bash
   kubectl get applications,applicationsets -n krci -o custom-columns=KIND:.kind,NAME:.metadata.name,PROJECT:.spec.project,TEMPLATE:.spec.template.spec.project
   ```

2. Remove the namespace list:

   ```bash
   kubectl patch appproject core -n argocd --type=json \
     -p='[{"op":"remove","path":"/spec/sourceNamespaces"}]'
   ```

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
| eso.secretPath | string | `"/infra/core/addons/argocd"` | Defines the path to the secret in the provider. If provider is `vault`, this is the path must be prefixed with `secret/`. |
| eso.vault | object | `{"mountPath":"core","role":"argocd","server":"http://vault.vault:8200"}` | Vault configuration (if provider is `vault`). |
| eso.vault.mountPath | string | `"core"` | Mount path for the Kubernetes authentication method. |
| eso.vault.role | string | `"argocd"` | Vault role for the Kubernetes authentication method. |
| eso.vault.server | string | `"http://vault.vault:8200"` | Vault server URL. |
| githubApps | list | `[]` | GitHub organizations that get a GitHub App credential template. Used only with `eso.enabled`. |
| oidc.enabled | bool | `false` |  |
