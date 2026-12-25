# pgadmin

![Version: 1.70.4](https://img.shields.io/badge/Version-1.70.4-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 9.18](https://img.shields.io/badge/AppVersion-9.18-informational?style=flat-square)

pgAdmin4 is a web based administration tool for PostgreSQL database

Requires the `postgres-operator` add-on. Administrator login: `pgadmin4.env.email` (full email address).

## Secrets

With `eso.enabled: true` (default), ESO creates the Secrets from the JSON at `eso.secretPath`. With `false`, create them in the add-on namespace.

| Secret | Key | Property |
|--------|-----|----------|
| `pgadmin4-password` | `password`, `email` | `pgadmin4.password`, `pgadmin4.admin` |
| `pgadmin4-oauth2-secret` (Keycloak login; ESO creates it in any case) | `OAUTH2_CLIENT_ID` (`pgadmin4`), `OAUTH2_CLIENT_SECRET` | `pgadmin4.OAUTH2_CLIENT_ID`, `pgadmin4.OAUTH2_CLIENT_SECRET` |

## Keycloak login

Requires the `keycloak-operator` and `kuberocketci-rbac` add-ons.

1. Set `oidc.enabled: true`.
2. Uncomment `extraConfigmapMounts` and `envVarsFromSecrets` in [values.yaml](values.yaml).
3. Replace `idp.example.com` in [cm-pgadmin4-config.yaml](templates/cm-pgadmin4-config.yaml) with the Keycloak host.

To admit only users added in pgAdmin, set `OAUTH2_AUTO_CREATE_USER = False` in the same file.

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://helm.runix.net | pgadmin4 | 1.70.4 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| eso.aws | object | `{"region":"eu-central-1","roleArn":"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"}` | AWS configuration (if provider is `aws`). |
| eso.aws.region | string | `"eu-central-1"` | AWS region. |
| eso.aws.roleArn | string | `"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"` | AWS role ARN for the ExternalSecretOperator to assume. |
| eso.enabled | bool | `true` | Install components of the ESO. |
| eso.generic.secretStore.providerConfig | object | `{}` | Defines SecretStore provider configuration. |
| eso.provider | string | `"aws"` | Defines provider type. One of `aws`, `generic`, or `vault`. |
| eso.secretPath | string | `"/infra/core/addons/pgadmin"` | Defines the path to the secret in the provider. If provider is `vault`, this is the path must be prefixed with `secret/`. |
| eso.vault | object | `{"mountPath":"core","role":"pgadmin","server":"http://vault.vault:8200"}` | Vault configuration (if provider is `vault`). |
| eso.vault.mountPath | string | `"core"` | Mount path for the Kubernetes authentication method. |
| eso.vault.role | string | `"pgadmin"` | Vault role for the Kubernetes authentication method. |
| eso.vault.server | string | `"http://vault.vault:8200"` | Vault server URL. |
| oidc.enabled | bool | `false` |  |
| pgadmin4.env.email | string | `"pgadmin4@epam.com"` |  |
| pgadmin4.envVarsExtra[0].name | string | `"CONFIG_DATABASE_URI"` |  |
| pgadmin4.envVarsExtra[0].valueFrom.secretKeyRef.key | string | `"uri"` |  |
| pgadmin4.envVarsExtra[0].valueFrom.secretKeyRef.name | string | `"pgadmin-pguser-pgadmin"` |  |
| pgadmin4.existingSecret | string | `"pgadmin4-password"` |  |
| pgadmin4.ingress.enabled | bool | `true` |  |
| pgadmin4.ingress.hosts[0].host | string | `"pgadmin4.example.com"` |  |
| pgadmin4.ingress.hosts[0].paths[0].path | string | `"/"` |  |
| pgadmin4.ingress.hosts[0].paths[0].pathType | string | `"Prefix"` |  |
| pgadmin4.persistentVolume.enabled | bool | `false` |  |
