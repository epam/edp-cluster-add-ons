# kuberocketci-rbac

![Version: 0.1.0](https://img.shields.io/badge/Version-0.1.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 0.1.0](https://img.shields.io/badge/AppVersion-0.1.0-informational?style=flat-square)

A Helm chart for kuberocketci-rbac

Creates `ClusterKeycloak` `keycloak` and `ClusterKeycloakRealm` `main` (realm `sharedService`). With `broker.create: true`, also creates the broker realm, used as identity provider of the shared realm.

## Prerequisites

- `keycloak-operator` add-on.
- Set `keycloakUrl`.

## Secrets

With `eso.enabled: true` (default), ESO creates the Secrets from the JSON at `eso.secretPath`. With `false`, create them in the add-on namespace.

| Secret | Key | Property | Required |
|--------|-----|----------|----------|
| `keycloak` (Keycloak admin) | `username`, `password` | `keycloak.username`, `keycloak.password` | Always |
| `keycloak-client-shared-secret` | `clientSecret` | `keycloak-client-shared-secret.clientSecret` | Always |
| `keycloak-client-eks-secret` | `clientSecret` | `keycloak-client-eks-secret.clientSecret` | `kubernetes.enabled: true` |

`ClusterKeycloak` reads the Secret `keycloak` from the namespace of `keycloak-operator`. Deploy both add-ons into one namespace, or create the Secret there.

## Existing broker realm

1. Set `broker.create: false` and `existingBroker: <realm>`.
2. In that realm, create a client named as `sharedService`.
3. Create the Secret `keycloak-client-shared-secret` with the client secret. ESO does not create it in this mode.

## User access

- Platform: assign the realm role `administrator` or `developer` in the shared realm. The roles include `sonar-administrators` and `sonar-developers`, created by `sonar-operator` with `oidc.enabled: true`.
- Kubernetes (`kubernetes.enabled: true`): add the user to `krci-oidc-admins`, `krci-oidc-developers`, `krci-oidc-viewers` or `oidc-cluster-admins` (`cluster-admin`).

Model: [Platform authentication](https://docs.kuberocketci.io/docs/operator-guide/auth/platform-auth-model/).

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| broker.create | bool | `true` |  |
| broker.name | string | `"broker"` |  |
| eso.aws | object | `{"region":"eu-central-1","roleArn":"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"}` | AWS configuration (if provider is `aws`). |
| eso.aws.region | string | `"eu-central-1"` | AWS region. |
| eso.aws.roleArn | string | `"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"` | AWS role ARN for the ExternalSecretOperator to assume. |
| eso.enabled | bool | `true` | Install components of the ESO. |
| eso.generic.secretStore.providerConfig | object | `{}` | Defines SecretStore provider configuration. |
| eso.provider | string | `"aws"` | Defines provider type. One of `aws`, `generic`, or `vault`. |
| eso.secretPath | string | `"/infra/core/addons/kuberocketci-rbac"` | Defines the path to the secret in the provider. If provider is `vault`, this is the path must be prefixed with `secret/`. |
| eso.vault | object | `{"mountPath":"core","role":"kuberocketci-rbac","server":"http://vault.vault:8200"}` | Vault configuration (if provider is `vault`). |
| eso.vault.mountPath | string | `"core"` | Mount path for the Kubernetes authentication method. |
| eso.vault.role | string | `"kuberocketci-rbac"` | Vault role for the Kubernetes authentication method. |
| eso.vault.server | string | `"http://vault.vault:8200"` | Vault server URL. |
| keycloakUrl | string | `"https://example.com"` |  |
| kubernetes | object | `{"enabled":false}` | This block enable the creation of Keycloak operator resources for the EKS OIDC configuration, such as client, client scope, and realm groups. |
| sharedService | string | `"shared"` |  |
