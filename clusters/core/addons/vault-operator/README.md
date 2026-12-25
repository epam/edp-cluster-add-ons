# vault-operator

![Version: 1.24.1](https://img.shields.io/badge/Version-1.24.1-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 1.24.1](https://img.shields.io/badge/AppVersion-1.24.1-informational?style=flat-square)

A Helm chart for Vault Operator

Deploys Vault through the Bank-Vaults operator.

## Prerequisites

- Deploy into the namespace `vault`. Templates hardcode it.
- `postgres-operator` add-on (`vault.pgo.enabled: true`, default).

## External database

Set `vault.pgo.enabled: false` and create the Secret named in `vault.database.secretName`:

```bash
kubectl create secret generic vault-pguser-vault -n vault \
  --from-literal=host=<host> \
  --from-literal=port=<port> \
  --from-literal=user=<user> \
  --from-literal=password=<password> \
  --from-literal=dbname=<database> \
  --from-literal=uri=<connection-uri>
```

## Roles and secret engines

- Each `vault.roles` entry creates a role on the auth mount `in-cluster` and a policy of the same name: `read` and `list` on `path` and its `metadata` path.
- `vault.extraSecrets` is a list: keep the `secret` entry when adding mounts.

## OIDC with Keycloak

Requires the `keycloak-operator` and `kuberocketci-rbac` add-ons.

1. Create the client Secret. The add-on has no ExternalSecret for it.

   ```bash
   kubectl create secret generic keycloak-client-vault-secret -n vault \
     --from-literal=clientSecret=<clientSecret>
   ```

2. Set `vault.oidc.enabled: true`, `issuer_url`, `discovery_url` and `groups`.

## Remote cluster

1. On the remote cluster, install the [vault-remote-rbac](../../../prod/addons/vault-remote-rbac) add-on.
2. On the remote cluster, read the token:

   ```bash
   kubectl get secret vault-reader-token -n vault -o jsonpath='{.data.token}' | base64 -d
   ```

3. On the Vault cluster, store it:

   ```bash
   kubectl create secret generic <secretName> -n vault \
     --from-literal=TOKEN_REVIEWER_JWT=<token>
   ```

4. Add an entry to `vault.remoteCluster`: `name` (auth mount path), `host`, `cert`, `secretName`, `roles`.

Client manifests: [eso_remote_example](eso_remote_example).

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| oci://ghcr.io/bank-vaults/helm-charts | vault-operator | 1.24.1 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| vault-operator.bankVaults.image.repository | string | `"ghcr.io/bank-vaults/bank-vaults"` | Bank-Vaults image repository. |
| vault-operator.bankVaults.image.tag | string | `"v1.33.2"` | Bank-Vaults image tag (pinned to supported Bank-Vaults version). |
| vault-operator.fullnameOverride | string | `""` | A name to substitute for the full names of resources. |
| vault-operator.image.bankVaultsRepository | string | `""` | Bank-Vaults image repository **Deprecated:** use `bankVaults.image.repository` instead. |
| vault-operator.image.bankVaultsTag | string | `""` | Bank-Vaults image tag **Deprecated:** use `bankVaults.image.tag` instead. |
| vault-operator.image.imagePullSecrets | list | `[]` | Reference to one or more secrets to be used when [pulling images](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/#create-a-pod-that-uses-your-secret) (from private registries). (`global.imagePullSecrets` is also supported) |
| vault-operator.image.pullPolicy | string | `"IfNotPresent"` | [Image pull policy](https://kubernetes.io/docs/concepts/containers/images/#updating-images) for updating already existing images on a node. |
| vault-operator.image.repository | string | `"ghcr.io/bank-vaults/vault-operator"` | Name of the image repository to pull the container image from. |
| vault-operator.image.tag | string | `""` | Image tag override for the default value (chart appVersion). |
| vault-operator.nameOverride | string | `""` | A name in place of the chart name for `app:` labels. |
| vault-operator.pdb.create | bool | `true` | Create pod disruption budget if replicaCount > 1. |
| vault-operator.pdb.minAvailable | int | `1` | Min available for PDB. |
| vault-operator.replicaCount | int | `1` | Number of replicas (pods) to launch. |
| vault-operator.syncPeriod | string | `"5m"` |  |
| vault-operator.watchNamespace | string | `"vault"` | The namespace where the operator watches for vault CR objects. If not defined all namespaces are watched. |
| vault.bankVaultsContainer.image | string | `"ghcr.io/bank-vaults/bank-vaults"` |  |
| vault.bankVaultsContainer.tag | string | `"v1.33.2"` |  |
| vault.database.dbNameKey | string | `"dbname"` |  |
| vault.database.hostKey | string | `"host"` |  |
| vault.database.passwordKey | string | `"password"` |  |
| vault.database.portKey | string | `"port"` |  |
| vault.database.secretName | string | `"vault-pguser-vault"` |  |
| vault.database.userKey | string | `"user"` |  |
| vault.extraPolicies | list | `[]` |  |
| vault.extraSecrets[0].description | string | `"General secrets for krci-project and addons-project"` |  |
| vault.extraSecrets[0].options.version | int | `2` |  |
| vault.extraSecrets[0].path | string | `"secret"` |  |
| vault.extraSecrets[0].type | string | `"kv"` |  |
| vault.ingress.host | string | `"vault.core.kuberocketci.io"` |  |
| vault.oidc.clientSecret | string | `"keycloak-client-vault-secret"` |  |
| vault.oidc.client_id | string | `"vault"` |  |
| vault.oidc.discovery_url | string | `"https://keycloak.example.com/realms/<realm_name>"` |  |
| vault.oidc.enabled | bool | `false` |  |
| vault.oidc.groups[0].name | string | `"administrator"` |  |
| vault.oidc.groups[0].policies[0] | string | `"vault-admin"` |  |
| vault.oidc.groups[1].name | string | `"developer"` |  |
| vault.oidc.groups[1].policies[0] | string | `"vault-ro"` |  |
| vault.oidc.issuer_url | string | `"https://keycloak.example.com/realms/<realm_name>"` |  |
| vault.pgo.enabled | bool | `true` |  |
| vault.remoteCluster | list | `[]` |  |
| vault.replicaCount | int | `1` |  |
| vault.roles[0].extraPolicies | list | `[]` |  |
| vault.roles[0].name | string | `"krci-reader"` |  |
| vault.roles[0].namespace | string | `"krci"` |  |
| vault.roles[0].path | string | `"secret/data/krci"` |  |
| vault.roles[0].serviceAccount | string | `"externalsecrets-vault"` |  |
| vault.roles[1].extraPolicies | list | `[]` |  |
| vault.roles[1].name | string | `"nexus"` |  |
| vault.roles[1].namespace | string | `"nexus"` |  |
| vault.roles[1].path | string | `"secret/data/addons/nexus"` |  |
| vault.roles[1].serviceAccount | string | `"nexus"` |  |
| vault.roles[2].extraPolicies | list | `[]` |  |
| vault.roles[2].name | string | `"sonar"` |  |
| vault.roles[2].namespace | string | `"sonar"` |  |
| vault.roles[2].path | string | `"secret/data/addons/sonar"` |  |
| vault.roles[2].serviceAccount | string | `"sonar"` |  |
| vault.vaultContainer.image | string | `"hashicorp/vault"` |  |
| vault.vaultContainer.tag | string | `"1.15.2"` |  |
