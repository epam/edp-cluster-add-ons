# krci-env-daemon

![Version: 0.2.0](https://img.shields.io/badge/Version-0.2.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 0.2.0](https://img.shields.io/badge/AppVersion-0.2.0-informational?style=flat-square)

A Helm chart for the KubeRocketCI krci-env-daemon add-on, which wakes KEDA-scaled environments on their first request through Envoy Gateway

**Homepage:** <https://docs.kuberocketci.io/>

## Prerequisites

- `envoy-gateway` and `envoy-gateway-resources` add-ons (Envoy Gateway v1.9 or later). Environments are served by HTTPRoutes on `main-gateway`.
- `keda` add-on (KEDA 2.17 or later).

## Turn on

1. Enable this add-on with an `environments` entry for each namespace in keda-tenants `kedaTenants.namespaces`.
2. `envoy-gateway-resources`: set `krciEnvDaemon.enabled: true`. Not before step 1.
3. `keda-tenants`: set `trigger: krci-env-daemon`.

Turn off in reverse order.

An open Portal tab keeps its environment awake. Other limitations: [krci-env-daemon](https://github.com/KubeRocketCI/krci-env-daemon).

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://epam.github.io/edp-helm-charts/stable | krci-env-daemon | 0.2.0 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| krci-env-daemon.environments | list | `[{"namespace":"krci"}]` | The environments the daemon serves, one per namespace of keda-tenants `kedaTenants.namespaces`. `namespace` gives the daemon read access. `route` (the environment's krci-portal HTTPRoute) and `hostnames` (the hosts of that route) add the waiting page shown while the environment starts. |
| krci-env-daemon.idle | string | `"15m"` | How long an environment stays awake after its last request through the gateway or its last running pipeline. KEDA scales its workloads to zero a keda-tenants `cooldownPeriod` later. |
