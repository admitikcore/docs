---
title: Trigger
linkTitle: Trigger
weight: 10
description: Which resources make a policy run, and on which events.
---

Every policy declares what wakes it up in `triggers`:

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
```

A policy reads the same block whatever it does: validating, mutating or generating.

## Resource triggers

| Field | Meaning |
| --- | --- |
| `group` | The API group. Empty means the core group |
| `version` | The version, such as `v1` |
| `resource` | The plural name, such as `deployments` |
| `operations` | Any of `CREATE`, `UPDATE`, `DELETE`, `CONNECT`, or `*` |
| `filters` | Which objects of the type reach the policy |

A policy can list as many as it needs. An object that matches any of them wakes it up, including two
entries with the same `group`, `version` and `resource` and different filters.

## operations

Validation and mutation policies require it, and the API server only sends the operations they
declare. Generation policies can leave it out: `CREATE` and `UPDATE` wake them up, and `DELETE` is
rejected.

## filters

Filters select objects by their metadata.

```yaml
filters:
  namespace:
    matchList: ["production", "staging"]
  name:
    matchRegex:
      expression: "^web-"
  metadata:
    matchLabels:
      team: core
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

The filters of one trigger are applied together: an object has to pass all of them.

Triggers take no templating engines. This stage decides whether a policy runs, and it has to answer
the same for the same object every time, so the values are literal. What needs the object or another
resource belongs to [sources](/docs/concepts/sources-and-conditions/#sources) or
[conditions](/docs/concepts/sources-and-conditions/#conditions).
