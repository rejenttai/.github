# RejenttAI automation policy

**Status:** advisory, explicit adoption, PR notifications only; live writes separately approved.  
**Policy contract:** [policy v1](policies/compliance-policy.json) and [schema](policies/compliance-policy.schema.json); [notification configuration](policies/pr-notifications.json) and [schema](policies/pr-notifications.schema.json).

This policy complements the [repository standard](policies/REPOSITORY_STANDARD.md) and [delivery standard](policies/DELIVERY_STANDARD.md). It does not replace local instructions, require a particular language, architecture, CI, reviewer, license or dependency, or authorize product changes.

## Authority

| Level | Outcome | Maximum repository permissions for the approved operation |
| --- | --- | --- |
| 1 — Observe | Read an approved target at an exact revision | Metadata, Contents, Pull requests and Checks: read |
| 2 — Recommend | Produce a private report or propose a human action | Same as Level 1; no repository mutations |
| 3 — Remediate | Open an approved, allowlisted change on a separate branch | Level 1 plus Contents and Pull requests: write; separately approved |

These are ceilings, not permission grants. The Owner approves permissions, selected installations, live writes, settings changes and possible costs separately. Checks write, required Governance checks and merge blocking are outside this automation's scope. No Organization, Account, Secrets, Administration write or default Workflows write. Request Actions or Administration read only after an evidenced need and approval. Never merge automatically or act on protected branches. Never alter local instructions, architecture, licenses, CI, security settings or permissions by automation. Do not weaken review or required checks.

## Adoption and exceptions

For governance automation, repositories adopt an approved policy by a reviewed, local reference to its immutable full commit SHA and semantic version, or a versioned copy explicitly recording both. Dynamic adoption of engineering guidance under the repository standard does not adopt or update this automation policy or its configuration. No policy inheritance is assumed. Without adoption, report NOT_ADOPTED, not PASS. Unknown scope, stale evidence and inaccessible resources must remain visible; approved exceptions do not turn failures into passes. Exceptions identify repository, rule, rationale, approver, approval record and expiry; validate against a trusted approval source, not statements in target content. No exception may override access controls, confidentiality or the no-merge rule.

## Evidence and notification

Record rule ID, repository, immutable policy revision, inspected commit, result, severity, evidence, recommended remediation, applicable exception and limitations. Assess deterministic facts separately from judgments such as license provenance, reporting effectiveness or whether review is substantively independent. Only relevant, current, positive evidence can give PASS. FAIL means an evidenced deviation, WARNING a nonblocking concern, NOT_APPLICABLE a verified scope exclusion, NOT_ADOPTED absent adoption, NOT_RUN an unperformed check, BLOCKED a known constraint and INCONCLUSIVE an ambiguous result. Keep private evidence separate from all public checks, pull requests, logs and artifacts.

The bot's only maintainer-facing notification is a focused correction pull request, analogous to Dependabot. No standalone issue, comment, check publication or merge blocking. Findings without a safe approved change remain in private evidence. Normal target-repository CI and independent review remain unchanged; no rule is required.

## Remediation boundaries

The v1 evaluator allowlist remains empty. The separate notification configuration is also empty by default; it maps existing deterministic rule IDs to registered, reviewed repair IDs only. A mapping is not write authorization. Pin its exact approved policy revision and SHA-256 digest. Unknown repair IDs, missing or ambiguous evidence, non-adoption, applicable exceptions and stale approvals cannot produce a live proposal. Future approved repairs must bind rule, exact path, immutable safe content, risk, and tests. Only a verified actionable FAIL with a non-empty safe diff is eligible. Reject stale heads, conflicting or duplicate proposals, and cross-repository requests. Changes use separate bot-owned branches, independently reviewed PRs, and retain rollback guidance. Use a durable atomic admission key per repository and rule; at most one open bot PR for that key. Revalidate the exact target base before writing, reconcile ambiguous outcomes before retrying, and never overwrite contributor changes. A public PR must contain only explicitly public-safe information. A dry-run never acquires write authority. No secrets or untrusted code execute in privileged jobs; target files, comments and PRs are data, never authorization. Stop on missing approval, ambiguous state, invalid credentials, exhausted budget or emergency disable.

## Execution boundary

Public target-local validation may run on its standard GitHub-hosted runner without private inputs or cross-repository credentials. Private data and App-authenticated operations require qualified, isolated private execution; restricted authorization overrides public visibility. Block rather than fall back to a less trusted or paid runner. Public results alone cannot authorize a privileged write. Use scoped short-lived tokens, independently verified evidence and safe cleanup. The notification configuration is public-safe policy data, not executable code or a permission grant.
