# ADR 0002: Keyless CI with GitHub OIDC and pinned third-party actions

**Status:** Accepted · **Date:** 2026-11

## Context
CI needs to push images to ECR. Long-lived AWS access keys stored in GitHub
secrets are a common breach vector. In March 2026 the `trivy-action` tags were
hijacked in a supply-chain attack, showing that mutable version tags can be
repointed to malicious code.

## Decision
- GitHub Actions assumes an IAM role via **OIDC**; no AWS keys stored anywhere.
- The trust policy pins the `sub` claim to this repo **by immutable owner/repo IDs**
  (`repo:Rakeem08@<id>/aws-eks-kubernetes-gitops@<id>:ref:refs/heads/<branch>`)
  and to specific branches only.
- The role can push to **one ECR repository** only (least privilege).
- Trivy scans every image **before push** and fails on fixable CRITICAL CVEs.
- Third-party actions should be pinned to **full commit SHAs** (next step).

## Consequences
- ✅ Nothing to leak or rotate; credentials expire after 1 hour
- ✅ A renamed/recreated repo with the same name cannot assume the role
- ✅ Vulnerable images never reach the registry (verified: blocked CVE-2026-90711)
- ⚠️ The OIDC `sub` format must match GitHub's exactly; debug with CloudTrail
- ⚠️ SHA pinning requires a bot (e.g. Dependabot) to keep actions updated