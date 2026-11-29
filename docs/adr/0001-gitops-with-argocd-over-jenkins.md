# ADR 0001: GitOps with Argo CD instead of Jenkins push deploys

**Status:** Accepted · **Date:** 2026-11

## Context
The original project deployed with Jenkins on a single EC2 instance running
`helm upgrade` against the cluster. That required cluster credentials outside
the cluster, an always-on server with SSH open, and gave no drift detection.

## Decision
Use **GitOps with Argo CD** and the **app-of-apps** pattern. GitHub Actions builds,
scans (Trivy) and pushes an immutable SHA-tagged image, then commits the new tag
to `values-dev.yaml`. Argo CD, running inside the cluster, pulls and reconciles.

## Consequences
- ✅ No cluster credentials in CI; Jenkins server and port 22 removed
- ✅ Git is the source of truth; drift is auto-corrected (self-heal)
- ✅ Disaster recovery = `terraform apply` → install Argo CD → apply `root-app.yaml` (verified)
- ✅ Rollback = `git revert`
- ⚠️ Bootstrapping Argo CD itself still needs one manual Helm install
- ⚠️ Kubernetes-created AWS resources (ALBs) must be deleted before `terraform destroy`