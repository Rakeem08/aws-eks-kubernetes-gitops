# ADR 0003: Pod Identity for workloads; keep IMDS locked down

**Status:** Accepted · **Date:** 2026-11

## Context
The AWS Load Balancer Controller crashed with
`failed to fetch VPC ID from instance metadata`. Nodes restrict IMDS
(hop limit 1), so pods cannot read node metadata or the node's IAM credentials.

## Options
1. Raise the IMDS hop limit so pods can reach metadata
2. Configure the controller explicitly and give it its own identity

## Decision
Option 2. Keep IMDS hardened. Give the controller its own IAM role via
**EKS Pod Identity**, and discover the VPC **by tag** (`vpcTags: Name=rakeem-dev-vpc`)
instead of a hard-coded VPC ID that changes on every rebuild.

## Consequences
- ✅ Pods cannot steal node credentials through IMDS
- ✅ Each workload has a narrowly scoped role (workload identity, least privilege)
- ✅ Config survives rebuilds (tags are stable, IDs are not)
- ⚠️ Every controller that needs AWS APIs must be given region/VPC explicitly