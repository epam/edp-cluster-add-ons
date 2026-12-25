# defectdojo

![Version: 1.9.65](https://img.shields.io/badge/Version-1.9.65-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 3.5.0](https://img.shields.io/badge/AppVersion-3.5.0-informational?style=flat-square)

Requires the `postgres-operator` add-on. DefectDojo 3.x open source has no SSO: keep `oidc.enabled: false`.

## Secrets

With `eso.enabled: true`, store the properties at `eso.secretPath`. A dot in a property is a JSON nesting level. With `eso.enabled: false`, create `defectdojo` and `defectdojo-valkey-specific` by hand.

| Secret | Key | Property |
|--------|-----|----------|
| `defectdojo` | `DD_ADMIN_PASSWORD` | `defectdojo.DD_ADMIN_PASSWORD` |
| `defectdojo` | `DD_SECRET_KEY` | `defectdojo.DD_SECRET_KEY` |
| `defectdojo` | `DD_CREDENTIAL_AES_256_KEY` | `defectdojo.DD_CREDENTIAL_AES_256_KEY` |
| `defectdojo` | `METRICS_HTTP_AUTH_PASSWORD` | `defectdojo.METRICS_HTTP_AUTH_PASSWORD` |
| `defectdojo-valkey-specific` | `valkey-password` | `defectdojo.redis-password` |
| `defectdojo-extrasecrets` | `DD_SOCIAL_AUTH_KEYCLOAK_SECRET` | `defectdojo.oidcClientSecret`: any value, ignored by DefectDojo 3.x |

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://raw.githubusercontent.com/DefectDojo/django-DefectDojo/helm-charts | defectdojo | 1.9.65 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| defectdojo.alternativeHosts[0] | string | `"defectdojo-django.defectdojo"` |  |
| defectdojo.celery.beat.extraEnv | list | `[{"name":"DD_CREDENTIAL_AES_256_KEY","valueFrom":{"secretKeyRef":{"key":"DD_CREDENTIAL_AES_256_KEY","name":"defectdojo"}}}]` | The chart passes `DD_CREDENTIAL_AES_256_KEY` only to uwsgi and the initializer. |
| defectdojo.celery.worker.extraEnv | list | `[{"name":"DD_CREDENTIAL_AES_256_KEY","valueFrom":{"secretKeyRef":{"key":"DD_CREDENTIAL_AES_256_KEY","name":"defectdojo"}}}]` | The chart passes `DD_CREDENTIAL_AES_256_KEY` only to uwsgi and the initializer. Without it async tasks (e.g. Jira push) decrypt stored tool credentials with the shipped default key. |
| defectdojo.dbMigrationChecker.extraEnv | list | `[{"name":"DD_CREDENTIAL_AES_256_KEY","valueFrom":{"secretKeyRef":{"key":"DD_CREDENTIAL_AES_256_KEY","name":"defectdojo"}}}]` | The chart passes `DD_CREDENTIAL_AES_256_KEY` only to uwsgi and the initializer. Without it `manage.py migrate --check` reports the shipped default key (`dojo.W003`). |
| defectdojo.django.ingress.activateTLS | bool | `false` |  |
| defectdojo.django.ingress.annotations."nginx.ingress.kubernetes.io/proxy-body-size" | string | `"1G"` |  |
| defectdojo.django.ingress.enabled | bool | `true` |  |
| defectdojo.django.mediaPersistentVolume.persistentVolumeClaim.size | string | `"2Gi"` |  |
| defectdojo.django.uwsgi.livenessProbe.initialDelaySeconds | int | `20` |  |
| defectdojo.extraConfigs.DD_CSRF_COOKIE_SECURE | string | `"True"` |  |
| defectdojo.extraConfigs.DD_SECURE_SSL_REDIRECT | string | `"False"` |  |
| defectdojo.extraConfigs.DD_SESSION_COOKIE_SECURE | string | `"True"` |  |
| defectdojo.fullnameOverride | string | `"defectdojo"` |  |
| defectdojo.host | string | `"defectdojo.example.com"` |  |
| defectdojo.initializer.run | bool | `true` |  |
| defectdojo.postgresServer | string | `"defectdojo-primary.defectdojo.svc"` |  |
| defectdojo.postgresql.auth.existingSecret | string | `"defectdojo-pguser-defectdojo"` |  |
| defectdojo.postgresql.auth.secretKeys.adminPasswordKey | string | `"password"` |  |
| defectdojo.postgresql.auth.secretKeys.userPasswordKey | string | `"password"` |  |
| defectdojo.postgresql.enabled | bool | `false` |  |
| defectdojo.site_url | string | `"https://defectdojo.example.com"` |  |
| defectdojo.valkey.auth.existingSecret | string | `"defectdojo-valkey-specific"` |  |
| defectdojo.valkey.auth.existingSecretPasswordKey | string | `"valkey-password"` |  |
| defectdojo.valkey.enabled | bool | `true` |  |
| defectdojo.valkey.persistence.size | string | `"2Gi"` |  |
| defectdojo.valkey.service.port | int | `6379` |  |
| eso.aws | object | `{"region":"eu-central-1","roleArn":"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"}` | AWS configuration (if provider is `aws`). |
| eso.aws.region | string | `"eu-central-1"` | AWS region. |
| eso.aws.roleArn | string | `"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"` | AWS role ARN for the ExternalSecretOperator to assume. |
| eso.enabled | bool | `true` | Install components of the ESO. |
| eso.generic.secretStore.providerConfig | object | `{}` | Defines SecretStore provider configuration. |
| eso.provider | string | `"aws"` | Defines provider type. One of `aws`, `generic`, or `vault`. |
| eso.secretPath | string | `"/infra/core/addons/defectdojo"` | Defines the path to the secret in the provider. If provider is `vault`, this is the path must be prefixed with `secret/`. |
| eso.vault | object | `{"mountPath":"core","role":"defectdojo","server":"http://vault.vault:8200"}` | Vault configuration (if provider is `vault`). |
| eso.vault.mountPath | string | `"core"` | Mount path for the Kubernetes authentication method. |
| eso.vault.role | string | `"defectdojo"` | Vault role for the Kubernetes authentication method. |
| eso.vault.server | string | `"http://vault.vault:8200"` | Vault server URL. |
| oidc.enabled | bool | `false` |  |
