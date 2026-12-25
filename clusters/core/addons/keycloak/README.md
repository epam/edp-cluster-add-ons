# keycloak

![Version: 3.0.0](https://img.shields.io/badge/Version-3.0.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 26.6.4](https://img.shields.io/badge/AppVersion-26.6.4-informational?style=flat-square)

A Helm chart for Keycloak

## Setup

- Database, one of:
  - `pgo.enabled: true` (default): `postgres-operator` add-on.
  - `keycloak-postgresql` add-on: set `pgo.enabled: false` and switch `keycloakx.database` to the commented block in [values.yaml](values.yaml).
- Replace `idp.example.com` in `KC_HOSTNAME`, `KC_HOSTNAME_ADMIN` and both Ingress rules.
- To publish user endpoints externally, set `keycloakx.ingress.ingressClassName: external-nginx` (`ingress-nginx-external` add-on). Keep `keycloakx.ingress.console` on `nginx`.

## Secrets

With `eso.enabled: true` (default), ESO creates the Secret from the JSON at `eso.secretPath`. With `false`, create it in the add-on namespace.

| Secret | Key | Property |
|--------|-----|----------|
| `keycloak-admin-creds` (temporary admin, first startup only) | `username`, `password` | `keycloak-admin-creds.username`, `keycloak-admin-creds.password` |

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://codecentric.github.io/helm-charts | keycloakx | 7.2.2 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| eso.aws | object | `{"region":"eu-central-1","roleArn":"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"}` | AWS configuration (if provider is `aws`). |
| eso.aws.region | string | `"eu-central-1"` | AWS region. |
| eso.aws.roleArn | string | `"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"` | AWS role ARN for the ExternalSecretOperator to assume. |
| eso.enabled | bool | `true` | Install components of the ESO. |
| eso.generic.secretStore.providerConfig | object | `{}` | Defines SecretStore provider configuration. |
| eso.provider | string | `"aws"` | Defines provider type. One of `aws`, `generic`, or `vault`. |
| eso.secretPath | string | `"/infra/core/addons/keycloak"` | Defines the path to the secret in the provider. If provider is `vault`, this is the path must be prefixed with `secret/`. |
| eso.vault | object | `{"mountPath":"core","role":"keycloak","server":"http://vault.vault:8200"}` | Vault configuration (if provider is `vault`). |
| eso.vault.mountPath | string | `"core"` | Mount path for the Kubernetes authentication method. |
| eso.vault.role | string | `"keycloak"` | Vault role for the Kubernetes authentication method. |
| eso.vault.server | string | `"http://vault.vault:8200"` | Vault server URL. |
| keycloakx.autoscaling.behavior.scaleDown.policies[0].periodSeconds | int | `300` |  |
| keycloakx.autoscaling.behavior.scaleDown.policies[0].type | string | `"Pods"` |  |
| keycloakx.autoscaling.behavior.scaleDown.policies[0].value | int | `1` |  |
| keycloakx.autoscaling.behavior.scaleDown.stabilizationWindowSeconds | int | `300` |  |
| keycloakx.autoscaling.enabled | bool | `true` |  |
| keycloakx.autoscaling.labels | object | `{}` |  |
| keycloakx.autoscaling.maxReplicas | int | `3` |  |
| keycloakx.autoscaling.metrics[0].resource.name | string | `"cpu"` |  |
| keycloakx.autoscaling.metrics[0].resource.target.averageUtilization | int | `80` |  |
| keycloakx.autoscaling.metrics[0].resource.target.type | string | `"Utilization"` |  |
| keycloakx.autoscaling.metrics[0].type | string | `"Resource"` |  |
| keycloakx.autoscaling.minReplicas | int | `1` |  |
| keycloakx.command[0] | string | `"/opt/keycloak/bin/kc.sh"` |  |
| keycloakx.command[1] | string | `"--verbose"` |  |
| keycloakx.command[2] | string | `"start"` |  |
| keycloakx.database.database | string | `"keycloak"` |  |
| keycloakx.database.existingSecret | string | `"keycloak-pguser-admin"` |  |
| keycloakx.database.hostname | string | `"keycloak-primary.security.svc"` |  |
| keycloakx.database.port | int | `5432` |  |
| keycloakx.database.username | string | `"admin"` |  |
| keycloakx.database.vendor | string | `"postgres"` |  |
| keycloakx.dbchecker.enabled | bool | `true` |  |
| keycloakx.extraEnv | string | `"# Both hostnames expect a full URL, not a bare host. Keep the scheme when\n# substituting your own domain.\n- name: KC_HOSTNAME\n  value: \"https://idp.example.com\"\n- name: KC_HOSTNAME_ADMIN\n  value: \"https://idp.example.com\"\n- name: KC_HOSTNAME_STRICT\n  value: \"false\"\n- name: KC_SPI_EVENTS_LISTENER_JBOSS_LOGGING_SUCCESS_LEVEL\n  value: \"info\"\n# Keycloak's outbound pool never expires idle connections, so the identity provider callback\n# can reuse one the network path already closed and fail with Connection reset. Expire them\n# after 30s, which still covers the token, userinfo and JWKS calls of a single callback.\n- name: KC_SPI_CONNECTIONS_HTTP_CLIENT_DEFAULT_CONNECTION_TTL_MILLIS\n  value: \"30000\"\n- name: KC_SPI_CONNECTIONS_HTTP_CLIENT_DEFAULT_MAX_CONNECTION_IDLE_TIME_MILLIS\n  value: \"30000\"\n# Credentials of the temporary admin created on first startup only.\n- name: KC_BOOTSTRAP_ADMIN_USERNAME\n  valueFrom:\n    secretKeyRef:\n      name: keycloak-admin-creds\n      key: username\n- name: KC_BOOTSTRAP_ADMIN_PASSWORD\n  valueFrom:\n    secretKeyRef:\n      name: keycloak-admin-creds\n      key: password\n"` |  |
| keycloakx.fullnameOverride | string | `"keycloakx"` |  |
| keycloakx.health.enabled | bool | `false` |  |
| keycloakx.http.relativePath | string | `"/"` |  |
| keycloakx.image.tag | string | `"26.6.4"` |  |
| keycloakx.ingress.annotations."nginx.ingress.kubernetes.io/proxy-buffer-size" | string | `"256k"` |  |
| keycloakx.ingress.console.annotations | string | `nil` |  |
| keycloakx.ingress.console.enabled | bool | `true` |  |
| keycloakx.ingress.console.ingressClassName | string | `"nginx"` |  |
| keycloakx.ingress.console.rules[0].host | string | `"idp.example.com"` |  |
| keycloakx.ingress.console.rules[0].paths[0].path | string | `"{{ tpl .Values.http.relativePath $ | trimSuffix \"/\" }}/admin"` |  |
| keycloakx.ingress.console.rules[0].paths[0].pathType | string | `"Prefix"` |  |
| keycloakx.ingress.enabled | bool | `true` |  |
| keycloakx.ingress.ingressClassName | string | `"nginx"` |  |
| keycloakx.ingress.rules[0].host | string | `"idp.example.com"` |  |
| keycloakx.ingress.rules[0].paths[0].path | string | `"{{ tpl .Values.http.relativePath $ | trimSuffix \"/\" }}/realms/"` |  |
| keycloakx.ingress.rules[0].paths[0].pathType | string | `"Prefix"` |  |
| keycloakx.ingress.rules[0].paths[1].path | string | `"{{ tpl .Values.http.relativePath $ | trimSuffix \"/\" }}/resources/"` |  |
| keycloakx.ingress.rules[0].paths[1].pathType | string | `"Prefix"` |  |
| keycloakx.ingress.rules[0].paths[2].path | string | `"{{ tpl .Values.http.relativePath $ | trimSuffix \"/\" }}/robots.txt"` |  |
| keycloakx.ingress.rules[0].paths[2].pathType | string | `"Prefix"` |  |
| keycloakx.ingress.rules[0].paths[3].path | string | `"{{ tpl .Values.http.relativePath $ | trimSuffix \"/\" }}/js/"` |  |
| keycloakx.ingress.rules[0].paths[3].pathType | string | `"Prefix"` |  |
| keycloakx.metrics.enabled | bool | `false` |  |
| keycloakx.nameOverride | string | `"keycloakx"` |  |
| keycloakx.proxy.enabled | bool | `true` |  |
| keycloakx.proxy.http.enabled | bool | `true` |  |
| keycloakx.proxy.mode | string | `"xforwarded"` |  |
| keycloakx.replicas | int | `1` |  |
| keycloakx.resources.limits.memory | string | `"2048Mi"` |  |
| keycloakx.resources.requests.cpu | string | `"50m"` |  |
| keycloakx.resources.requests.memory | string | `"512Mi"` |  |
| pgo.enabled | bool | `true` | Enables creating a new database with Postgres operator. |
