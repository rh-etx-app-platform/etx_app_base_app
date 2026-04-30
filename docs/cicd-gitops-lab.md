# Parasol CICD + GitOps Lab

## Target flow

This lab uses:

- Red Hat OpenShift Pipelines for CI
- Red Hat OpenShift GitOps for CD
- Red Hat Streams for Apache Kafka for messaging
- GitLab hosted in-cluster as the SCM endpoint for the lab

Cluster sizing for the full in-cluster variant is documented in [cluster-sizing.md](C:/Users/sergi/git/parasol-insurance-lab/docs/cluster-sizing.md).

## Branch model

- `dev`: source branch for feature integration
- `gitops-lab`: desired-state branch watched by Argo CD

## Flow

1. A commit lands on `dev` in the in-cluster GitLab repo.
2. A GitLab webhook calls the Tekton `EventListener`.
3. Tekton clones the repo, builds the image, and pushes it to the OpenShift internal registry.
4. Tekton updates `openshift/gitops/envs/lab/kustomization.yaml` with the new image tag for the desired state.
5. Tekton commits that manifest change to `gitops-lab`.
6. Argo CD watches `gitops-lab` and reconciles the desired state into `parasol-lab`.

## Bootstrap note

The initial desired-state overlay starts with `parasol-app:latest` so the lab can bootstrap from the already available image stream. After the first `dev` push, Tekton promotes immutable commit-based tags into `gitops-lab`.

For smaller clusters, prefer reusing the default `openshift-gitops` instance instead of creating a second dedicated Argo CD control plane.

## Conflict note

GitLab is included because you explicitly requested eliminating dependency on an external repository. That overrides the earlier “Red Hat only” preference for the SCM component, while the CI, CD, cluster, runtime images, database, and Kafka stack remain Red Hat based.
