---
title: Generation
linkTitle: Generation
weight: 30
description: Write the objects that should exist because something else exists.
---

A `ClusterGenerationPolicy` runs in the background. It watches resources, and when the conditions
match it writes the objects the policy defines with the labels that mark where they came from.

```yaml
apiVersion: admitik.dev/v1alpha1
kind: ClusterGenerationPolicy
metadata:
  name: namespace-baseline
spec:
  overwriteExisting: true
  deletionPolicy: Delete
  pruneOrphans: true
  triggers:
    resources:
      - group: ""
        version: v1
        resource: namespaces
  conditions:
    - name: skip-system
      engine: cel
      key: object.metadata.name != "kube-system"
      value: "true"
  objects:
    - definition:
        engine: gotmpl
        template: |
          apiVersion: v1
          kind: ResourceQuota
          metadata:
            name: default
            namespace: {{ .object.metadata.name }}
          spec:
            hard:
              pods: "50"
    - definition:
        engine: gotmpl
        template: |
          apiVersion: v1
          kind: LimitRange
          metadata:
            name: defaults
            namespace: {{ .object.metadata.name }}
          spec:
            limits:
              - type: Container
                default:
                  cpu: 500m
```

## Writing the objects

The `definition` template renders a whole Kubernetes object, YAML included, with the same context as
the conditions. Any engine works, and Go templates are usually the shortest way to fill in names and
namespaces.

`objects` is a list, written in order. A template that fails to render stops the list, and nothing is
written for that event.

## overwriteExisting

- `false` (default): the object is written once. Later changes made by people are left alone.
- `true`: every event on a watched resource renders the object again and writes it, so drift is
  corrected.

## pruneOrphans

- `false` (default): the objects stay in the cluster when the policy stops generating them.
- `true`: a worker compares what the policy generates with what it has written and deletes the
  difference.

The policy stops generating an object when the resource that triggered it goes away, when the
template renames it, or when its resource type leaves `triggers.resources`.

The worker runs every `--generation-prune-interval`, `10m` by default, and `0` disables it. It deletes
on its pass, so an object outlives its trigger for up to one interval. A generated object deleted by
hand comes back on the next event of its trigger.

## deletionPolicy

- `Keep` (default): deleting the policy leaves the generated objects in place.
- `Delete`: everything the policy wrote is removed with it.

`deletionPolicy` covers the policy going away. `pruneOrphans` covers the objects the policy stops
generating.

## Provenance

Every generated object carries three labels:

```yaml
admitik.dev/managed-by: admitik
admitik.dev/policy: default-quota
admitik.dev/policy-kind: ClusterGenerationPolicy
```

They are how the prune and `deletionPolicy: Delete` find the objects, and how you can tell what wrote
a resource.
