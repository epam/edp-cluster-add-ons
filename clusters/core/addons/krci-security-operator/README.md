# krci-security-operator

![Version: 0.4.0](https://img.shields.io/badge/Version-0.4.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 0.4.0](https://img.shields.io/badge/AppVersion-0.4.0-informational?style=flat-square)

A Helm chart for the KubeRocketCI krci-security-operator add-on, which imports the Trivy Operator reports of every namespace into DefectDojo

**Homepage:** <https://docs.kuberocketci.io/>

## Prerequisites

- `trivy-operator` add-on.
- DefectDojo 3.5.200 or later and an [API v2 token](https://github.com/KubeRocketCI/krci-security-operator/blob/main/docs/trivy.md#defectdojo-api-token).

## Setup

1. Set `krci-security-operator.clusterName`: required, unique per DefectDojo.
2. Provide the credentials. With `eso.enabled: true` (default), ESO reads the properties `defectdojo.url` and `defectdojo.token` at `eso.secretPath`. With `false`, create the Secret:

   ```bash
   kubectl create secret generic defectdojo-credentials -n krci-security \
     --from-literal=url=https://defectdojo.example.com \
     --from-literal=token=<api-token>
   ```

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://epam.github.io/edp-helm-charts/stable | krci-security-operator | 0.4.0 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| eso.aws | object | `{"region":"eu-central-1","roleArn":"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"}` | AWS configuration (if provider is `aws`). |
| eso.aws.region | string | `"eu-central-1"` | AWS region. |
| eso.aws.roleArn | string | `"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"` | AWS role ARN for the ExternalSecretOperator to assume. |
| eso.enabled | bool | `true` | Install components of the ESO. |
| eso.generic.secretStore.providerConfig | object | `{}` | Defines SecretStore provider configuration. |
| eso.provider | string | `"aws"` | Defines provider type. One of `aws`, `generic`, or `vault`. |
| eso.secretPath | string | `"/infra/core/addons/krci-security-operator"` | Defines the path to the secret in the provider. If provider is `vault`, this is the path must be prefixed with `secret/`. The secret holds the properties `defectdojo.url` and `defectdojo.token`. |
| eso.vault | object | `{"mountPath":"core","role":"krci-security-operator","server":"http://vault.vault:8200"}` | Vault configuration (if provider is `vault`). |
| eso.vault.mountPath | string | `"core"` | Mount path for the Kubernetes authentication method. |
| eso.vault.role | string | `"krci-security-operator"` | Vault role for the Kubernetes authentication method. |
| eso.vault.server | string | `"http://vault.vault:8200"` | Vault server URL. |
| krci-security-operator.clusterName | string | `""` | Required, no default: set it per cluster. Unique name of this cluster in the DefectDojo, a lowercase RFC 1123 DNS label. Every namespace product is named `<clusterName>/<namespace>`, and the operator closes only the tests of its own cluster. The add-on does not render while it is empty. |
| krci-security-operator.defectdojo.productType | string | `"KubeRocketCI"` | DefectDojo Product Type of the namespace products. Use one value for every cluster that writes into the same DefectDojo; a product that exists under another Product Type fails its reimports |
| krci-security-operator.defectdojo.secretName | string | `"defectdojo-credentials"` | Secret in the add-on namespace with the keys `url` and `token` of the cluster's DefectDojo |
| krci-security-operator.excludeNamespaces | list | `[]` | Glob patterns of namespaces that are skipped. The tests of an excluded namespace are closed |
| krci-security-operator.labelTags.namespace | list | `["app.edp.epam.com/tenant"]` | Keys of namespace labels copied into tags `<key>:<value>` of the namespace products. KubeRocketCI labels the namespaces of its Environments with `app.edp.epam.com/tenant=<platform namespace>`, and the KubeRocketCI Portal lists the namespace products with this tag as managed by the installation |
