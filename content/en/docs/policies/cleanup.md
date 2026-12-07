---
title: Deletion
linkTitle: Deletion
weight: 50
description: Delete objects that should no longer exist. In progress.
---

{{% alert title="In progress" color="warning" %}}
There is no `ClusterDeletionPolicy` yet. What exists today is `deletionPolicy: Delete` on a
generation policy, which removes what that policy wrote when the policy is deleted.
{{% /alert %}}

A `ClusterDeletionPolicy` will delete objects under its own rules: what a policy wrote when the
source disappears, what has been idle for too long, what nobody claimed.

It reads the same [triggers](/docs/concepts/trigger/) as the rest of the policies. When the
conditions pass for an object, the object is deleted. A `schedule` lets it sweep what nothing is
changing, and `operations` says which events wake it up.

Until then, the only thing that goes away on its own is a generated object whose policy is removed,
which is what `deletionPolicy: Delete` in [Generation](/docs/policies/generation/) does.
