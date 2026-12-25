# keda-tenants

![Version: 0.2.0](https://img.shields.io/badge/Version-0.2.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 0.1.0](https://img.shields.io/badge/AppVersion-0.1.0-informational?style=flat-square)

## Prerequisites

- `keda` add-on.
- `trigger: prometheus`: Prometheus at `http://prom-prometheus.monitoring.svc:9090` (`prometheus-operator` add-on) and NGINX Ingress Controller metrics. A workload wakes on a pod created in its namespace, or on requests to the Portal Ingress, within `timeInterval` seconds.
- `trigger: krci-env-daemon`: `krci-env-daemon` add-on. Enable in the order of its README.

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| cooldownPeriod | int | `300` | Idle period in seconds before KEDA scales the workload down to the minimum replica count. |
| gitProviders | list | `["github"]` | https://github.com/epam/edp-install/blob/master/deploy-templates/values.yaml#L2 |
| kedaTenants.namespaces | list | `["krci"]` | This value specifies the namespaces where KubeRocketCI deployed. |
| krciEnvDaemon.scalerAddress | string | `"krci-env-daemon.krci-env-daemon.svc:9090"` | Address of the krci-env-daemon scaler: Service krci-env-daemon in the namespace krci-env-daemon, port 9090. |
| krciEnvDaemon.workloads | list | `["cd-pipeline-operator","codebase-operator","krci-portal","tekton-interceptor"]` | Deployments KEDA scales in every tenant namespace when `trigger` is `krci-env-daemon`. The event listener `el-edp-<provider>` of each of `gitProviders` is added and starts after `tekton-interceptor` is Ready. |
| maxReplicaCount | int | `1` | Maximum number of replicas for the scaled workload. |
| minReplicaCount | int | `0` | Minimum number of replicas for the scaled workload. |
| pollingInterval | int | `30` | Interval in seconds for KEDA to poll the triggers: Prometheus, or the krci-env-daemon scaler. |
| thresholdPods | int | `1` | Number of newly created pods within the lookback window required to trigger scaling. |
| thresholdRequests | int | `1` | Number of matching HTTP requests within the lookback window required to trigger scaling. |
| timeInterval | string | `"3600"` | Lookback window for activity metrics, in seconds. |
| trigger | string | `"prometheus"` | What wakes the tenant workloads. `prometheus`: the triggers above, on recently created pods and on NGINX Ingress requests. `krci-env-daemon`: the external-push scaler of the krci-env-daemon add-on, which wakes an environment on its first request through Envoy Gateway; every namespace in `kedaTenants.namespaces` then needs an entry in that add-on's `environments`. |
