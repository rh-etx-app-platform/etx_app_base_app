# Parasol OpenShift Lab Runbook

## Goal

Run the Parasol lab on OpenShift with a cluster-hosted application, keeping Git as the source of truth for both application code and deployment manifests.

The lab uses Red Hat products only:

- OpenShift
- Red Hat OpenShift GitOps
- Red Hat OpenShift Pipelines
- Red Hat build/runtime images for the app and PostgreSQL
- Red Hat Streams for Apache Kafka (AMQ Streams)

The SCM endpoint is intended to run in-cluster through GitLab so the exercise does not depend on an external repository. GitLab is included as setup scaffolding because you explicitly requested it, even though it is not a Red Hat product.

Before provisioning a fresh cluster, review [cluster-sizing.md](C:/Users/sergi/git/parasol-insurance-lab/docs/cluster-sizing.md). The full in-cluster stack is not a good fit for a 32 GiB single-node cluster.

## Preconditions

- `oc` logged in with rights to create projects and workloads
- local clone of this repository
- current branch contains the intended lab change
- cluster credentials exported outside the repo

Example:

```powershell
$env:OPENSHIFT_API = "https://api.cluster.example:6443"
$env:OPENSHIFT_USER = "admin"
$env:OPENSHIFT_PASSWORD = "<provided-out-of-band>"
$env:POSTGRESQL_USER = "parasol"
$env:POSTGRESQL_PASSWORD = "<db-password>"
$env:POSTGRESQL_DATABASE = "parasol"
$env:GITLAB_REPO_URL = "https://gitlab.<apps-domain>/<group>/parasol-insurance-lab.git"
$env:GITLAB_REPO_USERNAME = "<gitlab-user>"
$env:GITLAB_REPO_TOKEN = "<gitlab-token>"
$env:GITLAB_WEBHOOK_SECRET = "<webhook-secret>"
```

## One-time environment setup

```powershell
oc login $env:OPENSHIFT_API -u $env:OPENSHIFT_USER -p $env:OPENSHIFT_PASSWORD --insecure-skip-tls-verify=true
oc apply -f openshift/lab/base/project.yaml
oc create secret generic parasol-db -n parasol-lab `
  --from-literal=POSTGRESQL_USER=$env:POSTGRESQL_USER `
  --from-literal=POSTGRESQL_PASSWORD=$env:POSTGRESQL_PASSWORD `
  --from-literal=POSTGRESQL_DATABASE=$env:POSTGRESQL_DATABASE `
  --dry-run=client -o yaml | oc apply -f -
oc apply -f openshift/lab/base/amq-streams-operator.yaml
oc apply -f openshift/bootstrap/operators/gitops-subscription.yaml
oc apply -f openshift/bootstrap/operators/pipelines-subscription.yaml
oc wait --for=jsonpath='{.status.currentCSV}' subscription/amq-streams -n openshift-operators --timeout=5m
oc wait --for=jsonpath='{.status.currentCSV}' subscription/openshift-gitops-operator -n openshift-operators --timeout=5m
oc wait --for=jsonpath='{.status.currentCSV}' subscription/openshift-pipelines-operator-rh -n openshift-operators --timeout=5m
oc wait --for=condition=Succeeded csv -l operators.coreos.com/amq-streams.openshift-operators= -n openshift-operators --timeout=10m
oc apply -f openshift/bootstrap/operators/tekton-config.yaml
oc apply -f openshift/bootstrap/gitops/lab-argocd.yaml
oc apply -f openshift/bootstrap/gitops/lab-project.yaml
oc apply -f openshift/bootstrap/gitlab/project.yaml
oc apply -f openshift/bootstrap/gitlab/operator-subscription.yaml
oc create secret generic gitlab-ci-auth -n parasol-lab `
  --from-literal=username=$env:GITLAB_REPO_USERNAME `
  --from-literal=token=$env:GITLAB_REPO_TOKEN `
  --dry-run=client -o yaml | oc apply -f -
oc create secret generic gitlab-webhook-secret -n parasol-lab `
  --from-literal=secretToken=$env:GITLAB_WEBHOOK_SECRET `
  --dry-run=client -o yaml | oc apply -f -
oc apply -k openshift/gitops/envs/lab
oc wait --for=condition=Available deployment/parasol-db -n parasol-lab --timeout=5m
oc wait --for=condition=Ready pod -l strimzi.io/name=parasol-kafka-kafka -n parasol-lab --timeout=10m
oc rollout status deployment/parasol-app -n parasol-lab --timeout=5m
```

The app deployment overrides Kafka client security to `PLAINTEXT` for this lab by setting `KAFKA_SECURITY_PROTOCOL=PLAINTEXT`. The GitOps overlay bootstraps with `parasol-app:latest`; after the first `dev` push, Tekton promotes commit-based tags into the `gitops-lab` branch.

## Enable Argo CD against the in-cluster repo

```powershell
oc create secret generic parasol-gitlab-repo -n parasol-cicd `
  --from-literal=type=git `
  --from-literal=url=$env:GITLAB_REPO_URL `
  --from-literal=username=$env:GITLAB_REPO_USERNAME `
  --from-literal=password=$env:GITLAB_REPO_TOKEN `
  --from-literal=name=parasol-gitlab `
  --dry-run=client -o yaml | oc apply -f -
```

Set the real repo URL in `openshift/bootstrap/gitops/lab-application.yaml`, then apply it:

```powershell
oc apply -f openshift/bootstrap/gitops/lab-application.yaml
```

## Validate the deployment and CICD wiring

Get the route:

```powershell
oc get route parasol-app -n parasol-lab -o jsonpath='{.spec.host}'
```

Health:

```powershell
oc get --raw /api/v1/namespaces/parasol-lab/services/http:parasol-app:8080/proxy/q/health/live
oc get --raw /api/v1/namespaces/parasol-lab/services/http:parasol-app:8080/proxy/q/health/ready
```

UI shell change:

```powershell
$route = oc get route parasol-app -n parasol-lab -o jsonpath='{.spec.host}'
Invoke-WebRequest -UseBasicParsing "http://$route/js/layout.js" | Select-Object -ExpandProperty Content
```

The deployed `layout.js` should include `Parasol Flow`.

This route is created without TLS termination in the lab manifests, so use `http://` unless you add TLS separately.

Check Tekton and the webhook endpoint:

```powershell
oc get pipeline,task,eventlistener,triggerbinding,triggertemplate -n parasol-lab
oc get route parasol-gitlab-listener -n parasol-lab -o jsonpath='{.spec.host}'
```

Check Argo CD:

```powershell
oc get argocd -n parasol-cicd
oc get route parasol-gitops-server -n parasol-cicd -o jsonpath='{.spec.host}'
```

## Troubleshooting

- `oc logs deployment/parasol-app -n parasol-lab`
- `oc logs deployment/parasol-db -n parasol-lab`
- `oc logs -l strimzi.io/name=parasol-kafka-kafka -n parasol-lab`
- `oc logs deployment/el-parasol-gitlab-listener -n parasol-lab`
- `oc get pipelineruns -n parasol-lab`
- `oc get applications.argoproj.io -n parasol-cicd`
- `oc get pods -n parasol-lab`

## Cleanup

```powershell
oc delete project parasol-lab
```
