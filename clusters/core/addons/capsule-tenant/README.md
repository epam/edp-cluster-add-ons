# KubeRocketCI Capsule tenant

1. Uncomment an owner in [krci-tenant.yaml](krci-tenant.yaml).
2. Make sure the owner's group is in `capsule.manager.options.users` in [capsule/values.yaml](../capsule/values.yaml).
3. Enable `capsule`, then `capsule-tenant`, in [apps/values.yaml](../../apps/values.yaml).
4. As the tenant owner, create the `krci` namespace.
5. Enable `kuberocketci` in [apps/values.yaml](../../apps/values.yaml).
