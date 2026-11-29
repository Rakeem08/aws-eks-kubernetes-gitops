# AWS EKS Platform with GitOps, Policy-as-Code, and Keyless CI

A production-style Kubernetes platform on AWS, built with Terraform modules,
deployed with Argo CD (GitOps), secured with OIDC, Kyverno, and NetworkPolicies,
and observed with Prometheus and Grafana. Every capability below was built,
tested, and verified, and the whole environment can be rebuilt from Git.

**Total cloud cost to build and test: about $2.50**, by destroying the
environment after every session.

---

## Architecture

```mermaid
flowchart LR
    Dev["Developer"] -->|git push| GH["GitHub repo"]
    GH -->|triggers| GHA["GitHub Actions<br/>build → Trivy scan → push"]
    GHA -->|bot commits new image tag| GH

    subgraph ORG["AWS Organization"]
      MGMT["Management account<br/>Identity Center · SCPs · org CloudTrail · budget"]
      subgraph DEVACCT["Dev account · Workloads / NonProd OU"]
        ECR[("ECR<br/>immutable SHA tags")]
        STATE[("Terraform state<br/>S3 + native locking")]
        subgraph VPC["VPC 10.20.0.0/16 · 2 AZs"]
          ALB["ALB<br/>public subnets"]
          NAT["NAT gateway<br/>public subnet"]
          subgraph EKS["EKS 1.36 · Spot nodes · private subnets"]
            Argo["Argo CD<br/>app-of-apps"]
            LBC["AWS LB Controller<br/>Pod Identity"]
            App["App pods<br/>HPA · PDB · NetworkPolicy"]
            Kyv["Kyverno<br/>admission policies"]
            Prom["Prometheus · Grafana<br/>SLI + alerts"]
          end
        end
      end
      PROD["Prod account · Workloads / Prod OU<br/>same modules · planned only"]
    end

    GHA -->|OIDC role, no stored keys| ECR
    GH -->|desired state| Argo
    Argo -->|syncs| App
    LBC -->|creates from Ingress| ALB
    User(("Internet")) --> ALB
    ALB -->|only ALB subnets allowed| App
    ECR -->|image pull| App
    Kyv -.->|validates pods| App
    Prom -.->|measures pod health| App
    EKS -.->|outbound| NAT
    MGMT -.->|SSO access + guardrails| DEVACCT
    MGMT -.->|SSO access + guardrails| PROD
```

## What this demonstrates

| Area | Implementation |
|---|---|
| **Account foundation** | AWS Organizations (mgmt / dev / prod accounts, OUs), IAM Identity Center with group-based permission sets, root locked down with MFA, org-wide CloudTrail, budget alerts |
| **Guardrails** | SCP denying leaving the org, root usage, and IAM users/access keys in workload accounts |
| **Infrastructure as Code** | Reusable Terraform modules (`network`, `eks`, `ecr`), separate `dev`/`prod` environments, S3 remote state with native locking, input validation, `allowed_account_ids` |
| **Kubernetes** | EKS with access entries mapped to SSO roles, Pod Identity, managed add-ons, NetworkPolicy enforcement in the VPC CNI, Spot capacity in dev, N-1 version policy |
| **GitOps** | Argo CD app-of-apps managing the LB controller, Metrics Server, monitoring, Kyverno, and the app |
| **CI/CD security** | GitHub OIDC (no stored AWS keys), trust policy pinned to immutable repo IDs, Trivy gate before push, immutable SHA image tags, fail-fast checks |
| **Runtime security** | Kyverno enforcing ECR-only images and resource requests; NetworkPolicy allowing only the ALB to reach pods |
| **Reliability** | 2 replicas across AZs, PodDisruptionBudget, CPU-based HPA with scale-down stabilization |
| **Observability** | kube-prometheus-stack, availability SLI recording rule, critical/warning alerts |

## Verified results

### Account foundation & identity
| Claim | Evidence |
|---|---|
| Root user locked down with 2 MFA devices, no access keys | ![mfa](docs/images/root-mfa-two-devices.png) |
| Budget guardrail with forecast alerts | ![budget](docs/images/budget-guardrail.png) |
| Multi-account org: management + Workloads OU (NonProd / Prod) | ![org](docs/images/org-ou-structure.png) |
| Identity Center: admin in dev; read-only by default + admin in prod | ![sso](docs/images/sso-dev-prod-assignments.png) |
| Daily access via SSO role, not root | ![login](docs/images/sso-console-login.png) |
| CLI uses short-lived SSO credentials; no access keys on disk | ![cli](docs/images/cli-sso-no-keys.png) |
| Least privilege: prod read-only role cannot create resources (implicit deny) | ![ro](docs/images/prod-readonly-denied.png) |

### Guardrails & state
| Claim | Evidence |
|---|---|
| SCP on the Workloads OU (deny leave-org, root, IAM users/keys) | ![scp](docs/images/scp-workloads-ou.png) |
| SCP explicit deny blocks IAM user creation even for admins | ![deny](docs/images/scp-explicit-deny.png) |
| Organization-wide CloudTrail across all accounts | ![trail](docs/images/cloudtrail-org-trail.png) |
| Remote Terraform state in S3 per account (versioned, encrypted, locked) | ![state](docs/images/tfstate-bucket-dev.png) |
| Terraform refuses to run against the wrong account (`allowed_account_ids`) | ![guard](docs/images/allowed-account-ids-blocked.png) |

