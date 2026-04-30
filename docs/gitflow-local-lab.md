# Parasol GitFlow Local Lab

## Goal

Practice a simple GitFlow-style change in Parasol while keeping Git as the source of truth and treating a tracked branch as the desired state reference.

## Constraints used for this run

- Upstream repository: `redhat-ads-tech/parasol-insurance`
- Private GitHub forks of a public repository are not supported in the same way as public forks, so this lab uses a private repo copy under `scanalesespinoza/parasol-insurance-lab`
- No OpenShift cluster available
- No GitOps controller available
- Validation limited to local build/run readiness for the selected change

## Repository and branch setup

The upstream project only exposes `main`, so the lab creates a lightweight GitFlow model in the private copy:

- `main`: stable baseline
- `dev`: integration branch for the lab
- `feature/lab-sidebar-rebrand`: short-lived feature branch

## Change selected for the 30-minute lab

The selected change updates the shared sidebar brand from `Parasol` to `Parasol Flow`. It is intentionally small, visible, and isolated to the UI shell so the exercise stays focused on flow instead of implementation complexity.

Source of truth for this lab:

- the branch contents in Git
- the pull request from `feature/lab-sidebar-rebrand` into `dev`

Desired state for this lab:

- locally, the code present in the checked out branch and packaged by Quarkus
- in a future GitOps-enabled setup, whatever branch an Argo CD `Application` or `ApplicationSet` tracks

## Commands executed

```powershell
gh repo create scanalesespinoza/parasol-insurance-lab --private --description "Private lab copy of redhat-ads-tech/parasol-insurance" --disable-issues --disable-wiki
git clone https://github.com/redhat-ads-tech/parasol-insurance.git C:\Users\sergi\git\parasol-insurance-lab
git -C C:\Users\sergi\git\parasol-insurance-lab remote rename origin upstream
git -C C:\Users\sergi\git\parasol-insurance-lab remote add origin https://github.com/scanalesespinoza/parasol-insurance-lab.git
git -C C:\Users\sergi\git\parasol-insurance-lab push -u origin main
git -C C:\Users\sergi\git\parasol-insurance-lab checkout -b dev
git -C C:\Users\sergi\git\parasol-insurance-lab push -u origin dev
git -C C:\Users\sergi\git\parasol-insurance-lab checkout -b feature/lab-sidebar-rebrand
```

## Local validation strategy

Because this environment does not have an OpenShift cluster, GitOps controller, Docker, or a running Podman machine, the validation scope is reduced to what can be proven locally without changing the architecture of the sample app:

- confirm the UI branding change in the shared layout source
- package the application with Maven
- create a PR from `feature/lab-sidebar-rebrand` into `dev`

## Validation results from this run

- `mvnw.cmd -DskipTests package`: passed
- `java -jar target/quarkus-app/quarkus-run.jar`: failed during startup because the packaged app expects PostgreSQL at host `parasol-db`

That startup failure is consistent with the sample's current production-oriented defaults and the lack of a local PostgreSQL/Kafka setup in this machine. The lab therefore validates the Git flow and the targeted source change, but not full runtime behavior.

## What was learned

- The app is a Quarkus backend serving static HTML, CSS, and JavaScript from `src/main/resources/META-INF/resources`
- The branding shell is centralized in `src/main/resources/META-INF/resources/js/layout.js`, which makes it a good candidate for a small flow exercise
- The upstream repo does not provide a `dev` branch or GitOps manifests, so the GitFlow/GitOps narrative must be modeled in the private lab repo instead of assumed from upstream
- Without a cluster or GitOps, the useful concept to practice is still the same: a branch only becomes the target state once the tracked branch advances

## If GitOps were added later

The next step would be to point a dev environment deployment definition at `dev`. In that setup:

- commits to `feature/*` would not affect the environment
- merging into `dev` would change the desired state
- the controller would reconcile actual state toward that new commit
