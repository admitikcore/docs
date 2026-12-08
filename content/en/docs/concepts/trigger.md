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

A `{{cel: ...}}` placeholder is rejected. What needs the object or another resource belongs to
[conditions](/docs/concepts/sources-and-conditions/#conditions).

## What it costs

**Admission costs requests.** Each resource trigger becomes one rule in the webhook configuration,
built from its `group`, `version`, `resource` and `operations`. `operations` narrows what the API
server sends. `name` and `namespace` do not: the request arrives and Admitik discards it afterwards.

**Background costs memory.** Admitik keeps a copy of the watched resource type in memory. A filter
narrows the copy when it holds one value:

| Filter | Copy |
| --- | --- |
| `namespace.matchList` with one value | That namespace |
| `name.matchList` with one value | That object |
| `metadata.matchLabels` | The objects with those labels |
| Everything else | The whole resource type |

Two policies with the same scope share one copy. A watch over a resource type that does not exist in
the cluster retries forever and writes to the log of the controller. Leave out what you do not have.
