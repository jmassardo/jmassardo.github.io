---
layout: post
title: "GitHub Actions Runner Scaling Patterns: GitHub-Hosted vs ARC"
date: 2026-04-29 10:00:00 -0500
category: Blog
tags: [github, actions, runners, kubernetes, arc, scaling, devops]
excerpt: "Scaling GitHub Actions runners requires different architectural patterns depending on whether you're using GitHub-hosted runners or Actions Runner Controller. Here's why the approaches are essentially opposite—and how to get each one right."
last_updated: 2026-12-11
---

## Introduction

When organizations start scaling GitHub Actions, they inevitably hit the question: how do we organize and scale our runners effectively? The answer depends entirely on which runner infrastructure you're using—and here's the fun part: the best practices are essentially backwards from each other.

If you're using GitHub-hosted runners (including larger runners with private networking), the pattern is: **create runners, organize them into groups, and direct workflows to the appropriate group**.

If you're using Actions Runner Controller (ARC) on Kubernetes, the pattern is: **create multiple clusters with the same runner scale set name but different runner groups**.

Let's break down why these patterns exist and how to implement each one correctly.

---

## Understanding the Core Difference

The fundamental distinction comes down to where scaling happens and who controls it.

### GitHub-Hosted Runners

GitHub manages the infrastructure. You define runner configurations, set concurrency limits, and organize runners into groups. GitHub handles provisioning, scaling, and cleanup. Your job is to direct workflows to the right resources. See [Managing larger runners](https://docs.github.com/en/actions/how-tos/manage-runners/larger-runners/manage-larger-runners) for the full configuration reference.

**Scaling model**: GitHub scales runners based on demand within your configured limits. You control access and routing through runner groups.

### Actions Runner Controller (ARC)

You manage the infrastructure. ARC runs on your Kubernetes clusters and provisions runner pods on demand. You control everything: cluster sizing, node pools, pod specs, and autoscaling behavior. See the [ARC quickstart](https://docs.github.com/en/actions/tutorials/use-actions-runner-controller/get-started) to get up and running. Use the current `gha-runner-scale-set-controller` and `gha-runner-scale-set` charts. The older community-maintained "legacy" ARC modes (`RunnerDeployment` with `HorizontalRunnerAutoscaler`) are not what this post describes and aren't supported by GitHub.

**Scaling model**: You scale by deploying more clusters or increasing node capacity. ARC handles pod lifecycle within each cluster.

---

## Pattern 1: GitHub-Hosted Runners

### The Architecture

With GitHub-hosted runners, the scaling pattern follows a top-down approach:

```text
Enterprise
└── Runner Groups (access control layer)
    └── Runners (capacity layer)
        └── Workflows (consumption layer)
```

You create runners with specific configurations (OS, size, software, networking), assign them to runner groups, and grant organizations/repositories access to those groups. Workflows then target groups by name.

### Best Practice: Direct Workflows to Runner Groups

The key insight: **workflows should target runner groups, not individual runner names**.

```yaml
# Good: Target the runner group
jobs:
  build:
    runs-on:
      group: production-linux-runners

# Also good: Target group plus a runner label
jobs:
  build:
    runs-on:
      group: production-linux-runners
      labels: ubuntu-24.04-4core
```

When you combine `group` and `labels`, a runner must satisfy both. Larger runners are automatically assigned a workflow label that matches the **runner name** you chose when creating it (here, a runner named `ubuntu-24.04-4core`). Generic labels like `ubuntu-latest` or `4-core` won't match a larger runner, and the job will sit in the queue. See [Running jobs on larger runners](https://docs.github.com/en/actions/how-tos/manage-runners/larger-runners/use-larger-runners).

Why runner groups instead of runner names?

1. **Flexibility**: Add or remove runners from a group without changing workflows
2. **Access control**: Manage which orgs/repos can use which resources
3. **Failover**: If one runner is busy, jobs route to another in the group
4. **Maintenance**: Take runners offline for updates without workflow changes

### Organizing Runner Groups

Structure your groups around access patterns and capabilities. See [Managing access to self-hosted runners using groups](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/manage-access) for setup instructions - the same runner group concepts apply to both GitHub-hosted larger runners and self-hosted runners.

```text
Enterprise Runner Groups
├── general-purpose (all orgs, public repos)
├── private-network (selected orgs, internal resources)
├── high-compute (selected repos, large builds)
└── production-deploy (restricted repos, deployment access)
```

Each group can contain multiple runners with the same or different configurations. The group is your unit of access control; the runners are your unit of capacity. Groups are flat: a group contains runners (or ARC scale sets), not other groups, and each runner belongs to exactly one group. Enterprise-level groups are shared down to selected organizations, but there's no parent/child group hierarchy to target.

### Scaling GitHub-Hosted Runners

To scale capacity:

1. **Increase concurrency limits** on existing runners - see [Configuring autoscaling for larger runners](https://docs.github.com/en/actions/how-tos/manage-runners/larger-runners/manage-larger-runners#configuring-autoscaling-for-larger-runners)
2. **Add more runners** to existing groups
3. **Create new groups** for new access patterns or capabilities

The scaling lever is always on the runner/group side, not the workflow side.

---

## Pattern 2: Actions Runner Controller (ARC)

### The Architecture

With ARC, the scaling pattern is essentially inverted:

```text
Kubernetes Clusters (capacity layer)
└── Runner Scale Sets (identity layer)
    └── Runner Groups (access control layer)
        └── Workflows (consumption layer)
```

Here's the critical difference: you create **multiple clusters with the same runner scale set name** but register them to **different runner groups**.

### Why This Pattern?

ARC's scaling is tied to Kubernetes cluster capacity. Each cluster has:

- Node limits (how many VMs can run)
- Pod density limits (runners per node)
- Resource constraints (CPU, memory per runner)

When you hit a cluster's capacity, you can't just "add more runners" like you can with GitHub-hosted. You need to add more clusters or scale node capacity. But here's the problem: if every cluster has a uniquely named scale set, your workflows need to know which cluster to target.

The solution: **same scale set name across clusters, different runner groups**.

This is explicitly supported in the [official documentation](https://docs.github.com/en/enterprise-cloud@latest/actions/how-tos/manage-runners/use-actions-runner-controller/deploy-runner-scale-sets#high-availability-and-automatic-failover):

> Runner scale set names are unique within the runner group they belong to. If you want to deploy multiple runner scale sets with the same name, they must belong to different runner groups.

### Best Practice: Consistent Names, Different Groups

Using the official Helm chart configuration (full options in [values.yaml](https://github.com/actions/actions-runner-controller/blob/master/charts/gha-runner-scale-set/values.yaml)):

```yaml
# Cluster A - Region: East US (values-east.yaml)
runnerScaleSetName: "arc-linux-runners"
runnerGroup: "arc-cluster-east"
githubConfigUrl: "https://github.com/your-org"

maxRunners: 30
minRunners: 2

template:
  spec:
    containers:
      - name: runner
        image: ghcr.io/actions/actions-runner:latest
        resources:
          limits:
            cpu: "2"
            memory: "4Gi"
```

```yaml
# Cluster B - Region: West US (values-west.yaml)
runnerScaleSetName: "arc-linux-runners"  # Same name!
runnerGroup: "arc-cluster-west"          # Different group!
githubConfigUrl: "https://github.com/your-org"

maxRunners: 30
minRunners: 2

template:
  spec:
    containers:
      - name: runner
        image: ghcr.io/actions/actions-runner:latest
        resources:
          limits:
            cpu: "2"
            memory: "4Gi"
```

The `values.yaml` excerpts above omit authentication. In practice you'll also set `githubConfigSecret` to a Kubernetes secret holding GitHub App credentials (preferred over a PAT). See [Authenticating ARC to the GitHub API](https://docs.github.com/en/actions/how-tos/manage-runners/use-actions-runner-controller/authenticate-to-the-api).

Deploy each with Helm. Install the controller first in every cluster, and pin both charts to the same version so the controller and scale set CRDs match (`0.15.1` was current at the time of this update; check the [ARC releases](https://github.com/actions/actions-runner-controller/releases) before you install):

```bash
ARC_VERSION="0.15.1"

# Run in each cluster: the controller
helm install arc \
  --namespace arc-systems \
  --create-namespace \
  --version "${ARC_VERSION}" \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller

# Cluster A: the scale set
helm install arc-linux-runners \
  --namespace arc-runners \
  --create-namespace \
  --version "${ARC_VERSION}" \
  --values values-east.yaml \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set

# Cluster B: the scale set
helm install arc-linux-runners \
  --namespace arc-runners \
  --create-namespace \
  --version "${ARC_VERSION}" \
  --values values-west.yaml \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set
```

The examples use `ghcr.io/actions/actions-runner:latest` for brevity. In production, pin the runner image to a specific version (or digest) and roll it forward deliberately, since self-hosted runners that fall too far behind the current runner release stop receiving jobs.

### How It Works: Job Distribution

When both scale sets match a job's `runs-on` selector and have access to the repository, either can pick up the job. GitHub handles assignment; don't count on even distribution or geographic affinity. If a cluster goes down, the other scale set can still accept queued jobs that match it. Jobs pinned to the unavailable group can't use the other cluster, and a job already running on the failed cluster isn't migrated.

This gives you:
- **Resilience**: Shared targets leave an eligible scale set for new work during a cluster outage
- **Geographic distribution**: Run jobs closer to your resources
- **Capacity headroom**: Scale by adding clusters, not reconfiguring workflows

### How Workflows Target ARC Runners

With this pattern, workflows can target either:

**Option A: Target a specific cluster via runner group**

```yaml
jobs:
  build:
    runs-on:
      group: arc-cluster-east
```

ARC scale sets don't get the classic `self-hosted`, `linux`, `x64` labels automatically, so don't add them to `runs-on` unless you've configured them yourself (see Option C).

**Option B: Target the scale set name directly**

If both runner groups have access to the same repos, you can use the scale set name in `runs-on`:

```yaml
jobs:
  build:
    runs-on: arc-linux-runners
```

Either eligible scale set can pick up these jobs; GitHub doesn't promise a first-capacity routing order.

**Option C: Target shared labels with `runnerScaleSetLabels`**

Runner groups can't be nested, so there's no "parent group" that spans both regions. With [ARC 0.14.0 or later](https://docs.github.com/en/actions/concepts/runners/runner-scale-sets), give both scale sets the same labels in their Helm values and target those labels. This lets you route by capability (GPU, private network) rather than by scale set name:

```yaml
# Add to both values-east.yaml and values-west.yaml
runnerScaleSetLabels:
  - linux
  - x64
  - private-network
```

```yaml
jobs:
  build:
    runs-on: [linux, x64, private-network]
```

As with Option B, both runner groups must grant access to the repositories that use these labels. See [Using ARC runners in a workflow](https://docs.github.com/en/actions/how-tos/manage-runners/use-actions-runner-controller/use-arc-in-a-workflow).

### Scaling ARC

To scale capacity:

1. **Adjust `maxRunners`/`minRunners`** in your Helm values - see [Setting the maximum and minimum number of runners](https://docs.github.com/en/enterprise-cloud@latest/actions/how-tos/manage-runners/use-actions-runner-controller/deploy-runner-scale-sets#setting-the-maximum-and-minimum-number-of-runners)
2. **Scale Kubernetes nodes** in existing clusters
3. **Deploy additional clusters** with the same scale set name (different runner group) - see [High availability and automatic failover](https://docs.github.com/en/enterprise-cloud@latest/actions/how-tos/manage-runners/use-actions-runner-controller/deploy-runner-scale-sets#high-availability-and-automatic-failover)
4. **Grant every regional runner group access to the same orgs/repos**, and target the shared scale set name or shared `runnerScaleSetLabels` for unified workflow targeting

The scaling lever is on the infrastructure side (clusters), not the workflow side.

---

## Comparing the Patterns

| Aspect | GitHub-Hosted | ARC |
|--------|---------------|-----|
| **Scaling unit** | Runner/concurrency | Kubernetes cluster + `maxRunners` |
| **Identity granularity** | Individual runner | Scale set name (unique per group) |
| **Access control** | Runner groups | Runner groups |
| **Workflow targeting** | Group name (recommended) | Group name or scale set name |
| **Adding capacity** | Add runners to group | Add clusters with same scale set name |
| **Who manages infra** | GitHub | You |
| **Autoscaling** | Automatic (GitHub-managed) | Listener-based (within `minRunners`/`maxRunners`) |
| **HA pattern** | Multiple runners in group | Same name, different groups across clusters |

### Mental Model

**GitHub-hosted**: Think of runner groups as pools. You fill pools with runners. Workflows draw from pools.

**ARC**: Think of clusters as capacity zones. You name zones consistently, and each zone lives in its own runner group. Workflows target the shared name (or shared labels) to span zones, or a single group to pin to one zone.

---

## Common Anti-Patterns

### GitHub-Hosted Anti-Patterns

**❌ Targeting specific runner names in workflows**

```yaml
# Bad: Coupled to specific runner
runs-on: my-specific-runner-name
```

This creates brittleness. If that runner goes offline, jobs fail. Use groups instead.

**❌ One runner per group**

Creates unnecessary management overhead and eliminates failover benefits.

**❌ Ignoring concurrency limits**

Queued jobs aren't scaling—they're waiting. Monitor queue depth and increase concurrency.

### ARC Anti-Patterns

**❌ Unique scale set names per cluster without runner groups**

```yaml
# Bad: Now workflows need to know cluster details
# Cluster A values.yaml
runnerScaleSetName: "linux-runners-east"
# Cluster B values.yaml  
runnerScaleSetName: "linux-runners-west"
```

This leaks infrastructure details into workflows and complicates scaling. When you add Cluster C, you have to update workflows.

**❌ Same runner group for multiple scale sets with the same name**

Per the docs: "Runner scale set names are unique within the runner group they belong to." You'll get registration conflicts.

**❌ Single cluster for all workloads**

You'll hit Kubernetes limits (nodes, pods, API server) before you hit GitHub's job limits. Plan for multi-cluster from the start.

**❌ Ignoring `maxRunners` and `minRunners`**

Without `maxRunners`, a burst of jobs can overwhelm your cluster. Without `minRunners`, cold starts delay job pickup. Tune these based on your workload patterns.

**❌ No runner groups, just labels**

Labels work for routing but don't give you the access control granularity of groups. Use runner groups to control which orgs/repos can use which scale sets.

---

## Hybrid Scenarios

Many enterprises use both GitHub-hosted and ARC runners. The patterns still apply—just keep them separate:

```yaml
jobs:
  build:
    runs-on:
      group: github-hosted-builders  # GitHub-hosted
  
  deploy:
    runs-on:
      group: arc-production-cluster  # ARC in private network
    needs: build
```

Use GitHub-hosted for general compute and ARC for specialized workloads requiring:

- Private network access
- Custom hardware (GPUs, ARM)
- Specific compliance requirements
- Cost optimization at scale

On cost, check current numbers rather than old assumptions. GitHub cut GitHub-hosted runner prices by up to 39% on January 1, 2026, and the separately announced $0.002 per-minute platform charge for self-hosted runners was [postponed](https://github.com/resources/insights/2026-pricing-changes-for-github-actions). Today self-hosted runner usage, including ARC, [is still free](https://docs.github.com/en/billing/concepts/product-billing/github-actions) from a GitHub billing perspective, so your ARC cost is your Kubernetes bill plus the people who run it. Compare that against current hosted and larger-runner rates before deciding.

As a best practice from the [ARC documentation](https://docs.github.com/en/enterprise-cloud@latest/actions/how-tos/manage-runners/use-actions-runner-controller/deploy-runner-scale-sets#using-arc-across-organizations): create a unique namespace for each organization, or even each runner scale set, to maximize isolation and security.

---

## Takeaways

- **GitHub-hosted**: Create runners, organize into groups, target groups from workflows. Scale by adding runners or increasing concurrency.
- **ARC**: Create clusters with consistent scale set names, assign to different runner groups, target the shared scale set name (or shared labels) from workflows. Scale by adding clusters.
- **Both patterns**: Runner groups are your access control and routing layer. Use them consistently.
- **Key insight**: ARC scale set names must be unique *within a runner group*, not globally. This enables the multi-cluster HA pattern.
- **Avoid**: Coupling workflows to specific runner names or infrastructure details. Let groups abstract the underlying capacity.

The patterns are opposite because the scaling models are opposite. GitHub-hosted scales within a managed platform; ARC scales across your managed clusters. Once you internalize this difference, the best practices make sense.

---

*Questions about runner scaling or managing ARC across clusters? Find me on [LinkedIn](https://www.linkedin.com/in/jenna-massardo/), [Bluesky](https://bsky.app/profile/jmassardo.bsky.social), or [GitHub](https://github.com/jmassardo).*
