# Runbook: aws-eks-kubernetes-gitops

Operational guide for building, recovering, troubleshooting, and tearing down
the platform. Every procedure here has been executed and verified.

---

## 1. Prerequisites
- AWS CLI v2, Terraform >= 1.10, kubectl, Helm, Docker
- IAM Identity Center access (`rakeem.admin`) with profiles:
  `mgmt-admin`, `dev-admin`, `prod-readonly`, `prod-admin`
- Local, git-ignored files: `dev.tfvars`, `dev.s3.tfbackend` (see `*.example`)

## 2. Start a session
```powershell
aws sso login --sso-session rakeem-sso
$env:AWS_PROFILE = "dev-admin"
aws sts get-caller-identity      # MUST show the dev account before any change
(Invoke-RestMethod https://checkip.amazonaws.com).Trim()   # must match dev.tfvars
```

## 3. Build / disaster recovery (from nothing to a live app)
```powershell
cd terraform\envs\dev
terraform init -backend-config="dev.s3.tfbackend"
terraform plan -var-file="dev.tfvars" -out="dev.tfplan"   # read it: 0 to destroy
terraform apply "dev.tfplan"                               # ~20 min
aws eks update-kubeconfig --name rakeem-dev-eks --region us-east-1 --profile dev-admin
cd ..\..\..
helm install argocd argo/argo-cd -n argocd --create-namespace --version 10.18.3
kubectl apply -f gitops/root-app.yaml
kubectl get applications -n argocd -w       # wait: all Synced + Healthy
```
If ECR was recreated (empty), re-run CI so the image is rebuilt from Git.
After install: change the Argo CD admin password, then
`kubectl -n argocd delete secret argocd-initial-admin-secret`.

## 4. Teardown (ORDER MATTERS)
Kubernetes creates AWS resources Terraform does not track (ALBs, their security
groups, EBS volumes from PVCs). Delete them first, while controllers still run.
```powershell
kubectl delete application root -n argocd
kubectl delete application tech-challenge-2 -n argocd
kubectl delete ingress --all -n tech-challenge-2
aws elbv2 describe-load-balancers --query "LoadBalancers[].LoadBalancerName" --output text
# ^ MUST be empty before continuing
cd terraform\envs\dev
terraform plan -destroy -var-file="dev.tfvars" -out="destroy.tfplan"
terraform apply "destroy.tfplan"
```
Verify: `terraform state list`, EKS clusters, NAT gateways, Elastic IPs, and
load balancers all return empty.

## 5. Troubleshooting (real incidents)

| Symptom | Cause | Fix |
|---|---|---|
| `terraform destroy` → `DependencyViolation` on a subnet | ALB created by Kubernetes still attached | Find the ENI owner (`describe-network-interfaces --filters Name=subnet-id,...`); delete the ALB, its `k8s-` target group and security groups; re-plan destroy |
| LB controller `CrashLoopBackOff`: `failed to fetch VPC ID from instance metadata` | IMDS hop limit blocks pods (by design) | Set `region` + `vpcTags` in the chart values. Do **not** loosen IMDS (ADR 0003) |
| CI: `Not authorized to perform sts:AssumeRoleWithWebIdentity` | OIDC `sub` claim doesn't match trust policy | CloudTrail → `AssumeRoleWithWebIdentity` event → copy exact `userName`; match it (IDs format) |
| CI: `Credentials could not be loaded` | `vars.AWS_ROLE_ARN` empty/misnamed | Fix the repo variable name; the workflow now fails fast on this |
| CI fails at Trivy | Fixable CRITICAL CVE | Update the dependency (e.g. `npm update <pkg>`), commit lockfile |
| NetworkPolicy exists but traffic isn't blocked | CNI not enforcing | VPC CNI `enableNetworkPolicy = "true"`; verify configmap `enable-network-policy-controller` = `true` |
| Kyverno shows `Audit`, bad pods admitted | Policy field unsupported by installed version | `kubectl apply --dry-run=server -f gitops/policies/`; use `spec.validationFailureAction: Enforce` |
| Argo app `Degraded` briefly after deploy | Pods still starting | Watch with `-w`; act only if it persists |
| Windows `docker login` to ECR fails | PowerShell pipe encoding / credential store limits | Save token to a variable, `--password`; set `credsStore` to `""` |

## 6. Break-glass access
If Identity Center sign-in fails:
1. Sign in as the **management-account root user** (2 MFA devices registered).
2. IAM Identity Center → Users → reset `rakeem.admin` password / MFA.
3. Sign out of root immediately. Root has no access keys and is never used day to day.

Root in member accounts (dev/prod) is denied by the `workloads-baseline-guardrails` SCP.