### Platform
| Claim | Evidence |
|---|---|
| Nodes spread across 2 AZs on Spot, private subnet IPs | ![nodes](docs/images/nodes-multi-az-spot.png) |
| Prod planned from the same modules (on-demand, NAT per AZ) | ![prod](docs/images/prod-plan-only.png) |

### CI/CD & GitOps
| Claim | Evidence |
|---|---|
| No AWS keys stored in GitHub: only a role ARN variable (OIDC) | ![vars](docs/images/github-vars-no-secrets.png) |
| Keyless CI: build, Trivy scan, push, GitOps tag bump | ![ci](docs/images/ci-green.png) |
| Trivy blocked a CRITICAL CVE (CVE-2026-90711), fixed via lockfile update | ![trivy](docs/images/trivy-blocked-critical.png) |
| Full platform rebuilt from Git; running image traced to the CI build | ![dr](docs/images/gitops-dr-rebuild.png) |
| Argo CD app-of-apps: all components Synced + Healthy | ![argocd](docs/images/argocd-all-healthy.png) |

### Reliability & observability
| Claim | Evidence |
|---|---|
| PodDisruptionBudget protects 2 replicas; CPU-only HPA | ![ha](docs/images/ha-hpa-pdb.png) |
| HPA scaled 2 → 6 under load (and back to 2 after) | ![hpa](docs/images/hpa-scaled-to-6.png) |
| Availability SLI recording rule = 1.0 | ![sli](docs/images/slo-availability-sli.png) |

### Runtime security
| Claim | Evidence |
|---|---|
| Before Kyverno: a pod from an untrusted registry was admitted | ![before](docs/images/kyverno-before.png) |
| After Kyverno: the same pod was rejected by both policies | ![after](docs/images/kyverno-after.png) |
| Before NetworkPolicy: any pod could reach the app | ![before](docs/images/netpol-before.png) |
| After NetworkPolicy: cross-namespace traffic timed out | ![after](docs/images/netpol-after.png) |
| The ALB still serves traffic and pods stay healthy | ![alb](docs/images/netpol-alb-still-works.png) |

## Real problems solved

- **OIDC trust failure:** GitHub's token `sub` claim now includes immutable owner/repo IDs. Found the exact value in **CloudTrail** and matched it, instead of loosening the trust policy.
- **Supply-chain incident:** `trivy-action` tags were removed after the March 2026 tag-hijack attack. Moved to `v0.36.0` and documented SHA pinning (ADR 0002).
- **Vulnerable dependency:** the Trivy gate blocked CVE-2026-90711 in a transitive dependency (`proxy-addr` via Express); patched via the lockfile before any image reached the registry.
- **LB controller crash (IMDS):** pods are blocked from instance metadata by design. Kept IMDS hardened; configured `region` + `vpcTags` instead (ADR 0003).
- **Kyverno in Audit mode:** the first test showed the policy wasn't blocking. A server-side dry run revealed a field unsupported by the installed version; fixed and re-verified.
- **NetworkPolicy silently ignored by default:** enabled enforcement in the VPC CNI add-on, then proved it with a real connection test.
- **Teardown `DependencyViolation`:** a Kubernetes-created ALB blocked subnet deletion. Traced the ENI owner, cleaned up, and codified the correct teardown order in the runbook.

## Repository layout

```
terraform/
  bootstrap/        S3 state buckets (one per account)
  modules/          network, eks, ecr (reusable, secure defaults)
  envs/dev/         dev environment (applied)
  envs/prod/        prod environment (planned only: on-demand, NAT per AZ)
gitops/
  root-app.yaml     Argo CD app-of-apps entry point
  apps/             one Application per component
  policies/         Kyverno ClusterPolicies
helm/tech-challenge-2/   app chart (HPA, PDB, NetworkPolicy, Ingress)
.github/workflows/ci.yml keyless build → scan → push → GitOps deploy
docs/adr/           architecture decision records
docs/runbook.md     build, DR, teardown, troubleshooting, break-glass
```

## Run it
See **[docs/runbook.md](docs/runbook.md)** for build, disaster recovery,
correct teardown order, and troubleshooting.

## Design decisions
- [ADR 0001: GitOps with Argo CD over Jenkins](docs/adr/0001-gitops-with-argocd-over-jenkins.md)
- [ADR 0002: Keyless CI with OIDC and pinned dependencies](docs/adr/0002-oidc-and-pinned-ci-dependencies.md)
- [ADR 0003: Pod Identity and locked-down IMDS](docs/adr/0003-workload-identity-and-imds.md)

## Next improvements
- Request-based SLOs (app metrics via `prom-client` or ALB metrics), not just availability
- Pin all GitHub Actions to commit SHAs with Dependabot updates
- Karpenter for node autoscaling; Argo Rollouts for canary deploys
- Mirror system images into ECR and enforce the registry policy cluster-wide
- Argo CD SSO via Identity Center instead of a local admin account
- Dedicated log-archive and security accounts; GuardDuty and Security Hub
- A staging account between dev and prod
