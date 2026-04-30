# Parasol Lab Cluster Sizing

## Why this matters

This lab combines several memory-heavy components in the same cluster:

- Red Hat OpenShift GitOps
- Red Hat OpenShift Pipelines
- Red Hat Streams for Apache Kafka
- PostgreSQL for the Parasol application
- the Parasol application itself
- GitLab running in-cluster for SCM

In the first validation attempt, a single-node OpenShift cluster with roughly 16 vCPU and 32 GiB RAM reached about 98-99% memory requests once GitOps, Pipelines, Kafka, Parasol, and GitLab were combined. That profile is not adequate for the full lab.

## Sizing summary

| Profile | Intended use | Worker capacity target | Result |
| --- | --- | --- | --- |
| Too small | Single-node workshop cluster around 16 vCPU / 32 GiB RAM | ~15.5 vCPU allocatable / ~31 GiB RAM allocatable | Not enough for the full lab with in-cluster GitLab |
| Minimum viable | Single-node lab for one person | 16 vCPU / 48 GiB RAM / 200 GiB storage | Possible with tuning and little headroom |
| Recommended | Single-node lab for reliable execution | 16 vCPU / 64 GiB RAM / 250+ GiB storage | Good balance for the full workflow |
| Preferred | Multi-node shared lab or smoother demos | 24+ vCPU / 96+ GiB RAM across workers / 300+ GiB storage | Best option if several users or retries are expected |

## Recommended cluster shape

### Recommended for a single user

| Item | Recommendation |
| --- | --- |
| OpenShift version | 4.18 or later |
| Topology | 1 worker-capable node is acceptable for a private lab |
| vCPU | 16 |
| Memory | 64 GiB |
| Persistent storage | 250 GiB or more |
| Dynamic storage class | Required |
| Internal image registry | Required |
| Route / apps domain | Required |

### Preferred for repeatable workshops

| Item | Recommendation |
| --- | --- |
| Topology | 3 worker nodes plus control plane |
| Worker CPU | 8 vCPU per worker minimum |
| Worker memory | 32 GiB per worker minimum |
| Aggregate worker capacity | 24 vCPU / 96 GiB RAM minimum |
| Persistent storage | 300 GiB or more |

## Component budget

The table below is the practical sizing budget for the lab. Values are intentionally conservative so the cluster still has headroom for platform pods.

| Component | CPU request target | Memory request target | Notes |
| --- | --- | --- | --- |
| OpenShift platform reserve | 4 vCPU | 12-14 GiB | Base platform consumption varies by cluster add-ons |
| OpenShift GitOps | 0.5-1 vCPU | 0.75-1.5 GiB | Use the default `openshift-gitops` instance or tune requests down on small clusters |
| OpenShift Pipelines | 0.5-1 vCPU | 1-2 GiB | Includes Tekton controllers, triggers, results, and eventing components |
| AMQ Streams operator + single-node Kafka | 0.5-1.25 vCPU | 1.5-2.5 GiB | Kafka node request dominates here |
| Parasol app + PostgreSQL | 0.5 vCPU | 0.75-1.25 GiB | App runtime is light; PostgreSQL and Java heap drive usage |
| GitLab in-cluster | 1-2 vCPU | 2.5-4 GiB | Webservice, Sidekiq, Gitaly, PostgreSQL, Redis, MinIO, shell, migrations |
| Safety headroom | 2 vCPU | 6-8 GiB | Needed for rescheduling, init containers, image pulls, and retries |

## Practical minimums by product

| Product | Required for this lab | Practical note |
| --- | --- | --- |
| Red Hat OpenShift | Yes | Cluster admin access needed for operator install and bootstrap |
| Red Hat OpenShift GitOps | Yes | Prefer the built-in `openshift-gitops` namespace on smaller clusters |
| Red Hat OpenShift Pipelines | Yes | Needed for the `dev -> build -> commit -> gitops-lab` promotion flow |
| Red Hat Streams for Apache Kafka | Yes | Required by Parasol messaging |
| OpenShift internal registry | Yes | Tekton pushes images there |
| Dynamic PVC provisioning | Yes | Required for PostgreSQL, Redis, Gitaly, MinIO, and GitLab/PostgreSQL PVCs |
| GitLab Operator / GitLab CE | Yes for the in-cluster SCM variant | Not a Red Hat product; OLM support is experimental |

## Storage expectations

| Consumer | Recommended size |
| --- | --- |
| Parasol PostgreSQL PVC | 1 GiB |
| GitLab PostgreSQL PVC | 8 GiB |
| GitLab Gitaly PVC | 10 GiB |
| GitLab MinIO PVC | 5-10 GiB |
| Tekton workspace PVCs | 2-5 GiB |
| Extra buffer for images and retries | 20+ GiB |

Use a storage class that supports dynamic provisioning and ReadWriteOnce volumes.

## Networking and ingress requirements

| Requirement | Needed |
| --- | --- |
| Cluster route domain | Yes |
| Public route to Parasol | Yes |
| Public route to Tekton EventListener webhook | Yes |
| Public route to GitLab webservice | Yes |
| DNS resolving `*.apps.<cluster-domain>` | Yes |

## Recommendation for the next cluster

If the goal is to run the full exercise with all tools in-cluster and without constantly tuning components, request at least:

| Resource | Recommended value |
| --- | --- |
| vCPU | 16 |
| RAM | 64 GiB |
| Storage | 250 GiB |
| OpenShift routes/apps domain | Enabled |
| Dynamic storage class | Enabled |

If the cluster will be shared or reused for multiple runs, use at least:

| Resource | Recommended value |
| --- | --- |
| Worker vCPU total | 24 |
| Worker RAM total | 96 GiB |
| Storage | 300 GiB |

## Design guidance

- Do not plan this lab on a 32 GiB single-node cluster if GitLab runs in-cluster.
- If the new cluster is still memory-constrained, reuse the default `openshift-gitops` instance instead of creating a dedicated Argo CD instance for the lab.
- Keep GitLab requests low, but do not remove headroom for migrations; the bootstrap phase is burstier than steady state.
- Treat GitLab as the dominant sizing driver once the rest of the lab is already running.
