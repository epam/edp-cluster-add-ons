# krci-events: Platform Notifications

The `krci-events` add-on routes platform events to the KRCI portal and Microsoft Teams. It requires the `argo-events` add-on in the same namespace. All settings are in [values.yaml](../clusters/core/addons/krci-events/values.yaml).

- `eventTypes`: the event to match (`ceType`, `matchData`) and the notification fields to extract.
- `destinations`: the delivery endpoint and its `routes` (`eventTypes` names). Each enabled destination renders one Sensor `notify-<name>`.

`*Template` values are Sprig templates that Argo Events renders against `.Input.header` and `.Input.body`.

## Enable a destination

Set `destinations.<name>.enabled: true`, then provide its secret:

- `portal`: Secret `portal-events-token`, key `token`, in the add-on namespace. Set the same value as `INTERNAL_EVENTS_TOKEN` of the portal.
- `msteams`: `webhookUrl` (Power Automate Workflows webhook) and `linkFallbackUrl`. The URL contains its credential and cannot come from a Secret: supply it from a private values source.

## Add an event type

1. Copy the `build-failed` entry of `eventTypes` under a new key.
2. Set `ceType`, `matchData` and `notification`.
3. Add the key to `routes` of each destination.

- Escape dots in label keys of `matchData` paths: `body.pipelineRun.metadata.labels.app\.edp\.epam\.com/pipelinetype`.
- Use templates with a default for optional fields. A missing `dataKey` aborts the trigger.
- `idTemplate` is the portal deduplication key. It must return the same value on redelivery.
- Card button: `buttonLinkKind: pipelineUrl` uses the Tekton `pipelineUrl` parameter, else `linkFallbackUrl`. `buttonLinkKind: template` uses `buttonLinkTemplate`.

## Add a destination

Add an entry under `destinations` with `enabled`, `kind` (`portal` or `msteams-card`), `routes`, `retryStrategy`, and the fields of its kind. A new `kind` requires changes in `templates/_helpers.tpl` and `templates/sensors.yaml`.

## Send events from other producers

```text
POST http://tekton-events-eventsource-svc.<namespace>.svc:12000/tekton
Ce-Type: <event type matched by ceType>
Ce-Time: <RFC3339>
Content-Type: application/json
```

Add an event type whose templates read the fields of the body.

## Test

Requires the `msteams` destination enabled. For `portal`, change the label in the last command.

```bash
kubectl run curl-test -i --rm --restart=Never -n argo-events \
  --image=curlimages/curl:8.9.1 --command -- sh -c \
  'curl -s -X POST -H "Content-Type: application/json" \
     -H "Ce-Id: smoke-$(date +%s)" -H "Ce-Type: dev.tekton.event.pipelinerun.failed.v1" \
     -H "Ce-Source: /smoke" -H "Ce-Specversion: 1.0" \
     -d "{\"pipelineRun\":{\"metadata\":{\"name\":\"smoke\",\"namespace\":\"krci\",\"uid\":\"smoke-1\",\"labels\":{\"app.edp.epam.com/pipelinetype\":\"build\"}}}}" \
     http://tekton-events-eventsource-svc:12000/tekton'
kubectl logs -n argo-events -l sensor-name=notify-msteams --tail=100
```

A successful trigger in the Sensor log does not confirm that Teams accepted the card. Check the channel.
