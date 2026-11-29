---
id: 2026-11-28-workload-boundary-on-lambda-roles
tier: 2
status: accepted
quiet: yes
paths:
  - infra/main.tf
  - infra/lambda.tf
  - infra/newsletter/main.tf
  - infra/newsletter/lambda.tf
---

# The two Lambda roles carry the civic workload boundary

## Problem

`civic-deployer` could make itself an admin through any `civic-*` or `newsletter-*` role. It
now changes a role only when that role carries `civic-workload-boundary`. That policy and rule
live in `yimby.watchdog/infra/iam.tf`. This repo's `civic-data-lambda` and
`newsletter-lambda` had no boundary, so the deployer could no longer change them.

## Change

Both roles set `permissions_boundary` to `civic-workload-boundary`. Each root gains an
`aws_caller_identity` data source to build the ARN.

## Invariants

- **S1** Both roles SHALL carry `civic-workload-boundary`.
- **S2** Both Lambdas SHALL still do their work under the boundary.
- **S3** The change SHALL NOT redeploy Lambda code.

## Blast radius

A boundary that missed an action a Lambda uses would break it at runtime. The boundary holds
S3 reads, DynamoDB items, SES sends, KMS decrypt and logs, which covers both roles' policies.

The data root has an unrelated pending change. The `civic-data-query` code hash differs from
the deployed code. This change does not apply it.

## Rejected

- **A full apply of the data root.** It would also redeploy `civic-data-query`, which is not
  this change.

## Verification

Applied live on 2026-11-28, as `civic-deployer`.

| Invariant | How |
|---|---|
| S1 | `get-role` shows the boundary on both. newsletter applied `0 added, 1 changed, 0 destroyed`; the data role was set with `put-role-permissions-boundary`. A targeted plan matched that one change |
| S2 | `GET /query/votes` returned 200. A bogus unsubscribe token returned the handler's own 404 after a DynamoDB query. Neither log group had an AccessDenied line |
| S3 | `civic-data-query` LastModified is unchanged, 2026-07-15 |
