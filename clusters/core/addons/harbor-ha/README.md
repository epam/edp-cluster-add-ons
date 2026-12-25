# harbor-ha

![Version: 1.19.4](https://img.shields.io/badge/Version-1.19.4-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 2.15.4](https://img.shields.io/badge/AppVersion-2.15.4-informational?style=flat-square)

Requires the `postgres-operator` add-on. Retention policy script: [hack/harbor](hack/harbor/README.md).

## Secrets

With `eso.enabled: true`, store the properties at `eso.secretPath`. A dot in a property is a JSON nesting level. With `eso.enabled: false`, create the secrets by hand.

| Secret | Key | Property | Needed |
|--------|-----|----------|--------|
| `harbor` | `HARBOR_ADMIN_PASSWORD` | `harbor.HARBOR_ADMIN_PASSWORD` | always |
| `harbor` | `secretKey` | `harbor.secretKey` | always |
| `harbor` | `REGISTRY_PASSWD` | `harbor.REGISTRY_PASSWD` | always |
| `harbor` | `REGISTRY_HTPASSWD` | `harbor.REGISTRY_HTPASSWD` | always |
| `harbor-s3` | `REGISTRY_STORAGE_S3_ACCESSKEY` | `s3-user.ACCESSKEY` | always |
| `harbor-s3` | `REGISTRY_STORAGE_S3_SECRETKEY` | `s3-user.SECRETKEY` | always |
| `centralized-minio-users` | `username1` | built from `s3-user.ACCESSKEY`, `s3-user.SECRETKEY` | always |
| `redis-creds` | `REDIS_PASSWORD` | `redis.REDIS_PASSWORD` | always |
| `minio-admin-ui` | `root-user` | `minio.ROOT_USER` | always |
| `minio-admin-ui` | `root-password` | `minio.ROOT_PASSWORD` | always |
| `keycloak-client-harbor-secret` | `clientSecret` | `harbor.oidcClientSecret` | `oidc.enabled` |

- `REGISTRY_HTPASSWD`: bcrypt htpasswd line of the user `harbor_registry_user` with the password `REGISTRY_PASSWD`.
- Set `harbor.redis.external.password` to the value of `REDIS_PASSWORD`.
- Set `oidc_client_secret` in `harbor.core.configureUserSettings` to the Keycloak client secret.
- Manual `username1` value, one line each, no indentation: `username=<access key>`, `password=<secret key>`, `disabled=false`, `policies=harbor`, `setPolicies=false`.

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://charts.bitnami.com/bitnami | minio | 12.6.5 |
| https://charts.bitnami.com/bitnami | redis | 17.11.6 |
| https://helm.goharbor.io | harbor | 1.19.4 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| eso.aws | object | `{"region":"eu-central-1","roleArn":"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"}` | AWS configuration (if provider is `aws`). |
| eso.aws.region | string | `"eu-central-1"` | AWS region. |
| eso.aws.roleArn | string | `"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"` | AWS role ARN for the ExternalSecretOperator to assume. |
| eso.enabled | bool | `true` | Install components of the ESO. |
| eso.generic.secretStore.providerConfig | object | `{}` | Defines SecretStore provider configuration. |
| eso.provider | string | `"aws"` | Defines provider type. One of `aws`, `generic`, or `vault`. |
| eso.secretPath | string | `"/infra/core/addons/harbor-ha"` | Defines the path to the secret in the provider. If provider is `vault`, this is the path must be prefixed with `secret/`. |
| eso.vault | object | `{"mountPath":"core","role":"harbor-ha","server":"http://vault.vault:8200"}` | Vault configuration (if provider is `vault`). |
| eso.vault.mountPath | string | `"core"` | Mount path for the Kubernetes authentication method. |
| eso.vault.role | string | `"harbor-ha"` | Vault role for the Kubernetes authentication method. |
| eso.vault.server | string | `"http://vault.vault:8200"` | Vault server URL. |
| harbor.core.configureUserSettings | string | `"{\n  \"auth_mode\": \"oidc_auth\",\n  \"oidc_name\": \"keycloak\",\n  \"oidc_endpoint\": \"https://keycloak.example.com/auth/realms/shared\",\n  \"oidc_client_id\": \"harbor\",\n  \"oidc_client_secret\": \"YOURSECRET\",\n  \"oidc_groups_claim\": \"roles\",\n  \"oidc_admin_group\": \"administrator\",\n  \"oidc_scope\": \"openid,email,profile,roles\",\n  \"oidc_auto_onboard\": \"true\",\n  \"oidc_user_claim\": \"preferred_username\"\n}\n"` |  |
| harbor.core.replicas | int | `2` |  |
| harbor.core.resources.requests.cpu | float | `0.05` |  |
| harbor.core.resources.requests.memory | string | `"150Mi"` |  |
| harbor.core.xsrfKey | string | `"somekey"` |  |
| harbor.database.external.existingSecret | string | `"harbor-pguser-harbor"` |  |
| harbor.database.external.host | string | `"harbor-primary.harbor.svc"` |  |
| harbor.database.external.port | string | `"5432"` |  |
| harbor.database.external.username | string | `"harbor"` |  |
| harbor.database.type | string | `"external"` |  |
| harbor.existingSecretAdminPassword | string | `"harbor"` |  |
| harbor.existingSecretAdminPasswordKey | string | `"HARBOR_ADMIN_PASSWORD"` |  |
| harbor.existingSecretSecretKey | string | `"harbor"` |  |
| harbor.expose.ingress.hosts.core | string | `"registry.example.com"` |  |
| harbor.expose.tls.enabled | bool | `false` |  |
| harbor.externalURL | string | `"https://registry.example.com"` |  |
| harbor.fullnameOverride | string | `"harbor"` |  |
| harbor.ipFamily.ipv6.enabled | bool | `false` |  |
| harbor.jobservice.jobLoggers[0] | string | `"database"` |  |
| harbor.jobservice.replicas | int | `2` |  |
| harbor.jobservice.resources.requests.cpu | float | `0.01` |  |
| harbor.jobservice.resources.requests.memory | string | `"50Mi"` |  |
| harbor.jobservice.secret | string | `"SomeSecret"` |  |
| harbor.metrics.enabled | bool | `true` |  |
| harbor.metrics.serviceMonitor.enabled | bool | `true` |  |
| harbor.notary.enabled | bool | `false` |  |
| harbor.persistence.enabled | bool | `true` |  |
| harbor.persistence.imageChartStorage.disableredirect | bool | `true` |  |
| harbor.persistence.imageChartStorage.s3.bucket | string | `"harbor"` |  |
| harbor.persistence.imageChartStorage.s3.existingSecret | string | `"harbor-s3"` |  |
| harbor.persistence.imageChartStorage.s3.regionendpoint | string | `"http://minio.harbor.svc.cluster.local:9000"` |  |
| harbor.persistence.imageChartStorage.type | string | `"s3"` |  |
| harbor.persistence.persistentVolumeClaim.trivy.size | string | `"5Gi"` |  |
| harbor.persistence.persistentVolumeClaim.trivy.storageClass | string | `"gp3-retain"` |  |
| harbor.persistence.resourcePolicy | string | `"keep"` |  |
| harbor.portal.replicas | int | `2` |  |
| harbor.redis.external.addr | string | `"redis-node-0.redis-headless.harbor.svc.cluster.local:26379,redis-node-1.redis-headless.harbor.svc.cluster.local:26379,redis-node-2.redis-headless.harbor.svc.cluster.local:26379"` |  |
| harbor.redis.external.password | string | `"SomeSecret"` |  |
| harbor.redis.external.sentinelMasterSet | string | `"mymaster"` |  |
| harbor.redis.type | string | `"external"` |  |
| harbor.registry.credentials.existingSecret | string | `"harbor"` |  |
| harbor.registry.credentials.username | string | `"harbor_registry_user"` |  |
| harbor.registry.registry.resources.requests.cpu | float | `0.1` |  |
| harbor.registry.registry.resources.requests.memory | string | `"300Mi"` |  |
| harbor.registry.replicas | int | `2` |  |
| harbor.registry.secret | string | `"SomeSecret"` |  |
| harbor.updateStrategy.type | string | `"Recreate"` |  |
| minio.auth.existingSecret | string | `"minio-admin-ui"` |  |
| minio.auth.forceNewKeys | bool | `true` |  |
| minio.fullnameOverride | string | `"minio"` |  |
| minio.ingress.enabled | bool | `true` |  |
| minio.ingress.hostname | string | `"minio-harbor.example.com"` |  |
| minio.mode | string | `"distributed"` |  |
| minio.persistence.size | string | `"10Gi"` |  |
| minio.provisioning.buckets[0].name | string | `"harbor"` |  |
| minio.provisioning.enabled | bool | `true` |  |
| minio.provisioning.policies[0].name | string | `"harbor"` |  |
| minio.provisioning.policies[0].statements[0].actions[0] | string | `"s3:*"` |  |
| minio.provisioning.policies[0].statements[0].effect | string | `"Allow"` |  |
| minio.provisioning.policies[0].statements[0].resources[0] | string | `"arn:aws:s3:::harbor"` |  |
| minio.provisioning.policies[0].statements[0].resources[1] | string | `"arn:aws:s3:::harbor/*"` |  |
| minio.provisioning.usersExistingSecrets[0] | string | `"centralized-minio-users"` |  |
| minio.resources.limits.memory | string | `"5000Mi"` |  |
| minio.resources.requests.cpu | string | `"200m"` |  |
| minio.resources.requests.memory | string | `"250Mi"` |  |
| oidc.enabled | bool | `false` |  |
| redis.auth.existingSecret | string | `"redis-creds"` |  |
| redis.auth.existingSecretPasswordKey | string | `"REDIS_PASSWORD"` |  |
| redis.auth.sentinel | bool | `false` |  |
| redis.fullnameOverride | string | `"redis"` |  |
| redis.master.persistence.size | string | `"1Gi"` |  |
| redis.replica.persistence.size | string | `"1Gi"` |  |
| redis.replica.resources.limits.memory | string | `"512Mi"` |  |
| redis.replica.resources.requests.cpu | string | `"50m"` |  |
| redis.replica.resources.requests.memory | string | `"100Mi"` |  |
| redis.sentinel.enabled | bool | `true` |  |
