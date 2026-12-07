---
title: Trigger
linkTitle: Trigger
weight: 10
description: Which resources make a policy run, and on which events.
---

Every policy declares what wakes it up, in `triggers`:

```yaml
triggers:
  resources:
    - group: apps
      version: v1
      resource: deployments
      operations: [CREATE, UPDATE]
      filters:
        namespace:
          matchList: [production]
  schedules:
    - "0 3 * * *"
```

- `resources` are the resource types whose events wake the policy up.
- `schedules` are cron expressions that wake it up with no object in the context.

A policy reads the same block whatever it does: validating, mutating or generating.

## Resource triggers

| Field | Meaning |
| --- | --- |
| `group` | The API group. Empty means the core group |
| `version` | The version, such as `v1` |
| `resource` | The plural name, such as `deployments` |
| `operations` | Any of `CREATE`, `UPDATE`, `DELETE`, `CONNECT`, or `*` |
| `filters` | Which objects of the type reach the policy |

A policy can list as many resource triggers as it needs, including two entries with the same
`group`, `version` and `resource` and different filters. Two entries of the same type work as two
searches: an object that matches either one wakes the policy up.

## Filters

Filters select objects by their metadata. They take plain values, never expressions: what needs the
object or another resource to be resolved belongs to [conditions](/docs/concepts/sources-and-conditions/#conditions).
A `{{cel: ...}}` placeholder in a trigger is an error, not a filter that never matches. Sources keep
theirs, because there the object that woke the policy is already in hand.

```yaml
filters:
  namespace:
    matchList: ["production", "staging"]
  name:
    matchRegex:
      expression: "^web-"
      negative: false
  metadata:
    matchLabels:
      team: core
    matchAnnotations:
      owner: platform
```

| Filter | Meaning |
| --- | --- |
| `namespace.matchList` | The namespace is one of these |
| `namespace.matchRegex` | The namespace matches the expression |
| `name.matchList` | The name is one of these |
| `name.matchRegex` | The name matches the expression |
| `metadata.matchLabels` | Every label is present with its value |
| `metadata.matchAnnotations` | Every annotation is present with its value |

`matchList` wins over `matchRegex` in the same block. `negative` inverts the result of the
expression, and it is `false` when left out.

The filters of one trigger are applied together: an object has to pass all of them to reach the
policy.

## Which kinds accept what

| Kind | `resources` | `schedules` | `operations` |
| --- | --- | --- | --- |
| `ClusterValidationPolicy` | required | no | required |
| `ClusterMutationPolicy` | required | no | required |
| `ClusterGenerationPolicy` | required | no | optional, `CREATE` and `UPDATE` by default |
| `ClusterDeletionPolicy` | optional | optional | optional |

A policy needs at least one of `resources` or `schedules`. A deletion policy can be both: it runs
when the objects it watches change, and it sweeps on its schedule.

## What it costs

**Admission costs requests.** Each resource trigger becomes one rule in the webhook configuration,
built from its `group`, `version`, `resource` and `operations`. Every matching request is evaluated,
so each trigger adds work to the cluster.`operations` narrows what the API server sends, and
`name` and `namespace` do not: the request arrives and Admitik decides afterwards.

**Background costs memory.** To notice that an object appeared or changed, Admitik keeps a copy of
the resource type in memory, updated with every change. The copy is narrowed when a filter leaves no
room for doubt:

| Filter | Narrowing |
| --- | --- |
| `namespace.matchList` with one value | The watch covers that namespace |
| `name.matchList` with one value | The watch covers that object |
| `metadata.matchLabels` | The watch covers the objects with those labels |
| Everything else | The watch covers the whole resource type |

A narrowed watch holds fewer objects, and two policies with the same scope share one copy. A watch
over a resource type that does not exist in the cluster retries forever and writes to the log of the
controller. Leave out what you do not have.
