# OpenShift Lab Setup

This folder contains the workload layer for the Parasol lab. The full lab now expects GitOps and Tekton to sit in front of it.

Resources included:

- `Project` named `parasol-lab`
- PostgreSQL 15
- Red Hat Streams for Apache Kafka operator installation
- a single-node AMQ Streams Kafka cluster for the email flow
- app `Deployment`, `Service`, and `Route`
- Tekton pipeline resources through `openshift/gitops/envs/lab`
- Argo CD bootstrap manifests through `openshift/bootstrap`

The app runtime sets `KAFKA_SECURITY_PROTOCOL=PLAINTEXT` for the lab so it can connect to an internal AMQ Streams listener without SASL.

Before applying the namespaced resources, set non-sensitive placeholders to real values in your shell and create the lab secret from those values:

```powershell
$env:POSTGRESQL_USER = "parasol"
$env:POSTGRESQL_PASSWORD = "<your-db-password>"
$env:POSTGRESQL_DATABASE = "parasol"
oc create secret generic parasol-db -n parasol-lab `
  --from-literal=POSTGRESQL_USER=$env:POSTGRESQL_USER `
  --from-literal=POSTGRESQL_PASSWORD=$env:POSTGRESQL_PASSWORD `
  --from-literal=POSTGRESQL_DATABASE=$env:POSTGRESQL_DATABASE `
  --dry-run=client -o yaml | oc apply -f -
```

For the full lab flow, start with [openshift/bootstrap/README.md](C:/Users/sergi/git/parasol-insurance-lab/openshift/bootstrap/README.md) and [docs/cicd-gitops-lab.md](C:/Users/sergi/git/parasol-insurance-lab/docs/cicd-gitops-lab.md).

Apply the legacy local-build resources only if you want to bypass GitOps and Tekton:

```powershell
oc apply -f openshift/lab/base/project.yaml
oc apply -f openshift/lab/base/amq-streams-operator.yaml
oc wait --for=jsonpath='{.status.currentCSV}' subscription/amq-streams -n openshift-operators --timeout=5m
oc wait --for=condition=Succeeded csv -l operators.coreos.com/amq-streams.openshift-operators= -n openshift-operators --timeout=10m
oc apply -f openshift/lab/base/postgres.yaml -f openshift/lab/base/app-build.yaml -f openshift/lab/base/app-runtime.yaml
oc apply -f openshift/lab/base/kafka-cluster.yaml
```

Build and roll out the app from the current workspace contents:

```powershell
oc wait --for=condition=Available deployment/parasol-db -n parasol-lab --timeout=5m
oc wait --for=condition=Ready pod -l strimzi.io/name=parasol-kafka-kafka -n parasol-lab --timeout=10m
oc start-build parasol-app -n parasol-lab --from-dir=. --follow
oc rollout status deployment/parasol-app -n parasol-lab --timeout=5m
```
