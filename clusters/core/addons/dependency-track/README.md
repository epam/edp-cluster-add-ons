# dependency-track

![Version: 2.9.0](https://img.shields.io/badge/Version-2.9.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 5.2.1](https://img.shields.io/badge/AppVersion-5.2.1-informational?style=flat-square)

Requires the `postgres-operator` add-on.

Chart 2.x (Dependency-Track 5) has no in-place upgrade from 4.x. Delete the old application, the `PostgresCluster` `deptrack` and its volumes first. All data is lost.

## Before the first sync

The API server does not start without the key encryption key. A lost or changed key makes the stored secrets unreadable.

```bash
kubectl create namespace dependency-track
kubectl -n dependency-track create secret generic dependency-track-kek \
  --from-literal=kek="$(openssl rand -base64 32)"
```

## After the first start

1. In **Administration > Access Management > OpenID Connect Groups**, create a group (for example `administrator`) and map it to the team `Administrators`. Without it, Keycloak users have no permissions.
2. Create an API key for CI. Team permissions: `BOM_UPLOAD`, `PROJECT_CREATION_UPLOAD`, `VIEW_PORTFOLIO`, `VIEW_VULNERABILITY`, `VIEW_POLICY_VIOLATION`, `VIEW_BADGES`.

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://dependencytrack.github.io/helm-charts | dependency-track | 2.9.0 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| dependency-track.apiServer.extraEnv[0].name | string | `"DT_OIDC_ENABLED"` |  |
| dependency-track.apiServer.extraEnv[0].value | string | `"true"` |  |
| dependency-track.apiServer.extraEnv[1].name | string | `"DT_OIDC_CLIENT_ID"` |  |
| dependency-track.apiServer.extraEnv[1].value | string | `"deptrack"` |  |
| dependency-track.apiServer.extraEnv[2].name | string | `"DT_OIDC_ISSUER"` |  |
| dependency-track.apiServer.extraEnv[2].value | string | `"https://keycloak.example.com/auth/realms/shared"` |  |
| dependency-track.apiServer.extraEnv[3].name | string | `"DT_OIDC_USERNAME_CLAIM"` |  |
| dependency-track.apiServer.extraEnv[3].value | string | `"preferred_username"` |  |
| dependency-track.apiServer.extraEnv[4].name | string | `"DT_OIDC_USER_PROVISIONING"` |  |
| dependency-track.apiServer.extraEnv[4].value | string | `"true"` |  |
| dependency-track.apiServer.extraEnv[5].name | string | `"DT_OIDC_TEAMS_CLAIM"` |  |
| dependency-track.apiServer.extraEnv[5].value | string | `"roles"` |  |
| dependency-track.apiServer.extraEnv[6].name | string | `"DT_OIDC_TEAM_SYNCHRONIZATION"` |  |
| dependency-track.apiServer.extraEnv[6].value | string | `"true"` |  |
| dependency-track.apiServer.topology | string | `"monolith"` |  |
| dependency-track.apiServer.web.replicaCount | int | `1` |  |
| dependency-track.apiServer.web.resources.limits.cpu | string | `"2"` |  |
| dependency-track.apiServer.web.resources.limits.memory | string | `"4608Mi"` |  |
| dependency-track.apiServer.web.resources.requests.cpu | string | `"1"` |  |
| dependency-track.apiServer.web.resources.requests.memory | string | `"768Mi"` |  |
| dependency-track.database.existingSecret.name | string | `"deptrack-pguser-deptrack"` |  |
| dependency-track.database.existingSecret.passwordKey | string | `"password"` |  |
| dependency-track.database.existingSecret.usernameKey | string | `"user"` |  |
| dependency-track.database.jdbcUrl | string | `"jdbc:postgresql://deptrack-primary.dependency-track.svc:5432/deptrack?reWriteBatchedInserts=true"` |  |
| dependency-track.fileStorage.local.size | string | `"20Gi"` |  |
| dependency-track.fileStorage.provider | string | `"local"` |  |
| dependency-track.frontend.apiBaseUrl | string | `"https://deptrack.example.com"` |  |
| dependency-track.frontend.extraEnv[0].name | string | `"OIDC_ISSUER"` |  |
| dependency-track.frontend.extraEnv[0].value | string | `"https://keycloak.example.com/auth/realms/shared"` |  |
| dependency-track.frontend.extraEnv[1].name | string | `"OIDC_CLIENT_ID"` |  |
| dependency-track.frontend.extraEnv[1].value | string | `"deptrack"` |  |
| dependency-track.frontend.extraEnv[2].name | string | `"OIDC_SCOPE"` |  |
| dependency-track.frontend.extraEnv[2].value | string | `"openid profile email"` |  |
| dependency-track.frontend.extraEnv[3].name | string | `"OIDC_LOGIN_BUTTON_TEXT"` |  |
| dependency-track.frontend.extraEnv[3].value | string | `"Login with Keycloak"` |  |
| dependency-track.frontend.extraEnv[4].name | string | `"OIDC_FLOW"` |  |
| dependency-track.frontend.extraEnv[4].value | string | `"code"` |  |
| dependency-track.frontend.replicaCount | int | `1` |  |
| dependency-track.frontend.resources.limits.cpu | string | `"500m"` |  |
| dependency-track.frontend.resources.limits.memory | string | `"128Mi"` |  |
| dependency-track.frontend.resources.requests.cpu | string | `"150m"` |  |
| dependency-track.frontend.resources.requests.memory | string | `"64Mi"` |  |
| dependency-track.fullnameOverride | string | `"deptrack"` |  |
| dependency-track.ingress.annotations."kubernetes.io/ingress.class" | string | `"nginx"` |  |
| dependency-track.ingress.annotations."nginx.ingress.kubernetes.io/proxy-body-size" | string | `"10m"` |  |
| dependency-track.ingress.enabled | bool | `true` |  |
| dependency-track.ingress.hostname | string | `"deptrack.example.com"` |  |
| dependency-track.ingress.tls | list | `[]` |  |
| dependency-track.nameOverride | string | `"deptrack"` |  |
| dependency-track.secretManagement.database.kek.existingSecret.key | string | `"kek"` |  |
| dependency-track.secretManagement.database.kek.existingSecret.name | string | `"dependency-track-kek"` |  |
| dependency-track.secretManagement.database.kek.mode | string | `"config"` |  |
| dependency-track.secretManagement.provider | string | `"database"` |  |
| oidc.enabled | bool | `false` |  |
