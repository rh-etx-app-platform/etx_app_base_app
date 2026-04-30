# Bootstrap Setup

This bootstrap layer installs the cluster-level building blocks for the in-cluster CICD and GitOps flow:

- Red Hat OpenShift GitOps operator
- Red Hat OpenShift Pipelines operator
- Tekton configuration
- a dedicated Argo CD instance for the lab
- optional GitLab operator scaffolding

Sizing guidance for the full stack is documented in [cluster-sizing.md](C:/Users/sergi/git/parasol-insurance-lab/docs/cluster-sizing.md).

## Apply order

```powershell
oc apply -f openshift/bootstrap/operators/gitops-subscription.yaml
oc apply -f openshift/bootstrap/operators/pipelines-subscription.yaml
oc apply -f openshift/bootstrap/operators/tekton-config.yaml
oc apply -f openshift/bootstrap/gitops/lab-argocd.yaml
oc apply -f openshift/bootstrap/gitops/lab-project.yaml
```

After the operators are available, create the runtime secrets outside Git and bootstrap the desired-state resources:

```powershell
oc -n parasol-lab apply -f openshift/tekton/secrets.example.yaml
oc -n parasol-lab apply -k openshift/gitops/envs/lab
```

Apply the Argo CD repository secret and the `Application` only after the in-cluster GitLab route and repository URL are known:

```powershell
oc -n parasol-cicd apply -f openshift/bootstrap/gitops/gitlab-repo-secret.example.yaml
oc -n parasol-cicd apply -f openshift/bootstrap/gitops/lab-application.yaml
```

GitLab is intentionally separated because its operator installation is heavier and OLM support is marked experimental by the vendor:

```powershell
oc apply -f openshift/bootstrap/gitlab/project.yaml
oc apply -f openshift/bootstrap/gitlab/operatorgroup.yaml
oc apply -f openshift/bootstrap/gitlab/operator-subscription.yaml
oc apply -f openshift/bootstrap/gitlab/ingressclass.yaml
oc apply -f openshift/bootstrap/gitlab/gitlab-instance.lab.yaml
oc apply -f openshift/bootstrap/gitlab/web-route.yaml
```
