# Parasol OpenShift Lab Exercise

## Scenario

You are operating Parasol in OpenShift and want a simple 30-minute exercise to practice:

- Git as the source of truth
- a lightweight GitFlow branch model
- the difference between a branch change and a deployed desired state
- CI promotion by commit
- CD reconciliation with Argo CD

Constraint for this variant:

- use Red Hat products only
- keep credentials and passwords out of Git; provide them via environment variables or cluster secrets
- host the repository endpoint in-cluster through GitLab so the lab does not depend on an external SCM

## Suggested branch model

- `main`: stable baseline
- `dev`: integration branch used by the lab environment
- `gitops-lab`: desired-state branch watched by Argo CD
- `feature/*`: short-lived branch for the exercise

## Exercise flow

1. Start from `dev`.

```powershell
git checkout dev
git pull --ff-only origin dev
git checkout -b feature/rebrand-sidebar
```

2. Make a tiny visible change in the shared shell.

Suggested file:

- `src/main/resources/META-INF/resources/js/layout.js`

Suggested change:

- replace the brand text with a new label such as `Parasol Flow`

3. Validate locally as far as the current environment allows.

```powershell
.\mvnw.cmd -DskipTests package
```

4. Push the feature branch and open a merge request into `dev` in the in-cluster GitLab.

```powershell
git push -u origin feature/rebrand-sidebar
```

5. Merge the change into `dev`.

Discussion point:

- Why should Tekton listen to `dev` and not to every feature branch?

6. Observe the CI handoff.

```powershell
oc get pipelineruns -n parasol-lab -w
```

Expected result:

- Tekton builds the container image for the merge commit.
- Tekton commits the promoted image tag into `gitops-lab`.

7. Observe the CD handoff.

```powershell
oc get applications.argoproj.io -n parasol-cicd
```

Expected result:

- Argo CD detects the commit on `gitops-lab`.
- Argo CD reconciles `parasol-lab` to the new image tag.

8. Re-validate what is actually deployed.

```powershell
$route = oc get route parasol-app -n parasol-lab -o jsonpath='{.spec.host}'
Invoke-WebRequest -UseBasicParsing "http://$route/js/layout.js"
```

## Discussion prompts

- What was the source of truth before the PR merged?
- What changed in Git after CI finished but before CD applied?
- Why is `gitops-lab` the desired-state branch instead of `dev`?
- What is the benefit of promoting by commit instead of letting Argo CD track the CI branch directly?
