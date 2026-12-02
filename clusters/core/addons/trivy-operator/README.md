# trivy-operator

![Version: 0.37.0](https://img.shields.io/badge/Version-0.37.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 0.35.0](https://img.shields.io/badge/AppVersion-0.35.0-informational?style=flat-square)

A Helm chart for Trivy Operator - Kubernetes-native security toolkit

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://aquasecurity.github.io/helm-charts/ | trivy-operator | 0.37.0 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| eso.aws | object | `{"region":"eu-central-1","roleArn":"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"}` | AWS configuration (if provider is `aws`). |
| eso.aws.region | string | `"eu-central-1"` | AWS region. |
| eso.aws.roleArn | string | `"arn:aws:iam::012345678910:role/AWSIRSA_Shared_ExternalSecretOperatorAccess"` | AWS role ARN for the ExternalSecretOperator to assume. |
| eso.enabled | bool | `false` | Create the ExternalSecret regcred in trivy-system and list it in the ServiceAccount imagePullSecrets. Requires ESO. |
| eso.generic.secretStore.providerConfig | object | `{}` | Defines SecretStore provider configuration. |
| eso.provider | string | `"aws"` | Defines provider type. One of `aws`, `generic`, or `vault`. |
| eso.secretPath | string | `"/edp/deploy-secrets"` | Defines the path to the secret in the provider: the value of `externalSecrets.manageEDPInstallSecretsName` in edp-install, which holds the property `regcred`. If provider is `vault`, the path must be prefixed with `secret/`. |
| eso.vault | object | `{"mountPath":"core","role":"trivy-operator","server":"http://vault.vault:8200"}` | Vault configuration (if provider is `vault`). |
| eso.vault.mountPath | string | `"core"` | Mount path for the Kubernetes authentication method. |
| eso.vault.role | string | `"trivy-operator"` | Vault role for the Kubernetes authentication method. |
| eso.vault.server | string | `"http://vault.vault:8200"` | Vault server URL. |
| trivy-operator.compliance.specs[0] | string | `"eks-cis-1.4"` |  |
| trivy-operator.compliance.specs[1] | string | `"k8s-nsa-1.0"` |  |
| trivy-operator.compliance.specs[2] | string | `"k8s-pss-baseline-0.1"` |  |
| trivy-operator.compliance.specs[3] | string | `"k8s-pss-restricted-0.1"` |  |
| trivy-operator.excludeNamespaces | string | `"kube-system,kube-public,kube-node-lease,trivy-system,sentinel,krci"` |  |
| trivy-operator.nodeCollector.useNodeSelector | bool | `false` |  |
| trivy-operator.operator.accessGlobalSecretsAndServiceAccount | bool | `false` |  |
| trivy-operator.operator.builtInTrivyServer | bool | `true` |  |
| trivy-operator.operator.clusterSbomCacheEnabled | bool | `false` |  |
| trivy-operator.operator.sbomGenerationEnabled | bool | `false` |  |
| trivy-operator.operator.scanJobsConcurrentLimit | int | `3` |  |
| trivy-operator.operator.scannerReportTTL | string | `"168h"` |  |
| trivy-operator.serviceAccount.create | bool | `false` | Keep false: templates/serviceaccount.yaml renders the ServiceAccount whatever this value is; with true the chart renders a second one of the same name. |
| trivy-operator.serviceAccount.imagePullSecrets | list | `[]` | Secrets in trivy-system with the credentials of the scanned images, as `- name: <Secret>` entries, such as a copy of the Stage pull secret regcred of each KubeRocketCI installation on the cluster. |
| trivy-operator.serviceAccount.name | string | `"trivy-operator"` | Name of the ServiceAccount. Keep the name the chart gives it for the release name: trivy-operator for release trivy-operator. |
| trivy-operator.targetNamespaces | string | `""` |  |
| trivy-operator.trivy.command | string | `"rootfs"` |  |
| trivy-operator.trivy.ignoreUnfixed | bool | `true` |  |
| trivy-operator.trivy.severity | string | `"HIGH,CRITICAL"` |  |
| trivy-operator.trivy.skipDirs | string | `"/var/trivyoperator"` |  |
| trivy-operator.trivy.supportedConfigAuditKinds | string | `"Workload,Service,Role,ClusterRole,Ingress"` |  |
| trivy-operator.trivyOperator.scanJobPodTemplateContainerSecurityContext.allowPrivilegeEscalation | bool | `false` |  |
| trivy-operator.trivyOperator.scanJobPodTemplateContainerSecurityContext.capabilities.drop[0] | string | `"ALL"` |  |
| trivy-operator.trivyOperator.scanJobPodTemplateContainerSecurityContext.privileged | bool | `false` |  |
| trivy-operator.trivyOperator.scanJobPodTemplateContainerSecurityContext.readOnlyRootFilesystem | bool | `true` |  |
| trivy-operator.trivyOperator.scanJobPodTemplateContainerSecurityContext.runAsNonRoot | bool | `true` |  |
| trivy-operator.trivyOperator.scanJobPodTemplateContainerSecurityContext.runAsUser | int | `65534` |  |
| trivy-operator.trivyOperator.scanJobPodTemplatePodSecurityContext.runAsGroup | int | `65534` |  |
| trivy-operator.trivyOperator.scanJobPodTemplatePodSecurityContext.runAsNonRoot | bool | `true` |  |
| trivy-operator.trivyOperator.scanJobPodTemplatePodSecurityContext.runAsUser | int | `65534` |  |
| trivy-operator.trivyOperator.scanJobPodTemplatePodSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` |  |
| trivy-operator.trivyOperator.scanJobsInSameNamespace | bool | `false` |  |

